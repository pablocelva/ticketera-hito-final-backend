# Arquitectura, Stack y Modelo de Dominio (DDD)

[← Volver al README](../README.md)

## Tecnologías y dependencias

### Lenguaje y plataforma
- **Java 17** sobre **Spring Boot 3.5.7** (`spring-boot-starter-parent`)
- **Hibernate** como proveedor JPA (incluido en `spring-boot-starter-data-jpa`)

### Build
- **Apache Maven** — Sistema de construcción y gestión de dependencias
- **spring-boot-maven-plugin** — Empaqueta el jar ejecutable y permite arrancar con `mvn spring-boot:run`

### Infraestructura
- **Docker / Docker Compose** — Provisiona la base de datos del microservicio (`compose.yaml`)
- **PostgreSQL 16** — Base de datos relacional persistente (contenedor `pg-ticketera`, puerto `5433`)

### Dependencias principales

| Dependencia | Versión | Propósito |
|---|---|---|
| `spring-boot-starter-web` | gestionada por Spring Boot | API REST con Spring Web MVC y Tomcat embebido |
| `spring-boot-starter-validation` | gestionada por Spring Boot | Validación declarativa con Jakarta Bean Validation (`@Valid`, `@NotBlank`, etc.) |
| `spring-boot-starter-data-jpa` | gestionada por Spring Boot | Persistencia con Spring Data JPA e Hibernate |
| `postgresql` | gestionada por Spring Boot | Driver JDBC de PostgreSQL (scope `runtime`) |
| `spring-boot-starter-security` | gestionada por Spring Boot | Autenticación JWT stateless (login/register) y autorización por roles para las mutaciones admin |
| `springdoc-openapi-starter-webmvc-ui` | 2.8.9 | Especificación OpenAPI 3 y Swagger UI interactiva |

### Dependencias de testing (scope: test)

| Dependencia | Versión | Propósito |
|---|---|---|
| `spring-boot-starter-test` | gestionada por Spring Boot | Incluye JUnit 5 (API, engine y params), Mockito, AssertJ y MockMvc |
| `h2` | gestionada por Spring Boot | Base de datos en memoria para tests de integración de Security (scope `test`) |

### Plugins de Maven

| Plugin | Versión | Propósito |
|---|---|---|
| `spring-boot-maven-plugin` | 3.5.7 | Genera el jar ejecutable y habilita `mvn spring-boot:run` |
| `maven-surefire-plugin` | gestionada por Spring Boot | Ejecuta la suite de tests con soporte para nombres legibles de JUnit 5 |
| `jacoco-maven-plugin` | 0.8.15 | Instrumenta el código y genera reportes de cobertura (instrucciones, ramas, métodos, líneas). Excluye `com/ticketera/infrastructure/**` y la clase bootstrap `TicketeraApplication` |
| `jacoco-console-reporter` | 1.3.2 | Imprime un resumen de cobertura directamente en la consola |

> **Nota sobre cobertura:** la capa `infrastructure` (detalles técnicos: adaptador de persistencia JPA y notificador por email), los contratos de `domain/repository` (interfaces puras sin lógica) y la clase bootstrap `TicketeraApplication` quedan **excluidos** del reporte de cobertura. Esto se configura con la propiedad `sonar.coverage.exclusions` (usada por el console-reporter) y con `<excludes>` en `jacoco-maven-plugin` (usada por el reporte HTML). La cobertura se mide sobre `domain` (entidades, value objects, excepciones) y `application` (casos de uso). Los enums simples como `EventStatus` se marcan como 100% cubiertos automáticamente ya que no contienen lógica ejecutable; su cobertura depende de las clases que los referencian.

## Arquitectura

El proyecto está organizado en capas según Clean Architecture, con dependencias apuntando siempre hacia el dominio (DDD):

- **`domain`**: el corazón del sistema. Entidades (Aggregate Roots), Value Objects, excepciones de negocio y contratos (interfaces de repositorio y servicios). Sin dependencias de producción.
- **`application`**: casos de uso que orquestan las reglas del dominio. Dependen únicamente de contratos de `domain`.
- **`infrastructure`**: adaptadores que implementan los contratos del dominio (persistencia JPA/PostgreSQL, notificación por email) y exponen la interfaz de red (controladores REST, DTOs y manejo global de errores). Aislada del dominio y **excluida del reporte de cobertura**.

Las interacciones externas se modelan como interfaces inyectadas por constructor, de modo que la capa de dominio nunca depende de una implementación concreta.

### Estructura del directorio

```
hito4-backend-spring-boot/
├── Dockerfile
├── pom.xml
├── compose.yaml
├── db/
│   └── init-schema.sql
├── .env.example
├── README.md
├── bruno/
│   └── ticketera-api/
│       ├── 01-listar-eventos.bru
│       ├── 02-crear-evento.bru
│       ├── 03-comprar-entradas.bru
│       ├── 04-compra-sin-stock.bru
│       ├── 05-evento-inexistente.bru
│       ├── 06-compra-invalida.bru
│       ├── bruno.json
│       └── environments/local.bru
└── src/
    ├── main/java/com/ticketera/
    │   ├── TicketeraApplication.java
    │   ├── application/
    │   │   ├── port/
    │   │   │   └── MessageNotifier.java
    │   │   └── usecase/
    │   │       ├── CreateCityUseCase.java
    │   │       ├── CreateEventUseCase.java
    │   │       ├── DeleteCityUseCase.java
    │   │       ├── DeleteEventUseCase.java
    │   │       ├── GetCitiesUseCase.java
    │   │       ├── GetCityDetailsUseCase.java
    │   │       ├── GetEventDetailsUseCase.java
    │   │       ├── GetEventsUseCase.java
    │   │       ├── GetEventTicketsUseCase.java
    │   │       ├── OrderResult.java
    │   │       ├── ProcessOrderUseCase.java
    │   │       ├── SendBookingConfirmationUseCase.java
    │   │       ├── UpdateCityUseCase.java
    │   │       └── UpdateEventUseCase.java
    │   ├── domain/
    │   │   ├── entity/
    │   │   │   ├── City.java
    │   │   │   ├── Customer.java
    │   │   │   ├── Event.java
    │   │   │   ├── Ticket.java
    │   │   │   └── TicketPool.java
    │   │   ├── exception/
    │   │   │   ├── CityNotFoundException.java
    │   │   │   ├── EventNotFoundException.java
    │   │   │   ├── InvalidEmailException.java
    │   │   │   ├── InvalidOrderException.java
    │   │   │   └── SoldOutException.java
    │   │   ├── repository/
    │   │   │   ├── CityRepository.java
    │   │   │   ├── EventRepository.java
    │   │   │   └── TicketRepository.java
    │   │   └── valueobject/
    │   │       ├── CityId.java
    │   │       ├── Email.java
    │   │       ├── EventId.java
        │   │       ├── EventStatus.java
        │   │       ├── Money.java
        │   │       ├── OrderStatus.java
    │   │       ├── TicketId.java
    │   │       └── TicketQuantity.java
    │   └── infrastructure/
    │       ├── config/
    │       │   ├── ApplicationConfig.java
    │       │   ├── DevDataSeeder.java
    │       │   └── SecurityConfig.java
    │       ├── notification/
    │       │   └── EmailNotificationService.java
    │       ├── persistence/
    │       │   ├── CityEntity.java
    │       │   ├── CityJpaRepository.java
    │       │   ├── EventEntity.java
    │       │   ├── EventJpaRepository.java
    │       │   ├── JpaCityRepository.java
    │       │   ├── JpaEventRepository.java
    │       │   ├── JpaTicketRepository.java
    │       │   ├── TicketEntity.java
    │       │   └── TicketJpaRepository.java
    │       └── web/
    │           ├── config/
    │           │   └── OpenApiConfig.java
    │           ├── controller/
    │           │   ├── CityController.java
    │           │   ├── EventController.java
    │           │   ├── HealthController.java
    │           │   └── TicketOrderController.java
    │           ├── dto/
    │           │   ├── ApiResponse.java
    │           │   ├── CityRequestDto.java
    │           │   ├── CityResponseDto.java
    │           │   ├── CreateEventRequest.java
    │           │   ├── ErrorResponse.java
    │           │   ├── EventResponse.java
    │           │   ├── OrderResponse.java
    │           │   ├── TicketOrderRequest.java
    │           │   ├── TicketResponseDto.java
    │           │   ├── UpdateCityRequest.java
    │           │   └── UpdateEventRequest.java
    │           └── GlobalExceptionHandler.java
    ├── main/resources/
    │   ├── application.yml
    │   ├── application-dev.yml
    │   └── application-prod.yml
    └── test/java/com/ticketera/
        ├── application/usecase/
        │   ├── CreateCityUseCaseTest.java
        │   ├── CreateEventUseCaseTest.java
        │   ├── DeleteCityUseCaseTest.java
        │   ├── DeleteEventUseCaseTest.java
        │   ├── GetCitiesUseCaseTest.java
        │   ├── GetCityDetailsUseCaseTest.java
        │   ├── GetEventDetailsUseCaseTest.java
        │   ├── GetEventsUseCaseTest.java
        │   ├── GetEventTicketsUseCaseTest.java
        │   ├── ProcessOrderUseCaseTest.java
        │   ├── SendBookingConfirmationUseCaseTest.java
        │   ├── UpdateCityUseCaseTest.java
        │   └── UpdateEventUseCaseTest.java
        ├── domain/
        │   ├── entity/
        │   │   ├── CityTest.java
        │   │   ├── CustomerTest.java
        │   │   ├── EventTest.java
        │   │   ├── TicketPoolTest.java
        │   │   └── TicketTest.java
        │   └── valueobject/
        │       ├── CityIdTest.java
        │       ├── EmailTest.java
        │       ├── EventIdTest.java
        │       ├── EventStatusTest.java
        │       ├── MoneyTest.java
        │       ├── OrderStatusTest.java
        │       ├── TicketIdTest.java
        │       └── TicketQuantityTest.java
        └── infrastructure/
            ├── config/
            │   └── SecurityConfigTest.java
            ├── persistence/
            │   └── JpaEventRepositoryTest.java
            └── web/
                ├── controller/
                │   ├── CityControllerTest.java
                │   ├── EventControllerTest.java
                │   └── TicketOrderControllerTest.java
                ├── dto/
                │   └── ApiResponseTest.java
                └── exception/
                    └── GlobalExceptionHandlerTest.java
```

### Descripción de archivos

**Arranque del microservicio:**

| Archivo | Responsabilidad |
|---|---|
| `TicketeraApplication.java` | Clase principal `@SpringBootApplication` ubicada en la raíz `com.ticketera`. Punto de entrada del microservicio; su escaneo de componentes cubre todas las capas. Excluida de la medición de cobertura por ser código de bootstrap sin lógica de negocio. |

**Configuración de Spring (composition root y perfiles):**

| Archivo | Responsabilidad |
|---|---|
| `ApplicationConfig.java` | Clase `@Configuration` que actúa como *composition root*: registra los catorce casos de uso como beans (`@Bean`), inyectándoles los adaptadores de infraestructura. Mantiene `domain` y `application` libres de anotaciones de framework. |
| `OpenApiConfig.java` | Bean `OpenAPI` con la metadata de la documentación. Anotado con `@Profile("dev")`: fuera del perfil dev ni siquiera se registra en el contexto. |
| `DevDataSeeder.java` | `CommandLineRunner` acotado al perfil `dev` (`@Profile("dev")`): siembra el **usuario admin** (`admin@ticketera.com` / `admin123`, rol `ROLE_ADMIN`), el **usuario cliente** (`user@ticketera.com` / `user123`, rol `ROLE_USER`), tres ciudades (`SCL` Santiago, `VAP` Valparaíso, `VDA` Valdivia) y los **7 eventos de los artistas del proyecto** (*Braxton Cook, Elena Pinderhughes, The Internet, Genevieve Artadi, Jazmin Sullivan, Louis Cole, Terrace Martin*). |
| `SecurityConfig.java` | `@Configuration` con `@EnableWebSecurity`: define un `SecurityFilterChain` con **JWT stateless**, CSRF deshabilitado (API stateless), sesiones `STATELESS` y CORS centralizado via `CorsConfigurationSource`. Registra `JwtAuthenticationFilter` antes del filtro de autenticación por usuario/contraseña y un `DaoAuthenticationProvider` apoyado en `CustomUserDetailsService` (que carga los usuarios de la tabla `users`). Lectura pública (GET events/cities/tickets, POST orders, healthcheck, `/api/v1/auth/**`, Swagger en dev). Mutaciones admin protegidas con rol `ROLE_ADMIN` (POST/PUT/DELETE events y cities). Passwords con BCrypt. |

**Recursos de configuración e infraestructura local:**

| Archivo | Responsabilidad |
|---|---|
| `src/main/resources/application.yml` | Configuración común: puerto `8081`, nombre de la aplicación y perfil por defecto (`dev`). |
| `src/main/resources/application-dev.yml` | Perfil desarrollo: credenciales locales de Docker, `ddl-auto: update`, SQL en consola, Swagger habilitado, CORS permitido desde `localhost:5173` y secret/firma JWT con valores de ejemplo (`JWT_SECRET`, `JWT_EXPIRATION_MS`). |
| `src/main/resources/application-prod.yml` | Perfil producción: credenciales externalizadas (`TICKETERA_DB_URL/USERNAME/PASSWORD`, `JWT_SECRET`, `JWT_EXPIRATION_MS`, `CORS_ALLOWED_ORIGINS`), `ddl-auto: validate`, SQL silencioso y Swagger deshabilitado. Importa opcionalmente el archivo `.env`. |
| `compose.yaml` | Docker Compose con dos servicios: `db` (PostgreSQL 16 para desarrollo) y `api` (build multi-stage desde Dockerfile, perfil prod, dependencia de DB healthy). El servicio `db` monta `db/init-schema.sql` en `/docker-entrypoint-initdb.d/` para inicializar el esquema automáticamente en un volumen vacío. |
| `db/init-schema.sql` | DDL PostgreSQL que replica el esquema que generan las entidades JPA (`cities`, `events`, `tickets` y `users`). Se ejecuta una sola vez, en el primer arranque del contenedor `db` con el volumen de datos vacío, y deja el esquema listo para que el perfil prod (`ddl-auto: validate`) pueda validar contra tablas existentes. |
| `.env.example` | Plantilla commiteada con todas las variables: BD (`TICKETERA_DB_*`), JWT (`JWT_SECRET`, `JWT_EXPIRATION_MS`) y CORS (`CORS_ALLOWED_ORIGINS`). Se copia a `.env` (ignorado por git). |

**Entidades (Aggregate Roots):**

| Archivo | Responsabilidad |
|---|---|
| `Event.java` | Aggregate Root del contexto Ticketing. Identificado por un `EventId` (String code) y un `Long id` (PK auto-generado), vinculado a una `CityId`. Contiene nombre, venue, capacidad, artista, fecha/hora del evento, precio (`Money`), URL de imagen, bandera `featured` y estado (`EventStatus`). Delega el control de inventario a su `TicketPool`. Expone `hasAvailability()`, `getAvailableTickets()`, `getTicketSold()`, `hasSoldTickets()`, `reserveTickets(TicketQuantity)` y `updateDetails(...)` como puntos de entrada para modificar el estado. Modela el ciclo de vida del evento con `markOnSale()`, `markSoldOut()` y `markCanceled()` (con reglas de negocio que impiden transiciones inválidas desde agotado/cancelado); `reserveTickets()` marca `SOLD_OUT` automáticamente al agotarse las entradas, y `effectiveStatus(now)` computa el estado vigente derivando `FINISHED` a partir de la fecha del evento. Incluye la fábrica estática `reconstitute(...)` para reconstruir el agregado desde la base de datos. |
| `Ticket.java` | Entidad que representa una entrada vendida, identificada por un `TicketId` (UUID) y vinculada a un `EventId` (VO). Almacena nombre y email del cliente (`Email` VO, null para anónimos). Incluye campos enriquecidos de la orden: `orderId`, `unitPrice` (Money), `totalAmount` (Money), `status` (OrderStatus) y `createdAt`. |
| `TicketPool.java` | Entidad interna que gestiona el stock de entradas disponibles. Valida que la capacidad sea positiva y que haya stock suficiente antes de reservar, evitando la sobreventa. Su constructor de reconstitución `(capacidad, disponibles)` valida que las disponibles estén entre 0 y la capacidad. |
| `Customer.java` | Entidad que representa a la persona que compra entradas, identificada por un `id` único y un email válido (Value Object `Email`). |
| `City.java` | Entidad que representa una ciudad, identificada por un `Long id` (PK auto-generado) y un `String code` (código inmutable). Tiene un `name` mutable que se modifica con `rename()`. El campo `id` se establece después de persistir con `setId(Long)`. |

**Value Objects:**

| Archivo | Responsabilidad |
|---|---|
| `EventId.java` | Identificador inmutable de un evento. Rechaza `null` y valores en blanco. |
| `CityId.java` | Identificador de ciudad envuelto en un `Long`. Rechaza `null`. Implementa `equals()` y `hashCode()` para comparación consistente. |
| `TicketId.java` | Identificador de entrada envuelto en un `String` (UUID). Rechaza `null` y valores en blanco, normaliza con trim. |
| `TicketQuantity.java` | Cantidad de entradas de una orden. Rechaza valores ≤ 0 (`InvalidOrderException`). |
| `Money.java` | Precio de una entrada. Rechaza valores ≤ 0 (`InvalidOrderException`). |
| `Email.java` | Email normalizado (trim + minúsculas). Rechaza `null`, vacíos o formatos inválidos (`InvalidEmailException`). |
| `EventStatus.java` | Enum que representa los estados posibles de un evento: `SCHEDULED`, `ON_SALE`, `SOLD_OUT`, `LIVE`, `FINISHED`, `CANCELED`. Se persiste como `String` en la base de datos; solo se almacenan `SCHEDULED`, `ON_SALE`, `SOLD_OUT` y `CANCELED` (el resto se reporta derivado o no se usa). |
| `OrderStatus.java` | Enum que representa los estados posibles de una orden: `CONFIRMED`, `CANCELLED`, `REFUNDED`. Se usa en `Ticket` y `OrderResult` para rastrear el estado de la compra. |

**Casos de uso:**

| Archivo | Responsabilidad |
|---|---|
| `ProcessOrderUseCase.java` | Procesa una orden: construye los Value Objects, busca el evento, reserva las entradas, **persiste el cambio con `save()`**, **crea una entrada en la tabla `tickets` por cada unidad comprada** con precio unitario (Money), total (Money), estado (`OrderStatus.CONFIRMED`), orderId (UUID) y fecha de creación, notifica al administrador y retorna un `OrderResult` enriquecido. Depende de `EventRepository`, `TicketRepository` y `MessageNotifier`. |
| `CreateEventUseCase.java` | Crea un nuevo evento generando su identificador (`UUID`), asignando la `cityId` proporcionada, delegando las validaciones al dominio, persistiéndolo y devolviendo el `Long id` generado. Aplica el `status` opcional de la petición (`applyStatus`) para publicar/cancelar el evento al crearlo. Depende de `EventRepository`. |
| `GetEventsUseCase.java` | Consulta la cartelera completa delegando en `EventRepository.findAll()`. |
| `GetEventDetailsUseCase.java` | Consulta un evento por identificador (`Long`) y lanza `EventNotFoundException` cuando no existe. |
| `UpdateEventUseCase.java` | Actualiza nombre, lugar, capacidad y demás atributos de un evento existente. Valida que la nueva capacidad no sea menor que las entradas vendidas. Aplica el `status` opcional de la petición (`applyStatus`) para publicar/cancelar el evento durante la actualización. Depende de `EventRepository`. |
| `DeleteEventUseCase.java` | Elimina un evento que no tenga entradas vendidas. Lanza `InvalidOrderException` si tiene ventas. Depende de `EventRepository`. |
| `GetEventTicketsUseCase.java` | Consulta todas las entradas vendidas de un evento. Depende de `TicketRepository`. |
| `CreateCityUseCase.java` | Crea una nueva ciudad con código y nombre, persistiéndola y devolviendo el `Long id` generado. Depende de `CityRepository`. |
| `GetCitiesUseCase.java` | Consulta todas las ciudades delegando en `CityRepository.findAll()`. |
| `GetCityDetailsUseCase.java` | Consulta una ciudad por identificador y lanza `CityNotFoundException` cuando no existe. |
| `UpdateCityUseCase.java` | Actualiza el nombre de una ciudad existente (el código es inmutable). Depende de `CityRepository`. |
| `DeleteCityUseCase.java` | Elimina una ciudad. Depende de `CityRepository`. |
| `SendBookingConfirmationUseCase.java` | Envía una confirmación de reserva al cliente. Depende de `MessageNotifier` (inyectado por constructor). |
| `OrderResult.java` | Record de aplicación que transporta el resultado de una orden hacia la capa de presentación. Contiene `id` (UUID), `eventId`, `eventName`, `customerName`, `customerEmail`, `ticketsPurchased`, `remainingTickets`, `unitPrice`, `totalPrice`, `status` (CONFIRMED/CANCELLED/REFUNDED) y `createdAt`. |

**Puertos de Aplicación:**

| Archivo | Responsabilidad |
|---|---|
| `MessageNotifier.java` | Interfaz que define el contrato para envío de notificaciones. Permite cambiar la implementación (SMS, email, push) sin modificar la capa de aplicación. |

**Contratos (interfaces del dominio):**

| Archivo | Responsabilidad |
|---|---|
| `EventRepository.java` | Contrato para acceso a datos de eventos (`Optional<Event> findById(Long)`, `List<Event> findAll()`, `Long save(Event)`, `void deleteById(Long)`). |
| `TicketRepository.java` | Contrato para acceso a datos de entradas vendidas (`List<Ticket> findByEventId(Long)`, `void save(Ticket)`). |
| `CityRepository.java` | Contrato para acceso a datos de ciudades (`Optional<City> findById(Long)`, `List<City> findAll()`, `Long save(City)`, `void deleteById(Long)`). |

**Excepciones personalizadas:**

| Archivo | Responsabilidad |
|---|---|
| `SoldOutException.java` | Se lanza cuando no hay entradas suficientes para satisfacer una reserva. |
| `EventNotFoundException.java` | Se lanza cuando no existe el evento solicitado (se mapeará a HTTP 404 desde la capa web). |
| `CityNotFoundException.java` | Se lanza cuando no existe la ciudad solicitada (se mapea a HTTP 404). |
| `InvalidOrderException.java` | Se lanza cuando una orden tiene datos inválidos (cantidad o precio ≤ 0). |
| `InvalidEmailException.java` | Se lanza cuando un email no es válido. |

**Capa Web REST (controladores y manejo de errores):**

| Archivo | Responsabilidad |
|---|---|
| `EventController.java` | `@RestController` de la cartelera: `GET /api/v1/events`, `GET /api/v1/events/{id}`, `POST /api/v1/events`, `PUT /api/v1/events/{id}`, `DELETE /api/v1/events/{id}` y `GET /api/v1/events/{id}/tickets`. Valida la entrada con `@Valid` y delega en los casos de uso correspondientes. |
| `TicketOrderController.java` | `@RestController` de compras: `POST /api/v1/orders`. Ejecuta `ProcessOrderUseCase` y, si se proporciona email, dispara `SendBookingConfirmationUseCase`. Retorna 201 con el detalle de la compra. |
| `CityController.java` | `@RestController` de ciudades: CRUD completo (`GET`, `GET/{id}`, `POST`, `PUT/{id}`, `DELETE/{id}`). |
| `HealthController.java` | `@RestController` de salud: `GET /healthcheck`. Retorna 200 OK para verificar que el servicio está activo. |
| `GlobalExceptionHandler.java` | `@RestControllerAdvice` que centraliza el mapeo de excepciones de negocio y validación a respuestas JSON unificadas (`ErrorResponse`), sin exponer stacktraces. |

**DTOs de la capa web (records):**

| Archivo | Responsabilidad |
|---|---|
| `CreateEventRequest.java` | Petición de creación de evento con `cityId`, `name`, `venue`, `capacity`, `artist`, `eventDate`, `eventTime`, `price`, `imageUrl`, `featured` y `status` (opcional). Validaciones `@NotBlank`/`@Positive`/`@NotNull`. |
| `UpdateEventRequest.java` | Petición de actualización de evento con `name`, `venue`, `capacity`, `artist`, `eventDate`, `eventTime`, `price`, `imageUrl`, `featured` y `status` (opcional). |
| `TicketOrderRequest.java` | Petición de compra (`eventId`, `quantity`, `customerName?`, `customerEmail?` con `@Email`, `unitPrice?`). |
| `EventResponse.java` | Respuesta de cartelera/detalle con `id`, `code`, `cityId`, `name`, `venue`, `capacity`, `availableTickets`, `ticketsSold`, `artist`, `eventDate`, `eventTime`, `price`, `imageUrl`, `featured`, `status`. Se construye con `fromDomain(Event)`, calculando `status` mediante `effectiveStatus(now)`. |
| `OrderResponse.java` | Confirmación de compra construida desde `OrderResult`. Contiene `id`, `eventId`, `eventName`, `customerName`, `customerEmail`, `ticketsPurchased`, `remainingTickets`, `unitPrice`, `totalPrice`, `status`, `createdAt`. |
| `TicketResponseDto.java` | Respuesta de una entrada vendida con `id`, `eventId`, `customerName`, `customerEmail`. |
| `CityRequestDto.java` | Petición de creación de ciudad (`code`, `name`). |
| `CityResponseDto.java` | Respuesta de ciudad con `id`, `code` y `name`. |
| `UpdateCityRequest.java` | Petición de actualización de ciudad (solo `name`, el código es inmutable). |
| `CreateCityRequest.java` | Petición de creación de ciudad con `code` y `name`. |
| `ApiResponse.java` | DTO de respuesta exitosa genérica con `message` y `name`. |
| `ErrorResponse.java` | JSON unificado de errores (`code`, `message`, `timestamp`) con fábrica estática `of(...)`. |

**Infraestructura (excluida de cobertura):**

| Archivo | Responsabilidad |
|---|---|
| `EventEntity.java` | Modelo de persistencia JPA (`@Entity`, tabla `events`) con columnas `id` (Long, auto-generado), `code`, `city_id`, `name`, `venue`, `capacity`, `available_tickets`, `artist`, `event_date`, `event_time`, `price`, `image_url`, `featured`, `status`. Mapea desde/hacia el agregado `Event` mediante `fromDomain()`/`toDomain()`. |
| `TicketEntity.java` | Modelo de persistencia JPA (`@Entity`, tabla `tickets`) con columnas `id` (String UUID), `event_id` (Long), `customer_name`, `customer_email`, `order_id` (VARCHAR), `unit_price` (DOUBLE), `total_amount` (DOUBLE), `status` (VARCHAR), `created_at` (TIMESTAMP). Mapea desde/hacia la entidad `Ticket`. |
| `CityEntity.java` | Modelo de persistencia JPA (`@Entity`, tabla `cities`) con columnas `id` (Long, auto-generado), `code` (String único), `name`. Mapea desde/hacia la entidad `City`. |
| `EventJpaRepository.java` | Interfaz que hereda de `JpaRepository<EventEntity, Long>` (Spring Data). Genera las operaciones CRUD de forma automática. |
| `TicketJpaRepository.java` | Interfaz que hereda de `JpaRepository<TicketEntity, String>` con método `findByEventId(Long)`. |
| `CityJpaRepository.java` | Interfaz que hereda de `JpaRepository<CityEntity, Long>` (Spring Data). |
| `JpaEventRepository.java` | Adaptador `@Repository` que implementa el puerto del dominio `EventRepository`, delegando en `EventJpaRepository` y traduciendo entidad ↔ dominio. |
| `JpaTicketRepository.java` | Adaptador `@Repository` que implementa `TicketRepository`, delegando en `TicketJpaRepository`. |
| `JpaCityRepository.java` | Adaptador `@Repository` que implementa `CityRepository`, delegando en `CityJpaRepository`. |
| `EmailNotificationService.java` | Implementación `@Component` de `MessageNotifier` que imprime el email en consola. |

### Nota sobre la arquitectura

La estructura de este proyecto combina tres patrones complementarios:

- **Clean Architecture**: separación en capas (`domain`, `application`, `infrastructure`) con dependencias apuntando hacia el núcleo.
- **Domain-Driven Design (DDD)**: modelado del negocio con entidades, Value Objects auto-validantes, Aggregate Roots y lenguaje ubicuo.
- **Hexagonal Architecture (Ports & Adapters)**: puertos (`application/port/` y `domain/repository/`) para servicios externos y adaptadores (`infrastructure/persistence/`, `infrastructure/notification/`) para implementaciones concretas.

## Modelo de datos

```mermaid
erDiagram
    CITIES {
        bigint id PK "Auto-generado"
        varchar code UK "Codigo de ciudad"
        varchar name "Nombre"
    }
    EVENTS {
        bigint id PK "Auto-generado"
        varchar code UK "Identificador unico"
        bigint city_id FK "Ciudad"
        varchar name "Nombre"
        varchar venue "Lugar"
        int capacity "Capacidad total"
        int available_tickets "Disponibles"
        varchar artist "Artista o banda"
        datetime event_date "Fecha y hora"
        varchar event_time "Hora legible"
        double price "Precio de entrada"
        varchar image_url "URL de imagen"
        boolean featured "Destacado"
        varchar status "Estado del evento"
    }
    TICKETS {
        varchar id PK "UUID de la entrada"
        bigint event_id FK "Evento"
        varchar customer_name "Nombre del cliente"
        varchar customer_email "Email del cliente"
        varchar order_id "ID de la orden"
        double unit_price "Precio unitario"
        double total_amount "Precio total"
        varchar status "Estado de la orden"
        bigint user_id FK "Usuario registrado (opcional)"
        datetime created_at "Fecha de creacion"
    }
    USERS {
        bigint id PK "Auto-generado"
        varchar email UK "Email del usuario"
        varchar full_name "Nombre completo"
        varchar encoded_password "Password (BCrypt)"
        varchar role "Rol (ROLE_ADMIN / ROLE_USER)"
        datetime created_at "Fecha de creacion"
    }
    CITIES ||--o{ EVENTS : "tiene"
    EVENTS ||--o{ TICKETS : "genera"
    USERS ||--o{ TICKETS : "registra"
```

## Lenguaje Ubicuo

Glosario compartido entre el equipo de negocio y el equipo técnico. Cada término de esta lista se usa de forma idéntica en el código, los tests y la documentación.

| Término | Definición |
|---|---|
| `Event` | Reunión pública con artista, sede, fecha, precio y capacidad definidos. Raíz del agregado del contexto Ticketing. Incluye estado (`SCHEDULED`, `ON_SALE`, `SOLD_OUT`, `LIVE`, `FINISHED`, `CANCELED`) y bandera `featured` para destacados en la cartelera. |
| `Ticket` | El derecho a asistir a un `Event`. Una unidad del inventario del `Event`. Incluye datos de la orden: `orderId`, precio unitario/total, estado (`CONFIRMED`, `CANCELLED`, `REFUNDED`) y fecha de creación. |
| `TicketPool` | El inventario de entradas disponibles de un `Event`. Evita la sobreventa al respetar la capacidad. |
| `Order` | La solicitud de un cliente de comprar una cantidad de entradas para un `Event`. Incluye estado (`CONFIRMED`, `CANCELLED`, `REFUNDED`), precio unitario/total y fecha de creación. |
| `Booking` | Una reserva de entradas confirmada, producida al procesar con éxito una `Order`. |
| `Customer` | Persona que compra entradas, identificada por un `id` único y un email válido. |
| `Venue` | El lugar físico donde se realiza un `Event`. |
| `Capacity` | El número máximo de entradas que un `Event` puede vender. |
| `Sold Out` | Estado de un `Event` cuando no quedan entradas disponibles. |
| `Notification` | Un mensaje de salida (email, SMS) enviado a un cliente o al administrador. |

## Contexto Delimitado

**Ticketing** es el único contexto delimitado de este sistema. Su frontera cubre el catálogo de eventos, el inventario de entradas, la solicitud de órdenes y la confirmación de reservas. Conceptos como el procesamiento de pagos (facturación) o el control de acceso físico quedan excluidos de forma intencional y pertenecerían a contextos separados en un sistema de mayor escala.

