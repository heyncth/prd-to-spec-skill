# AGENTS.md — Working Agreement for Coding Agents

## Repo map
| Path | Role |
|---|---|
| `src/` | application code (Fastify routes, link service, db layer) |
| `docs/` | living specs — read before changing behavior |
| `scripts/validate_ids.py` | cross-document ID validator |

## Commands
- dev: `npm run dev`
- build: `npm run build`
- test: `npm test`
- lint: `npm run lint`
- typecheck: `npx tsc --noEmit`
- validate docs: `python ./scripts/validate_ids.py`

Stack: Node 22, TypeScript 5.x, Fastify 5.x, better-sqlite3

## Read order
On session start: `docs/PRD.md` → `docs/TDD.md` → `docs/IMPLEMENTATION_PLAN.md`; other `docs/` files only when the task touches them. Never implement from memory of a doc — re-read the relevant section.

Before a task: restate what it must do + name its `verify:` command. Either unclear → ask, don't guess.

## Conventions
- Route handlers stay thin — business logic lives in `src/services/` (pattern: `src/services/links.ts`).
- Errors return the single envelope from `docs/API_SPEC.md` — never ad-hoc JSON shapes.
- All new endpoints need a `TBL:` line in `docs/API_SPEC.md` before merging.
- Anti-patterns: no logic in route files; no raw SQL outside `src/db/`; no silent catch-and-ignore.

## Boundaries
- **Do without asking:** fixes inside an approved task, tests for existing behavior, behavior-preserving refactors (verify must stay green).
- **Ask first:** DB schema changes, auth/security changes, public API contract changes, new dependencies.

## Hard gate
- `python ./scripts/validate_ids.py` — docs integrity
- `npm test`, `npm run lint`, `npx tsc --noEmit` — code integrity
A rule that keeps breaking here belongs in a test or hook, not in more text in this file.

## Living-docs law
If code changes behavior, data shape, API contract, or stack: identify affected `docs/` files — run `python ./scripts/validate_ids.py --impact <ID>` — report and get user approval BEFORE editing, then re-run `python ./scripts/validate_ids.py`.

## Task progress
- `[x]` in `docs/IMPLEMENTATION_PLAN.md` only after the task's `verify:` passes — never on a red build.
- `[~]` (reframed) and `[-]` (skipped) need a written reason and a user report.

## When stuck (debug & search)
1. Reproduce the error; read the full error + stack trace.
2. Check `docs/` (TDD, API_SPEC) for the intended behavior.
3. Fix from first principles; run the failing verify.
4. Still stuck → search: official docs → GitHub issues → Stack Overflow → Reddit.
5. Still stuck → stop and report: exact error, what you tried, what you found.
Never guess a fix and commit it without a passing verify.
