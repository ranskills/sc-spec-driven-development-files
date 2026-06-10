# Validation — Phase 1: Agent Registry & Dashboard

## Automated checks

| Check | Command | Expected result |
|-------|---------|-----------------|
| TypeScript compiles cleanly | `npm run build` | Exit 0, no errors; `dist/` contains `index.js`, `shared/`, `server/`, and `client/` |
| Unit tests pass | `npm test` | Exit 0; coverage includes agents route handlers |
| Seed script runs cleanly | `npm run seed` | Exit 0; `agents` table has 3–5 rows |
| Dev server starts | `npm run dev` (or `npm start` after build) | Listens on expected port without crashes |

### Specific assertions
- `GET /api/agents` returns `200` and a JSON array where each item has `id`, `name`, `role`, `status`, `created_at`.
- `GET /api/agents/1` returns `200` and a single object when seeded; `GET /api/agents/9999` returns `404`.
- `status` values are strictly one of `active`, `inactive`, `on_leave`.
- Dashboard `GET /` returns HTML with working filter input and populated agent cards.

## Manual walkthrough

1. Run `npm run seed`.
2. Run `npm run build && npm start`.
3. Open `http://localhost:<PORT>/`.
4. **Observe**: 3–5 agent cards rendered in a calm, whitespace-friendly grid.
5. **Filter**: Type a name or role into the filter input; only matching cards remain visible.
6. **Keyboard navigation**: Tab from filter to cards; each card is focusable and readable.
7. **Accessibility**: Run browser DevTools Lighthouse audit; no contrast errors on pastel badges.
8. **Tone check**: Copy on page reads as a welcoming clinic, not a management tool.

## Edge cases to verify
- Empty `agents` table: dashboard renders gracefully with an empty-state message.
- Seed script run twice: no duplicate rows created.
- Filter with no matches: clear "No agents found" message shown.
- Invalid `:id` parameter (e.g., string instead of number): returns `404`, not `500`.

## Definition of done
- [ ] All automated checks pass.
- [ ] Manual walkthrough completed without issues.
- [ ] Edge cases handled and verified.
- [ ] Feature branch `phase-1-agent-registry-dashboard` is clean and ready for merge.
