# Infraestructura Docker, Perfiles y Despliegue

[← Volver al README](../README.md)

## Infraestructura Docker

`compose.yaml` define dos servicios:

| Servicio | Imagen | Puerto | Descripción |
|---|---|---|---|
| `db` | `postgres:16-alpine` | `5433` → `5432` | Base de datos con healthcheck (`pg_isready`) y esquema inicializado en volumen nuevo (`db/init-schema.sql`) |
| `api` | Build multi-stage (`Dockerfile`) | `8081` | Microservicio en perfil prod, depends_on `db` healthy, usuario no-root |

### Dockerfile (multi-stage)

| Etapa | Imagen base | Contenido |
|---|---|---|
| Build | `maven:3.9-eclipse-temurin-17` | Compila el jar con Maven (sin tests) |
| Runtime | `eclipse-temurin:17-jre-alpine` | JRE mínimo + usuario `appuser` (no-root) |

### Esquema inicial en base nueva

El perfil prod usa `ddl-auto: validate`, que **valida** el esquema contra las entidades pero **no lo crea**. Para que una base recién creada (volumen vacío) arranque sin pasos previos, el contenedor `db` ejecuta `db/init-schema.sql` en su primer inicio (directorio `/docker-entrypoint-initdb.d`). Ese script replica exactamente el esquema que generan las entidades JPA (`cities`, `events`, `tickets`, `users`), por lo que el `validate` del perfil prod pasa desde el primer arranque.

### Credenciales

| Variable | Desarrollo (default) | Producción |
|---|---|---|
| `TICKETERA_DB_USERNAME` | `user_ticketera` | Variable de entorno requerida |
| `TICKETERA_DB_PASSWORD` | `pass_ticketera` | Variable de entorno requerida |
| `JWT_SECRET` | Secret de ejemplo en `application-dev.yml` | Variable de entorno requerida (secreto fuerte) |
| `JWT_EXPIRATION_MS` | `86400000` (24 h) | Externalizada (default `86400000`) |
| `CORS_ALLOWED_ORIGINS` | `http://localhost:5173` | Variable de entorno requerida |

> **Nota:** la autenticación ya no usa `ADMIN_USERNAME/ADMIN_PASSWORD` (se eliminaron con la migración a JWT).
> El **usuario admin se siembra solo en el perfil dev** (`admin@ticketera.com` / `admin123!`, rol
> `ROLE_ADMIN`) vía `DevDataSeeder`. En el perfil `prod` **no hay seed**: el admin debe crearse con
> `POST /api/v1/auth/register` (o provisionarse en la base) antes de usar las mutaciones del panel.

## Perfiles de ejecución

| Aspecto | `dev` (por defecto) | `prod` |
|---|---|---|
| Activación | Automática (`spring.profiles.default: dev`) | `-Dspring-boot.run.profiles=prod` |
| Credenciales BD | Fijas en `application-dev.yml` | Externalizadas en variables `TICKETERA_DB_*` (entorno o archivo `.env`) |
| Auth / seguridad | JWT stateless; admin sembrado `admin@ticketera.com` / `admin123!` (`ROLE_ADMIN`) | JWT stateless; **sin seed** (crear admin vía `/api/v1/auth/register`) |
| CORS | `http://localhost:5173` (default) | Externalizado en `CORS_ALLOWED_ORIGINS` |
| Esquema | `ddl-auto: update` (crea/actualiza tablas) | `ddl-auto: validate` (solo valida contra las entidades); en volumen nuevo lo crea `db/init-schema.sql` |
| SQL en consola | Sí (`show-sql: true`) | No |
| Swagger UI / api-docs | Habilitados | Bloqueados (propiedades + SecurityConfig) |
| Datos semilla | `DevDataSeeder` inserta el admin, 3 ciudades y 4 eventos enriquecidos si las tablas están vacías | No corre (sin seed en producción) |

Datos semilla del perfil dev:

| Ciudad | Evento | Artista | Venue | Precio | Capacidad | Disponibles | Featured | Status |
|---|---|---|---|---|---|---|---|---|
| `SCL` Santiago | `evt-braxton-001` Braxton Cook Live | Braxton Cook | Teatro Nescafé de las Artes | $45.000 | 800 | 800 | Sí | `ON_SALE` |
| `SCL` Santiago | `evt-elena-002` Elena Pinderhughes Quintet | Elena Pinderhughes | Centro Cultural Gabriela Mistral | $55.000 | 600 | 450 | Sí | `SCHEDULED` |
| `VAP` Valparaíso | `evt-internet-003` The Internet - Hive Mind Tour | The Internet | Teatro Caupolicán | $65.000 | 4500 | 4000 | Sí | `SCHEDULED` |
| `VDA` Valdivia | `evt-genevieve-004` Genevieve Artadi Solo | Genevieve Artadi | Teatro del Lago | $48.000 | 1000 | 800 | No | `SCHEDULED` |
| `SCL` Santiago | `evt-jazmin-005` Jazmin Sullivan - Heaux Tales | Jazmin Sullivan | Movistar Arena | $75.000 | 12000 | 9000 | Sí | `SCHEDULED` |
| `VAP` Valparaíso | `evt-louis-006` Louis Cole - Quality Over Opinion | Louis Cole | Centro de Convenciones | $50.000 | 2000 | 1700 | No | `SCHEDULED` |
| `VDA` Valdivia | `evt-terrace-007` Terrace Martin - Velvet Portraits | Terrace Martin | Teatro Municipal | $52.000 | 1500 | 1400 | Sí | `SCHEDULED` |

> **Nota sobre `.env` y seguridad:** el perfil prod resuelve todas sus credenciales desde variables de entorno del sistema o desde el archivo `.env` (importado vía `spring.config.import`). El perfil prod no tiene defaults — si falta alguna variable (incluido `JWT_SECRET`), la app no arranca. `.env` está ignorado por git; solo se commitea la plantilla `.env.example`. La autenticación **JWT stateless** protege las mutaciones admin (POST/PUT/DELETE events y cities) exigiendo el rol `ROLE_ADMIN` en el token. El CORS restringe los orígenes permitidos. Las passwords se almacenan con **BCrypt** en la tabla `users` (PostgreSQL).

### Verificación del aislamiento (receta del evaluador)

Con Docker y la base de datos levantados:

```powershell
# 0) Login (perfil dev) para obtener el token JWT del admin sembrado
$TOKEN = (Invoke-RestMethod -Method Post -Uri http://localhost:8081/api/v1/auth/login `
  -ContentType "application/json" `
  -Body '{"email":"admin@ticketera.com","password":"admin123!"}').token

# 1) Perfil dev: Swagger visible, mutaciones requieren token admin
mvn spring-boot:run
#    -> http://localhost:8081/swagger-ui.html opera con normalidad
#    -> POST /api/v1/events sin token → 401
#    -> POST /api/v1/events con "Authorization: Bearer $TOKEN" → 201

# 2) Perfil prod: Swagger bloqueado, API operativa (crear .env solo la primera vez)
Copy-Item .env.example .env
mvn spring-boot:run "-Dspring-boot.run.profiles=prod"
#    -> Login igual en /api/v1/auth/login (admin creado previamente)
#    -> POST /api/v1/events con "Authorization: Bearer $TOKEN" → 201
#    -> /swagger-ui.html → bloqueado
```

| URL con perfil prod activo | Resultado esperado |
|---|---|
| `/api/v1/events` | 200 con la cartelera |
| `/api/v1/auth/login` | 200 con `{ token, id, email, fullName, role }` (credenciales válidas) |
| `/swagger-ui.html` | Bloqueada (error; sin consola interactiva) |
| `/v3/api-docs` | Bloqueada (sin especificación expuesta) |
| `POST /api/v1/events` sin token | 401 Unauthorized |
| `POST /api/v1/events` con token `ROLE_ADMIN` | 201 (body válido) |


## Instrucciones de ejecución

> **Resumen rápido:** tres formas de levantar el stack completo (backend + DB), según el perfil y el modo de despliegue.

---

### 📋 Prerrequisitos comunes

- **Java 17** + **Maven 3.9+** (o usar `./mvnw`)
- **Docker Desktop** en ejecución
- **Git** (para clonar el frontend si se desea)
- **pnpm** (opcional, para el frontend)

> 💡 **Nota sobre puertos:**
> - Backend API: `8081`
> - PostgreSQL: `5433` (host) → `5432` (contenedor)
> - Frontend (Vite): `5173`

---

## 🚀 Perfil DEV (desarrollo local)

> Perfil por defecto. Ideal para desarrollo: Swagger habilitado, `ddl-auto: update`, seed automático, logs SQL.

### Opción A — Maven + Docker (recomendada para desarrollo)

```bash
# 1) Levantar solo la base de datos
docker compose up -d db

# 2) Verificar que la DB esté healthy
docker compose ps db
# Debe mostrar: STATUS "Up ... (healthy)"

# 3) Arrancar el microservicio en perfil dev (puerto 8081)
mvn spring-boot:run
# o: ./mvnw spring-boot:run
```

**Verificaciones:**
- Swagger UI: <http://localhost:8081/swagger-ui.html> ✅
- Cartelera (con seed): <http://localhost:8081/api/v1/events> ✅
- Healthcheck: <http://localhost:8081/healthcheck> → `{"status":"UP"}` ✅

> 💡 El `DevDataSeeder` (perfil dev) inserta el admin `admin@ticketera.com` / `admin123!` (`ROLE_ADMIN`), 3 ciudades y 4 eventos si las tablas están vacías.

### Opción B — Todo en Docker (dev)

```bash
# Construye la imagen y levanta DB + API en perfil dev
# Nota: requiere ajustar compose.yaml para usar perfil dev (SPRING_PROFILES_ACTIVE=dev)
docker compose -f compose.yaml -f compose.dev.yaml up -d --build
# (compose.dev.yaml no incluido por defecto; usar Opción A)
```

---

## 🏭 Perfil PROD (producción / demo final)

> Perfil endurecido: `ddl-auto: validate`, Swagger bloqueado, credenciales/JWT externalizadas, sin seed (crear admin vía `/api/v1/auth/register`).

### Opción A — Spring Boot por consola + DB por Docker (recomendado para demo)

> Ideal cuando quieres ver logs en consola y tener control total del proceso Java.

```bash
# 1) Levantar solo PostgreSQL
docker compose up -d db

# 2) Verificar DB healthy
docker compose ps db
# STATUS "Up ... (healthy)"

# 3) Crear archivo .env (solo la primera vez)
# Windows (PowerShell):
Copy-Item .env.example .env
# Linux/macOS:
cp .env.example .env

# 4) Editar .env si necesitas cambiar credenciales/CORS
# Variables requeridas en .env:
# TICKETERA_DB_URL=jdbc:postgresql://localhost:5433/ticketera_db
# TICKETERA_DB_USERNAME=user_ticketera
# TICKETERA_DB_PASSWORD=pass_ticketera
# JWT_SECRET=<secreto fuerte>
# JWT_EXPIRATION_MS=86400000
# CORS_ALLOWED_ORIGINS=http://localhost:5173

# 4) Arrancar en perfil prod
mvn spring-boot:run "-Dspring-boot.run.profiles=prod"
```

**Verificaciones:**
- Healthcheck: <http://localhost:8081/healthcheck> → `200 OK`
- Cartelera: <http://localhost:8081/api/v1/events> → `200` (array, puede estar vacío en prod)
- Swagger bloqueado: <http://localhost:8081/swagger-ui.html> → **401/403** ✅
- POST `/api/v1/events` sin token → **401** ✅
- Login/crear admin → `POST /api/v1/auth/login` / `POST /api/v1/auth/register` → **200/201**, luego `Authorization: Bearer <token>` → **201** ✅

> ⚠️ **Importante:** En prod el esquema se valida (`ddl-auto: validate`). Si la DB está vacía (volumen nuevo), el script `db/init-schema.sql` se ejecuta automáticamente al arrancar `docker compose up -d db` (gracias a `/docker-entrypoint-initdb.d/`). **No necesitas correr dev antes.**

---

### Opción B — Todo en Docker Compose (backend + DB juntos)

> Todo en contenedores. Ideal para CI/CD, staging o demo portable.

```bash
# 1) Asegúrate de tener .env creado (ver Opción A paso 3)
# 2) Levantar stack completo (DB + API en prod)
docker compose up -d --build

# 3) Verificar ambos servicios
docker compose ps
# db:    Up ... (healthy)
# api:   Up ... (healthy)
```

**Verificaciones:** mismas que Opción A.

> 💡 `docker compose up -d --build` compila la imagen, ejecuta `db/init-schema.sql` en volumen nuevo y arranca la API en prod. Todo en un comando.

---

### Opción C — Stack completo: Backend (Docker) + Frontend (consola)

> Para probar la integración completa frontend ↔ backend.

```bash
# Terminal 1: Backend + DB (prod)
docker compose up -d --build

# Terminal 2: Frontend
# 1) Clonar frontend (si no lo tienes)
git clone https://github.com/pablocelva/ticketera-hito-final-frontend.git
cd ticketera-hito-final-frontend

# 2) Instalar dependencias
pnpm install

# 3) Configurar variable de entorno para que el frontend apunte al backend en prod
# Crea .env.local en la raíz del frontend:
echo "VITE_API_BASE_URL=http://localhost:8081" > .env.local

# 4) Arrancar frontend
pnpm run dev
# Abre http://localhost:5173
```

**Verificación end-to-end:**
1. Abre <http://localhost:5173> → cartelera cargada desde backend prod
2. Compra entradas → pedido 201, stock descuenta
3. Ve a `/admin` → login con `admin@ticketera.com` / `admin123!` (perfil dev) o con el admin creado en prod → crea ciudad → crea evento → aparece en cartelera

> 💡 El frontend usa `VITE_API_BASE_URL` para saber dónde está la API. En dev usa proxy Vite; en prod apunta directo a `localhost:8081`.

---

## 🔧 Comandos de verificación rápidos

| Qué verificar | Comando |
|---|---|
| Healthcheck | `curl http://localhost:8081/healthcheck` |
| Cartelera | `curl http://localhost:8081/api/v1/events` |
| Ciudades | `curl http://localhost:8081/api/v1/cities` |
| Login (token JWT) | `curl -X POST http://localhost:8081/api/v1/auth/login -H "Content-Type: application/json" -d '{"email":"admin@ticketera.com","password":"admin123!"}'` |
| Crear evento (admin) | `curl -X POST http://localhost:8081/api/v1/events -H "Authorization: Bearer <TOKEN>" -H "Content-Type: application/json" -d '{"cityId":1,"name":"Test","venue":"X","capacity":10,"eventDate":"2026-12-15T20:00:00","price":100}'` |
| Ver logs API (Docker) | `docker compose logs -f api` |
| Ver logs DB (Docker) | `docker compose logs -f db` |
| Reset DB completo | `docker compose down -v && docker compose up -d db` |

## Referencia rápida de comandos

### Infraestructura

```bash
docker compose up -d                                        # levantar PostgreSQL
docker compose ps                                           # verificar estado healthy
docker compose stop                                         # detener conservando datos
docker compose down -v                                      # detener y borrar datos
docker exec -it pg-ticketera psql -U user_ticketera -d ticketera_db -c "SELECT id, name, artist, price, capacity, available_tickets, status, featured FROM events;"
```

### Aplicación

```bash
Copy-Item .env.example .env                                 # crear .env (solo la primera vez, solo Windows)
mvn spring-boot:run                                         # perfil dev (default)
mvn spring-boot:run "-Dspring-boot.run.profiles=prod"       # perfil prod
```

### Build y testing

```bash
mvn clean compile                                           # compilar
mvn test                                                    # ejecutar 194 tests
mvn clean test jacoco:report                                # tests + reporte de cobertura
bru run --env local                                         # tests de contrato (requiere app levantada)
```

### Reset completo

```bash
docker compose down -v && docker compose up -d              # resetear DB
# reiniciar Spring Boot, luego:
bru run --env local                                         # ejecutar contratos contra datos frescos
```
