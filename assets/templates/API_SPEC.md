<!--
API_SPEC.md — Conditional: DELETE THIS FILE if the project exposes no API.
Purpose: endpoints consumed by clients (frontend, mobile, third parties).
ID scheme: API-xxx (required when this file exists).
Rules: each endpoint maps to >= 1 REQ-xxx or US-xxx, and (when a DB exists)
       references TBL-xxx or states "TBL: none - reason". Error shapes defined
       once, referenced everywhere. Validated by ./scripts/validate_ids.py.
Delete this comment block after filling.
-->

# API Spec

## Conventions
<!-- Base URL, versioning, auth mechanism, content type, pagination — one short section. -->

## Error format
<!-- Define the single error envelope once: status, code, message. -->

## Endpoints

### API-001 — <Name>
**Maps to:** REQ-xxx / US-xxx
**TBL:** TBL-xxx (or: `none — <reason: health check / webhook / third-party proxy>`)
`METHOD /path`

**Auth:** <!-- none / token / role -->
**Request:**
<!-- params/body fields: name, type, required, validation -->
**Success (2xx):** <!-- response shape -->
**Errors:** <!-- status → condition -->
**Example:**
<!-- one worked request → response pair, real field values -->

## Endpoint index

| ID | Method + Path | Maps to |
|----|---------------|---------|
| API-001 | <!-- GET /users --> | REQ-001 |
