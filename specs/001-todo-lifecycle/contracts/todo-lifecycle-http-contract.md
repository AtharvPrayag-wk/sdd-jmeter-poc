# Contract: Todo Lifecycle HTTP Interface

## Scope

Public API under test: `https://jsonplaceholder.typicode.com`

This contract defines request/response expectations for the Todo Lifecycle POC and is intended for JMeter implementation planning.

## Common Request Headers

- `Content-Type: application/json`
- `Accept: application/json`

## Endpoint 1: Create Todo

- Method: `POST`
- Path: `/todos`

Request body:

```json
{
  "userId": 1,
  "title": "SDD JMeter POC Todo",
  "completed": false
}
```

Expected status: `201`

Required response JSON paths:
- `$.id`
- `$.userId`
- `$.title`
- `$.completed`

Correlation output:
- Extract `todo_id` from `$.id`

## Endpoint 2: Retrieve Todo

- Method: `GET`
- Path: `/todos/{id}` where `{id}` is `${todo_id}` by default

Expected status: `200`

Required response JSON paths:
- `$.id`
- `$.userId`
- `$.title`
- `$.completed`

Fallback rule:
- If GET with `${todo_id}` fails due to simulated non-persistence behavior, switch to known existing ID and continue validation.

## Endpoint 3: Update Todo

- Method: `PUT`
- Path: `/todos/{id}` where `{id}` is `${todo_id}` by default (or fallback known ID)

Request body:

```json
{
  "userId": 1,
  "title": "SDD JMeter POC Todo Updated",
  "completed": true
}
```

Expected status: `200`

Required response JSON paths:
- `$.id`
- `$.userId`
- `$.title`
- `$.completed`

## Failure Handling Contract

- If `todo_id` extraction is missing or empty after POST, dependent GET/PUT MUST be treated as failed and skipped.
- Status code mismatch MUST fail the corresponding sampler assertion.
- Missing required JSON path MUST fail the corresponding sampler assertion.

## Assumptions vs Validated Facts

Validated facts from clarified spec:
- Request headers and payload structure
- Expected status codes (POST 201, GET 200, PUT 200)
- Correlation path `$.id`
- Required field paths

Assumptions requiring runtime validation evidence:
- POST-created ID reusability across GET/PUT in JSONPlaceholder due to simulated write behavior
- Exact runtime trigger condition for fallback path usage
