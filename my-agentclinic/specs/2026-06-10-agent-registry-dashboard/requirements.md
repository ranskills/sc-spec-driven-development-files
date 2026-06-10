# Phase 1 — Agent Registry & Dashboard

## Scope

### What is included
- SQLite `agents` table with columns: `id`, `name`, `role`, `status`, `created_at`
- Express API routes:
  - `GET /api/agents` — list all agents
  - `GET /api/agents/:id` — single agent details
- Frontend dashboard page (`/`) that displays all registered agents in a calm, card-based layout
- Filter input on the dashboard to search agents by name or role
- Separate seed script (`npm run seed`) that populates 3–5 sample agents for demo
- Shared TypeScript types in `src/shared/types.ts`

### What is not included
- Pagination (all agents shown at once; acceptable for early growth)
- Sorting beyond default order (by `created_at` DESC)
- Agent creation, editing, or deletion UI (admin panel comes in Phase 5)
- Real avatars (placeholder initials or icon only)
- Authentication or authorization

## Decisions

| Decision | Choice | Rationale |
|----------|--------|-----------|
| Status values | Enum: `active`, `inactive`, `on_leave` | Constrained domain prevents dirty data; easy to map to pastel badge colors |
| Dashboard layout | Card-based grid | Matches mission’s "calm over chaos" value; scannable and pleasant |
| Card content | Avatar placeholder (initials), name, role, status badge | Clean visual hierarchy; no external image assets needed |
| Seed approach | Separate `npm run seed` script | Explicit, idempotent, avoids surprises on every dev server start |
| Database driver | `better-sqlite3` (sync) | Matches tech-stack mandate; simpler than async drivers for read-heavy Phase 1 |
| Filter behavior | Client-side filtering by name and role | Small dataset; avoids extra API complexity; instant feedback feels calm |
| Status colors | Soft/pastel CSS badges | Reinforces "calm" brand tone; avoids aggressive reds/greens |

## Context

### Tone & UX rules
- **Calm first**: whitespace, rounded corners, soft pastels — nothing jarring.
- **Accessible**: keyboard-navigable filter input and card grid; sufficient color contrast even with pastels.
- **Agent-first language**: copy should read as if the clinic serves agents, not manages them.

### Stack pointers
- Backend: Express + TypeScript + `better-sqlite3`
- Frontend: Vanilla TypeScript + DOM, plain CSS, served static from Express
- Types: `src/shared/types.ts` consumed by both server and client
- Build: `tsc` compiles to `dist/`; static assets copied via build script

### Existing patterns to follow
- Keep routes thin; data access in small modules under `src/server/db/`.
- Serve `src/client/` static files from Express root.
- Shared types are the source of truth for any data shape crossing the wire.

### Open questions
- None at this time.
