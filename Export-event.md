# Export event

Generates a document (PDF or CSV) with the selected information of the event.

---

## Export an event

`POST /api/events/{id}/export` — every role

Unlike the rest, this endpoint **returns a binary file**, not JSON.

### Body

| Field | Type | Required | Values |
|-------|------|:--------:|--------|
| `format` | string | yes | `PDF` or `CSV`. |
| `selectedSections` | string[] | yes | At least one section. E.g. `["RESUMEN", "TAREAS", "INCIDENCIAS", "DECISIONES", "HISTORIAL"]`. |

### Example

```json
// Request
{
  "format": "PDF",
  "selectedSections": ["RESUMEN", "TAREAS", "INCIDENCIAS"]
}
```

### Response

- `Content-Type`: `application/pdf` or `text/csv`.
- `Content-Disposition`: `attachment; filename="acto-{id}.pdf"` (or `.csv`).
- Body: file bytes.
