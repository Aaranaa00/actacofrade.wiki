# My profile

Endpoints for the user to manage **their own** data.
No special role needed: any authenticated user can use them on themselves.

---

## View my profile

`GET /api/me`

Returns the data of the connected user.

```json
// Response 200
{
  "id": 1,
  "fullName": "Manuel Arana",
  "email": "manuel@cofrade.com",
  "roles": ["ADMINISTRADOR"],
  "active": true,
  "lastLogin": "2026-03-26T10:30:00",
  "hasAvatar": true
}
```

---

## Edit my profile

`PUT /api/me`

| Field | Type | Required | Notes |
|-------|------|:--------:|-------|
| `fullName` | string | yes | 3–150 characters. |
| `email` | string | yes | Valid email. |

---

## Change my password

`PATCH /api/me/password` → **204 No Content**

| Field | Type | Required | Notes |
|-------|------|:--------:|-------|
| `currentPassword` | string | yes | Current password. |
| `newPassword` | string | yes | 8–100, with uppercase, lowercase, digit and special. |

- If the current password does not match → **400 Bad Request**.

---

## Upload avatar

`POST /api/me/avatar` (`multipart/form-data`)

Form field: `file` (image).
Returns the updated profile with `hasAvatar: true`.

---

## Delete my avatar

`DELETE /api/me/avatar` → **204 No Content**

---

## Download a user's avatar

`GET /api/me/avatar/{userId}`

Returns the binary avatar image (not JSON).
If the user has no avatar → **404 Not Found**.
You can only see avatars from users in your same hermandad.
