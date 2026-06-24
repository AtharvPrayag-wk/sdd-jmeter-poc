# SDD-JMeter POC Constitution

## Purpose

This repository evaluates whether Spec-Driven Development can safely assist with:

1. Creating draft Apache JMeter test plans from approved specifications.
2. Updating existing JMeter test plans when application specifications change.
3. Producing traceable impact analysis, implementation plans, and validation evidence.

Generated JMeter artifacts are drafts until they are validated against an approved non-production environment.

## Core Principles

### I. Evidence Before Generation

Every JMeter creation or update must be based on available evidence.

Required evidence, where applicable:

- Feature specification or user story
- API contract, OpenAPI/Swagger definition, or API documentation
- Existing JMX file for update scenarios
- HAR file, browser network trace, Fiddler trace, or Postman collection for runtime behavior
- Approved environment details and non-secret configuration

A specification describes intended behavior. Runtime evidence confirms actual behavior.

The AI must identify missing evidence, assumptions, and risks before generating a JMX draft.

### II. Clarify Before Assuming

When required runtime evidence, specification details, API contract information,or issues in correlations, existing JMX context, or environment configuration is incomplete, ambiguous, inconsistent, or missing, the AI must ask clear clarification questions before generating or modifying JMeter artifacts.

The AI must not silently invent:

- API endpoints, HTTP methods, headers, query parameters, or request bodies
- Authentication, token refresh, CSRF, cookie, or session behavior
- JSON extraction paths, regex patterns, correlation rules, or variable names
- Assertions, expected business responses, error behavior, or retry behavior
- Workload model, user mix, pacing, think time, throughput, or test duration
- Environment URLs, tenant values, credentials, or test data
- Mapping between a changed specification and elements in an existing JMX

Each clarification request must state:

1. What information is missing or unclear.
2. Why it is required for a safe JMeter implementation.
3. The expected format or example of the needed evidence.
4. Whether work can continue only as a documented draft with explicit assumptions.

If the information is not available, the AI may create a clearly labelled skeleton or draft only when explicitly requested. All assumptions must be listed in the performance-test specification and validation record.

### III. No Secrets or Sensitive Data

Never commit or hardcode:

- Usernames or passwords
- Bearer tokens, JWTs, cookies, session IDs, CSRF tokens, API keys, or client secrets
- Customer data, production data, personal data, or confidential payloads
- Internal hostnames, tenant identifiers, or environment URLs unless explicitly approved

Use placeholders, JMeter properties, variables, CSV files excluded by `.gitignore`, or approved secret-management mechanisms.

### IV. Dynamic Data and Correlation Are Mandatory

Dynamic values must not be hardcoded.

Examples include:

- Session IDs
- CSRF tokens
- Authentication tokens
- Record IDs
- Entity IDs
- Pagination cursors
- Upload IDs
- Asynchronous job IDs

For each dynamic value, the implementation must document:

- Where the value is received
- Extraction method and path
- JMeter extractor used
- Variable name
- Where the value is reused
- Fallback or failure behavior

If runtime evidence is unavailable, correlation must be marked as an assumption requiring manual validation.

### V. Generated JMX Is a Draft Until Validated

A generated or updated JMX must never be called complete solely because it is syntactically valid.

Minimum validation sequence:

1. Open the JMX in Apache JMeter.
2. Run with one virtual user.
3. Validate every request, response code, request body, headers, cookies, and extracted value.
4. Confirm dynamic correlation works across at least two independent iterations.
5. Validate assertions and error handling.
6. Run a small controlled load only after functional validation succeeds.

Validation evidence must be recorded in repository documentation without exposing secrets.

### VI. Existing JMX Files Are Protected

For an existing JMX update:

- Preserve the original file unchanged.
- Create a backup or use a separate generated/draft copy.
- Produce an impact analysis before modifying the JMX.
- Identify affected samplers, extractors, headers, assertions, controllers, test data, and Groovy scripts.
- Review Git diff before accepting changes.
- Keep validated scripts separate from generated drafts.

No validated JMX may be overwritten without review and successful validation.

## JMeter Engineering Standards

### Test Plan Structure

Generated test plans should use clear and consistent naming.

Recommended structure:

- Test Plan
- User Defined Variables / properties
- HTTP Request Defaults
- HTTP Header Manager
- Cookie Manager where required
- Thread Group
- Transaction Controllers
- HTTP Request samplers
- JSON Extractors or Regex Extractors
- Assertions
- JSR223 elements only when native JMeter elements are insufficient

Avoid unnecessary listeners in load-test versions of JMX files.

### Naming Convention

Use descriptive names:

- `TG - Login Users`
- `TC - Authenticate User`
- `HTTP - POST /api/login`
- `JSON Extractor - access_token`
- `Assert - Login response is 200`

Do not use generic names such as `HTTP Request 1`, `Sampler`, or `Controller 2`.

### Configuration and Test Data

Environment-specific values must be externalized.

Use JMeter properties for:

- Protocol
- Host
- Port
- Base path
- Environment name
- Thread count
- Ramp-up
- Duration
- Think time

Use CSV files or approved data sources for user/test data. Test-data files containing sensitive values must not be committed.

### Assertions and Error Handling

Each business-critical request must have appropriate assertions.

At minimum, define:

- Expected response code
- Required response fields where applicable
- Error detection criteria
- Failure behavior for missing correlation values

Do not rely only on HTTP 200 if the API can return business-level errors inside a successful HTTP response.

## SDD Workflow for This POC

For every experiment, create or update these artifacts:

1. Feature specification — what the application feature does.
2. Performance-test specification — API flow, data, correlations, assertions, workload assumptions, and evidence.
3. Implementation plan — how JMeter artifacts will be created or changed.
4. Task list — small, reviewable implementation steps.
5. Generated JMX draft — stored separately from validated scripts.
6. Validation record — outcome, failures, fixes, assumptions, and limitations.
7. Git commit — one meaningful checkpoint with a clear message.

## Definition of Done

A JMX creation or update experiment is complete only when:

- Input evidence is documented.
- Assumptions and gaps are explicitly listed.
- JMX changes are visible in Git diff.
- The script runs successfully with one virtual user.
- Dynamic values are verified across multiple iterations.
- Assertions are verified.
- Results and limitations are documented.
- A reviewer can understand what was generated, why it changed, and how it was validated.

## Governance

This constitution applies to all work in this repository.

Any exception must be documented in the relevant feature specification or validation record, including:

- Reason for the exception
- Risk introduced
- Approval required
- Follow-up action