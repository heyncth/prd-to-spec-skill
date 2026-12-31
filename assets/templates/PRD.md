<!--
PRD.md — Product Requirements Document
Purpose: single source of truth for WHAT the product must do.
ID scheme: REQ-xxx (required). Number sequentially: REQ-001, REQ-002...
Coverage: every REQ must appear in IMPLEMENTATION_PLAN.md or TDD.md, or be
          marked [out-of-scope: <reason>] / [deferred: <reason>] on its row.
          Missing both fails ./scripts/validate_ids.py (ERROR).
Assumptions: any content the user did not confirm gets [ASSUMPTION: ...] inline.
Depth rule: write deep detail for auth, data, core flows; keep CRUD/simple features brief.
Required sections below. Delete this comment block after filling.
-->

# PRD — <Project Name>

## Problem
<!-- 2–5 sentences. What pain exists, for whom, why now. -->

## Goals
<!-- Measurable outcomes. 3–5 bullets max. -->

## Non-Goals
<!-- Explicitly excluded from this version. A PRD without non-goals is not plannable. Prevents scope creep. -->

## Users & Context
<!-- Who uses it, in what situation, technical literacy. -->

## Requirements
<!-- One row per requirement. Keep each row atomic and testable.
     A REQ deferred to a later version: append [out-of-scope: <reason>]
     or [deferred: <reason>] on its row so validation passes. -->

| ID | Requirement | Priority (P0/P1/P2) | Risk (high/med/low) |
|----|--------------|----------------------|----------------------|
| REQ-001 | <!-- e.g. Users can sign up with email and password --> | P0 | high |

<!-- Unconfirmed rows carry [ASSUMPTION: ...] in the requirement cell. -->

## Core Flows
<!-- Only the 3–5 flows that make or break the product. Each 3–6 sentences.
     Point to USER_FLOWS.md for full detail. Highlight auth/data/risk points. -->

## Constraints
<!-- Budget, timeline, platform, compliance, team size, tech limits. -->

## Out of Scope
<!-- Deferred features, excluded platforms, excluded user segments. -->
