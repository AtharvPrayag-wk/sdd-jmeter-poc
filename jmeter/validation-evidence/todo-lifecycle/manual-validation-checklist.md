# Manual Validation Checklist - Todo Lifecycle POST Scope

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

## Evidence Capture

- [ ] Record run details in `jmeter/validation-evidence/todo-lifecycle/validation-record.md`
- [ ] Store any logs under `jmeter/validation-evidence/todo-lifecycle/run-logs/`
- [ ] Store response snapshots under `jmeter/validation-evidence/todo-lifecycle/response-snapshots/`

## Scope Compliance

- [ ] No GET sampler exists in this draft
- [ ] No PUT sampler exists in this draft
- [ ] No fallback controller exists in this draft
- [ ] No files were moved/copied to `jmeter/validated/todo-lifecycle/`
