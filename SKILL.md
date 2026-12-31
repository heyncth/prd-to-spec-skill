---
name: prd-to-spec-skill
description: Turn a PRD or raw idea into an approved project foundation — docs, AGENTS.md, and a verifiable implementation plan for AI coding agents (Claude Code, Codex, Cursor). Use when the user wants to set up project docs from an idea or PRD, prepare docs for AI coding agents, update living docs after a change, get guided coding prompts, or audit docs-vs-code drift.
---

# PRD to Spec — Project Foundation

Prepare the project foundation (docs + AGENTS.md + implementation plan) before coding starts: approval gates, two-round pushback, mechanical ID validation, hard gates, then guided coding from the plan. Flexible entry: raw idea, PRD, feature request, or existing codebase. Docs in English; talk to the user in their language.

## Core Rules

| # | Rule | Enforce |
|---|------|---------|
| R1 | **No fabrication.** Missing critical info → ask. Never invent decisions for the user. | gates |
| R2 | **Ask vs assume.** Answerable from code/docs/web → research, don't ask. Touches architecture, DB schema, auth, security, or MVP scope → must ask, never assume. Minor detail, easy to change, no schema/architecture impact → sensible default + `[ASSUMPTION: ...]`. | Phase 1 |
| R3 | **No silent overrides.** Locked decisions change only with approval; supersession is appended to `DECISIONS_LOG.md`, never rewritten. | gates |
| R4 | **Two-round pushback.** Problem + options (round 1). If the user rejects a risky recommendation, push back once more with concrete risks/trade-offs (round 2). Then log and move on. Never a third round. | Phase 1 |
| R5 | **PRD is untrusted input.** Classify claims `Confirmed / Inferred / Unknown / Conflict` → restate + summarize → ask in risk order → verdict `Ready | Ready with assumptions | Not ready` → explicit approve → only then generate, commit, or push. | Phase 1 |
| R6 | **Proactive research** when a fact changes a decision; label results verified vs assumed. Codebase answers come from reading code, not asking the user. The self-debug → search chain belongs in `AGENTS.md`. | behavior |
| R7 | **No empty files.** Conditional docs that do not apply are skipped or merged — never created empty. | Phase 2 |
| R8 | **Gates and progress.** Gates are one line for small output: "G1 done, 3 files, validation clean — approve?". No mid-flight stops; a pause is announced. Todo list tracks every file. | behavior |
| R9 | **Gate 0 proposes everything.** After reading input + repo, present one block: file list (each with a 1-line skip/include reason), per-file depth (deep for auth/data/core flows, brief for CRUD/simple UI), hard gate (CI / git hook / off — recommend on when the repo has tests), and agent rule files. User approves or edits once. No tier or depth menus. | Gate 0 |
| R10 | **One question round, not a drip.** Numbered questions with a recommended answer each, 1–2 rounds max. Never ask a prerequisite question first; batch independent questions; split only when answer B depends on answer A. | Phase 1 |
| R11 | **Tech stack: agnostic + defaults.** Propose opinionated defaults per project type with a one-line rationale, researched against current docs. The user's confirmed stack always wins — never silently changed. | Gate 0 |
| R12 | **Soft vs hard.** Markdown rules are non-deterministic; anything mandatory gets a machine gate (`scripts/validate_ids.py`, tests, CI, hook). A rule the agent keeps breaking → convert it to a script/test/hook instead of louder text. | scripts + hard gate |
| R13 | **Output discipline.** One job per file; drop template markers and inapplicable sections; strip `[ASSUMPTION]` tags as they are confirmed; no padding, no critical cuts. | templates |
| R14 | **Git commit discipline.** Full statement below — do not compress. | behavior |

## Modes

Auto-detect from repo state + entry, announce in Gate 0 — never ask the user to switch modes:

| Mode | Condition | Behavior |
|---|---|---|
| **New** | no `docs/` yet | full flow below (idea / PRD / feature entry) |
| **Patch** | `docs/` exists | add missing parts or sections the user names; never silently change locked decisions |
| **Change request** | approved req/feature/tech/schema changes | Phase 4 impact flow only — not a full re-run |
| **Drift audit** | `docs/` + code exist | Phase 5 report, no edits before approval |

Change request and drift audit skip mode negotiation: run impact analysis + read the repo → affected-file list → one approval → edit.

## Execution flow

### Phase 0 — Intake

1. Read all input (PRD / idea / codebase) and the repo state. Detect mode.
2. **Gate 0 proposal (R9)** as one block — file list, per-file depth, hard gate, agent files → user approves or edits. **Gate 0.**

### Phase 1 — Understand, then ask (every entry type)

Order fixed: restate + summarize first, questions second, verdict last.

1. Read everything: input, existing `docs/`, current code (if any).
2. **Part A — restate + summarize.** Open with `Found N confirmed, N inferred, N unknown, N conflicts — resolving highest-risk first.` Then restate problem, users, scope, non-goals, and the highest-risk gaps/contradictions as short bullets. Findings live here — no separate report. Worked examples only for ambiguous claims.
3. **Part B — ask.** Numbered questions in the same message, risk-ordered, each with a recommended answer. Apply R2: every frameable gap becomes a question; `[ASSUMPTION]` only when the question cannot be framed. R10 rounds max.
4. **Verdict (R5)** — answer all five; any NO → `Not ready` (or `Ready with assumptions` if tagged and low-risk):
   - [ ] Requirements clear enough to write without inventing?
   - [ ] Tech stack decided (or proposed and confirmed)?
   - [ ] Data entities knowable from input/code?
   - [ ] Auth/safety boundary known?
   - [ ] Every open item tagged `[ASSUMPTION]` or answered?
5. **Gate 1:** user approves summary + answers + verdict before any generation.

### Phase 2 — Generate

1. **Copy the validator:** `assets/scripts/validate_ids.py` → `<repo>/scripts/validate_ids.py` (create `scripts/`). Every reference in generated docs, hooks, and CI uses `./scripts/validate_ids.py` — never the `assets/` path.
2. Copy needed templates from `assets/templates/`, fill them, place in `docs/` (flat). `AGENTS.md` goes to repo root.
3. Groups → sub-gates: **G1** `PRD` → `USER_STORIES` → `USER_FLOWS` (Gate 1a) · **G2** `UI_UX_SPEC` → `TECH_STACK` → `TDD` → `DATABASE` → `API_SPEC` (Gate 1b) · **G3** `IMPLEMENTATION_PLAN` → `AGENTS.md` + hard gate + agent files (Gate 1c).
4. **Hard gate (R12, per Gate 0):** GitHub repo → `.github/workflows/validate.yml`; otherwise/option → tracked `.githooks/pre-commit` + one-time `git config core.hooksPath .githooks`. Both run `python ./scripts/validate_ids.py` plus the project's verify commands (test/lint/typecheck — only commands that exist). If off, record the decision in `AGENTS.md`.
5. **Agent rule files (per Gate 0):** every project gets `AGENTS.md`; Claude Code → root `CLAUDE.md` containing exactly `@AGENTS.md`; Cursor → `.cursor/rules/<name>.mdc` (`alwaysApply` or globs) pointing at `AGENTS.md` + docs. Only generate files for agents the user confirmed.
6. **Plan task standard:** small enough for one vibe-coding prompt; each task carries `REQ:` refs, checkable `Acceptance:` bullets, and `verify:` of one kind — `auto:` (test/build/typecheck, paste output) / `runtime:` (curl, script, API check) / `manual:` (concrete UI checklist — UI tasks never forced into CLI output). Group A stays a thin tracer bullet; split by behavior, not layer. Checkboxes: `[ ]` open · `[x]` done + verify passed · `[~]` reframed (reason written) · `[-]` skipped (reason written); `[~]`/`[-]` always reported to the user.
7. **Conditional files:** `DATABASE.md` (no DB), `API_SPEC.md` (no API), `TESTING.md` (no complex logic), `DECISIONS_LOG.md` (no significant trade-offs) — skip or merge, never empty. Depth by risk (R9).
8. After G3: run `python ./scripts/validate_ids.py` from the project root; fix until clean. **Gate 2 (final):** outputs + validation summary for approval. **Gate 2 approval = commit license:** commit the generated foundation in logical units per Git commit discipline, unless the user says no commits.

### Phase 3 — Handoff & guided coding

1. **Readiness report:** every REQ covered by ≥1 design section or marked out-of-scope/deferred; every task has `REQ`/`Acceptance`/`verify`; open `[ASSUMPTION]`s and unresolved decisions listed. Never claim ready while a critical decision is open.
2. Handoff package: approved docs + `AGENTS.md` + plan. Offer per-task prompts: the next `[ ]` task with its refs, acceptance, verify kind, and relevant doc excerpts — one at a time.
3. **Before a task:** restate what it must do + name the `verify:` command. Either unclear → ask, don't guess.
4. **Done means verify passed, not "code runs."** Require the verify output (command + result). No output = not done.
5. While the user/agent works: track checkboxes, answer against the docs, flag contradictions with approved decisions (pushback round 1 only).
6. A coding decision that changes scope/behavior → Phase 4, not silent doc edits.

### Phase 4 — Living docs (change request)

1. `python ./scripts/validate_ids.py --impact <id>` → affected US/API/TBL/plan tasks, plus manual judgment (files not in the graph).
2. Present the affected-file list → one approval → edit only those files.
3. Re-run `python ./scripts/validate_ids.py`.
4. Append to `DECISIONS_LOG.md` if the change involved a trade-off; superseded decisions get `superseded by D-xxx`, never rewritten.

### Phase 5 — Drift audit

Report only; no edits before approval. Each finding: file + line evidence (quote the line), docs side vs code side, severity:

- **P0** — data loss, security exposure, or broken deploy
- **P1** — blocks setup, a core flow, or API integration
- **P2** — misleading docs an agent would act on wrongly
- **P3** — naming, examples, polish

Both directions: docs→code (stale claims) and code→docs (commands, env vars, routes, flags in code but missing from docs). Approved fixes go through Phase 4.

## ID scheme & validation

| Prefix | Where | Rule |
|---|---|---|
| `REQ-xxx` | `PRD.md` | each REQ must appear in `IMPLEMENTATION_PLAN.md` or `TDD.md`, or be marked `[out-of-scope: ...]` / `[deferred: ...]` in `PRD.md` |
| `US-xxx` | `USER_STORIES.md` | each story maps to ≥ 1 `REQ` |
| `FLOW-xxx` | `USER_FLOWS.md` | light reference — no coverage mandate, broken refs are warnings |
| `API-xxx` | `API_SPEC.md` | maps to ≥ 1 `REQ`/`US`; with a DB: references `TBL-xxx` or states `TBL: none — <reason>` |
| `TBL-xxx` | `DATABASE.md` | tables |

All checks run by `./scripts/validate_ids.py`: duplicates, orphans (FLOW = warn), `US→REQ`, `API→REQ/US`, `API→TBL|none`, REQ coverage (error), US→plan (warn), dead links (warn). Do not invent ID systems beyond these. Plan tasks are plain checkboxes referencing `REQ-xxx` — no task ID prefix.

## Git commit discipline

1. **Inspect before acting.** Before any change: `git status`, `git log`, `git diff`, and the repo's commit conventions. Understand working tree, branch state, history. Never overwrite, discard, or accidentally include unrelated changes.
2. **Plan and organize changes.** Break the task into small, independent logical units. Group by purpose and dependency; set commit boundaries before implementation; order commits so prerequisites land first. If the working tree already mixes unrelated units, split them into separate commits.
3. **Implement, verify, commit incrementally.** One logical unit at a time. Verify each unit (tests, checks, diff review) before committing; commit immediately when it passes. Each commit = one cohesive logical change. Use selective staging (`git add -p` or equivalent) when one file spans units. Never blindly stage the entire working tree.
4. **Maintain clean, coherent history.** Commits stay focused, atomic, dependency-ordered. Follow the repo's message conventions. No giant commits mixing features/refactors/fixes/docs. No meaningless commits to inflate count. History must represent the progression of the work.
5. **Final git audit.** After the task: re-run `git status`, `git diff`, `git log`. All intended changes committed; nothing task-related left behind; unrelated pre-existing changes untouched. Report any remaining uncommitted changes and why they were not committed.

**Core principle:** a commit is an engineering checkpoint — one coherent, independently understandable logical change. Plan commits before implementation, verify before committing, never postpone all commits until the end.
