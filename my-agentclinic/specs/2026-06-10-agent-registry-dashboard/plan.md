# Plan — Phase 1: Agent Registry & Dashboard

## 1. Database & Schema
1.1 Install `better-sqlite3` dependency.  
1.2 Create `src/server/db/index.ts` — open SQLite connection, export `db` instance, ensure `data/` directory exists.  
1.3 Write `src/server/db/migrate.ts` — run `CREATE TABLE IF NOT EXISTS agents (...)` with columns `id INTEGER PRIMARY KEY`, `name TEXT NOT NULL`, `role TEXT NOT NULL`, `status TEXT NOT NULL CHECK(status IN ('active', 'inactive', 'on_leave'))`, `created_at DATETIME DEFAULT CURRENT_TIMESTAMP`.  
1.4 Add migration invocation to dev startup (`src/server/index.ts` or a pre-start hook).  
1.5 Add `src/shared/types.ts` with `Agent` interface matching the schema.

## 2. API Routes
2.1 Create `src/server/routes/agents.ts` with Express router.  
2.2 Implement `GET /api/agents` — query all agents, return JSON `Agent[]`.  
2.3 Implement `GET /api/agents/:id` — query by id, return JSON `Agent` or `404` if missing.  
2.4 Wire router into `src/server/index.ts` under `/api/agents`.  
2.5 Test routes with curl or a simple HTTP client.

## 3. Seed Script
3.1 Create `src/server/db/seed.ts` — insert 3–5 sample agents with varied statuses and roles.  
3.2 Handle duplicate runs gracefully (e.g., `INSERT OR IGNORE` or delete-then-insert).  
3.3 Add `seed` npm script: `"seed": "ts-node src/server/db/seed.ts"` (or compile-then-run).  
3.4 Run script and verify rows exist via direct DB query.

## 4. Frontend Dashboard
4.1 Create `src/client/index.html` with semantic structure: header, filter input, card container.  
4.2 Create `src/client/dashboard.ts` — fetch `GET /api/agents`, build card DOM elements, append to container.  
4.3 Add client-side filter: listen to input, show/hide cards by agent name or role.  
4.4 Create `src/client/styles.css` — soft/pastel status badges, whitespace, rounded cards, responsive grid.  
4.5 Wire Express to serve `src/client/` as static files.  
4.6 Load dashboard in browser and confirm agents render correctly.

## 5. Navigation & Integration
5.1 Ensure `GET /` serves `src/client/index.html` (or redirect).  
5.2 Verify end-to-end: seed → start server → load `/` → see cards → filter → click into detail (if detail link is added; Phase 4 will expand this).  
5.3 Update `package.json` scripts: `dev`, `build`, `start`, `seed`, `test`.

## 6. Tests & Validation
6.1 Add `vitest` dev dependency.  
6.2 Write unit test for `GET /api/agents` — mock or spin up in-memory SQLite, assert JSON shape and 200.  
6.3 Write unit test for `GET /api/agents/:id` — assert 200 for known id, 404 for unknown.  
6.4 Run `npm test` and ensure all pass.  
6.5 Run `npm run build` and confirm `dist/` contains compiled server + copied client assets.
