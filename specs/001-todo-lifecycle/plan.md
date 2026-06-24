# Implementation Plan: Todo Lifecycle Performance Testing POC

**Branch**: `main` | **Date**: 2026-06-25 | **Spec**: `specs/001-todo-lifecycle/spec.md`

**Input**: Feature specification from `specs/001-todo-lifecycle/spec.md`

## Summary

Create a constitution-compliant JMeter implementation plan for the Todo Lifecycle API flow against JSONPlaceholder without generating a JMX file yet. The plan defines repository folder layout, test-plan structure, one-user functional validation settings, request/response contracts, correlation and fallback behavior, assertions, and validation evidence expectations.

## Technical Context

**Language/Version**: Apache JMeter test plan XML (`.jmx`) authored for Apache JMeter 5.x

**Primary Dependencies**: Apache JMeter core elements (HTTP Request, HTTP Header Manager, JSON Extractor, Response Assertion, JSON JMES/JSON Assertion where available)

**Storage**: N/A (external public API only; no repository persistence required for runtime)

**Testing**: JMeter one-user functional validation run plus documented validation evidence

**Target Platform**: Local non-production workstation running Apache JMeter

**Project Type**: Performance-test planning and artifact workflow

**Performance Goals**: Safe functional baseline only (not load/performance benchmarking in this phase)

**Constraints**:
- Do not create a JMX file in this phase
- Use only `https://jsonplaceholder.typicode.com`
- No credentials, tokens, cookies, secrets, or customer data
- JSONPlaceholder POST/PUT are simulated and may not persist data

**Scale/Scope**:
- Functional validation profile only: 1 thread, 1 second ramp-up, 1 loop, 0 ms think time, no duration control
- Scenario scope: POST `/todos` -> GET `/todos/${todo_id}` -> PUT `/todos/${todo_id}` with assertions

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

### Pre-Phase 0 Gate Review

- Evidence Before Generation: PASS (feature spec and API documentation-based behavior are present; missing runtime trace is explicitly tracked as assumption/risk)
- Clarify Before Assuming: PASS (request body, response codes, JSON paths, fallback correlation behavior, and one-user workload clarified in chat and captured in spec)
- No Secrets or Sensitive Data: PASS (public endpoint, public test payload, no auth material)
- Dynamic Data and Correlation: PASS (todo_id extraction via `$.id`, reuse in GET/PUT, explicit fallback behavior defined)
- Generated JMX Is Draft Until Validated: PASS (this phase creates plan artifacts only; no JMX generation)
- Existing JMX Protection: PASS (no existing JMX update requested)

### Post-Phase 1 Gate Review

- PASS: Design artifacts document assumptions vs validated facts, manual validation flow, and evidence capture locations.
- PASS: Folder separation between generated drafts and validated scripts is explicit.

## Project Structure

### Documentation (this feature)

```text
specs/001-todo-lifecycle/
├── plan.md
├── research.md
├── data-model.md
├── quickstart.md
├── contracts/
│   └── todo-lifecycle-http-contract.md
└── tasks.md                     # Created later by /speckit.tasks
```

### Source Code (repository root)

```text
jmeter/
├── generated/
│   └── todo-lifecycle/
│       └── drafts/             # Generated JMX drafts (AI-produced, unvalidated)
├── validated/
│   └── todo-lifecycle/         # Human-validated JMX files only
├── test-data/
│   └── todo-lifecycle/         # CSV/JSON test data (non-sensitive)
└── validation-evidence/
    └── todo-lifecycle/
        ├── run-logs/
        ├── response-snapshots/
        └── validation-record.md
```

**Structure Decision**: Use a dedicated `jmeter/` root with strict separation between generated drafts, validated artifacts, test data, and validation evidence to satisfy constitution governance and traceability.

## JMeter Implementation Plan

### Test Plan Structure (planned)

1. Test Plan
2. User Defined Variables / JMeter properties
3. HTTP Request Defaults
4. HTTP Header Manager
5. Thread Group (`TG - Todo Lifecycle Functional Validation`)
6. Transaction Controller (`TC - Todo Lifecycle`)
7. HTTP Sampler (`HTTP - POST /todos`)
8. JSON Extractor (`JSON Extractor - todo_id`, path `$.id`)
9. HTTP Sampler (`HTTP - GET /todos/${todo_id}`)
10. HTTP Sampler (`HTTP - PUT /todos/${todo_id}`)
11. Assertions for status codes and required fields

### Configuration for Functional Validation (exact)

- Threads: `1`
- Ramp-up: `1` second
- Loop count: `1`
- Think time: `0` ms
- Duration control: not used

### Request Details (exact)

- Base URL: `https://jsonplaceholder.typicode.com`
- Content-Type header: `application/json`
- Accept header: `application/json`

POST body:

```json
{
  "userId": 1,
  "title": "SDD JMeter POC Todo",
  "completed": false
}
```

PUT body (planned update behavior):

```json
{
  "userId": 1,
  "title": "SDD JMeter POC Todo Updated",
  "completed": true
}
```

### Correlation Design

- Extract variable: `todo_id`
- Source request: POST `/todos`
- Extraction path: `$.id`
- Reuse points: GET `/todos/${todo_id}`, PUT `/todos/${todo_id}`
- Fallback behavior for simulated persistence:
  - Attempt GET with `${todo_id}` first.
  - If GET indicates non-reusable POST ID due to simulation behavior, switch to known existing ID (for example `1`) and continue retrieval/update validation as documented fallback.
  - Mark fallback execution in validation evidence.

### Assertions and Failure Handling

Expected status code assertions:
- POST: `201`
- GET: `200`
- PUT: `200`

Required response field assertions (JSON paths):
- `$.id`
- `$.userId`
- `$.title`
- `$.completed`

Missing `todo_id` behavior:
- If JSON extraction for `$.id` fails or empty, fail the transaction immediately.
- Do not run dependent GET/PUT with an unresolved ID.
- Record failure in validation evidence with response snapshot.

Assumptions vs validated facts:
- Validated facts (from clarified spec): request bodies, expected status codes, JSON paths, one-user workload profile.
- Assumptions requiring manual validation evidence: persistence behavior of POST-generated ID across GET/PUT and exact fallback trigger conditions in runtime.

### Risks and Limitations

- JSONPlaceholder simulates writes; POST-created entities may not persist.
- Public API can change behavior without version pinning.
- One-loop functional run does not validate multi-iteration correlation stability.
- No production-like workload conclusions can be drawn from this phase.

### Manual Validation Steps

1. Create draft JMX in generated drafts folder (future phase only).
2. Run JMX with one user (1/1s/1 loop/0 ms think time).
3. Verify POST response includes extractable `$.id`.
4. Verify GET and PUT behavior with `${todo_id}`.
5. If correlation fails due to simulated persistence, execute fallback ID path and record it.
6. Verify status and field assertions for each request.
7. Save run logs and response snapshots under validation evidence.
8. Document validated outcomes, assumptions, and limitations in `validation-record.md`.

## Complexity Tracking

No constitution violations requiring exception handling at planning phase.
