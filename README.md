# prd-to-spec-skill

> **Turn a PRD or raw idea into docs, AGENTS.md, and an implementation plan.**
> Approved, cross-referenced, ID-validated — then handed to your coding agent.

[Agent Skills](https://agentskills.io) standard (`SKILL.md`) — works with Claude Code, Codex, Cursor, GitHub Copilot, and any skills-compatible agent.

## Why this exists

Spec-kit, BMAD, and friends own the full product lifecycle — constitutions, per-feature loops, subagent reviews. Right for a multi-month build. Wrong when you need a project foundation now: docs, working agreement, plan.

`prd-to-spec-skill` owns that preparation step:

| You want | This skill |
|---|---|
| Docs from a PRD or idea, approved before code | ✅ |
| A working agreement + plan your agent can execute | ✅ |
| Living docs that stay in sync with code | ✅ |
| The full multi-quarter delivery method | ❌ use [spec-kit](https://github.com/github/spec-kit) |

## Three pillars

1. **Understand** — flexible entry (raw idea, PRD, feature request, existing codebase). Treat the PRD as untrusted input: classify every claim, restate your understanding, grill gaps in risk order with recommended answers, and emit a Ready / Ready-with-assumptions / Not-ready verdict before anything is generated. Two-round pushback on risky choices. Proactive research when a fact changes a decision.
2. **Establish** — at Gate 0 the agent reads your project and proposes the file list, per-file depth, hard gate, and agent rule files in one block. On approval it generates docs cross-referenced with `REQ / US / API / TBL` IDs, validated by a script — not by vibes. Tech stack stays agnostic with opinionated defaults; your confirmed stack always wins.
3. **Maintain** — handoff with per-task coding prompts and checkbox tracking, then living-docs modes: impact analysis through the ID graph (`--impact REQ-001` → affected stories, endpoints, tables, tasks), change requests, and a P0–P3 drift audit. Docs never silently rot.

**Human-approved decisions. AI-generated documentation. Continuously maintained context.**

## What makes it different

- **Approval-first**: nothing is written as settled before you confirm it.
- **Ask vs assume, drawn hard**: architecture, schema, auth, security, scope → always asked; minor reversible details → default + `[ASSUMPTION: ...]`.
- **Mechanical cross-doc validation**: `validate_ids.py` fails on orphan/duplicate/broken `REQ→US→API→TBL` links, uncovered requirements, and endpoints without table mapping. No other foundation skill ships a validator.
- **Real hard gates**: the same validator runs in CI / a git hook — mandatory rules are enforced by machines, not by louder markdown (R12).
- **`[ASSUMPTION]` tags**: anything the agent inferred but you never confirmed is visibly tagged until you confirm it. No silent fabrication.
- **Graph-driven impact**: docs are a connected graph; changes propagate through it deterministically.

## What it generates

| File | Scope |
|------|-------|
| `docs/PRD.md` | requirements `REQ-xxx` (coverage or out-of-scope marker enforced) |
| `docs/USER_STORIES.md` | stories `US-xxx` → `REQ` |
| `docs/USER_FLOWS.md` | flows `FLOW-xxx` (light reference) |
| `docs/UI_UX_SPEC.md` | screens, states |
| `docs/TECH_STACK.md` | choices + rationale |
| `docs/TDD.md` | technical design (architecture, data flow) |
| `docs/DATABASE.md` | conditional — `TBL-xxx` |
| `docs/API_SPEC.md` | conditional — `API-xxx` (with `TBL: none` allowed) |
| `docs/IMPLEMENTATION_PLAN.md` | tasks: `REQ` refs + Acceptance + `verify:` auto/runtime/manual |
| `AGENTS.md` (root) | working agreement: repo map, commands, conventions, boundaries, debug flow |
| `CLAUDE.md` / `.cursor/rules/*.mdc` | per-agent rule files (Claude Code / Cursor) |
| `scripts/validate_ids.py` | copied validator — one path used everywhere |
| `.github/workflows/validate.yml` or `.githooks/pre-commit` | hard gate (if enabled at Gate 0) |
| `docs/TESTING.md` | conditional — complex logic only |
| `docs/DECISIONS_LOG.md` | conditional — significant decisions only |

The exact set is proposed at Gate 0 based on your project — conditional files are skipped when they don't apply, never created empty.

## Install

**Claude Code**

```bash
npx skills add heyncth/prd-to-spec-skill -a claude-code
# or manually
cp -r prd-to-spec-skill .claude/skills/   # project
cp -r prd-to-spec-skill ~/.claude/skills/ # global
```

**Codex**

```bash
cp -r prd-to-spec-skill .agents/skills/   # project
cp -r prd-to-spec-skill ~/.agents/skills/ # global
```

**Cursor / Copilot** — copy into `.agents/skills/` (Cursor also reads `.claude/skills/`; Copilot reads `.github/skills/`).

**Any agent via skills CLI**

```bash
npx skills add heyncth/prd-to-spec-skill -a claude-code -a codex -a cursor
```

## Use

```
/prd-to-spec-skill
```

Paste your PRD, raw idea, feature request, or point at an existing codebase. The agent reads everything, then at Gate 0 proposes: the files to generate, per-file depth, hard gate, and agent rule files — you approve or edit once. Next: restate + summary (Confirmed / Inferred / Unknown / Conflict), numbered questions with recommended answers, verdict, Gate 1 approval. Then docs are generated in gated groups, validated, and handed off — one plan task at a time as a ready-to-paste coding prompt with a `verify:` command.

Validation in your project:

```bash
python ./scripts/validate_ids.py            # full check
python ./scripts/validate_ids.py --impact REQ-001
```

## Example output

[`examples/sample-output/`](examples/sample-output/) — a complete run for a small link shortener (Shrinkr): PRD → stories → flows → tech stack → TDD → DB → API → plan → `AGENTS.md` + `CLAUDE.md` + `scripts/validate_ids.py`. Validates clean and the `--impact` graph resolves `REQ-001 → US-001 → API-001 → TBL-001`.

```bash
cd examples/sample-output
python ./scripts/validate_ids.py
python ./scripts/validate_ids.py --impact REQ-001
```

## Positioning (for the curious)

Direct small skills (`code-idea`, `docs-ai-prd`, `ai-project-starter`) aim at general documentation; heavyweight kits (Spec Kit ~140k★, BMAD ~55k★, OpenSpec ~71k★) own the full-product lifecycle. This skill owns **gated project preparation**: a file set and depth proposed per project, one question round, approval gates, a validator, hard gates, and lightweight living-docs maintenance.

## License

Apache-2.0
