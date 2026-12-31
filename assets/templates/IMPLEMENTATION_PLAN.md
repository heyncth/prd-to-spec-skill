<!--
IMPLEMENTATION_PLAN.md — Implementation Plan
Purpose: ordered, verifiable tasks for the coding agent.
Rules:
  - Checkboxes only: [ ] todo, [x] done + verified, [~] reframed, [-] skipped. No task ID prefixes.
  - Every task: REQ refs + checkable Acceptance + one verify kind:
      auto:   test/build/typecheck command — agent pastes the output
      runtime: curl / script / API check against a running build
      manual: concrete UI checklist steps (UI tasks never forced into CLI output)
  - Each task must fit one vibe-coding prompt (small scope, clear boundary).
  - Group A (first slice) must be a thin end-to-end tracer bullet: one path works user->data->UI, even if ugly. Split later groups by behavior, never by layer.
  - SIMPLE work -> grouped tasks (one task, several steps). COMPLEX / error-prone -> atomic tasks with dependencies.
Delete this comment block after filling.
-->

# Implementation Plan

## Legend
- `[ ]` todo · `[x]` done + verify passed · `[~]` reframed (approach changed — note why below the task) · `[-]` skipped (note why)
- `depends on:` blocking tasks · `REQ:` requirement refs · `Acceptance:` checkable outcomes · `verify:` `auto:` / `runtime:` / `manual:`
- `[~]` and `[-]` are reported to the user, never applied silently.

## Group A — Setup & foundations (grouped)
- [ ] **Bootstrap project** (scaffolding, lint, CI) — REQ-xxx
  - steps: 1) ... 2) ...
  - Acceptance: project runs locally; lint and typecheck green
  - verify: auto: `npm run build`

## Group B — Core features (split atomic where risky)
- [ ] **Auth: email+password login** — REQ-xxx
  - depends on: Bootstrap project
  - Acceptance: valid creds return 200 + session; wrong password returns 401 with the error envelope
  - verify: runtime: `curl -X POST localhost:3000/auth/login` returns 200 and sets the cookie
- [ ] **Auth: session expiry handling** — REQ-xxx
  - depends on: Auth: email+password login
  - Acceptance: expired token rejected with 401; user sent to login
  - verify: runtime: request with expired token returns 401

## Group C — UI (group aggressively, verify manually)
- [ ] **List + create + edit for <entity>** — REQ-xxx
  - steps: shared list/detail pattern per UI_UX_SPEC
  - Acceptance: list loads with spinner → table; empty state message when no rows; error banner when API fails; create/edit persist after reload
  - verify: manual: open the list → loading → table; create one → appears after reload; stop the API → error banner

## Rules for the coding agent
1. Never mark [x] without a passing verify.
2. `[~]` (reframed) and `[-]` (skipped) need a written reason and a user report — never applied silently.
3. A task change that alters behavior → update affected docs first (see AGENTS.md living-docs law).
