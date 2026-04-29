# My tasks

Personal view of the tasks assigned to the connected user, across any event in their hermandad.

---

## List my tasks

`GET /api/my-tasks` — every role

Paginated.

| Parameter | Type | Notes |
|-----------|------|-------|
| `eventType` | string | Filter by event type. |
| `statusGroup` | string | `PENDING`, `CONFIRMED`, `REJECTED` (logical grouping of the 6 task states). |
| `search` | string | Searches in task and event title. |
| `page` | int | Default 0. |
| `size` | int | Default 5. |

```json
// Response 200 — one element of page.content
{
  "id": 33,
  "eventId": 5,
  "eventType": "CABILDO",
  "eventTitle": "Cabildo de Salida",
  "title": "Preparar megafonía",
  "status": "IN_PREPARATION",
  "deadline": "2026-04-10",
  "rejectionReason": null,
  "confirmedAt": null,
  "completedAt": null,
  "updatedAt": "2026-03-26T10:00:00"
}
```

---

## My tasks stats

`GET /api/my-tasks/stats` — every role

```json
// Response 200
{
  "pendingCount": 4,
  "confirmedCount": 2,
  "rejectedCount": 1
}
```
