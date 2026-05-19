# Testing And Exception Handling Audit Prompts

Use these prompts for test strategy, coverage, CI, exception handling, resilience, edge cases, and fault tolerance.

## Full Testing Audit

```text
Use code-audit-review for a testing and exception handling audit.

Scope:
- Repository/path: <path>
- Feature/PR/range: <feature or base..head>
- Critical flows: <list>
- Known risks: <list>

Inventory:
- Unit tests
- Integration tests
- E2E/browser tests
- Contract tests
- Security tests
- Accessibility tests
- Load/performance tests
- CI matrix

Review:
- Are acceptance criteria directly covered?
- Are edge cases and failure paths covered?
- Are auth, permissions, validation, and data exposure tested?
- Do tests use realistic data and avoid brittle implementation coupling?
- Are exception paths explicit, observable, and recoverable?
- Are retries bounded and idempotent?
- Does CI run the right tests for changed packages and deployment targets?

Output:
- Findings first.
- Test gap matrix.
- Exact tests to add.
- Suggested commands to verify.
```

## Exception Handling Audit

```text
Use code-audit-review to audit exception handling for <service/feature>.

Check:
- Error classification: validation, auth, not found, conflict, dependency failure, timeout, internal bug.
- User-facing error messages: safe, useful, localized if needed.
- Logging: correlation IDs, structured context, no secrets/PII.
- Retries: bounded, jittered, idempotent, not retrying permanent errors.
- Timeouts: external APIs, database, queues, long operations.
- Partial failure: transactions, compensation, dead-letter queues, cleanup.
- Degraded mode: fallback behavior, user notification, observability.
- Security: stack traces and sensitive data are not exposed.

Output:
- Error path table: scenario, current behavior, expected behavior, tests.
- Findings with file:line evidence.
```

## Test Gap Matrix Prompt

```text
Use code-audit-review to build a test gap matrix for <feature>.

Inputs:
- Requirements or acceptance criteria: <paste/link>
- Changed files: <paths>
- Existing tests: <paths>

Create a matrix:
Requirement | Existing Test | Missing Scenario | Risk | Proposed Test | Priority

Include:
- Happy path
- Negative path
- Permission path
- Edge cases
- External dependency failure
- Concurrency or duplicate action
- Data migration/backward compatibility
- UI state coverage
- Security regression coverage
```

## CI Reliability Prompt

```text
Use code-audit-review to audit CI reliability and test selection.

Scope:
- CI provider: <GitHub Actions/GitLab/etc>
- Workflows: <paths>
- Monorepo packages: <if any>

Check:
- Correct jobs run for changed files.
- Required checks block merge.
- Dependency caching does not hide stale generated files.
- Matrix covers supported OS, language versions, browsers, and deployment targets.
- Flaky tests are tracked and not silently ignored.
- Coverage thresholds protect meaningful code, not generated files.
- Security scans fail appropriately by severity.
- Artifacts are uploaded without secrets.
- Pull request workflows are safe for forks.

Output:
- CI findings.
- Required check changes.
- Suggested workflow edits.
```

## Resilience And Fault Tolerance Prompt

```text
Use code-audit-review to audit resilience and fault tolerance for <system/flow>.

Failure scenarios:
- Database unavailable or slow.
- External API timeout.
- Queue duplicate delivery.
- Background job crash mid-operation.
- User retries submission.
- Network interruption.
- Partial deploy with mixed versions.
- Rate limit or quota exceeded.

For each scenario:
- Current behavior.
- User impact.
- Data integrity impact.
- Observability.
- Test coverage.
- Recommended fix.

Output:
- Findings by severity.
- Resilience test plan.
- Operational monitoring recommendations.
```
