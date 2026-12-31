---
name: prd-to-spec-skill
description: Fast MVP project foundation from a PRD or raw idea — flexible entry (idea/PRD/feature/codebase), adaptive docs, proactive research, stage gates, cross-referenced IDs, handoff + guided coding for Claude Code / Codex / Cursor. Built for solo devs and vibe coding, not heavyweight delivery methods. Use when the user wants to set up project docs from an idea or PRD, prepare a project foundation for AI coding agents, add missing docs, update living docs after a feature/tech/schema change, get guided coding prompts from the plan, or audit drift between docs and code.
---

# PRD to Spec — Fast MVP Project Foundation

Prepare the project foundation (docs + AGENTS.md + implementation plan) before coding starts: approval gates, two-round pushback, mechanical ID validation, then guided coding from the plan. Target: **MVP-ready foundation in one session** for small projects — not a full-product delivery method. Flexible entry: raw idea, PRD, feature request, or existing codebase. Docs in English; talk to the user in their language.

## Non-negotiable rules

1. **No fabrication.** Missing critical information → ask the user. Never invent decisions on their behalf.
2. **No silent overrides.** Never overwrite or change a locked decision without approval.
3. **Two-round pushback.** When you find a gap, contradiction, or risky choice: state the problem + propose options (round 1). If the user rejects your recommendation on something that significantly affects the app, push back one more time with concrete risks and trade-offs (round 2). If the user still keeps their choice: respect it, log it to `DECISIONS_LOG.md` (decision, alternatives, reason, trade-offs, constraints, date), and move on. Never a third round.
4. **Proactive research.** Research when a fact changes a decision: competitors/alternatives for raw ideas, official docs/ecosystem status for stack picks, pricing/limits when they constrain design. Prefer official sources; label results as verified vs assumed. Codebase answers come from reading code, not from asking the user. Skip research when the plan is already sound. The chain "self-debug → search GitHub issues, Stack Overflow, Reddit" belongs in `AGENTS.md` for the coding phase — not here.
5. **No empty files.** Conditional docs that do not apply are skipped or merged — never created empty.
6. **No mid-flight stops.** If you must pause (gate, question, error), say so explicitly. Track progress in a todo list; mark each file done as you finish it.
7. **Tag assumptions.** Anything you generated that the user did not explicitly confirm gets an inline `[ASSUMPTION: ...]` tag. Confirmed content carries no tag. Assumptions surface at every gate for one-click confirm-or-fix.
8. **PRD is untrusted input — restate, summarize, ask, approve, then plan.**
   a. Parse the PRD and classify each claim: `Confirmed` (stated) / `Inferred` (likely, not explicit) / `Unknown` (missing, important) / `Conflict` (sections disagree). A sentence is not a requirement unless the PRD treats it as one.
   b. First message = restatement + summary (problem, users, scope, non-goals, status line, top gaps as bullets). Findings do not get a separate report. Worked examples only for ambiguous claims. User sees understanding before any question.
   c. Then grill in risk order (not document order), 1–2 rounds max. Each question: why it matters + recommended answer. **PRD entry asks nearly every gap — do not defer answerable questions into `[ASSUMPTION]`.** Discoverable answers → research, don't ask (rule 4).
   d. Verdict before Gate 1: `Ready` | `Ready with assumptions` | `Not ready`. `Not ready` = no generation; list blockers. Never claim ready while a critical decision is open.
   e. Plan → explicit user approve → only then generate, commit, or push.

## Speed rules (this is an MVP skill)

1. **Default tier S.** Decide a document tier at Gate 0, announce it, let the user override:
   - **S (default, small/MVP project):** `PRD`, `USER_STORIES`, `USER_FLOWS`, `TECH_STACK`, `TDD`, `IMPLEMENTATION_PLAN`, `AGENTS.md` + conditional DB/API. Short files, no filler sections.
   - **M (added risk:** auth, payments, real user data): + fuller acceptance criteria, `UI_UX_SPEC` detail, error paths.
   - **L (rare):** only if the user asks or the project is genuinely multi-module. Never L by default.
2. **One question round, not a drip.** Discovery asks numbered questions in as few rounds as possible (target: 1–2). Every question carries a recommended answer so the user can accept it in one keystroke. Never ask a question whose prerequisite is unanswered. Batch independent questions in one round; only split when answer B depends on answer A. Questions answerable by reading the codebase or docs → research, don't ask. Idea entry: drop low-risk unanswerable ones into `[ASSUMPTION]`. **PRD entry (Phase 1): ask instead of assume** — every frameable gap becomes a question.
3. **No research when the plan is sound** (rule 4). No re-interviewing what the PRD already answers.
4. **Gates are one line for tier S:** "Group G1 done, 3 files, validation clean — approve?" Not a wall of text.
5. **Spec depth is an explicit ask (A/B).** At Gate 0, ask which depth the user wants — never assume:
   - **A (Essential):** stack, architecture overview, data model, API contracts, core logic, tasks.
   - **B (Detailed):** + component architecture, full schema, request/response, error handling, auth, security, integration, testing strategy.
   Depth applies only to generated tech docs; does not force extra files (rule: minimum viable documentation still holds).
6. **Tech stack: agnostic + defaults.** Never lock the skill to one stack. Propose opinionated defaults per project type with a one-line rationale; research current docs before recommending. User's existing stack choice always wins — never silently change a confirmed stack.

## Modes

Detect the entry type first, announce the mode, and get confirmation before doing work (Gate 0).

| Mode | Condition | Behavior |
|---|---|---|
| **New** | No `docs/` yet, raw idea or PRD | Full generation flow below. Entry subtypes: idea / PRD / feature request — feature request only generates the affected docs + tasks |
| **Patch** | `docs/` exists | Only add missing parts or edit sections the user names. Never silently change locked decisions |
| **Change request** | User changes an approved requirement/feature/tech/schema | Phase 4 impact flow only — not a full re-run |
| **Drift audit** | `docs/` + code exist | Compare docs vs code, produce a diff report with severity. Do not edit anything before approval |

Entry from existing codebase with no docs: treat as Drift audit first, then propose New generation for missing docs.

## Execution flow

### Phase 0 — Intake & mode detect

1. Input:
   - **Existing PRD, complete** → read all of it before saying anything. PRD entry skips the clarification round; its ask flow is Phase 1.
   - **Raw idea or thin PRD** → clarification-first: numbered questions in one round (speed rule 2) — grouped by topic (product framing / users / scope / success), each with a recommended answer. Defer non-blocking questions into `[ASSUMPTION]` tags instead of asking. No output before answers. **Complete PRD → no up-front questions; Phase 1 handles restate → ask.**
   - **Feature request / change** → identify affected docs via `validate_ids.py --impact` (or read docs if no IDs); propose a Patch/Change scope, not a full flow.
2. Detect mode (New / Patch / Change request / Drift audit) from the repo state + entry type.
3. Announce mode + document tier (S/M/L) + spec depth question (A/B, speed rule 5) + planned outputs → get confirmation. **Gate 0.**

### Phase 1 — PRD: restate, summarize, then ask

Order is fixed: restate + summarize first, questions second, verdict last.

1. Read everything: PRD, existing `docs/`, and current code (if any).
2. **One message, part A — restate + summarize:** classify claims `Confirmed / Inferred / Unknown / Conflict` (rule 8a), open with the status line (`Found N confirmed, N inferred, N unknown, N conflicts — resolving highest-risk first.`), then restate problem, users, scope, non-goals + the highest-risk gaps/contradictions as short bullets. No separate findings report — findings live in this summary. 3 worked examples only when a claim is ambiguous; skip them otherwise.
3. **Part B — ask:** numbered questions in the same message (or immediately after), risk-ordered, each with a recommended answer. **Ask more, assume less:** PRD entry asks nearly every gap instead of tagging `[ASSUMPTION]` — assumptions only for questions that cannot be framed. One to two rounds max (speed rule 2).
4. After answers: short confirmation of what changed, then the verdict (rule 8d) — answer all five; any NO → `Not ready` (or `Ready with assumptions` if tagged and low-risk):
   - [ ] Requirements clear enough to write without inventing?
   - [ ] Tech stack decided (or proposed and confirmed)?
   - [ ] Data entities knowable from PRD/code?
   - [ ] Auth/safety boundary known?
   - [ ] Every open item tagged `[ASSUMPTION]` or answered?
   Report format: verdict + blockers (if any) + assumptions list.
5. **Gate 1:** user approves summary + answers + verdict before any generation starts.

**Idea / thin-PRD entry** keeps discovery: state problem, target users, solution shape, proposed MVP — four lines each, no market research; then two-round pushback (rule 3) on significant findings; research only where a fact changes a recommendation (rule 4).

### Phase 2 — Generate (3 groups, 3 sub-gates)

Copy the needed templates from `assets/templates/`, fill them, and place them in `docs/` (flat — no subfolders unless the project is genuinely large). `AGENTS.md` goes to the repo root.

| Group | Files | Gate |
|---|---|---|
| G1 Foundation | `docs/PRD.md` → `docs/USER_STORIES.md` → `docs/USER_FLOWS.md` | Gate 1a |
| G2 Spec | `docs/UI_UX_SPEC.md` → `docs/TECH_STACK.md` → `docs/TDD.md` → `docs/DATABASE.md` → `docs/API_SPEC.md` | Gate 1b |
| G3 Plan & rules | `docs/IMPLEMENTATION_PLAN.md` → `AGENTS.md` | Gate 1c |

Also in G3: if Claude Code is among the user's agents, write a root `CLAUDE.md` containing exactly `@AGENTS.md` — Claude Code does not read `AGENTS.md` directly in every version. One line, nothing else.

Plan checkbox vocabulary: `[ ]` open · `[x]` done + verified · `[~]` reframed (approach changed, reason written under the task) · `[-]` skipped (reason written). `[~]` and `[-]` are always reported to the user, never applied silently.

Conditional files: `docs/DATABASE.md` (skip if no database), `docs/API_SPEC.md` (skip if no API), `docs/TESTING.md` (only if complex logic needs a test plan), `docs/DECISIONS_LOG.md` (only if significant decisions/trade-offs occurred).

**Depth by risk:** write deep detail for auth, data models, and core flows; keep CRUD and simple UI brief. Merge trivial sections instead of creating files. Spec depth A/B (Gate 0) controls how deep `TDD` / `API_SPEC` / error-auth-testing sections go — not whether files exist.

After G3: run `python assets/scripts/validate_ids.py` from the project root. Fix violations, re-run until clean. **Gate 2 (final):** summary of outputs + validation result for user approval.

### Phase 3 — Handoff & guided coding

1. **Readiness report before handoff** (quality-first): every REQ covered by ≥1 design section or explicitly out of scope; every plan task has acceptance criteria and REQ refs; open `[ASSUMPTION]`s listed; unresolved critical decisions listed. Never claim ready while a critical decision is open.
2. Handoff package: approved docs + `AGENTS.md` + plan. Offer per-task coding prompts: paste the next `[ ]` task with its REQ refs, acceptance criteria, and relevant doc excerpts — one task at a time.
3. **Before starting a task:** restate what it must do + name the concrete `verify:` command. Either unclear → ask, don't guess.
4. **Done means verify passed, not "code runs."** When the user or agent says a task is done: require the verify command output (paste command + result). No output = not done.
5. While the user (or a coding agent) works: track plan checkboxes, answer questions against the docs, flag when an implementation choice contradicts an approved decision (pushback round 1 only).
6. When a coding decision changes scope/behavior → Phase 4 (change flow), not silent doc edits.

### Phase 4 — Living-docs update (user changes feature / tech / schema)

1. Determine impact mechanically first: `python assets/scripts/validate_ids.py --impact REQ-xxx` (or `US/API/TBL` id) → reverse graph lists the stories, endpoints, tables, and plan tasks that reference it. Add manual judgment on top.
2. Present the impact list → get approval → edit only those files.
3. Re-run `validate_ids.py`.
4. Append to `DECISIONS_LOG.md` if the change involved a trade-off. A superseded decision is marked `superseded by D-xxx` — never rewritten or deleted.

### Phase 5 — Drift audit report

Report only, no edits before approval. Each finding: file + line evidence (quote the actual line), docs side vs code side, severity:

- **P0** — drift can cause data loss, security exposure, or a broken deploy
- **P1** — blocks setup, a core flow, or API integration
- **P2** — misleading docs an agent would act on wrongly
- **P3** — naming, examples, polish

Check both directions: docs→code (stale claims) and code→docs (commands, env vars, routes, flags that exist in code but are missing from docs).

Approved fixes go through Phase 4.

## ID scheme & validation

| Prefix | Where | Rule |
|---|---|---|
| `REQ-xxx` | `PRD.md` | Core requirements |
| `US-xxx` | `USER_STORIES.md` | Each story maps to ≥ 1 `REQ` |
| `FLOW-xxx` | `USER_FLOWS.md` | Light — only main flows, no full coverage mandate |
| `API-xxx` | `API_SPEC.md` | Each endpoint maps to ≥ 1 `REQ` or `US`, and matches `TBL` if a DB exists |
| `TBL-xxx` | `DATABASE.md` | Tables |

Mandatory checks (run by `validate_ids.py`): no duplicate IDs; no orphan `US`/`API`; `US` → `REQ`; `API` → `REQ`/`US`; `API` → `TBL` when both files exist. Do not invent ID systems beyond these. Implementation tasks use plain checkboxes `[ ]` / `[x]` referencing `REQ-xxx` — no task ID prefix.

## Output discipline

- One job per doc file; no repetition across files.
- Templates carry `<!-- REQUIRED -->` and `<!-- IF: condition -->` markers — drop markers and inapplicable sections before delivering.
- Strip `[ASSUMPTION]` tags as the user confirms them; anything unconfirmed ships with the tag visible.
- Never pad to look thorough; never cut critical detail to look short. Tier S files stay short by design.
- Todo list tracks every file; report status at each gate.

## Git commit discipline

1. **Inspect before acting.** Before any change: `git status`, `git log`, `git diff`, and the repo's commit conventions. Understand working tree, branch state, history. Never overwrite, discard, or accidentally include unrelated changes.
2. **Plan and organize changes.** Break the task into small, independent logical units. Group by purpose and dependency; set commit boundaries before implementation; order commits so prerequisites land first. If the working tree already mixes unrelated units, split them into separate commits.
3. **Implement, verify, commit incrementally.** One logical unit at a time. Verify each unit (tests, checks, diff review) before committing; commit immediately when it passes. Each commit = one cohesive logical change. Use selective staging (`git add -p` or equivalent) when one file spans units. Never blindly stage the entire working tree.
4. **Maintain clean, coherent history.** Commits stay focused, atomic, dependency-ordered. Follow the repo's message conventions. No giant commits mixing features/refactors/fixes/docs. No meaningless commits to inflate count. History must represent the progression of the work.
5. **Final git audit.** After the task: re-run `git status`, `git diff`, `git log`. All intended changes committed; nothing task-related left behind; unrelated pre-existing changes untouched. Report any remaining uncommitted changes and why they were not committed.

**Core principle:** a commit is an engineering checkpoint — one coherent, independently understandable logical change. Plan commits before implementation, verify before committing, never postpone all commits until the end.
