# Roles

## List system roles

`GET /api/roles`

Returns the list of available roles. Useful to fill role selectors in the frontend.

- **Allowed roles:** `ADMINISTRADOR`, `RESPONSABLE`, `COLABORADOR`.
- `CONSULTA` cannot use this endpoint.

```json
// Response 200
[
  { "id": 1, "code": "ADMINISTRADOR", "description": "..." },
  { "id": 2, "code": "RESPONSABLE",   "description": "..." },
  { "id": 3, "code": "COLABORADOR",   "description": "..." },
  { "id": 4, "code": "CONSULTA",      "description": "..." }
]
```
