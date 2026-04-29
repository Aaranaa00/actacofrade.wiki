# Incidents

Problems or blockers detected during an event.

## States

`ABIERTA` or `RESUELTA`.

All URLs start with `/api/events/{eventId}/incidents`.

---

## List incidents

`GET /api/events/{eventId}/incidents` — every role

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
    "resolvedById": null,
    "resolvedByName": null,
    "createdAt": "2026-03-26T10:00:00",
    "resolvedAt": null
  }
]
```

---

## Get one incident

`GET /api/events/{eventId}/incidents/{incidentId}` — every role

---

## Create incident

`POST /api/events/{eventId}/incidents` — `ADMINISTRADOR`, `RESPONSABLE` or `COLABORADOR`

| Field | Type | Required | Notes |
|-------|------|:--------:|-------|
| `description` | string | yes | Up to 1000. |
| `reportedById` | int | no | If omitted, uses the connected user. |

Response: **201**. Initial state `ABIERTA`.

---

## Delete incident

`DELETE /api/events/{eventId}/incidents/{incidentId}` → **204** — `ADMINISTRADOR` or `RESPONSABLE`

---

## Resolve incident

`PATCH /api/events/{eventId}/incidents/{incidentId}/resolve` — `ADMINISTRADOR` or `RESPONSABLE`

Moves to `RESUELTA` and saves who and when. **409** if already resolved.

---

## Reopen incident

`PATCH /api/events/{eventId}/incidents/{incidentId}/reopen` — `ADMINISTRADOR` or `RESPONSABLE`

Moves back to `ABIERTA` and clears the resolution data. **409** if already open.
