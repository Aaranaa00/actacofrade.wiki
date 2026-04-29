# Events

Events are the central entity of the app: cabildos, cultos, processions, rehearsals, etc.

## Lifecycle

`PLANIFICACION` → `PREPARACION` → `CONFIRMACION` → `CIERRE` → `CERRADO`

Phases only move forward; **going back is not allowed**.

## Event types

`CABILDO`, `CULTOS`, `PROCESION`, `ENSAYO`, `OTRO`.

---

## List all events

`GET /api/events` — every role

Returns the full list (no pagination) of events from your hermandad.

---

## List events with filters and pagination

`GET /api/events/filter` — every role

| Parameter | Type | Notes |
|-----------|------|-------|
| `eventType` | string | `CABILDO`, `CULTOS`, `PROCESION`, `ENSAYO`, `OTRO`. |
| `status` | string | Event status. |
| `eventDate` | date | `YYYY-MM-DD`. |
| `search` | string | Searches in title, reference and location. |
| `page` | int | Starts at 0. Default 0. |
| `size` | int | Default 10. |
| `sort` | string | Default `eventDate`. |

Example: `GET /api/events/filter?eventType=ENSAYO&search=general&page=0&size=5`

---

## Event history (paginated past events)

`GET /api/events/history` — every role

Returns past events in a paginated list, with optional filters.

| Parameter | Type | Notes |
|-----------|------|-------|
| `eventType` | string | Filter by type. |
| `responsibleId` | int | Filter by responsible user ID. |
| `dateFrom` | date | Lower bound (`YYYY-MM-DD`). |
| `dateTo` | date | Upper bound (`YYYY-MM-DD`). |
| `search` | string | Searches in title, reference and location. |
| `page` | int | Default 0. |
| `size` | int | Default 5. |

---

## Get one event

`GET /api/events/{id}` — every role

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
  "totalTasks": 8,
  "completedTasks": 5,
  "createdAt": "2026-03-26T10:00:00",
  "updatedAt": "2026-03-26T10:00:00"
}
```

> Counters (`pendingTasks`, `openIncidents`, `totalTasks`, `completedTasks`) are computed on each request.

---

## Dates with scheduled events

`GET /api/events/available-dates` — every role

Returns the dates (`YYYY-MM-DD`) that have at least one event. Useful to paint a calendar.

```json
// Response 200
["2026-03-30", "2026-04-15", "2026-05-01"]
```

---

## Create event

`POST /api/events` — `ADMINISTRADOR` or `RESPONSABLE`

The reference (`2026/0001`) and the initial status (`PLANIFICACION`) are set by the system.

| Field | Type | Required | Notes |
|-------|------|:--------:|-------|
| `title` | string | yes | Up to 255. |
| `eventType` | string | yes | Event type. |
| `eventDate` | date | yes | `YYYY-MM-DD`. **Cannot be in the past.** |
| `location` | string | no | Up to 255. |
| `responsibleId` | int | no | Responsible user ID. |
| `observations` | string | no | Up to 1000. |

Response: **201** with the full event.

---

## Edit event

`PUT /api/events/{id}` — `ADMINISTRADOR` or `RESPONSABLE`

Same fields as create, all optional.

---

## Delete event

`DELETE /api/events/{id}` → **204** — only `ADMINISTRADOR`

---

## Advance phase

`PATCH /api/events/{id}/advance-status` — `ADMINISTRADOR` or `RESPONSABLE`

- `PLANIFICACION` → `PREPARACION`
- `PREPARACION` → `CONFIRMACION`
- `CONFIRMACION` → `CIERRE`

Returns **409** if it is already in `CIERRE` or `CERRADO`.

---

## Close event

`PATCH /api/events/{id}/close` — `ADMINISTRADOR` or `RESPONSABLE`

Sets the event to `CERRADO`. Fails with **409** if:
- there are tasks not completed, or
- there are open incidents.

Resolve everything before closing.

---

## Lock / unlock for closing

`PATCH /api/events/{id}/toggle-lock` — `ADMINISTRADOR` or `RESPONSABLE`

Flips the `isLockedForClosing` flag. It is a visual hint that the event is being prepared for closing.

---

## Clone event

`POST /api/events/{id}/clone` — `ADMINISTRADOR` or `RESPONSABLE`

Copies the basic data into a new event in `PLANIFICACION` with a fresh reference.
Tasks, incidents and decisions are **not** copied.
Response: **201**.
