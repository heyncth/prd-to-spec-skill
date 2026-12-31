<!--
AGENTS.md — Repository root. Working agreement for AI coding agents.
Keep this always-on file short: conventions here, details in docs/ (read on demand).
Mandatory rules live in scripts/validate_ids.py + the hard gate, not in louder text here.
Delete this comment block after filling.
-->

# AGENTS.md — Working Agreement for Coding Agents

## Repo map
| Path | Role |
|---|---|
| `src/` | application code |
| `docs/` | living specs — read before changing behavior |
| `scripts/validate_ids.py` | cross-document ID validator |
<!-- list the real top-level dirs of THIS repo, one row each -->

## Commands
<!-- exact commands only — delete any line that does not work as written -->
- dev: `npm run dev`
- build: `npm run build`
- test: `npm test`
- lint: `npm run lint`
- typecheck: `npx tsc --noEmit`
- validate docs: `python ./scripts/validate_ids.py`

Stack: Node <version>, TypeScript <version>, <framework> <version>

## Read order
On session start: `docs/PRD.md` → `docs/TDD.md` → `docs/IMPLEMENTATION_PLAN.md`; other `docs/` files only when the task touches them. Never implement from memory of a doc — re-read the relevant section.

Before a task: restate what it must do + name its `verify:` command. Either unclear → ask, don't guess.

## Conventions
<!-- each rule points at a real example file, never pasted code -->
- Follow the pattern in `<real path>` for <thing>.
- <style/naming/structure rule>.
- Anti-patterns: <never do X in Y — one line why>.

## Boundaries
- **Do without asking:** fixes inside an approved task, tests for existing behavior, behavior-preserving refactors (verify must stay green).
- **Ask first:** DB schema changes, auth/security, public API contract changes, payments, new dependencies.

## Hard gate
<!-- what the CI workflow / .githooks/pre-commit enforces -->
- `python ./scripts/validate_ids.py` — docs integrity
- `<project verify commands>` — test / lint / typecheck
A rule that keeps breaking here belongs in a test or hook, not in more text in this file.

## Living-docs law
If code changes behavior, data shape, API contract, or stack: identify affected `docs/` files → report and get user approval BEFORE editing → re-run `python ./scripts/validate_ids.py`.

## Task progress
- `[x]` in `docs/IMPLEMENTATION_PLAN.md` only after the task's `verify:` passes — never on a red build.
- `[~]` (reframed) and `[-]` (skipped) need a written reason and a user report.

## When stuck (debug & search)
1. Reproduce the error; read the full error + stack trace.
2. Check `docs/` for the intended behavior.
3. Fix from first principles; run the failing verify.
4. Still stuck → search: official docs → GitHub issues → Stack Overflow → Reddit.
5. Still stuck → stop and report: exact error, what you tried, what you found.
Never guess a fix and commit it without a passing verify.
