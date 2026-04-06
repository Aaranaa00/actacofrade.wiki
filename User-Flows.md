This page explains how users interact with ActaCofrade step by step. Each section describes a different flow, from creating an account to closing an event.

---

## 1. Registration

A new user needs an account before using the system. Here is how registration works:

1. The user opens the app and goes to the registration page.
2. They fill in their **full name**, **email**, **password**, and select a **role**.
3. The system checks that the email is not already in use.
4. If everything is correct, the system creates the account and gives back a **JWT token**.
5. The app saves this token in the browser so the user stays logged in.

### Available roles

| Role | What they can do |
|------|-----------------|
| **Administrador** | Full access to every feature in the system |
| **Responsable** | Manage events, assign tasks, confirm tasks and resolve incidents |
| **Colaborador** | View events and confirm their assigned tasks |
| **Consulta** | Read-only access, they can only view information |

### Important details

- The password is stored safely using encryption. It is never saved as plain text.
- Each user can have one or more roles.
- The token is sent automatically with every request after login.

---

## 2. Login

When users already have an account, they log in like this:

1. The user clicks **"Acceder al sistema"** on the landing page.
2. A login modal appears on screen with two fields: email and password.
3. The user enters their **email** (for example: `ejemplo@hermandad.es`) and their **password**.
4. If the email or password is wrong, the system shows an error message.
5. If the credentials are correct, the system returns a JWT token and the user information.
6. The app saves the session and redirects to the main page.

### Session details

- The token is included in every API request using the `Authorization: Bearer` header.
- If the token expires or is not valid, the system redirects the user to the login page.
- The user can check **"Recordar sesión"** to keep their session active.
- Protected pages (like event forms) cannot be accessed without a valid token.

---

## 3. Event Management

Events are the main element of the system. They represent activities of the brotherhood like processions, meetings, or rehearsals.

### 3.1 Creating an event

1. The user goes to the event creation form.
2. They fill in these fields:
   - **Title** (required)
   - **Event type**: Cabildo, Cultos, Procesión, Ensayo, or Otro
   - **Date** (required)
   - **Location** (optional)
   - **Responsible person** (optional)
   - **Observations** (optional)
3. The system creates the event with a unique reference number (for example: `2026/0042`).
4. The initial status is always **Planificación**.

### 3.2 Event lifecycle

Every event goes through five phases in order:

```
Planificación → Preparación → Confirmación → Cierre → Cerrado
```

- **Planificación**: The team sets up the event details and basic information.
- **Preparación**: Tasks are assigned, decisions are created, and the team prepares everything.
- **Confirmación**: The team confirms that tasks are done and decisions are ready.
- **Cierre**: Final review. The system checks that everything is complete before closing.
- **Cerrado**: The event is finished and locked. No more changes are allowed.

To move an event to the next phase, the user clicks the advance button. The system moves it one step forward.

### 3.3 Closing an event

Closing an event has special rules. The system checks two things before allowing it:

- All tasks must be confirmed (no pending tasks).
- All incidents must be resolved (no open incidents).

If any task or incident is still pending, the system shows an error and does not close the event.

### 3.4 Cloning an event

Users can clone an existing event to create a copy with the same structure. This is useful for events that repeat every year. The clone starts with status **Planificación** and gets a new reference number.

### 3.5 Managing decisions

Each event can have decisions linked to it. Decisions belong to a specific area of the brotherhood (like Mayordomía, Secretaría, or Tesorería).

- A decision starts as **Pendiente** (pending).
- It can be marked as **Lista** (ready) when approved.
- It can be **Rechazada** (rejected) if not approved.
- A rejected or ready decision can be reset back to pending.

### 3.6 Managing incidents

Incidents are unexpected problems that happen during an event.

- Anyone can report an incident by adding a description.
- An incident starts as **Abierta** (open).
- Only users with **Administrador** or **Responsable** role can mark it as **Resuelta** (resolved).
- A resolved incident can be reopened if needed.

---

## 4. Task Confirmation

Task confirmation is a key feature of ActaCofrade. It tracks who confirmed each task and when.

### 4.1 Creating a task

1. Inside an event, the user creates a new task.
2. They provide a **title**, and optionally a **description**, **assigned person**, and **deadline**.
3. The task is created with status **Pendiente**.

### 4.2 Task states

Each task has one of three states:

| State | Meaning |
|-------|---------|
| **Pendiente** | The task is waiting to be confirmed or rejected |
| **Confirmada** | The task is done and confirmed by a responsible person |
| **Rechazada** | The task was rejected with a reason |

### 4.3 Confirming a task

1. A user with **Administrador** or **Responsable** role opens the task.
2. They click the confirm button.
3. The system records:
   - **Who** confirmed it (the user's name and ID).
   - **When** it was confirmed (the exact date and time).
4. The task status changes to **Confirmada**.

A task that is already confirmed cannot be confirmed again.

### 4.4 Rejecting a task

1. A user with **Administrador** or **Responsable** role opens the task.
2. They click the reject button and write a **reason** explaining why.
3. The system saves the rejection reason and records who rejected it and when.
4. The task status changes to **Rechazada**.

### 4.5 Resetting a task

If a task was confirmed or rejected by mistake, it can be reset back to **Pendiente**. This clears the confirmation data and the rejection reason.

### 4.6 Why confirmation tracking matters

The confirmation system keeps a clear record of responsibility. For each task, the brotherhood knows:
- Who said the task was done (or not done).
- When they made that decision.
- If it was rejected, why it was rejected.

This helps the brotherhood maintain good organization and accountability during their events.

---

## API Endpoints Summary

For developers who need to understand the technical details, here is a quick reference of all endpoints:

| Method | Path | Description |
|--------|------|-------------|
| POST | `/api/auth/register` | Register a new user |
| POST | `/api/auth/login` | Log in and get a token |
| GET | `/api/events` | List all events |
| POST | `/api/events` | Create a new event |
| PUT | `/api/events/{id}` | Update an event |
| DELETE | `/api/events/{id}` | Delete an event |
| PATCH | `/api/events/{id}/advance-status` | Move event to next phase |
| PATCH | `/api/events/{id}/close` | Close an event |
| POST | `/api/events/{id}/clone` | Clone an event |
| GET | `/api/events/{eventId}/tasks` | List tasks for an event |
| POST | `/api/events/{eventId}/tasks` | Create a task |
| PATCH | `/api/events/{eventId}/tasks/{taskId}/confirm` | Confirm a task |
| PATCH | `/api/events/{eventId}/tasks/{taskId}/reject` | Reject a task |
| PATCH | `/api/events/{eventId}/tasks/{taskId}/reset` | Reset a task |
| GET | `/api/events/{eventId}/decisions` | List decisions |
| POST | `/api/events/{eventId}/decisions` | Create a decision |
| PATCH | `/api/events/{eventId}/decisions/{id}/ready` | Mark decision as ready |
| GET | `/api/events/{eventId}/incidents` | List incidents |
| POST | `/api/events/{eventId}/incidents` | Report an incident |
| PATCH | `/api/events/{eventId}/incidents/{id}/resolve` | Resolve an incident |
