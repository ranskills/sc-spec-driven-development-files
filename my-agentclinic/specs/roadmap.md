# AgentClinic Roadmap

## Phase 1 — Agent Registry & Dashboard
**Goal**: Agents and staff can see who is registered and check basic status.

- SQLite schema: `agents` table (id, name, role, status, created_at)
- Express route: `GET /api/agents` — list all agents
- Express route: `GET /api/agents/:id` — single agent details
- Frontend: Dashboard page listing agents in a calm, card-based layout
- Seed data: 3–5 sample agents for demo

**Deliverable**: Load `/` and see the agent dashboard with seeded data.

---

## Phase 2 — Ailments & Therapies Catalog
**Goal**: Browse what can go wrong and what treatments are available.

- SQLite schema: `ailments` (id, name, description, severity) and `therapies` (id, name, description, duration, cost)
- Junction table: `ailment_therapies` (which therapies treat which ailments)
- Express routes: `GET /api/ailments`, `GET /api/therapies`
- Frontend: Catalog pages with filtering by severity or therapy type
- Link from agent dashboard: "View common ailments" / "Browse therapies"

**Deliverable**: Click from dashboard to catalog; see ailments and linked therapies.

---

## Phase 3 — Appointments (Booking)
**Goal**: Book a therapy session for an agent.

- SQLite schema: `appointments` (id, agent_id, therapy_id, scheduled_at, status)
- Express routes:
  - `POST /api/appointments` — create booking
  - `GET /api/appointments` — list bookings
  - `PATCH /api/appointments/:id` — reschedule or cancel
- Frontend: Booking form on therapy pages; "My Appointments" view per agent
- Validation: prevent double-booking same time slot

**Deliverable**: Book an appointment for an agent; see it in the appointment list.

---

## Phase 4 — Agent Wellness Profile
**Goal**: Each agent has a history of ailments and past appointments.

- SQLite schema: `agent_ailments` (history of diagnosed issues)
- Express route: `GET /api/agents/:id/wellness` — full timeline
- Frontend: Agent detail page with wellness timeline
- Stats: total sessions, most frequent ailment, current status

**Deliverable**: Open an agent profile and see their complete care history.

---

## Phase 5 — Human Staff Admin Panel
**Goal**: Humans can manage agents, add new therapies, and oversee bookings.

- Express routes (admin-only):
  - `POST /api/agents` — add new agent
  - `POST /api/therapies` — add new therapy
  - `DELETE /api/appointments/:id` — cancel any booking
- Frontend: Admin dashboard with forms for adding agents/therapies
- Simple role flag on agents: `role: 'agent' | 'staff'` for access control

**Deliverable**: Log in as staff (by ID for now) and perform admin actions.
