# Users

User management inside the hermandad.
Except for `GET /assignable`, **only `ADMINISTRADOR`** can use these endpoints.

---

## List users

`GET /api/users` — only `ADMINISTRADOR`

```json
// Response 200
[
  {
    "id": 1,
    "fullName": "Manuel Arana",
    "email": "manuel@cofrade.com",
    "roles": ["ADMINISTRADOR"],
    "active": true,
    "lastLogin": "2026-03-26T10:30:00",
    "hasAvatar": true
  }
]
```

---

## List assignable users

`GET /api/users/assignable` — `ADMINISTRADOR` or `RESPONSABLE`

Returns the users that can be **event responsibles** or **task assignees**.
Excludes deactivated users and users with role `CONSULTA`.

---

## Get one user

`GET /api/users/{id}` — only `ADMINISTRADOR`

Returns **404** if it does not exist or it is not in your hermandad.

---

## Stats by role

`GET /api/users/stats` — only `ADMINISTRADOR`

```json
// Response 200
{
  "administradores": 2,
  "responsables": 5,
  "colaboradores": 10,
  "consulta": 3
}
```

---

## Create user

`POST /api/users` — only `ADMINISTRADOR`

Creates a user inside **your** hermandad.
For security reasons, **other administrators cannot be created** here (only `RESPONSABLE`, `COLABORADOR` or `CONSULTA`).

| Field | Type | Required | Notes |
|-------|------|:--------:|-------|
| `fullName` | string | yes | 3–150 characters. |
| `email` | string | yes | Valid email, max 255. |
| `password` | string | yes | 8–100, with uppercase, lowercase, digit and special. |
| `roleCode` | string | yes | `RESPONSABLE`, `COLABORADOR` or `CONSULTA`. |

Response: **201** with the created user.

---

## Edit user

`PUT /api/users/{id}` — only `ADMINISTRADOR`

Every field optional: only the ones sent are updated.

| Field | Type | Notes |
|-------|------|-------|
| `fullName` | string | Up to 150 chars. |
| `email` | string | Valid email. |
| `roleCode` | string | `ADMINISTRADOR`, `RESPONSABLE`, `COLABORADOR` or `CONSULTA`. |

---

## Activate / deactivate user

`PATCH /api/users/{id}/toggle-active` — only `ADMINISTRADOR`

Flips the `active` flag. It is a **soft delete**: the user stays in the database.
A deactivated user **cannot log in**.

---

## Delete user

`DELETE /api/users/{id}` → **204 No Content** — only `ADMINISTRADOR`

Hard delete.
- You cannot delete yourself → **409 Conflict**.
- If the user has events or tasks attached, prefer deactivation.
