# Implementation Plan

## Legend
- `[ ]` todo · `[x]` done + verify passed · `[~]` reframed (reason below task) · `[-]` skipped (reason below task)
- `depends on:` blocking tasks · `REQ:` requirement refs · `Acceptance:` checkable outcomes · `verify:` `auto:` / `runtime:` / `manual:`

## Group A — Setup (grouped)
- [ ] **Bootstrap project** (Fastify + TypeScript + lint) — REQ-001
  - steps: 1) init package + tsconfig 2) health route 3) lint config
  - Acceptance: server starts on :3000; lint and typecheck green
  - verify: auto: `npm run build && npm test` — paste output

## Group B — Core (atomic, risky)
- [ ] **API key guard** — REQ-001
  - depends on: Bootstrap project
  - Acceptance: request without key → 401; request with key passes
  - verify: runtime: `curl localhost:3000/links` without key → 401 (also asserted in `auth.test.ts`)
- [ ] **Shorten endpoint** — REQ-001
  - depends on: API key guard
  - Acceptance: valid URL → 201 + short code; missing URL → 400; no key → 401
  - verify: runtime: `npm test -- links` covers 201 / 400 / 401 cases — paste output
- [ ] **Redirect + click counter** — REQ-002, REQ-003, REQ-004
  - depends on: Shorten endpoint
  - Acceptance: known code → 302 + counter increments; unknown code → 404 with the error envelope
  - verify: runtime: `npm test -- redirect` — 302, 404 JSON, counter increments
- [x] **Code generation with collision retry** — REQ-001
  - Acceptance: forced collision retries and accepts the second code
  - verify: auto: unit test forces collision, second code accepted — passed
- [~] **Rate limiting per key**
  - reframed: MVP ships without it; single trusted team (decision: D-001 in DECISIONS_LOG)
  - verify: —

## Group C — Read APIs (grouped)
- [ ] **List links endpoint** — REQ-005
  - depends on: Shorten endpoint
  - Acceptance: returns own links newest first, each with click count; other keys' links excluded
  - verify: runtime: `npm test -- list` — newest first, counts present
- [-] **Click count as separate endpoint**
  - skipped: covered inside list response (REQ-003), no `GET /links/:code/stats` needed
  - verify: —

## Rules for the coding agent
1. Never mark `[x]` without a passing verify.
2. `[~]` / `[-]` changes get reported to the user, never applied silently.
3. A task change that alters behavior → update affected docs first (see AGENTS.md living-docs law).
