# Quickstart: Todo Lifecycle Functional Validation (Planning Reference)

## Purpose

Provide a repeatable one-user validation procedure for the future JMX draft. This document does not create or execute a JMX in this phase.

## Prerequisites

- Apache JMeter installed locally
- Non-production environment access to `https://jsonplaceholder.typicode.com`
- No credentials, tokens, or sensitive data

## Planned JMeter Runtime Configuration

- Thread count: `1`
- Ramp-up: `1` second
- Loop count: `1`
- Think time: `0` ms
- Duration: not used

## Planned Sampler Sequence

1. `HTTP - POST /todos`
2. `JSON Extractor - todo_id` from `$.id`
3. `HTTP - GET /todos/${todo_id}`
4. `HTTP - PUT /todos/${todo_id}`

## Planned Request Details

Base URL: `https://jsonplaceholder.typicode.com`

Headers:
- `Content-Type: application/json`
- `Accept: application/json`

POST body:

```json
{
  "userId": 1,
  "title": "SDD JMeter POC Todo",
  "completed": false
}
```

PUT body:

```json
{
  "userId": 1,
  "title": "SDD JMeter POC Todo Updated",
  "completed": true
}
```

## Planned Assertions

- Status assertions: POST `201`, GET `200`, PUT `200`
- Required field assertions: `$.id`, `$.userId`, `$.title`, `$.completed`
- Correlation guard: fail if `todo_id` is empty or missing

## Planned Fallback Procedure

- Try GET/PUT with `${todo_id}` first.
- If behavior indicates non-persistent POST ID, switch to known existing ID for GET/PUT.
- Record fallback use and observed behavior in validation evidence.

## Validation Evidence to Capture

Store evidence under:
- `jmeter/validation-evidence/todo-lifecycle/run-logs/`
- `jmeter/validation-evidence/todo-lifecycle/response-snapshots/`
- `jmeter/validation-evidence/todo-lifecycle/validation-record.md`

## Limitations

- This profile validates functional correctness and correlation flow only.
- It is not a load test and must not be used for capacity conclusions.
