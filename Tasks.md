# Tasks

Tasks belong to an event. They have a multi-step lifecycle.

## States

| State | Meaning |
|-------|---------|
| `PLANNED` | Just created. Not yet accepted by the responsible. |
| `ACCEPTED` | Accepted. Ready to start. |
| `IN_PREPARATION` | The assignee is working on it. |
| `CONFIRMED` | The assignee declares it is done. |
| `COMPLETED` | The responsible gives the final approval. |
| `REJECTED` | Rejected by the responsible. Carries a reason. |

## Typical flow

```
PLANNED → ACCEPTED → IN_PREPARATION → CONFIRMED → COMPLETED
   │
   └──► REJECTED (with reason)
```

All URLs start with `/api/events/{eventId}/tasks`.

---

## List tasks of an event

`GET /api/events/{eventId}/tasks` — every role

```json
// Response 200
[
  {
    "id": 1,
    "eventId": 1,
    "title": "Preparar megafonía",
    "description": "Instalar altavoces en el templo",
    "assignedToId": 2,
    "assignedToName": "Pedro Ruiz",
    "createdByUserId": 1,
    "status": "PLANNED",
    "deadline": "2026-04-10",
    "rejectionReason": null,
    "confirmedById": null,
    "confirmedByName": null,
    "confirmedAt": null,
    "completedAt": null,
    "createdAt": "2026-03-26T10:00:00",
    "updatedAt": "2026-03-26T10:00:00"
  }
]
```

---

## Get one task

`GET /api/events/{eventId}/tasks/{taskId}` — every role

---

## Create task

`POST /api/events/{eventId}/tasks` — `ADMINISTRADOR`, `RESPONSABLE` or `COLABORADOR`

| Field | Type | Required | Notes |
|-------|------|:--------:|-------|
| `title` | string | yes | Up to 255. |
| `description` | string | no | Up to 1000. |
| `assignedToId` | int | no | Assigned user ID. |
| `deadline` | date | no | `YYYY-MM-DD`. Cannot be in the past. |

Response: **201**. Initial state `PLANNED`.

---

## Edit task

`PUT /api/events/{eventId}/tasks/{taskId}` — `ADMINISTRADOR`, `RESPONSABLE` or `COLABORADOR`

Same fields as create, all optional.

---

## Delete task

`DELETE /api/events/{eventId}/tasks/{taskId}` → **204** — `ADMINISTRADOR` or `RESPONSABLE`

---

## Accept task

`PATCH /api/events/{eventId}/tasks/{taskId}/accept` — `ADMINISTRADOR` or `RESPONSABLE`

Moves from `PLANNED` to `ACCEPTED`. Returns **409** if the task is in another state.

---

## Start preparation

`PATCH /api/events/{eventId}/tasks/{taskId}/start-preparation` — `ADMINISTRADOR`, `RESPONSABLE` or `COLABORADOR`

Moves from `ACCEPTED` to `IN_PREPARATION`.

---

## Confirm task

`PATCH /api/events/{eventId}/tasks/{taskId}/confirm` — `ADMINISTRADOR`, `RESPONSABLE` or `COLABORADOR`

Moves from `IN_PREPARATION` to `CONFIRMED`. Saves who and when.

---

## Complete task

`PATCH /api/events/{eventId}/tasks/{taskId}/complete` — `ADMINISTRADOR`, `RESPONSABLE` or `COLABORADOR`

Moves from `CONFIRMED` to `COMPLETED`. Final approval.

---

## Reject task

`PATCH /api/events/{eventId}/tasks/{taskId}/reject` — `ADMINISTRADOR` or `RESPONSABLE`

Moves to `REJECTED`. **A reason is required**: empty reason returns **400** or **409**.

```json
// Request
{ "rejectionReason": "No equipment available" }
```

---

## Reset to planned

`PATCH /api/events/{eventId}/tasks/{taskId}/reset` — `ADMINISTRADOR` or `RESPONSABLE`

Brings the task back to `PLANNED` and clears the rejection reason.
Useful to "undo" a rejection. Returns **409** if it was already `PLANNED`.
