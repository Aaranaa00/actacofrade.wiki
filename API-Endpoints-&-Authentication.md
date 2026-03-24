# API Endpoints & Authentication

## Authentication Flow

The application uses **JWT (JSON Web Token)** for stateless authentication:

1. The user sends credentials to `POST /api/auth/login`.
2. The server validates them and returns a JWT token.
3. The client stores the token and includes it in every subsequent request as:
   `Authorization: Bearer <token>`
4. The `JwtAuthenticationFilter` validates the token on every request.
5. Tokens expire after 24 hours, requiring a new login.

Passwords are hashed using **BCrypt** and never stored in plain text.

---

## Public Endpoints (no token required)

### POST /api/auth/register
Creates a new user account.

**Request body:**
| Field | Type | Required | Validation |
|-------|------|----------|------------|
| fullName | string | Yes | Max 150 chars |
| email | string | Yes | Valid email format |
| password | string | Yes | Min 8 chars |
| roleCode | string | Yes | ADMINISTRADOR, RESPONSABLE, COLABORADOR or CONSULTA |

**Response (201):**
| Field | Type | Description |
|-------|------|-------------|
| token | string | JWT access token |
| email | string | User email |
| fullName | string | User full name |
| roles | string[] | Assigned role codes |

### POST /api/auth/login
Authenticates a user and returns a token.

**Request body:**
| Field | Type | Required |
|-------|------|----------|
| email | string | Yes |
| password | string | Yes |

**Response (200):** Same structure as register.

---

## Protected Endpoints (token required)

### GET /api/users
Returns all users (used in the "Usuarios y Roles" screen).

### GET /api/users/{id}
Returns a single user by ID.

### GET /api/users/stats
Returns user count per role (the 4 counters in the dashboard).

**Response:**
| Field | Type |
|-------|------|
| administradores | number |
| responsables | number |
| colaboradores | number |
| consulta | number |

### PUT /api/users/{id}
Updates a user's data. All fields optional — only sent fields are updated.

**Request body:**
| Field | Type | Validation |
|-------|------|------------|
| fullName | string | Max 150 chars |
| email | string | Valid email |
| roleCode | string | Valid role code |

### PATCH /api/users/{id}/toggle-active
Toggles user active/inactive status (soft delete). No request body needed.

### GET /api/roles
Returns all available roles (for dropdowns).

---

## Security Notes

- **JWT secret** is loaded from environment variable `JWT_SECRET`, never hardcoded.
- **CSRF** is disabled (not needed with JWT-based stateless auth).
- **Sessions** are stateless — no server-side session storage.
- **Inactive users** (`active = false`) are automatically blocked by Spring Security.
- Naming conflict: `CustomUserDetailsService` uses the fully qualified name
  `org.springframework.security.core.userdetails.User` because the project entity
  is also named `User`. This is standard practice in Spring projects.

---

## Flyway Migrations

| Version | File | Description |
|---------|------|-------------|
| V1 | `V1__schema_initial.sql` | Creates all tables, enums and relationships |
| V2 | `V2__insert_default_roles.sql` | Inserts the 4 default roles |