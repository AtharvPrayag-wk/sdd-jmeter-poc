# Data Model: Todo Lifecycle Performance Testing POC

## Entity: TodoRequest

Description: JSON payload sent to POST and PUT samplers.

Fields:
- `userId` (integer, required)
- `title` (string, required, non-empty)
- `completed` (boolean, required)

Validation rules:
- `userId` MUST be integer (POC value: `1`)
- `title` MUST be non-empty string
- `completed` MUST be boolean (`true`/`false`)

## Entity: TodoResponse

Description: JSON response body expected from POST, GET, and PUT samplers.

Fields:
- `id` (integer, required for correlation)
- `userId` (integer, required)
- `title` (string, required)
- `completed` (boolean, required)

Validation rules:
- Required JSON paths MUST exist: `$.id`, `$.userId`, `$.title`, `$.completed`
- Status code MUST match sampler expectation (POST 201, GET 200, PUT 200)

## Entity: CorrelationVariable

Description: Dynamic JMeter variable extracted from POST response and reused downstream.

Fields:
- `name`: `todo_id`
- `source_sampler`: `HTTP - POST /todos`
- `extraction_path`: `$.id`
- `reuse_targets`: GET and PUT sampler paths

Validation rules:
- `todo_id` MUST be non-empty before dependent requests execute
- Missing value MUST trigger fail-fast behavior and evidence capture

## Entity: ValidationEvidenceRecord

Description: Artifact documenting functional validation outcomes.

Fields:
- `run_timestamp`
- `thread_profile` (1/1s/1 loop/0ms)
- `status_assertion_results`
- `field_assertion_results`
- `correlation_result`
- `fallback_used` (boolean)
- `limitations`

Validation rules:
- Evidence MUST distinguish validated facts from assumptions
- Fallback execution MUST be explicitly recorded when used

## Relationships

- `TodoRequest` generates `TodoResponse` for each sampler.
- `TodoResponse.id` maps to `CorrelationVariable.todo_id`.
- `CorrelationVariable.todo_id` is consumed by GET/PUT samplers.
- Validation outcomes are persisted in `ValidationEvidenceRecord`.

## State Transitions

1. `POST Sent` -> `POST Response Received`
2. `POST Response Received` -> `todo_id Extracted`
3. `todo_id Extracted` -> `GET/PUT With Correlated ID`
4. `GET/PUT With Correlated ID` -> `Assertions Passed`
5. If step 3 fails due to non-persistence -> `Fallback Known ID` -> `Assertions Re-evaluated`
6. Final -> `Evidence Recorded`
