# Conventions and errors

## General format

- All requests and responses use **JSON UTF-8**.
- **Dates** follow ISO 8601:
  - Date only: `YYYY-MM-DD` (e.g. `2026-04-15`)
  - Date and time: `YYYY-MM-DDTHH:mm:ss` (e.g. `2026-04-15T10:30:00`)
- **IDs** are integers.
- **Pagination** follows the Spring standard (`page`, `size`, `sort`).

## Required headers

| Header | When |
|--------|------|
| `Content-Type: application/json` | On POST, PUT and PATCH with a JSON body |
| `Authorization: Bearer <token>` | On every route except `/api/auth/*` |

## Error format

When something fails, the API always answers with this structure:

```json
{
  "timestamp": "2026-03-26T16:00:00.000Z",
  "status": 404,
  "error": "Not Found",
  "message": "Acto no encontrado con id: 99"
}
```

## Status codes

| Code | Meaning |
|------|---------|
| `200 OK` | Everything correct. |
| `201 Created` | Resource created. |
| `204 No Content` | Successful operation with no body (typical on `DELETE`). |
| `400 Bad Request` | Body fields invalid or missing. |
| `401 Unauthorized` | Missing or invalid token. |
| `403 Forbidden` | Your role does not allow this action. |
| `404 Not Found` | Resource does not exist or is not in your hermandad. |
| `409 Conflict` | Breaks a business rule (e.g. closing an event with open tasks). |
| `500 Internal Server Error` | Unexpected server error. |
