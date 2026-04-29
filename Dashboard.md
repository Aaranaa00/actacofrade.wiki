# Dashboard

Home page with a quick summary for the connected user.

---

## Get the dashboard

`GET /api/dashboard` — every role

Returns a personalized summary: recent events, alerts and counters.

```json
// Response 200
{
  "recentEvents": [
    {
      "id": 5,
      "reference": "2026/0005",
      "title": "Cabildo de Salida",
      "eventType": "CABILDO",
      "eventDate": "2026-03-30",
      "status": "PREPARACION",
      "responsibleName": "Manuel Arana",
      "pendingTasks": 3,
      "openIncidents": 1,
      "totalTasks": 8,
      "completedTasks": 5,
      "isLockedForClosing": false
    }
  ],
  "alerts": [
    {
      "type": "TASK_OVERDUE",
      "eventId": 5,
      "eventTitle": "Cabildo de Salida",
      "message": "You have 2 tasks past their deadline"
    }
  ],
  "pendingTasksCount": 4,
  "readyToCloseCount": 1
}
```

### Notes

- `pendingTasksCount` counts tasks assigned to you that are not yet completed.
- `readyToCloseCount` counts events in `CIERRE` phase with no pending tasks and no open incidents.
