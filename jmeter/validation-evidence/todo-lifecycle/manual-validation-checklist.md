# Manual Validation Checklist - Todo Lifecycle POST/GET/PUT Scope

## Pre-Run

- [ ] Open `jmeter/generated/todo-lifecycle/drafts/todo-lifecycle-draft.jmx` in Apache JMeter
- [ ] Confirm thread profile: 1 thread, 1s ramp-up, 1 loop, scheduler off
- [ ] Confirm headers include `Content-Type: application/json` and `Accept: application/json`
- [ ] Confirm POST body is:

```json
{
  "userId": 1,
  "title": "SDD JMeter POC Todo",
  "completed": false
}
```

## POST Assertions

- [ ] POST sampler receives HTTP 201
- [ ] POST response contains required fields: `id`, `userId`, `title`, `completed`
- [ ] JSON extractor populates variable `todo_id` from `$.id`

## Hard Failure Behavior

- [ ] Missing/empty `todo_id` triggers assertion failure
- [ ] Failure message clearly indicates missing correlation value

## PUT Correlation Attempt

- [ ] PUT sampler `HTTP - PUT /todos/${todo_id} - Correlation Attempt` executes only when `todo_id` exists
- [ ] PUT request body includes `id` mapped from `${todo_id}`
- [ ] PUT sampler receives HTTP 200
- [ ] PUT response contains required fields: `id`, `userId`, `title`, `completed`
- [ ] PUT response `id` equals `${todo_id}`
- [ ] Evidence notes that JSONPlaceholder PUT 200 is simulated and does not prove persistence

## Evidence Capture

- [ ] Record run details in `jmeter/validation-evidence/todo-lifecycle/validation-record.md`
- [ ] Store any logs under `jmeter/validation-evidence/todo-lifecycle/run-logs/`
- [ ] Store response snapshots under `jmeter/validation-evidence/todo-lifecycle/response-snapshots/`

## Scope Compliance

- [ ] No PUT fallback exists in this draft
- [ ] No listeners were added to this draft
- [ ] No files were moved/copied to `jmeter/validated/todo-lifecycle/`
