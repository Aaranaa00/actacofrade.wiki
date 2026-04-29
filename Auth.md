# Auth (register and login)

Public endpoints. **No** token required.

---

## Register user and hermandad

`POST /api/auth/register`

Creates a new user **and** the related hermandad in the same operation.
The first user registered for a hermandad can be `ADMINISTRADOR`.

### Body

| Field | Type | Required | Notes |
|-------|------|:--------:|-------|
| `fullName` | string | yes | 3–150 characters. Letters and basic name signs only. |
| `email` | string | yes | Valid email. |
| `password` | string | yes | 8–100 characters. Must include uppercase, lowercase, digit and a special character (`@$!%*?&.#_-`). |
| `roleCode` | string | yes | `ADMINISTRADOR`, `RESPONSABLE`, `COLABORADOR` or `CONSULTA`. |
| `hermandadNombre` | string | yes | 3–200 characters. Hermandad name. |

### Example

```json
// Request
{
  "fullName": "Manuel Arana",
  "email": "manuel@cofrade.com",
  "password": "Segura123!",
  "roleCode": "ADMINISTRADOR",
  "hermandadNombre": "Hermandad de la Veracruz"
}

// Response 201
{
  "token": "eyJhbGciOiJIUzI1NiIs...",
  "email": "manuel@cofrade.com",
  "fullName": "Manuel Arana",
  "roles": ["ADMINISTRADOR"]
}
```

### Notes

- If the email already exists → **409 Conflict**.
- The `hermandadNombre` field is **required** and creates/links the user's hermandad.

---

## Log in

`POST /api/auth/login`

### Body

| Field | Type | Required |
|-------|------|:--------:|
| `email` | string | yes |
| `password` | string | yes |

### Example

```json
// Request
{
  "email": "manuel@cofrade.com",
  "password": "Segura123!"
}

// Response 200
{
  "token": "eyJhbGciOiJIUzI1NiIs...",
  "email": "manuel@cofrade.com",
  "fullName": "Manuel Arana",
  "roles": ["ADMINISTRADOR"]
}
```

### Notes

- Wrong credentials → **401 Unauthorized**.
- Deactivated user → **401 Unauthorized**.
