# Authentication and Roles

## How authentication works

ActaCofrade uses **JWT (JSON Web Token)**. The flow is simple:

1. The user registers (`POST /api/auth/register`) or logs in (`POST /api/auth/login`).
2. The API returns a **token**.
3. Every following call must send that token in the header:

```
Authorization: Bearer eyJhbGciOiJIUzI1NiIs...
```

If the token is missing, expired or invalid, the API responds **401 Unauthorized**.

The only routes that **do not need a token** are:

- `POST /api/auth/register`
- `POST /api/auth/login`

## Available roles

There are four roles. Each user has **one single role**.

| Role | What it is for |
|------|----------------|
| `ADMINISTRADOR` | Manages users, configures the hermandad and has full control. |
| `RESPONSABLE` | Creates and manages events, assigns tasks and approves decisions. |
| `COLABORADOR` | Works on tasks and reports incidents during events. |
| `CONSULTA` | Read-only. Cannot create or modify anything. |

## What each role can do

This table summarizes the most important write permissions.
Basic read access to events, tasks, incidents and decisions is open to all four roles.

| Action | ADMIN | RESPONSABLE | COLABORADOR | CONSULTA |
|--------|:-----:|:-----------:|:-----------:|:--------:|
| List / create / edit / delete users | ✅ | ❌ | ❌ | ❌ |
| Activate / deactivate users | ✅ | ❌ | ❌ | ❌ |
| List assignable users | ✅ | ✅ | ❌ | ❌ |
| Edit hermandad data | ✅ | ❌ | ❌ | ❌ |
| View hermandad data | ✅ | ✅ | ✅ | ✅ |
| Create / edit events | ✅ | ✅ | ❌ | ❌ |
| Delete events | ✅ | ❌ | ❌ | ❌ |
| Advance phase / close / clone event | ✅ | ✅ | ❌ | ❌ |
| Create task | ✅ | ✅ | ✅ | ❌ |
| Accept / reject / delete task | ✅ | ✅ | ❌ | ❌ |
| Start preparation / confirm / complete task | ✅ | ✅ | ✅ | ❌ |
| Create incident | ✅ | ✅ | ✅ | ❌ |
| Resolve / reopen / delete incident | ✅ | ✅ | ❌ | ❌ |
| Create decision | ✅ | ✅ | ✅ | ❌ |
| Edit / accept / reject / delete decision | ✅ | ✅ | ❌ | ❌ |
| List system roles | ✅ | ✅ | ✅ | ❌ |
| View dashboard, history, my tasks, my profile | ✅ | ✅ | ✅ | ✅ |

> When the role does not have permission, the API responds **403 Forbidden**.

## Hermandad isolation

Every user belongs to **one hermandad**. Even with a valid token, **you only see data from your own hermandad**.
If you ask for a resource from another one (for example `/api/events/99` when that event belongs to a different hermandad), you get **404 Not Found**.
