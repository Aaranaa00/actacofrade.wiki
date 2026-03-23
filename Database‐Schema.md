# 🗄️ Database Schema Documentation (PostgreSQL)

This page describes the structure and entities of the **ActaCofrade** database. The raw `.sql` file that defines this schema is managed by tool migrations and is located at: 
`backend/src/main/resources/db/migration/V1__schema_initial.sql`.

## 1. Security & Users Module

**`roles`**
Defines the hierarchical access levels in the application.
- `id` (PK): Unique integer.
- `code` *(ENUM)*: `ADMINISTRADOR`, `RESPONSABLE`, `COLABORADOR`, `CONSULTA`.
- `description`: Human-readable explanation.

**`users`**
Profiles of the board members or brothers.
- `id` (PK): Unique integer.
- `full_name`: Real name shown in avatars (e.g., "Manuel Arana").
- `email` *(UNIQUE)*: Used as login credential.
- `password_hash`: Secure hashed password.
- `active`: Boolean indicating if the user is suspended (Soft Delete).
- `last_login`: Timestamp.

**`user_roles`**
Junction table mapping users to their respective roles (N:M relationship).

---

## 2. Events Module (Expedientes)

**`events`**
Central entity storing Acts (Cabildos, Cultos, Procesiones, Ensayos).
- `id` (PK): Unique integer.
- `reference` *(UNIQUE)*: Official auto-generated code like "2026/0042".
- `title`: Event name.
- `event_type` *(ENUM)*: Category of the act (`CABILDO`, `CULTOS`, `PROCESION`, `ENSAYO`, `OTRO`).
- `event_date`: Date of celebration.
- `location`: "Casa Hermandad", "Parroquia", etc.
- `status` *(ENUM)*: `PLANIFICACION`, `PREPARACION`, `CONFIRMACION`, `CIERRE`, `CERRADO`.
- `responsible_id` *(FK)*: User responsible for the event.
- `is_locked_for_closing`: Boolean to prevent closure if `tareas` or `incidencias` exist.

**`event_clones`**
Traceability table handling historical tracking when an Event is copied identically for a new year. Maps `original_event_id` to `cloned_event_id`.

---

## 3. Tasks, Decisions & Incidents Module

**`tasks`**
Assignments needed to progress an event.
- `event_id` *(FK)*: Event it belongs to.
- `title`: Short objective ("Validar presupuesto").
- `assigned_to` *(FK)*: User executioner.
- `status` *(ENUM)*: `PENDIENTE`, `CONFIRMADA`, `RECHAZADA`.
- `deadline`: Limit date.
- `rejection_reason`: Mandatory text if a task gets rejected.

**`incidents`**
Blockers or lack of requirements to finish an event.
- `description`: The issue ("Falta firma digital").
- `status` *(ENUM)*: `ABIERTA`, `RESUELTA`.
- `reported_by` *(FK)*: Informer.

**`decisions`**
Bureaucratic resolutions.
- `area` *(ENUM)*: The board position responding (`MAYORDOMIA`, `SECRETARIA`...).
- `title`: What is voted/agreed upon.
- `status` *(ENUM)*: `PENDIENTE`, `LISTA`, `RECHAZADA`.
- `reviewed_by` *(FK)*: Signer of the decision.