# Database Schema Documentation (PostgreSQL)

This page describes the structure and entities of the **ActaCofrade** database. The raw `.sql` file that defines this schema is managed by Flyway migrations and is located at:
`backend/src/main/resources/db/migration/V1__schema_initial.sql`.

---

## Data Types (ENUMs)

| Enum | Values | Purpose |
|------|--------|---------|
| `role_code` | `ADMINISTRADOR`, `RESPONSABLE`, `COLABORADOR`, `CONSULTA` | User access levels |
| `event_status` | `PLANIFICACION`, `PREPARACION`, `CONFIRMACION`, `CIERRE`, `CERRADO` | Event lifecycle phases |
| `event_type` | `CABILDO`, `CULTOS`, `PROCESION`, `ENSAYO`, `OTRO` | Event classifications |
| `task_status` | `PENDIENTE`, `CONFIRMADA`, `RECHAZADA` | Task completion states |
| `hermandad_area` | `MAYORDOMIA`, `SECRETARIA`, `PRIOSTIA`, `TESORERIA`, `DIPUTACION_MAYOR` | Brotherhood organizational areas |
| `decision_status` | `PENDIENTE`, `LISTA`, `RECHAZADA` | Decision states |
| `incident_status` | `ABIERTA`, `RESUELTA` | Incident states |

---

## 1. Security & Users Module

**`roles`**
Defines the hierarchical access levels in the application.
- `id` (PK): Unique integer, auto-generated.
- `code` *(ENUM `role_code`, UNIQUE)*: `ADMINISTRADOR`, `RESPONSABLE`, `COLABORADOR`, `CONSULTA`.
- `description` *(VARCHAR 255)*: Human-readable explanation.

**`users`**
Profiles of the board members or brothers.
- `id` (PK): Unique integer, auto-generated.
- `full_name` *(VARCHAR 150, NOT NULL)*: Real name shown in avatars (e.g., "Manuel Arana").
- `email` *(VARCHAR 255, UNIQUE, NOT NULL)*: Used as login credential.
- `password_hash` *(VARCHAR 255, NOT NULL)*: Secure hashed password (bcrypt).
- `active` *(BOOLEAN, default TRUE)*: Indicates if the user is active. Used for Soft Delete.
- `last_login` *(TIMESTAMP)*: Last login date.
- `created_at` *(TIMESTAMP, default CURRENT_TIMESTAMP)*: Record creation date.

**`user_roles`**
Junction table mapping users to their respective roles (N:M relationship).
- `user_id` *(FK → users, ON DELETE CASCADE)*: Reference to the user.
- `role_id` *(FK → roles, ON DELETE CASCADE)*: Reference to the role.
- Primary Key: (`user_id`, `role_id`).

---

## 2. Events Module (Expedientes)

**`events`**
Central entity storing Acts (Cabildos, Cultos, Procesiones, Ensayos).
- `id` (PK): Unique integer, auto-generated.
- `reference` *(VARCHAR 20, UNIQUE, NOT NULL)*: Official auto-generated code like "2026/0042".
- `title` *(VARCHAR 255, NOT NULL)*: Event name.
- `event_type` *(ENUM `event_type`, NOT NULL)*: Category of the act (`CABILDO`, `CULTOS`, `PROCESION`, `ENSAYO`, `OTRO`).
- `event_date` *(DATE, NOT NULL)*: Date of celebration.
- `location` *(VARCHAR 255)*: "Casa Hermandad", "Parroquia", etc.
- `observations` *(TEXT)*: Additional notes or comments about the event.
- `status` *(ENUM `event_status`, default `PLANIFICACION`)*: `PLANIFICACION`, `PREPARACION`, `CONFIRMACION`, `CIERRE`, `CERRADO`.
- `responsible_id` *(FK → users)*: User responsible for the event.
- `is_locked_for_closing` *(BOOLEAN, default FALSE)*: Boolean to prevent closure if tasks or incidents are still open.
- `created_at` *(TIMESTAMP, default CURRENT_TIMESTAMP)*: Record creation date.
- `updated_at` *(TIMESTAMP, default CURRENT_TIMESTAMP)*: Last modification date.

**`event_clones`**
Traceability table handling historical tracking when an Event is copied identically for a new year.
- `original_event_id` *(FK → events)*: Source event.
- `cloned_event_id` *(FK → events)*: Duplicated event.
- `cloned_at` *(TIMESTAMP, default CURRENT_TIMESTAMP)*: Date of cloning.
- Primary Key: (`original_event_id`, `cloned_event_id`).

---

## 3. Tasks, Decisions & Incidents Module

**`tasks`**
Assignments needed to progress an event.
- `id` (PK): Unique integer, auto-generated.
- `event_id` *(FK → events, ON DELETE CASCADE)*: Event it belongs to.
- `title` *(VARCHAR 255, NOT NULL)*: Short objective ("Validar presupuesto").
- `description` *(TEXT)*: Detailed description of the task.
- `assigned_to` *(FK → users)*: User responsible for execution.
- `status` *(ENUM `task_status`, default `PENDIENTE`)*: `PENDIENTE`, `CONFIRMADA`, `RECHAZADA`.
- `deadline` *(DATE)*: Limit date.
- `rejection_reason` *(TEXT)*: Mandatory text when status is `RECHAZADA`.
- `created_at` *(TIMESTAMP, default CURRENT_TIMESTAMP)*: Record creation date.
- `updated_at` *(TIMESTAMP, default CURRENT_TIMESTAMP)*: Last modification date.

**`incidents`**
Blockers or issues that prevent event closure.
- `id` (PK): Unique integer, auto-generated.
- `event_id` *(FK → events, ON DELETE CASCADE)*: Event it belongs to.
- `description` *(TEXT, NOT NULL)*: The issue ("Falta firma digital").
- `status` *(ENUM `incident_status`, default `ABIERTA`)*: `ABIERTA`, `RESUELTA`.
- `reported_by` *(FK → users)*: User who reported the incident.
- `created_at` *(TIMESTAMP, default CURRENT_TIMESTAMP)*: Record creation date.
- `resolved_at` *(TIMESTAMP)*: Date when the incident was resolved.

**`decisions`**
Bureaucratic resolutions or agreements.
- `id` (PK): Unique integer, auto-generated.
- `event_id` *(FK → events, ON DELETE CASCADE)*: Event it belongs to.
- `area` *(ENUM `hermandad_area`, NOT NULL)*: The board area responding (`MAYORDOMIA`, `SECRETARIA`, `PRIOSTIA`, `TESORERIA`, `DIPUTACION_MAYOR`).
- `title` *(VARCHAR 255, NOT NULL)*: What is voted/agreed upon.
- `status` *(ENUM `decision_status`, default `PENDIENTE`)*: `PENDIENTE`, `LISTA`, `RECHAZADA`.
- `reviewed_by` *(FK → users)*: Signer/reviewer of the decision.
- `created_at` *(TIMESTAMP, default CURRENT_TIMESTAMP)*: Record creation date.
- `updated_at` *(TIMESTAMP, default CURRENT_TIMESTAMP)*: Last modification date.

---

## Entity Relationships

- **users ↔ roles**: Many-to-Many through `user_roles`.
- **events → users**: Many-to-One (one responsible per event).
- **tasks → events**: Many-to-One (CASCADE on delete).
- **tasks → users**: Many-to-One (one assignee per task).
- **incidents → events**: Many-to-One (CASCADE on delete).
- **incidents → users**: Many-to-One (one reporter per incident).
- **decisions → events**: Many-to-One (CASCADE on delete).
- **decisions → users**: Many-to-One (one reviewer per decision).
- **event_clones → events**: Maps original to cloned events for traceability.

---

## Extensions

- `pgcrypto`: Enabled for cryptographic functions (`gen_random_uuid()`, etc.).