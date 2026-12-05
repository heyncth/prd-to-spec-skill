<!--
DECISIONS_LOG.md — Conditional: create ONLY when a significant decision or
rejected pushback occurred. Do not create for projects with nothing to log.
Purpose: traceability of choices across sessions — survives context loss.
Rules: append-only. A superseded decision gets "superseded by D-xxx" on its own
record — never rewrite or delete history.
ID scheme: D-xxx, append-only.
Delete this comment block after filling.
-->

# Decisions Log

## D-001 — <decision title>
- **Date:** YYYY-MM-DD
- **Decision:** <!-- what was chosen -->
- **Status:** active | superseded by D-xxx
- **Alternatives:** <!-- options considered -->
- **Reason:** <!-- why chosen -->
- **Trade-offs:** <!-- what we gave up; risks accepted -->
- **Constraints:** <!-- what forced this (time, budget, platform) -->
- **Evidence:** <!-- pointer only: commit SHA, PR #, file:line, or artifact path — never prose -->
- **Approved by:** user (round 1 / round 2 of pushback)
