# AgentClinic Tech Stack

## Overview

Full-stack TypeScript application. Server handles data and API; client handles views and interactivity.

## Backend

| Layer        | Choice        | Rationale                                           |
|--------------|---------------|------------------------------------------------------|
| Runtime      | Node.js 20+   | Stable, well-supported, native TypeScript tooling   |
| Framework    | Express.js    | Lightweight, widely known, easy to add middleware   |
| Language     | TypeScript    | Stakeholder requirement; shared types with frontend   |
| Database     | SQLite        | File-based, zero-config, plenty for early growth    |
| ORM/Driver   | `better-sqlite3` | Fast, synchronous, simple API                     |
| Build        | `tsc`         | Already configured; compile backend to `dist/`      |

## Frontend

| Layer        | Choice            | Rationale                                               |
|--------------|-------------------|----------------------------------------------------------|
| Language     | TypeScript        | Shared types, stack consistency                           |
| Framework    | Vanilla TS + DOM  | No build step needed; fast to iterate; modern browsers   |
| Styling      | Plain CSS         | Light, no bundler complexity                              |
| Bundler      | None              | Serve static files directly from Express                 |

## Shared

- **Types**: Common interfaces (Agent, Ailment, Therapy, Appointment) live in `src/shared/types.ts` and are imported by both server and client.
- **Build output**: `dist/` folder contains compiled server code and copied static assets.

## Tooling

| Tool         | Purpose               |
|--------------|-----------------------|
| `typescript` | Compile TS to JS      |
| `nodemon`    | Dev server auto-reload|
| `vitest`     | Unit tests (backend)  |

## Dev Scripts (planned)

```json
{
  "dev": "nodemon dist/index.js",
  "build": "tsc && cp -r src/client dist/client",
  "test": "vitest run",
  "start": "node dist/index.js"
}
```
