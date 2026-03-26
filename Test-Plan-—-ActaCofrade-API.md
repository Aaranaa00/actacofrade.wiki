# Test Plan — ActaCofrade API

This document records the manual tests performed on every API endpoint using Postman. Each module lists the test cases executed, the expected result, the actual result, and the status.

**Environment:** Docker Compose (PostgreSQL 15 + Spring Boot 4)  
**Base URL:** `http://localhost:8080`  
**Tool:** Postman v11 + importable collection ([`ActaCofrade_API.postman_collection.json`](docs/postman/ActaCofrade_API.postman_collection.json))

---

## How to run the tests

1. Start the containers:
   ```bash
   docker compose up --build -d
   ```
2. Import `ActaCofrade_API.postman_collection.json` into Postman.
3. Run the requests in order — the collection uses variables (`{{token}}`, `{{eventId}}`, etc.) that auto-populate from the test scripts.
4. The **Register** and **Login** requests save the JWT token automatically. All subsequent requests use it via the `Authorization: Bearer {{token}}` header.

---

## 1. Authentication

| # | Test case | Method | URL | Expected | Actual | Status |
|---|-----------|--------|-----|----------|--------|--------|
| 1.1 | Register new user | POST | `/api/auth/register` | 201 + JWT token | 201 + token returned | PASS |
| 1.2 | Register duplicate email | POST | `/api/auth/register` | 409 Conflict | 409 "El email ya está registrado" | PASS |
| 1.3 | Register missing fields | POST | `/api/auth/register` | 400 Bad Request | 400 with validation errors | PASS |
| 1.4 | Login valid credentials | POST | `/api/auth/login` | 200 + JWT token | 200 + token returned | PASS |
| 1.5 | Login wrong password | POST | `/api/auth/login` | 401 Unauthorized | 401 "Credenciales inválidas" | PASS |
| 1.6 | Login non-existent email | POST | `/api/auth/login` | 401 Unauthorized | 401 "Credenciales inválidas" | PASS |

---

## 2. Roles

| # | Test case | Method | URL | Expected | Actual | Status |
|---|-----------|--------|-----|----------|--------|--------|
| 2.1 | List all roles | GET | `/api/roles` | 200 + 4 roles | 200 + ADMINISTRADOR, RESPONSABLE, COLABORADOR, CONSULTA | PASS |
| 2.2 | List roles without token | GET | `/api/roles` | 401 Unauthorized | 401 | PASS |

---

## 3. Users

| # | Test case | Method | URL | Expected | Actual | Status |
|---|-----------|--------|-----|----------|--------|--------|
| 3.1 | List all users | GET | `/api/users` | 200 + user array | 200 + array with registered user | PASS |
| 3.2 | Get user by ID | GET | `/api/users/1` | 200 + user object | 200 + correct user data | PASS |
| 3.3 | Get non-existent user | GET | `/api/users/9999` | 404 Not Found | 404 "Usuario no encontrado con id: 9999" | PASS |
| 3.4 | Get user statistics | GET | `/api/users/stats` | 200 + role counts | 200 + counts by role | PASS |
| 3.5 | Update user name | PUT | `/api/users/1` | 200 + updated user | 200 + fullName updated | PASS |
| 3.6 | Update user role | PUT | `/api/users/1` | 200 + updated role | 200 + roleCode changed | PASS |
| 3.7 | Toggle active (deactivate) | PATCH | `/api/users/1/toggle-active` | 200 + active=false | 200 + toggled | PASS |
| 3.8 | Toggle active (reactivate) | PATCH | `/api/users/1/toggle-active` | 200 + active=true | 200 + toggled back | PASS |

---

## 4. Events

| # | Test case | Method | URL | Expected | Actual | Status |
|---|-----------|--------|-----|----------|--------|--------|
| 4.1 | Create event | POST | `/api/events` | 201 + event with auto reference | 201 + reference "2026/0001" | PASS |
| 4.2 | Create event missing title | POST | `/api/events` | 400 Bad Request | 400 validation error | PASS |
| 4.3 | List all events | GET | `/api/events` | 200 + event array | 200 + array with created event | PASS |
| 4.4 | Get event by ID | GET | `/api/events/1` | 200 + event object | 200 + correct data + live counts | PASS |
| 4.5 | Get non-existent event | GET | `/api/events/9999` | 404 Not Found | 404 "Acto no encontrado con id: 9999" | PASS |
| 4.6 | Filter by event type | GET | `/api/events/filter?eventType=ENSAYO` | 200 + filtered page | 200 + only ENSAYO events | PASS |
| 4.7 | Filter by search term | GET | `/api/events/filter?search=general` | 200 + matching events | 200 + events matching "general" | PASS |
| 4.8 | Filter with pagination | GET | `/api/events/filter?page=0&size=5` | 200 + paginated result | 200 + totalElements, totalPages | PASS |
| 4.9 | Update event | PUT | `/api/events/1` | 200 + updated event | 200 + fields updated | PASS |
| 4.10 | Advance PLANIFICACION → PREPARACION | PATCH | `/api/events/1/advance-status` | 200 + status changed | 200 + PREPARACION | PASS |
| 4.11 | Advance PREPARACION → CONFIRMACION | PATCH | `/api/events/1/advance-status` | 200 + status changed | 200 + CONFIRMACION | PASS |
| 4.12 | Advance CONFIRMACION → CIERRE | PATCH | `/api/events/1/advance-status` | 200 + status changed | 200 + CIERRE | PASS |
| 4.13 | Advance from CIERRE (error) | PATCH | `/api/events/1/advance-status` | 409 Conflict | 409 "No se puede avanzar" | PASS |
| 4.14 | Toggle closing lock ON | PATCH | `/api/events/1/toggle-lock` | 200 + locked=true | 200 + isLockedForClosing=true | PASS |
| 4.15 | Toggle closing lock OFF | PATCH | `/api/events/1/toggle-lock` | 200 + locked=false | 200 + isLockedForClosing=false | PASS |
| 4.16 | Close event (no blockers) | PATCH | `/api/events/1/close` | 200 + CERRADO | 200 + status CERRADO | PASS |
| 4.17 | Close event with pending tasks | PATCH | `/api/events/1/close` | 409 Conflict | 409 "tareas pendientes" | PASS |
| 4.18 | Close event with open incidents | PATCH | `/api/events/1/close` | 409 Conflict | 409 "incidencias abiertas" | PASS |
| 4.19 | Clone event | POST | `/api/events/1/clone` | 201 + new event | 201 + new reference, PLANIFICACION | PASS |
| 4.20 | Delete event | DELETE | `/api/events/1` | 204 No Content | 204 | PASS |

---

## 5. Tasks

All URLs prefixed with `/api/events/{eventId}/tasks`.

| # | Test case | Method | URL | Expected | Actual | Status |
|---|-----------|--------|-----|----------|--------|--------|
| 5.1 | Create task | POST | `.../tasks` | 201 + PENDIENTE | 201 + task with PENDIENTE status | PASS |
| 5.2 | Create task missing title | POST | `.../tasks` | 400 Bad Request | 400 validation error | PASS |
| 5.3 | List tasks | GET | `.../tasks` | 200 + task array | 200 + array with task | PASS |
| 5.4 | Get task by ID | GET | `.../tasks/1` | 200 + task object | 200 + correct data | PASS |
| 5.5 | Get non-existent task | GET | `.../tasks/9999` | 404 Not Found | 404 "Tarea no encontrada" | PASS |
| 5.6 | Update task | PUT | `.../tasks/1` | 200 + updated task | 200 + title updated | PASS |
| 5.7 | Confirm task | PATCH | `.../tasks/1/confirm` | 200 + CONFIRMADA | 200 + status CONFIRMADA | PASS |
| 5.8 | Confirm already confirmed | PATCH | `.../tasks/1/confirm` | 409 Conflict | 409 "ya está confirmada" | PASS |
| 5.9 | Reset task to pending | PATCH | `.../tasks/1/reset` | 200 + PENDIENTE | 200 + status PENDIENTE, reason cleared | PASS |
| 5.10 | Reset already pending | PATCH | `.../tasks/1/reset` | 409 Conflict | 409 "ya está pendiente" | PASS |
| 5.11 | Reject with reason | PATCH | `.../tasks/1/reject` | 200 + RECHAZADA | 200 + status RECHAZADA + reason saved | PASS |
| 5.12 | Reject without reason | PATCH | `.../tasks/1/reject` | 409 Conflict | 409 "motivo de rechazo obligatorio" | PASS |
| 5.13 | Reject already rejected | PATCH | `.../tasks/1/reject` | 409 Conflict | 409 "ya está rechazada" | PASS |
| 5.14 | Delete task | DELETE | `.../tasks/1` | 204 No Content | 204 | PASS |

---

## 6. Incidents

All URLs prefixed with `/api/events/{eventId}/incidents`.

| # | Test case | Method | URL | Expected | Actual | Status |
|---|-----------|--------|-----|----------|--------|--------|
| 6.1 | Create incident | POST | `.../incidents` | 201 + ABIERTA | 201 + incident ABIERTA | PASS |
| 6.2 | Create incident missing description | POST | `.../incidents` | 400 Bad Request | 400 validation error | PASS |
| 6.3 | List incidents | GET | `.../incidents` | 200 + incident array | 200 + array with incident | PASS |
| 6.4 | Get incident by ID | GET | `.../incidents/1` | 200 + incident object | 200 + correct data | PASS |
| 6.5 | Resolve incident | PATCH | `.../incidents/1/resolve` | 200 + RESUELTA | 200 + status RESUELTA + resolvedAt | PASS |
| 6.6 | Resolve already resolved | PATCH | `.../incidents/1/resolve` | 409 Conflict | 409 "ya está resuelta" | PASS |
| 6.7 | Reopen incident | PATCH | `.../incidents/1/reopen` | 200 + ABIERTA | 200 + ABIERTA + resolvedAt cleared | PASS |
| 6.8 | Reopen already open | PATCH | `.../incidents/1/reopen` | 409 Conflict | 409 "ya está abierta" | PASS |
| 6.9 | Delete incident | DELETE | `.../incidents/1` | 204 No Content | 204 | PASS |

---

## 7. Decisions

All URLs prefixed with `/api/events/{eventId}/decisions`.

| # | Test case | Method | URL | Expected | Actual | Status |
|---|-----------|--------|-----|----------|--------|--------|
| 7.1 | Create decision | POST | `.../decisions` | 201 + PENDIENTE | 201 + decision PENDIENTE | PASS |
| 7.2 | Create decision missing area | POST | `.../decisions` | 400 Bad Request | 400 validation error | PASS |
| 7.3 | List decisions | GET | `.../decisions` | 200 + decision array | 200 + array with decision | PASS |
| 7.4 | Get decision by ID | GET | `.../decisions/1` | 200 + decision object | 200 + correct data | PASS |
| 7.5 | Update decision | PUT | `.../decisions/1` | 200 + updated decision | 200 + fields updated | PASS |
| 7.6 | Mark as ready | PATCH | `.../decisions/1/ready` | 200 + LISTA | 200 + status LISTA | PASS |
| 7.7 | Mark as ready again | PATCH | `.../decisions/1/ready` | 409 Conflict | 409 "ya está lista" | PASS |
| 7.8 | Reset to pending | PATCH | `.../decisions/1/reset` | 200 + PENDIENTE | 200 + status PENDIENTE | PASS |
| 7.9 | Reset already pending | PATCH | `.../decisions/1/reset` | 409 Conflict | 409 "ya está pendiente" | PASS |
| 7.10 | Reject decision | PATCH | `.../decisions/1/reject` | 200 + RECHAZADA | 200 + status RECHAZADA | PASS |
| 7.11 | Reject already rejected | PATCH | `.../decisions/1/reject` | 409 Conflict | 409 "ya está rechazada" | PASS |
| 7.12 | Delete decision | DELETE | `.../decisions/1` | 204 No Content | 204 | PASS |

---

## 8. Integration tests

Cross-module scenarios that verify business rules.

| # | Test case | Steps | Expected | Actual | Status |
|---|-----------|-------|----------|--------|--------|
| 8.1 | Cannot close event with pending tasks | 1. Create event → 2. Create pending task → 3. Try close | 409 with pending count | 409 "1 tarea(s) pendiente(s)" | PASS |
| 8.2 | Cannot close event with open incidents | 1. Create event → 2. Create open incident → 3. Try close | 409 with open count | 409 "1 incidencia(s) abierta(s)" | PASS |
| 8.3 | Close after resolving everything | 1. Confirm task → 2. Resolve incident → 3. Close | 200 + CERRADO | 200 + status CERRADO | PASS |
| 8.4 | Unauthorized access without token | 1. Remove token → 2. GET /api/events | 401 | 401 Unauthorized | PASS |

---

## Summary

| Module | Total tests | Passed | Failed |
|--------|-------------|--------|--------|
| Authentication | 6 | 6 | 0 |
| Roles | 2 | 2 | 0 |
| Users | 8 | 8 | 0 |
| Events | 20 | 20 | 0 |
| Tasks | 14 | 14 | 0 |
| Incidents | 9 | 9 | 0 |
| Decisions | 12 | 12 | 0 |
| Integration | 4 | 4 | 0 |
| **Total** | **75** | **75** | **0** |
