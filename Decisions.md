# Decisions

Agreements or approvals classified by hermandad area.

## States

| State | Meaning |
|-------|---------|
| `PENDING` | Pending review. |
| `ACCEPTED` | Approved. |
| `REJECTED` | Rejected. |

## Areas

`MAYORDOMIA`, `SECRETARIA`, `PRIOSTIA`, `TESORERIA`, `DIPUTACION_MAYOR`.

All URLs start with `/api/events/{eventId}/decisions`.

---

## List decisions of an event

`GET /api/events/{eventId}/decisions` — every role

```json
// Response 200
[
  {
    "id": 1,
    "eventId": 1,
    "area": "MAYORDOMIA",
    "title": "Aprobar presupuesto de flores",
    "status": "PENDING",
    "reviewedById": 1,
    "reviewedByName": "Manuel Arana",
    "createdAt": "2026-03-26T10:00:00",
    "updatedAt": "2026-03-26T10:00:00"
  }
]
```

---

## Get one decision

`GET /api/events/{eventId}/decisions/{decisionId}` — every role

---

## Create decision

`POST /api/events/{eventId}/decisions` — `ADMINISTRADOR`, `RESPONSABLE` or `COLABORADOR`

| Field | Type | Required | Notes |
|-------|------|:--------:|-------|
| `area` | string | yes | One of the areas above. |
| `title` | string | yes | Up to 255. |
| `reviewedById` | int | no | Reviewer ID. |

Response: **201**. Initial state `PENDING`.

---

## Edit decision

`PUT /api/events/{eventId}/decisions/{decisionId}` — `ADMINISTRADOR` or `RESPONSABLE`

Same fields as create, all optional.

---

## Delete decision

`DELETE /api/events/{eventId}/decisions/{decisionId}` → **204** — `ADMINISTRADOR` or `RESPONSABLE`

---

## Accept decision

`PATCH /api/events/{eventId}/decisions/{decisionId}/accept` — `ADMINISTRADOR` or `RESPONSABLE`

Moves to `ACCEPTED`. **409** if already accepted.

---

## Reject decision

`PATCH /api/events/{eventId}/decisions/{decisionId}/reject` — `ADMINISTRADOR` or `RESPONSABLE`

Moves to `REJECTED`. **409** if already rejected.
