# Testing, Cobertura y Pruebas de Contrato (Bruno)

[← Volver al README](../README.md)

## Pruebas de contrato (Bruno)

La colección [`bruno/ticketera-api`](bruno/ticketera-api) verifica los contratos HTTP contra el microservicio levantado, con persistencia real incluida: códigos de estado, estructura del JSON unificado de errores y efecto sobre el inventario en PostgreSQL.

| # | Request | Verifica |
|---|---|---|
| 01 | `GET /api/v1/events` | 200 y cuerpo tipo array |
| 02 | `POST /api/v1/events` (auth: token JWT admin) | 201 con el evento creado y su stock completo |
| 03 | `POST /api/v1/orders` (2 entradas, evento creado) | 201 e inventario descontado |
| 04 | `POST /api/v1/orders` (cantidad mayor al stock) | 422 con JSON unificado |
| 05 | `POST /api/v1/orders` (`eventId` inexistente) | 404 con JSON unificado |
| 06 | `POST /api/v1/orders` (`quantity: 0`) | 400 por validación perimetral |

### Ejecución de la colección

Requisitos previos: base de datos levantada (`docker compose up -d`) y microservicio corriendo en perfil dev. Las variables `adminUsername` y `adminPassword` están definidas en `environments/local.bru`.

**CLI (recomendada):** requiere Node.js. Instalar el cliente una única vez:

```bash
pnpm install -g @usebruno/cli
```

Ejecutar la colección completa:

```bash
cd bruno/ticketera-api
bru run --env local
```

> El flag `--env local` es **obligatorio** en la CLI: a diferencia de la GUI, no carga ningún entorno por defecto y sin él las variables como `{{baseUrl}}` no se resuelven.

Salida esperada:

```text
Execution Summary
Status      PASS
Requests    6 (6 Passed)
Tests       12 verdes (marcados con check por request)
```

El comando finaliza con código distinto de 0 si algún test falla, lo que lo hace apto para integración continua.

**GUI:** instalar Bruno desde [usebruno.com](https://www.usebruno.com), *Open Collection* → seleccionar `bruno/ticketera-api`, elegir el entorno `local` en el dropdown y ejecutar los requests individualmente o desde el Runner.

> **Colección stateful:** la aserción del request 03 asume que Jazz Night inicia con 500 entradas disponibles. Para una corrida limpia, resetear primero el entorno: `docker compose down -v` seguido de `docker compose up -d`, reiniciar el microservicio para que `DevDataSeeder` re-siembre los datos y ejecutar la colección una sola vez.

## Testing y Garantía de Calidad

Este proyecto utiliza **JUnit 5**, **Mockito** y **AssertJ** (gestionados por el BOM de Spring Boot) para asegurar los más altos estándares de calidad. La suite combina dos niveles: **tests unitarios puros** sobre `domain` y `application` (sin contexto de Spring ni base de datos, rápidos y deterministas) y **tests de corte web** con `@WebMvcTest` + MockMvc que verifican controladores, validación y el `GlobalExceptionHandler` mockeando los casos de uso. La verificación end-to-end sobre persistencia y red reales se realiza con la colección de contratos Bruno (ver [Pruebas de contrato](#pruebas-de-contrato-bruno)).

- **Patrón AAA Estricto**: Todos los tests están estructurados rigurosamente usando las fases Arrange, Act y Assert.
- **AssertJ Fluent Assertions**: Se usa `assertThatThrownBy`, `assertThatCode` y `.as("descripción")` para assertions legibles y auto-documentantes.
- **Parameterized Tests**: Se usa `@NullAndEmptySource` y `@ValueSource` para cubrir múltiples casos inválidos en un solo método.
- **Excepciones de Negocio**: Las excepciones personalizadas se verifican exhaustivamente usando AssertJ's `assertThatThrownBy`.
- **Cobertura 100%**: La suite garantiza 100% de cobertura de Líneas, Ramas, Métodos y Clases sobre las 36 clases analizadas por JaCoCo. Las interfaces/puertos (`application/port`) e `infrastructure` están excluidas del reporte.

### Resumen de cobertura por clase

| Clase | Tests | Cobertura |
|---|---|---|
| `Event` | 27 | `hasAvailability()` true + false, `reserveTickets` éxito/sold out/cantidad cero/negativa + `SOLD_OUT` automático al agotarse y repercusión en `effectiveStatus`, cálculo de disponibles/vendidas, reconstitución completa (artist, date, price, featured, status), `updateDetails` éxito/capacidad < vendidas con todos los campos, `hasSoldTickets` true + false, `setCityId`, transiciones `markOnSale`/`markSoldOut`/`markCanceled` (éxito y protecciones contra agotado/cancelado), `effectiveStatus` derivando `FINISHED` para eventos pasados, respetando `SOLD_OUT`/`CANCELED` y sin mutar el estado almacenado |
| `TicketPool` | 9 | `capacity ≤ 0`, `quantity ≤ 0`, `quantity > available`, éxito, pool vacío, reconstitución válida e inválida (disponibles fuera de rango, capacidad no positiva) |
| `Customer` | 5 | Creación válida (incluye `getEmail()`), `id` null/blank, `name` null/blank |
| `City` | 8 | Creación válida, `code` null/blank, `name` null/blank, rename éxito/null/blank |
| `Ticket` | 9 | Creación legacy (datos completos, email blank → null), creación con cliente anonymous, creación enriquecida (orderId, unitPrice, totalAmount, status, createdAt), customerName blank → excepción, customerName null → excepción, email null anónimo, ticket enriquecido con `userId` mantiene el usuario vinculado, ticket enriquecido sin `userId` permanece anónimo |
| `User` | 8 | Creación con defaults (rol `ROLE_USER`, `createdAt` actual), rol `ROLE_ADMIN` preservado, `fullName` blank/null → excepción, password blank/null → excepción, email inválido → `InvalidEmailException`, trim de `fullName` |
| `TicketQuantity` | 4 | Valor válido, `quantity ≤ 0` (parameterized: 0, -1, -10) |
| `Money` | 4 | Valor válido, `price ≤ 0` (parameterized: 0.0, -1.0, -100.0) |
| `Email` | 6 | Normalización, null/blank/vacío (parameterized), sin `@`, sin dominio |
| `EventId` | 4 | Trim, null/blank (parameterized) |
| `EventStatus` | 4 | Verificar los 6 valores del enum, resolución por `valueOf()`, nombre correcto, `IllegalArgumentException` para nombre inválido |
| `OrderStatus` | 4 | Verificar los 3 valores del enum, resolución por `valueOf()`, nombre correcto, `IllegalArgumentException` para nombre inválido |
| `TicketId` | 5 | Valor válido, trim, null/blank (parameterized) |
| `CityId` | 7 | Valor válido, `null`, equals mismo valor, equals distinto valor, equals distinto tipo, equals misma referencia, hashCode consistente |
| `ProcessOrderUseCase` | 11 | `eventId` null/vacío, `quantity` 0/negativo, evento no encontrado, éxito con respuesta enriquecida (id, unitPrice, totalPrice, status, createdAt), cliente anónimo (null), cliente con nombre/email, email blank tratado como anónimo, email de solo espacios tratado como anónimo, ticket vinculado al usuario registrado por email (`userId`), ticket sin usuario registrado deja `userId` null |
| `AuthUseCase` | 4 | `register` crea usuario `ROLE_USER` y lo persiste, `register` lanza `UserAlreadyExistsException` si el email ya existe, `findByEmail` devuelve el usuario cuando existe, `findByEmail` lanza `IllegalArgumentException` cuando no existe |
| `SendBookingConfirmationUseCase` | 3 | Email null/vacío, éxito |
| `CreateEventUseCase` | 6 | Creación válida con `cityId` (id generado + persistencia + verificación de `getCityId()`), validación delegada al dominio, aplicación de `status` (`ON_SALE`, `SOLD_OUT`, `CANCELED`) y default `SCHEDULED` cuando es null |
| `GetEventDetailsUseCase` | 2 | Evento encontrado, `EventNotFoundException` cuando no existe |
| `GetEventsUseCase` | 1 | Retorna la cartelera completa desde el repositorio |
| `UpdateEventUseCase` | 7 | Éxito, evento no encontrado, capacidad < vendidas, preservación de estado con `status` null, `SCHEDULED` como default (no-op), `SOLD_OUT` y `CANCELED` durante la actualización |
| `DeleteEventUseCase` | 3 | Éxito, evento no encontrado, evento con ventas |
| `GetEventTicketsUseCase` | 2 | Retorna tickets, lista vacía con `assertThat(result).isEmpty()` |
| `CreateCityUseCase` | 3 | Creación válida (id generado + persistencia), validación delegada al dominio |
| `GetCitiesUseCase` | 1 | Retorna lista de ciudades |
| `GetCityDetailsUseCase` | 2 | Ciudad encontrada, no encontrada |
| `UpdateCityUseCase` | 3 | Éxito, no encontrada, nombre blank |
| `DeleteCityUseCase` | 1 | Éxito |
| `EventControllerTest` | 9 | Corte web: listado, detalle, 404, creación 201 (con `cityId`), validación 400, actualización 200, actualización 404, eliminación 204, eliminación 404 (excluido del reporte de cobertura) |
| `TicketOrderControllerTest` | 4 | Corte web: compra 201 con respuesta enriquecida (id, unitPrice, totalPrice, status, createdAt), email opcional, sold out 422 y validación 400 (excluido del reporte de cobertura) |
| `CityControllerTest` | 7 | Corte web: listado, detalle, 404, creación 201, actualización 200, actualización 404, eliminación 204 (excluido del reporte de cobertura) |
| `JpaEventRepositoryTest` | 3 | Persistencia: crear y recuperar, reservar entradas, listar todos (excluido del reporte de cobertura) |
| `ApiResponseTest` | 4 | OK con nombre, OK sin nombre, error, timestamp (excluido del reporte de cobertura) |
| `GlobalExceptionHandlerTest` | 6 | Corte web MockMvc: 404 Events, 404 Cities, 422 SoldOut, 400 validación, 409 conflicto, 500 inesperado (excluido del reporte de cobertura) |
| `SecurityConfigTest` | 8 | Integración Spring Security: GET público (events, cities, healthcheck, orders), register → 201 con token, login con credenciales incorrectas → 401, POST sin token → 403, POST con token `ROLE_ADMIN` válido → permitido (excluido del reporte de cobertura) |
| **Total** | **194 tests (153 unitarios + 41 de integración/web)** | **100% líneas, 100% métodos, 100% ramas** sobre las 36 clases analizadas |

¹ Las interfaces/puertos (`application/port/`) y la capa `infrastructure` están excluidas del reporte JaCoCo por ser contratos sin código ejecutable y detalles técnicos respectivamente.

