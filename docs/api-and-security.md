# API REST, Contratos y Swagger UI

[← Volver al README](../README.md)

## API REST

La capa web expone rutas semánticas bajo `/api/v1` con los verbos HTTP correspondientes. Los controladores son delgados: validan la entrada de forma perimetral con Jakarta Bean Validation y delegan la lógica en los casos de uso; nunca acceden al dominio directamente. El servicio escucha en el puerto **8081**, por lo que la URL base es `http://localhost:8081`.

| Método | Ruta | Auth | Descripción | Éxito | Errores |
|---|---|---|---|---|---|
| `GET` | `/api/v1/events` | público | Cartelera completa | 200 | — |
| `GET` | `/api/v1/events/{id}` | público | Detalle de un evento | 200 | 404 |
| `POST` | `/api/v1/auth/register` | público | Crea un usuario y devuelve token JWT | 201 | 400, 409 |
| `POST` | `/api/v1/auth/login` | público | Inicia sesión y devuelve token JWT | 200 | 401 |
| `POST` | `/api/v1/events` | admin (JWT) | Crea un evento | 201 | 400, 401 |
| `PUT` | `/api/v1/events/{id}` | admin (JWT) | Actualiza todos los campos del evento | 200 | 400, 401, 404 |
| `DELETE` | `/api/v1/events/{id}` | admin (JWT) | Elimina un evento sin ventas | 204 | 401, 404, 409 |
| `GET` | `/api/v1/events/{id}/tickets` | público | Entradas vendidas de un evento | 200 | 404 |
| `POST` | `/api/v1/events/upload-cover` | admin (JWT) | Carga imagen de portada y la convierte a Data-URI Base64 | 200 | 400, 401 |
| `GET` | `/api/v1/users/me/tickets` | usuario (JWT) | Obtiene las entradas compradas del usuario autenticado | 200 | 401 |
| `POST` | `/api/v1/orders` | público | Compra entradas y confirma la reserva | 201 | 400, 404, 422 |
| `GET` | `/api/v1/cities` | público | Lista de ciudades | 200 | — |
| `GET` | `/api/v1/cities/{id}` | público | Detalle de una ciudad | 200 | 404 |
| `POST` | `/api/v1/cities` | admin (JWT) | Crea una ciudad | 201 | 400, 401 |
| `PUT` | `/api/v1/cities/{id}` | admin (JWT) | Actualiza nombre de ciudad | 200 | 401, 404 |
| `DELETE` | `/api/v1/cities/{id}` | admin (JWT) | Elimina una ciudad | 204 | 401, 404 |

### Manejo global de errores

Un único `@RestControllerAdvice` captura las excepciones de negocio y de validación, devolviendo siempre el mismo JSON unificado (`ErrorResponse`: `code`, `message`, `timestamp`):

| Excepción | HTTP | Escenario |
|---|---|---|
| `MethodArgumentNotValidException` | 400 | Cuerpo inválido (campos vacíos, cantidad ≤ 0, email mal formado) |
| `InvalidOrderException` / `InvalidEmailException` / `IllegalArgumentException` | 400 | Los Value Objects del dominio rechazan los datos |
| `EventNotFoundException` / `CityNotFoundException` | 404 | El recurso solicitado no existe |
| `SoldOutException` | 422 | No hay entradas suficientes (regla de negocio) |
| `IllegalStateException` | 409 | Conflicto (ej: eliminar evento con ventas) |
| `Exception` | 500 | Error inesperado (mensaje genérico, sin filtrar stacktrace) |

Ejemplo de respuesta de error:

```json
{
  "code": 422,
  "message": "Not enough tickets available",
  "timestamp": "2026-08-23T15:30:00.000000"
}
```

### Contratos de los endpoints

#### Events

**`POST /api/v1/events`** — Crear evento

Request:
```json
{
  "cityId": 1,
  "name": "Jazz Night",
  "venue": "Gran Teatro Lima",
  "capacity": 500,
  "artist": "Miles Davis Quartet",
  "eventDate": "2026-12-15T20:00:00",
  "eventTime": "20:00",
  "price": 25000.0,
  "imageUrl": "/images/jazz.webp",
  "featured": true,
  "status": "ON_SALE"
}
```

| Campo | Tipo | Requerido | Validación |
|---|---|---|---|
| `cityId` | `Long` | Sí | `@Positive` |
| `name` | `String` | Sí | `@NotBlank` |
| `venue` | `String` | Sí | `@NotBlank` |
| `capacity` | `int` | Sí | `@Positive` |
| `artist` | `String` | No | — |
| `eventDate` | `LocalDateTime` | Sí | `@NotNull` |
| `eventTime` | `String` | No | — |
| `price` | `double` | Sí | `@Positive` |
| `imageUrl` | `String` | No | — |
| `featured` | `boolean` | No | default `false` |
| `status` | `EventStatus` | No | default `SCHEDULED`; `ON_SALE`/`SOLD_OUT`/`CANCELED` aplican la transición |

Response `201`:
```json
{
  "id": 1,
  "code": "evt-jazz-night-202aff",
  "cityId": 1,
  "name": "Jazz Night",
  "venue": "Gran Teatro Lima",
  "capacity": 500,
  "availableTickets": 500,
  "ticketsSold": 0,
  "artist": "Miles Davis Quartet",
  "eventDate": "2026-12-15T20:00:00",
  "eventTime": "20:00",
  "price": 25000.0,
  "imageUrl": "/images/jazz.webp",
  "featured": true,
  "status": "SCHEDULED"
}
```

---

**`GET /api/v1/events`** — Listar eventos

Response `200`:
```json
[
  {
    "id": 1,
    "code": "evt-jazz-night-202aff",
    "cityId": 1,
    "name": "Jazz Night",
    "venue": "Gran Teatro Lima",
    "capacity": 500,
    "availableTickets": 500,
    "ticketsSold": 0,
    "artist": "Miles Davis Quartet",
    "eventDate": "2026-12-15T20:00:00",
    "eventTime": "20:00",
    "price": 25000.0,
    "imageUrl": "/images/jazz.webp",
    "featured": true,
    "status": "SCHEDULED"
  }
]
```

---

**`GET /api/v1/events/{id}`** — Detalle de evento

Response `200`:
```json
{
  "id": 1,
  "code": "evt-jazz-night-202aff",
  "cityId": 1,
  "name": "Jazz Night",
  "venue": "Gran Teatro Lima",
  "capacity": 500,
  "availableTickets": 500,
  "ticketsSold": 0,
  "artist": "Miles Davis Quartet",
  "eventDate": "2026-12-15T20:00:00",
  "eventTime": "20:00",
  "price": 25000.0,
  "imageUrl": "/images/jazz.webp",
  "featured": true,
  "status": "SCHEDULED"
}
```

Response `404`:
```json
{
  "code": 404,
  "message": "Event not found: 999",
  "timestamp": "2026-08-25T12:00:00.000000"
}
```

---

**`PUT /api/v1/events/{id}`** — Actualizar evento

Request:
```json
{
  "name": "Jazz Night Updated",
  "venue": "Teatro Nacional",
  "capacity": 600,
  "artist": "Miles Davis Quartet",
  "eventDate": "2027-01-20T21:00:00",
  "eventTime": "21:00",
  "price": 30000.0,
  "imageUrl": "/images/jazz-v2.webp",
  "featured": true,
  "status": "ON_SALE"
}
```

| Campo | Tipo | Requerido | Validación |
|---|---|---|---|
| `name` | `String` | Sí | `@NotBlank` |
| `venue` | `String` | Sí | `@NotBlank` |
| `capacity` | `int` | Sí | `@Positive` |
| `artist` | `String` | No | — |
| `eventDate` | `LocalDateTime` | Sí | `@NotNull` |
| `eventTime` | `String` | No | — |
| `price` | `double` | Sí | `@Positive` |
| `imageUrl` | `String` | No | — |
| `featured` | `boolean` | No | — |
| `status` | `EventStatus` | No | default `SCHEDULED`; `ON_SALE`/`SOLD_OUT`/`CANCELED` aplican la transición |

> **Nota:** No se puede cambiar el `cityId` ni el `code`. La capacidad nueva no puede ser menor que las entradas ya vendidas.

Response `200`: mismo schema que `GET /api/v1/events/{id}`.

---

**`DELETE /api/v1/events/{id}`** — Eliminar evento

Response `204`: sin body.

Response `404`:
```json
{
  "code": 404,
  "message": "Event not found: 999",
  "timestamp": "2026-08-25T12:00:00.000000"
}
```

Response `409` (evento con ventas):
```json
{
  "code": 409,
  "message": "Cannot delete event with sold tickets",
  "timestamp": "2026-08-25T12:00:00.000000"
}
```

---

**`GET /api/v1/events/{id}/tickets`** — Entradas vendidas de un evento

Response `200`:
```json
[
  {
    "id": "550e8400-e29b-41d4-a716-446655440000",
    "eventId": 1,
    "customerName": "Juan Perez",
    "customerEmail": "customer@email.com"
  }
]
```

#### Orders

**`POST /api/v1/orders`** — Comprar entradas

Request:
```json
{
  "eventId": 1,
  "quantity": 2,
  "customerName": "Juan Perez",
  "customerEmail": "customer@email.com"
}
```

| Campo | Tipo | Requerido | Validación |
|---|---|---|---|
| `eventId` | `Long` | Sí | `@NotNull` |
| `quantity` | `int` | Sí | `@Positive` |
| `customerName` | `String` | No | — |
| `customerEmail` | `String` | No | `@Email` (si se provee) |
| `unitPrice` | `Double` | No | Precio unitario de la entrada |

Response `201`:
```json
{
  "id": "550e8400-e29b-41d4-a716-446655440000",
  "eventId": "evt-jazz-night-202aff",
  "eventName": "Jazz Night",
  "customerName": "Juan Perez",
  "customerEmail": "customer@email.com",
  "ticketsPurchased": 2,
  "remainingTickets": 498,
  "unitPrice": 25000.0,
  "totalPrice": 50000.0,
  "status": "CONFIRMED",
  "createdAt": "2026-08-25T12:00:00"
}
```

Response `404`:
```json
{
  "code": 404,
  "message": "Event not found: 999",
  "timestamp": "2026-08-25T12:00:00.000000"
}
```

Response `422` (sin stock):
```json
{
  "code": 422,
  "message": "Not enough tickets available",
  "timestamp": "2026-08-25T12:00:00.000000"
}
```

#### Cities

**`POST /api/v1/cities`** — Crear ciudad

Request:
```json
{
  "code": "LIM",
  "name": "Lima"
}
```

| Campo | Tipo | Requerido | Validación |
|---|---|---|---|
| `code` | `String` | Sí | `@NotBlank` |
| `name` | `String` | Sí | `@NotBlank` |

> **Nota:** El `code` es inmutable. No se puede cambiar después de la creación.

Response `201`:
```json
{
  "id": 1,
  "code": "LIM",
  "name": "Lima"
}
```

---

**`GET /api/v1/cities`** — Listar ciudades

Response `200`:
```json
[
  {
    "id": 1,
    "code": "LIM",
    "name": "Lima"
  }
]
```

---

**`GET /api/v1/cities/{id}`** — Detalle de ciudad

Response `200`:
```json
{
  "id": 1,
  "code": "LIM",
  "name": "Lima"
}
```

---

**`PUT /api/v1/cities/{id}`** — Actualizar nombre de ciudad

Request:
```json
{
  "name": "Lima Metropolitana"
}
```

| Campo | Tipo | Requerido | Validación |
|---|---|---|---|
| `name` | `String` | Sí | `@NotBlank` |

> **Nota:** Solo se puede actualizar el `name`. El `code` es inmutable.

Response `200`: mismo schema que `GET /api/v1/cities/{id}`.

---

**`DELETE /api/v1/cities/{id}`** — Eliminar ciudad

Response `204`: sin body.

#### Health Check

**`GET /healthcheck`** — Verificar que el servicio está activo

Response `200`:
```json
{
  "status": "UP",
  "app": "ticketera",
  "timestamp": "2026-08-25T12:00:00"
}
```

## Documentación interactiva (Swagger UI)

Gracias a `springdoc-openapi-starter-webmvc-ui`, la API se autodocumenta bajo especificación OpenAPI 3:

| Artefacto | URL |
|---|---|
| Swagger UI (consola interactiva) | `http://localhost:8081/swagger-ui.html` |
| Especificación OpenAPI JSON | `http://localhost:8081/v3/api-docs` |

El aislamiento por perfil —requisito del hito— está blindado por partida doble:

1. **Propiedades**: `springdoc.api-docs.enabled=false` y `springdoc.swagger-ui.enabled=false` en `application-prod.yml`.
2. **Contexto**: el bean de metadata (`OpenApiConfig`) lleva `@Profile("dev")`, por lo que no llega a registrarse si el perfil activo no es `dev`.

Resultado verificado: con perfil `dev` la consola es plenamente operativa; con perfil `prod` tanto `/swagger-ui.html` como `/v3/api-docs` quedan bloqueados mientras la API de negocio sigue atendiendo peticiones normalmente.

