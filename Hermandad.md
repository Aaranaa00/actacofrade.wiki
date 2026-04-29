# Hermandad

General data of the hermandad the user belongs to.

---

## View my hermandad

`GET /api/hermandades/me` — every role

```json
// Response 200
{
  "id": 1,
  "nombre": "Hermandad de la Veracruz",
  "descripcion": "Hermandad founded in the 16th century...",
  "anioFundacion": 1565,
  "localidad": "Sevilla",
  "direccionSede": "Calle Real 12",
  "emailContacto": "contacto@veracruz.org",
  "telefonoContacto": "+34 600 123 456",
  "sitioWeb": "https://veracruz.org",
  "createdAt": "2025-01-10T09:00:00",
  "updatedAt": "2026-03-26T10:00:00",
  "usersCount": 20,
  "eventsCount": 12
}
```

---

## Edit my hermandad

`PUT /api/hermandades/me` — only `ADMINISTRADOR`

All fields optional except `nombre`.

| Field | Type | Notes |
|-------|------|-------|
| `nombre` | string | **Required.** 3–200 characters. |
| `descripcion` | string | Up to 500. |
| `anioFundacion` | int | Between 1000 and 2100. |
| `localidad` | string | Up to 120. |
| `direccionSede` | string | Up to 200. |
| `emailContacto` | string | Valid email, up to 150. |
| `telefonoContacto` | string | 6–20, digits and `+ ( ) -`. |
| `sitioWeb` | string | Must start with `https://`, up to 200. |
