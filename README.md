# Ticketera - Microservicio de Venta de Entradas (Hito Final)

![Java 17](https://img.shields.io/badge/Java-17-orange?logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.5.7-6DB33F?logo=spring&logoColor=white)
![Maven](https://img.shields.io/badge/Maven-Build-C71A36?logo=apachemaven&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-4169E1?logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)
![Security](https://img.shields.io/badge/Spring%20Security-JWT-6DB33F?logo=springsecurity&logoColor=white)
![Swagger](https://img.shields.io/badge/OpenAPI-Swagger%20UI-85EA2D?logo=swagger&logoColor=black)
![JUnit](https://img.shields.io/badge/JUnit%205%20%2B%20Mockito%20%2B%20AssertJ-194%20tests-25A162?logo=junit5&logoColor=white)
![Coverage](https://img.shields.io/badge/cobertura-100%25-brightgreen)
![Bruno](https://img.shields.io/badge/contratos-Bruno%206%2F6-F6B93B)

Ticketera es un sistema de venta de entradas para eventos independientes. Este repositorio evoluciona el **Core de Dominio Puro** construido en el Hito 3 hacia un **microservicio con Spring Boot, PostgreSQL y Docker**, manteniendo el núcleo (`domain` y `application`) completamente aislado de frameworks, siguiendo los principios de **Clean Architecture**, **Domain-Driven Design (DDD)** y **Hexagonal Architecture (Ports & Adapters)**.

---

## Links del Proyecto

- **Repositorio Frontend (Angular 21 LTS):** [ticketera-hito-final-frontend](https://github.com/pablocelva/ticketera-hito-final-frontend)
- **Despliegue Frontend (Netlify):** [ticketera-hito-2.netlify.app](https://ticketera-hito-2.netlify.app/)
- **Evolución de Hitos:** [Hito 1](https://github.com/pablocelva/hito1-ticketera) · [Hito 2](https://github.com/pablocelva/hito2-ticketera-frontend) · [Hito 3 (DDD/Hexagonal)](https://github.com/pablocelva/hito3-backend-domain-driven-design) · [Hito 4 (Spring Boot)](https://github.com/pablocelva/hito4-backend-spring-boot)

---

## Inicio Rápido

### Desarrollo local (perfil `dev`)
```bash
# 1. Crear archivo de variables de entorno (solo la primera vez)
cp .env.example .env

# 2. Levantar PostgreSQL en Docker (puerto 5433)
docker compose up -d db

# 3. Arrancar el microservicio (puerto 8081)
./mvnw spring-boot:run
```
> En Windows PowerShell usa `Copy-Item .env.example .env` y `.\mvnw.cmd spring-boot:run`.

### Scripts principales
```bash
./mvnw test                                 # 194 tests + reporte JaCoCo (consola y HTML)
./mvnw clean test jacoco:report             # Limpiar, testear y generar cobertura
bru run --env local                         # Pruebas de contrato Bruno (6/6)
docker compose up -d --build                # Stack completo en Docker (DB + API en prod)
```

- **API Base:** `http://localhost:8081/api/v1`
- **Swagger UI (`dev`):** `http://localhost:8081/swagger-ui.html` (bloqueado en `prod`)
- **Healthcheck:** `http://localhost:8081/healthcheck`

---

## Arquitectura y Estrategias Clave

```text
src/main/java/com/ticketera/
├── domain/          # Entidades, Value Objects, excepciones y puertos de repositorio
├── application/     # Casos de uso y puertos de aplicación (aislados de Spring/JPA)
└── infrastructure/  # Adaptadores REST, persistencia JPA/PostgreSQL, JWT, CORS y Swagger
```

- **Ciclo de vida del evento:** transiciones de estado con reglas de negocio (`markOnSale()`, `markSoldOut()`, `markCanceled()`), `SOLD_OUT` automático al agotar stock y cálculo dinámico `effectiveStatus()` (`FINISHED` derivado por fecha).
- **Seguridad:** autenticación **JWT stateless** con usuarios reales en PostgreSQL, `BCrypt`, roles (`ROLE_ADMIN` para mutaciones del panel admin) y CORS centralizado vía `CorsConfigurationSource`.
- **Calidad y Testing:** 194 tests con JUnit 5 + Mockito + AssertJ, 100% cobertura en núcleo (`domain` y `application`) con JaCoCo y 6/6 pruebas de contrato con Bruno.

---

## Documentación Detallada (`/docs`)

Toda la documentación técnica completa está organizada en guías dedicadas:

| Guía | Contenido |
| :--- | :--- |
| [docs/architecture-and-ddd.md](./docs/architecture-and-ddd.md) | Tecnologías y dependencias, Arquitectura Hexagonal, estructura completa de archivos, modelo de datos, Lenguaje Ubicuo y Contexto Delimitado |
| [docs/api-and-security.md](./docs/api-and-security.md) | Contratos completos de todos los endpoints REST, manejo global de errores y Swagger UI |
| [docs/docker-and-deployment.md](./docs/docker-and-deployment.md) | Infraestructura Docker, perfiles `dev`/`prod`, despliegue (Opciones A, B y C), verificación rápida y referencia de comandos |
| [docs/testing-and-contracts.md](./docs/testing-and-contracts.md) | Pruebas de contrato con Bruno (6/6), estrategia de testing y tabla completa de cobertura por clase |
