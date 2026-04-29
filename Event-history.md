# Event history (Audit Log)

Every important change of an event (create, edit, advance phase, confirm tasks, etc.) is recorded.

---

## List the history of an event

`GET /api/events/{eventId}/history` — every role

Paginated. Default 5 entries per page, sorted by `performedAt`.

| Parameter | Type | Notes |
|-----------|------|-------|
| `page` | int | Starts at 0. |
| `size` | int | Default 5. |
| `sort` | string | Default `performedAt`. |

```json
// Response 200 (one element of page.content)
{
  "id": 12,
  "eventId": 5,
  "entityType": "TASK",
  "entityId": 33,
  "action": "CONFIRM",
  "performedById": 1,
  "performedByName": "Manuel Arana",
  "performedAt": "2026-03-26T11:15:00",
  "details": "Tarea 'Preparar megafonía' confirmada"
}
```
