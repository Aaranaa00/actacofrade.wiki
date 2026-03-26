# API Reference

Every endpoint needs a JWT token in the `Authorization` header, except for the auth ones (`/api/auth/*`).

Base URL: `http://localhost:8080`

## Error format

When something goes wrong, the API always returns this structure:

```json
{
  "timestamp": "2026-03-26T16:00:00.000Z",
  "status": 404,
  "error": "Not Found",
  "message": "Acto no encontrado con id: 99"
}
```

| Status | What it means |
|--------|---------------|
| 400 | Something is missing or wrong in the request |
| 401 | No token, expired token, or bad credentials |
| 404 | The thing you asked for does not exist |
| 409 | You can't do that right now (business rule) |

---

## 1. Authentication

No token needed for these.

### Register

`POST /api/auth/register`

| Field | Type | Required | Notes |
|-------|------|----------|-------|
| fullName | string | Yes | Up to 150 chars |
| email | string | Yes | Valid email format |
| password | string | Yes | Between 8 and 100 chars |
| roleCode | string | Yes | `ADMINISTRADOR`, `RESPONSABLE`, `COLABORADOR` or `CONSULTA` |

```json
// Request
{
  "fullName": "Manuel Arana",
  "email": "manuel@cofrade.com",
  "password": "securepass",
  "roleCode": "ADMINISTRADOR"
}

// Response 201
{
  "token": "eyJhbGciOiJIUzI1NiIs...",
  "email": "manuel@cofrade.com",
  "fullName": "Manuel Arana",
  "roles": ["ADMINISTRADOR"]
}
```

### Login

`POST /api/auth/login`

| Field | Type | Required |
|-------|------|----------|
| email | string | Yes |
| password | string | Yes |

```json
// Request
{
  "email": "manuel@cofrade.com",
  "password": "securepass"
}

// Response 200 — same structure as register
```

---

## 2. Roles

### List all roles

`GET /api/roles`

```json
// Response 200
[
  { "id": 1, "code": "ADMINISTRADOR", "description": "..." },
  { "id": 2, "code": "RESPONSABLE", "description": "..." },
  { "id": 3, "code": "COLABORADOR", "description": "..." },
  { "id": 4, "code": "CONSULTA", "description": "..." }
]
```

---

## 3. Users

### List all users

`GET /api/users`

```json
// Response 200
[
  {
    "id": 1,
    "fullName": "Manuel Arana",
    "email": "manuel@cofrade.com",
    "roles": ["ADMINISTRADOR"],
    "active": true,
    "lastLogin": "2026-03-26T10:30:00"
  }
]
```

### Get one user

`GET /api/users/{id}`

Returns 404 if the user does not exist.

### User statistics

`GET /api/users/stats`

```json
// Response 200
{
  "administradores": 2,
  "responsables": 5,
  "colaboradores": 10,
  "consulta": 3
}
```

### Update user

`PUT /api/users/{id}`

All fields optional. Only the ones you send will change.

| Field | Type | Notes |
|-------|------|-------|
| fullName | string | Up to 150 chars |
| email | string | Valid email |
| roleCode | string | `ADMINISTRADOR`, `RESPONSABLE`, `COLABORADOR` or `CONSULTA` |

### Activate or deactivate user

`PATCH /api/users/{id}/toggle-active`

Toggles the active flag. This is a soft delete — the user stays in the database.

---

## 4. Events

Events are the main thing in the app. Each one follows a lifecycle:

`PLANIFICACION` → `PREPARACION` → `CONFIRMACION` → `CIERRE` → `CERRADO`

### List all events

`GET /api/events`

### Filter events with pagination

`GET /api/events/filter`

| Param | Type | Required | Notes |
|-------|------|----------|-------|
| eventType | string | No | `CABILDO`, `CULTOS`, `PROCESION`, `ENSAYO` or `OTRO` |
| status | string | No | `PLANIFICACION`, `PREPARACION`, `CONFIRMACION`, `CIERRE` or `CERRADO` |
| eventDate | date | No | Format `YYYY-MM-DD` |
| search | string | No | Searches in title, reference and location |
| page | int | No | Starts at 0 |
| size | int | No | Default 10 |
| sort | string | No | Default `eventDate` |

Example: `GET /api/events/filter?eventType=ENSAYO&search=general&page=0&size=5`

### Get one event

`GET /api/events/{id}`

```json
// Response 200
{
  "id": 1,
  "reference": "2026/0001",
  "title": "Ensayo General",
  "eventType": "ENSAYO",
  "eventDate": "2026-04-15",
  "location": "Templo",
  "observations": null,
  "status": "PLANIFICACION",
  "responsibleId": 1,
  "responsibleName": "Manuel Arana",
  "isLockedForClosing": false,
  "pendingTasks": 3,
  "openIncidents": 1,
  "createdAt": "2026-03-26T10:00:00",
  "updatedAt": "2026-03-26T10:00:00"
}
```

The fields `pendingTasks` and `openIncidents` are live counts from the database, not stored values.

### Create event

`POST /api/events`

The reference (like `2026/0001`) is auto-generated. Status starts at `PLANIFICACION`.

| Field | Type | Required | Notes |
|-------|------|----------|-------|
| title | string | Yes | Up to 255 chars |
| eventType | string | Yes | `CABILDO`, `CULTOS`, `PROCESION`, `ENSAYO` or `OTRO` |
| eventDate | date | Yes | `YYYY-MM-DD` |
| location | string | No | Up to 255 chars |
| responsibleId | int | No | ID of the responsible user |
| observations | string | No | Free text |

Response: 201 with the full event object.

### Update event

`PUT /api/events/{id}`

Same fields as create but all optional. Only what you send gets updated.

### Delete event

`DELETE /api/events/{id}` → 204 No Content

### Advance phase

`PATCH /api/events/{id}/advance-status`

Moves to the next phase:
- `PLANIFICACION` → `PREPARACION`
- `PREPARACION` → `CONFIRMACION`
- `CONFIRMACION` → `CIERRE`

Returns 409 if the event is already in `CIERRE` or `CERRADO`.

### Close event

`PATCH /api/events/{id}/close`

Sets status to `CERRADO`. This will fail with 409 if there are tasks not confirmed or incidents still open. Everything must be resolved first.

### Toggle closing lock

`PATCH /api/events/{id}/toggle-lock`

Flips the `isLockedForClosing` flag. Just a visual indicator to warn that the event is being prepared for closing.

### Clone event

`POST /api/events/{id}/clone`

Copies the basic info into a new event with a fresh reference and `PLANIFICACION` status. Tasks, incidents and decisions are not copied. The system keeps a record of which event was cloned from which.

Response: 201 with the new event.

---

## 5. Tasks

Tasks are things that need to be done for an event. They belong to an event and have three states: `PENDIENTE`, `CONFIRMADA` or `RECHAZADA`.

All URLs start with `/api/events/{eventId}/tasks`.

### List tasks

`GET /api/events/{eventId}/tasks`

```json
// Response 200
[
  {
    "id": 1,
    "eventId": 1,
    "title": "Preparar megafonia",
    "description": "Instalar altavoces en el templo",
    "assignedToId": 1,
    "assignedToName": "Manuel Arana",
    "status": "PENDIENTE",
    "deadline": "2026-04-10",
    "rejectionReason": null,
    "createdAt": "2026-03-26T10:00:00",
    "updatedAt": "2026-03-26T10:00:00"
  }
]
```

### Get one task

`GET /api/events/{eventId}/tasks/{taskId}`

### Create task

`POST /api/events/{eventId}/tasks`

| Field | Type | Required | Notes |
|-------|------|----------|-------|
| title | string | Yes | Up to 255 chars |
| description | string | No | Free text |
| assignedToId | int | No | User ID |
| deadline | date | No | `YYYY-MM-DD` |

Response: 201. Status starts at `PENDIENTE`.

### Update task

`PUT /api/events/{eventId}/tasks/{taskId}`

Same fields as create, all optional.

### Delete task

`DELETE /api/events/{eventId}/tasks/{taskId}` → 204

### Confirm task

`PATCH /api/events/{eventId}/tasks/{taskId}/confirm`

Sets status to `CONFIRMADA`. Returns 409 if already confirmed.

### Reject task

`PATCH /api/events/{eventId}/tasks/{taskId}/reject`

Sets status to `RECHAZADA`. You must send a reason — the API won't accept it without one.

```json
// Request body
{
  "rejectionReason": "No hay equipos disponibles"
}
```

Returns 409 if already rejected or if the reason is empty.

### Reset task

`PATCH /api/events/{eventId}/tasks/{taskId}/reset`

Puts the task back to `PENDIENTE` and clears the rejection reason. Returns 409 if already pending.

---

## 6. Incidents

Incidents are problems or blockers reported during an event. Two states: `ABIERTA` or `RESUELTA`.

All URLs start with `/api/events/{eventId}/incidents`.

### List incidents

`GET /api/events/{eventId}/incidents`

```json
// Response 200
[
  {
    "id": 1,
    "eventId": 1,
    "description": "Fallo en el sistema de sonido",
    "status": "ABIERTA",
    "reportedById": 1,
    "reportedByName": "Manuel Arana",
    "createdAt": "2026-03-26T10:00:00",
    "resolvedAt": null
  }
]
```

### Get one incident

`GET /api/events/{eventId}/incidents/{incidentId}`

### Create incident

`POST /api/events/{eventId}/incidents`

| Field | Type | Required | Notes |
|-------|------|----------|-------|
| description | string | Yes | What happened |
| reportedById | int | No | User ID of who reported it |

Response: 201. Status starts at `ABIERTA`.

### Delete incident

`DELETE /api/events/{eventId}/incidents/{incidentId}` → 204

### Resolve incident

`PATCH /api/events/{eventId}/incidents/{incidentId}/resolve`

Sets status to `RESUELTA` and saves the timestamp. Returns 409 if already resolved.

### Reopen incident

`PATCH /api/events/{eventId}/incidents/{incidentId}/reopen`

Puts it back to `ABIERTA` and clears the resolved timestamp. Returns 409 if already open.

---

## 7. Decisions

Decisions are agreements classified by area of the brotherhood. They belong to an event and have three states: `PENDIENTE`, `LISTA` or `RECHAZADA`.

The available areas are: `MAYORDOMIA`, `SECRETARIA`, `PRIOSTIA`, `TESORERIA` and `DIPUTACION_MAYOR`.

All URLs start with `/api/events/{eventId}/decisions`.

### List decisions

`GET /api/events/{eventId}/decisions`

```json
// Response 200
[
  {
    "id": 1,
    "eventId": 1,
    "area": "MAYORDOMIA",
    "title": "Aprobar presupuesto flores",
    "status": "PENDIENTE",
    "reviewedById": 1,
    "reviewedByName": "Manuel Arana",
    "createdAt": "2026-03-26T10:00:00",
    "updatedAt": "2026-03-26T10:00:00"
  }
]
```

### Get one decision

`GET /api/events/{eventId}/decisions/{decisionId}`

### Create decision

`POST /api/events/{eventId}/decisions`

| Field | Type | Required | Notes |
|-------|------|----------|-------|
| area | string | Yes | `MAYORDOMIA`, `SECRETARIA`, `PRIOSTIA`, `TESORERIA` or `DIPUTACION_MAYOR` |
| title | string | Yes | Up to 255 chars |
| reviewedById | int | No | User ID of the reviewer |

Response: 201. Status starts at `PENDIENTE`.

### Update decision

`PUT /api/events/{eventId}/decisions/{decisionId}`

Same fields as create, all optional.

### Delete decision

`DELETE /api/events/{eventId}/decisions/{decisionId}` → 204

### Mark as ready

`PATCH /api/events/{eventId}/decisions/{decisionId}/ready`

Sets status to `LISTA`. Returns 409 if already ready.

### Reject decision

`PATCH /api/events/{eventId}/decisions/{decisionId}/reject`

Sets status to `RECHAZADA`. Returns 409 if already rejected.

### Reset decision

`PATCH /api/events/{eventId}/decisions/{decisionId}/reset`

Puts it back to `PENDIENTE`. Returns 409 if already pending.

---

## Important rules

- You **cannot close an event** while it has pending tasks or open incidents. Resolve everything first.
- Rejecting a task **needs a reason**. The API won't let you skip it.
- Event phases only go forward, never backwards.
- Cloning copies basic info only — no tasks, incidents or decisions.
- Reference codes like `2026/0042` are generated by the system and unique.
- All dates and timestamps follow ISO 8601.
