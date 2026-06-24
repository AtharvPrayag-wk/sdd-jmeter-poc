# Phase 0 Research: Todo Lifecycle Performance Testing POC

## Decision 1: Use JSONPlaceholder as the only target system

- Decision: Use `https://jsonplaceholder.typicode.com` exclusively for POST/GET/PUT todo lifecycle calls.
- Rationale: Matches feature scope and safe-learning constraints; no credentials or sensitive data required.
- Alternatives considered: Local mock server (rejected because it diverges from requested public API), production-like environment (rejected due to POC safety constraints).

## Decision 2: Use exact request payload and headers defined in clarifications

- Decision: Use `Content-Type: application/json` and `Accept: application/json`; POST payload is:

```json
{
  "userId": 1,
  "title": "SDD JMeter POC Todo",
  "completed": false
}
```

PUT payload updates title and completion flag.

- Rationale: Removes ambiguity and supports deterministic request construction for JMeter samplers.
- Alternatives considered: Dynamic/randomized payloads (rejected for first-pass functional validation), omitted Accept header (rejected to keep explicit JSON negotiation).

## Decision 3: Correlate todo ID using JSONPath `$.id`

- Decision: Extract `todo_id` from POST response via JSONPath `$.id`; reuse `${todo_id}` in GET and PUT paths.
- Rationale: Response object is flat and clarified paths are root-level; direct mapping minimizes extractor complexity.
- Alternatives considered: Regex extraction (rejected as less robust for JSON), fixed ID only (rejected because it bypasses correlation objective).

## Decision 4: Treat POST-ID reuse across GET/PUT as runtime assumption with fallback

- Decision: Attempt GET/PUT with `${todo_id}` first; if non-persistence behavior prevents reuse, fall back to a known existing ID for retrieval/update validation and record this in validation evidence.
- Rationale: Constitution requires explicit handling of simulated behavior and clear assumptions where runtime evidence is incomplete.
- Alternatives considered: Always using static ID (rejected because it defeats correlation test), assuming persistence unconditionally (rejected as risky and potentially false).

## Decision 5: One-user functional validation profile only

- Decision: Configure baseline validation at 1 thread, 1 second ramp-up, 1 loop, 0 ms think time, no duration control.
- Rationale: Satisfies constitution validation gate for initial functional checks without implying load-test claims.
- Alternatives considered: Multi-user load profile (rejected because workload values were not requested for this phase), duration-based control (rejected to keep deterministic single-iteration validation).

## Decision 6: Assertions and failure behavior

- Decision: Assert status codes POST=201, GET=200, PUT=200 and required fields `$.id`, `$.userId`, `$.title`, `$.completed`; fail fast if `todo_id` extraction is missing.
- Rationale: Meets constitution requirement for business-critical assertions and correlation failure handling.
- Alternatives considered: Status-code-only assertions (rejected as insufficient), continue-on-error for missing `todo_id` (rejected because dependent calls become invalid).

## Evidence Gaps and Research Conclusions

- Runtime trace evidence (HAR/Postman/JMeter run logs) is not yet present in repository.
- Plan proceeds as a documented draft with explicit assumptions and required manual validation steps.
- No JMX is created in this phase, by design.
