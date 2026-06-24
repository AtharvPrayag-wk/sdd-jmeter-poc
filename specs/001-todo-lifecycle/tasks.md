# Tasks: Todo Lifecycle JMeter POC

**Input**: Design documents from `specs/001-todo-lifecycle/`

**Prerequisites**: `plan.md`, `spec.md`, `research.md`, `data-model.md`, `contracts/todo-lifecycle-http-contract.md`

**Tests**: No separate automated test-suite tasks are defined in this phase; validation is performed via one-user functional execution checklist and evidence capture.

**Organization**: Tasks are grouped by user story to enable independent implementation and validation.

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Create repository scaffolding and non-sensitive environment configuration.

- [X] T001 Create folders `jmeter/generated/todo-lifecycle/drafts/` and `jmeter/validated/todo-lifecycle/`
- [X] T002 [P] Create folders `jmeter/test-data/todo-lifecycle/` and `jmeter/validation-evidence/todo-lifecycle/run-logs/`
- [X] T003 [P] Create folder `jmeter/validation-evidence/todo-lifecycle/response-snapshots/`
- [X] T004 Create non-sensitive environment config file `jmeter/test-data/todo-lifecycle/environment.properties` with protocol, host, and base_path keys
- [X] T005 Update `jmeter/test-data/todo-lifecycle/environment.properties` with fallback_todo_id=1 and functional validation settings (threads=1, ramp_up_seconds=1, loops=1, think_time_ms=0, duration_enabled=false)

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Define baseline JMeter draft structure and validation governance before story implementation.

**⚠️ CRITICAL**: No user story implementation should start before this phase is complete.

- [X] T006 Create planning skeleton `jmeter/generated/todo-lifecycle/drafts/todo-lifecycle-draft.jmx` with Test Plan root only
- [X] T007 Add User Defined Variables/properties section to `jmeter/generated/todo-lifecycle/drafts/todo-lifecycle-draft.jmx` using values from `jmeter/test-data/todo-lifecycle/environment.properties`
- [X] T008 Add HTTP Request Defaults to `jmeter/generated/todo-lifecycle/drafts/todo-lifecycle-draft.jmx` for protocol, host, and base path
- [X] T009 Add HTTP Header Manager to `jmeter/generated/todo-lifecycle/drafts/todo-lifecycle-draft.jmx` with `Content-Type: application/json` and `Accept: application/json`
- [X] T010 Add Thread Group `TG - Todo Lifecycle Functional Validation` to `jmeter/generated/todo-lifecycle/drafts/todo-lifecycle-draft.jmx` with 1 thread, 1 second ramp-up, 1 loop, no duration control
- [X] T011 Add Transaction Controller `TC - Todo Lifecycle` to `jmeter/generated/todo-lifecycle/drafts/todo-lifecycle-draft.jmx`
- [X] T012 Create validation record template `jmeter/validation-evidence/todo-lifecycle/validation-record.md` with sections for assumptions, validated facts, fallback usage, and limitations
- [X] T013 Create manual one-user validation checklist `jmeter/validation-evidence/todo-lifecycle/manual-validation-checklist.md`

**Checkpoint**: Foundation ready; user story execution tasks may proceed.

---

## Phase 3: User Story 1 - Create Todo and Correlate ID (Priority: P1) 🎯 MVP

**Goal**: Implement POST flow and correlation extraction for todo_id.

**Independent Test**: Run one-user execution and verify POST returns 201 with required fields and extractable `$.id`.

- [X] T014 [US1] Add sampler `HTTP - POST /todos` to `jmeter/generated/todo-lifecycle/drafts/todo-lifecycle-draft.jmx`
- [X] T015 [US1] Set POST request body in `jmeter/generated/todo-lifecycle/drafts/todo-lifecycle-draft.jmx` to `{"userId":1,"title":"SDD JMeter POC Todo","completed":false}`
- [X] T016 [US1] Add JSON Extractor `JSON Extractor - todo_id` with path `$.id` in `jmeter/generated/todo-lifecycle/drafts/todo-lifecycle-draft.jmx`
- [X] T017 [US1] Add hard-failure handling for missing `todo_id` in `jmeter/generated/todo-lifecycle/drafts/todo-lifecycle-draft.jmx` so dependent samplers do not run when extraction fails
- [X] T018 [US1] Add POST status assertion (201) and required-field assertions (`$.id`, `$.userId`, `$.title`, `$.completed`) in `jmeter/generated/todo-lifecycle/drafts/todo-lifecycle-draft.jmx`

**Checkpoint**: POST + correlation works or fails-fast with evidence-ready behavior.

---

## Phase 4: User Story 2 - Retrieve Todo with Correlated ID (Priority: P1)

**Goal**: Implement GET flow using `${todo_id}` first, with controlled POC fallback behavior.

**Independent Test**: Run one-user execution and verify GET is attempted with `${todo_id}`, returns 200 and required fields, or enters documented fallback only when persistence behavior requires it.

- [X] T019 [US2] Add sampler `HTTP - GET /todos/${todo_id}` to `jmeter/generated/todo-lifecycle/drafts/todo-lifecycle-draft.jmx`
- [X] T020 [US2] Add GET status assertion (200) and required-field assertions (`$.id`, `$.userId`, `$.title`, `$.completed`) in `jmeter/generated/todo-lifecycle/drafts/todo-lifecycle-draft.jmx`
- [X] T021 [US2] Add fallback controller logic in `jmeter/generated/todo-lifecycle/drafts/todo-lifecycle-draft.jmx` to use known ID `1` only when GET by `${todo_id}` fails due to non-persistence behavior
- [X] T022 [US2] Enforce guard in `jmeter/generated/todo-lifecycle/drafts/todo-lifecycle-draft.jmx` that fallback is never used when `todo_id` extraction failed or is empty
- [X] T023 [US2] Document POC-only fallback prohibition for real application scripts in `jmeter/validation-evidence/todo-lifecycle/validation-record.md`

**Checkpoint**: GET path validates correlation-first behavior and constrained fallback governance.

---

## Phase 5: User Story 3 - Update Todo with Correlated/Fallback ID (Priority: P1)

**Goal**: Implement PUT flow with updated payload and required assertions.

**Independent Test**: Run one-user execution and verify PUT targets `${todo_id}` (or allowed fallback ID), returns 200, and reflects updated fields.

- [X] T024 [US3] Add sampler `HTTP - PUT /todos/${todo_id}` to `jmeter/generated/todo-lifecycle/drafts/todo-lifecycle-draft.jmx`
- [X] T025 [US3] Set PUT request body in `jmeter/generated/todo-lifecycle/drafts/todo-lifecycle-draft.jmx` to `{"userId":1,"title":"SDD JMeter POC Todo Updated","completed":true}`
- [X] T026 [US3] Add PUT status assertion (200) in `jmeter/generated/todo-lifecycle/drafts/todo-lifecycle-draft.jmx`
- [X] T027 [US3] Add PUT required-field assertions (`$.id`, `$.userId`, `$.title`, `$.completed`) in `jmeter/generated/todo-lifecycle/drafts/todo-lifecycle-draft.jmx`
- [X] T028 [US3] Add business/error response checks in `jmeter/generated/todo-lifecycle/drafts/todo-lifecycle-draft.jmx` to fail on malformed/empty JSON body despite HTTP success

**Checkpoint**: PUT flow and assertions complete with consistent behavior across correlation and fallback paths.

---

## Phase 6: User Story 4 - Validate End-to-End Integrity and Evidence (Priority: P1)

**Goal**: Capture reproducible evidence for one-user validation and classify assumptions vs validated facts.

**Independent Test**: Execute one-user run and confirm evidence set captures status/field assertions, correlation outcomes, fallback usage, and limitations.

- [ ] T029 [US4] Create response snapshot placeholder files in `jmeter/validation-evidence/todo-lifecycle/response-snapshots/` for POST, GET, PUT success/failure cases
- [ ] T030 [US4] Configure run-log output location reference in `jmeter/validation-evidence/todo-lifecycle/validation-record.md` pointing to `jmeter/validation-evidence/todo-lifecycle/run-logs/`
- [ ] T031 [US4] Populate `jmeter/validation-evidence/todo-lifecycle/manual-validation-checklist.md` with one-user steps for correlation, fallback trigger validation, and assertion verification
- [ ] T032 [US4] Record assumptions vs validated facts and fallback trigger evidence in `jmeter/validation-evidence/todo-lifecycle/validation-record.md`

**Checkpoint**: End-to-end validation evidence process is complete and reviewable.

---

## Phase 7: Polish & Cross-Cutting Concerns

**Purpose**: Final governance and review before any validated promotion.

- [ ] T033 [P] Review repository diff with `git diff` and verify only expected files changed for Todo Lifecycle work
- [ ] T034 Verify no secrets/tokens/credentials are present in `jmeter/` artifacts and `specs/001-todo-lifecycle/` documentation
- [ ] T035 Verify generated JMX remains under `jmeter/generated/todo-lifecycle/drafts/` and is not moved to `jmeter/validated/todo-lifecycle/` before manual validation sign-off

---

## Dependencies & Execution Order

### Phase Dependencies

- Setup (Phase 1): No dependencies.
- Foundational (Phase 2): Depends on Setup completion; blocks all user stories.
- User Story phases (Phases 3-6): Depend on Foundational completion.
- Polish (Phase 7): Depends on completion of all selected user stories.

### User Story Dependencies

- US1 (Phase 3): Starts after Phase 2; no dependency on other stories.
- US2 (Phase 4): Depends on US1 correlation extraction and fail-fast behavior (T016-T018).
- US3 (Phase 5): Depends on US2 correlation/fallback path design (T021-T023).
- US4 (Phase 6): Depends on completed flow and assertions from US1-US3.

### Task-Level Dependencies (key)

- T005 depends on T004.
- T007-T011 depend on T006.
- T014-T018 depend on T011.
- T019-T023 depend on T016-T018.
- T024-T028 depend on T021-T023.
- T029-T032 depend on T018, T023, and T028.
- T033-T035 depend on all prior implementation tasks.

### Parallel Opportunities

- T002 and T003 can run in parallel after T001.
- T012 and T013 can run in parallel after T011.
- T033 can run in parallel with final documentation clean-up once implementation is complete.

---

## Parallel Example: Setup and Foundation

```bash
# Parallel folder creation after initial scaffold:
T002: Create test-data and run-log folders
T003: Create response-snapshots folder

# Parallel validation-document setup after JMX skeleton foundation:
T012: Create validation-record template
T013: Create manual validation checklist
```

---

## Implementation Strategy

### MVP First (User Story 1 Only)

1. Complete Phase 1 and Phase 2.
2. Complete Phase 3 (US1).
3. Validate POST + correlation fail-fast behavior with one-user run.
4. Stop and review before extending flow.

### Incremental Delivery

1. Add US2 for GET + guarded fallback.
2. Add US3 for PUT + error/business checks.
3. Add US4 for evidence and checklist completion.
4. Complete final governance review tasks.

### Parallel Team Strategy

1. One engineer focuses on JMX draft structure (T006-T011).
2. One engineer prepares validation artifacts (T012-T013, T029-T032).
3. Flow tasks proceed sequentially where dependency-bound (US1 -> US2 -> US3), then converge for US4 and final review.

---

## Notes

- All fallback logic is POC-only for JSONPlaceholder simulation behavior and must not be reused unchanged for real application scripts.
- Promotion from `jmeter/generated/todo-lifecycle/drafts/` to `jmeter/validated/todo-lifecycle/` requires manual validation completion and documented sign-off.
- No JMX file should be marked validated until checklist and evidence artifacts are complete.
