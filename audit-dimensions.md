# Audit Dimensions

This file defines the six audit dimensions used by `code-audit-review`. For full audits, review every dimension. For focused audits, load only the relevant section and still check cross-cutting risks such as security, tests, and release impact.

## Severity And Evidence

Every finding should include:

- Severity: Critical, High, Medium, Low, or Info.
- Evidence: file:line, command output, screenshot, PR text, spec excerpt, or test result.
- Impact: user, business, security, reliability, maintainability, or compliance consequence.
- Recommendation: concrete fix direction.
- Validation: command, test, design review, manual verification, or acceptance criterion.

## 1. Development Goals Review

Goal review answers: "Are we building the right thing, and is the implementation scope clear enough to review?"

Evidence sources:

- PRD, issue, epic, roadmap, acceptance criteria, user stories.
- PR title/body, linked issues, commits, release notes.
- Analytics goals, metrics, customer support evidence, incident reports.
- Non-goals, constraints, migration plan, rollout plan.

Checklist:

- [ ] The primary user or customer segment is explicitly named.
- [ ] The user problem is stated separately from the proposed solution.
- [ ] Business objective and success metrics are measurable.
- [ ] Non-goals and out-of-scope behavior are documented.
- [ ] Acceptance criteria are testable and not just narrative.
- [ ] Functional requirements cover create/read/update/delete or lifecycle variants where applicable.
- [ ] Error, empty, loading, permission-denied, and degraded states are defined.
- [ ] Edge cases include boundary values, invalid input, duplicate actions, retries, and concurrency.
- [ ] Security, privacy, compliance, and data-retention requirements are stated.
- [ ] Performance, scale, latency, and availability expectations are stated.
- [ ] Accessibility and localization expectations are stated when user-facing UI exists.
- [ ] Dependencies on external APIs, teams, data migrations, flags, or infrastructure are listed.
- [ ] Backward compatibility and migration constraints are clear.
- [ ] Rollout strategy, feature flags, monitoring, and rollback expectations are clear.
- [ ] Analytics and observability requirements are tied to the stated success metrics.
- [ ] Test expectations are defined for unit, integration, e2e, visual, security, or load tests.
- [ ] Documentation and support impact are identified.
- [ ] Risks and unresolved decisions are tracked with owners and due dates.
- [ ] The implementation diff can be mapped back to each requirement.
- [ ] The PR does not include unrelated scope that should be split.

Common findings:

- Ambiguous acceptance criteria that cannot be tested.
- Security/privacy requirements omitted from feature goals.
- PR implementation includes additional behavior not approved by the requirement.
- Rollout and rollback plan missing for risky migrations or integrations.

## 2. Technical Architecture Audit

Architecture audit answers: "Will this design remain correct and operable under expected change, scale, failure, and security pressure?"

Evidence sources:

- ADRs, diagrams, module boundaries, package manifests, infrastructure config.
- Routes, database schemas, migrations, queues, background workers, cron jobs.
- Dependency graphs, public APIs, service contracts, state machines.
- Observability dashboards, SLOs, alerts, logs, and runbooks.

Checklist:

- [ ] The architecture has clear ownership boundaries between UI, API, domain, persistence, jobs, and integrations.
- [ ] Domain logic is not duplicated across unrelated layers or services.
- [ ] Data ownership and source of truth are unambiguous.
- [ ] State transitions are explicit and prevent impossible states.
- [ ] Public APIs and contracts are versioned or backward-compatible where needed.
- [ ] Database migrations are safe for deploy order, rollback, and large tables.
- [ ] Read/write paths handle concurrency, idempotency, and retries.
- [ ] Queue, worker, cron, and event-processing flows have dedupe and poison-message handling.
- [ ] External service dependencies have timeouts, retries, circuit breakers, and fallback behavior.
- [ ] Caching has clear invalidation, TTL, and consistency expectations.
- [ ] Scalability assumptions are supported by data volume, traffic, and cost estimates.
- [ ] Critical paths avoid unnecessary synchronous calls, N+1 queries, and unbounded fan-out.
- [ ] Secrets, credentials, and privileged operations are isolated from broad application code.
- [ ] Trust boundaries and authorization checks align with the architecture.
- [ ] Dependency choices are maintained, licensed appropriately, and not excessive for the problem.
- [ ] Build, deployment, and runtime configuration match the documented topology.
- [ ] Observability covers logs, metrics, traces, alerts, and operational dashboards for key flows.
- [ ] Failure modes are documented with graceful degradation and recovery behavior.
- [ ] Local development, staging, and production environments are consistent enough to catch integration issues.
- [ ] The design supports expected roadmap changes without major rewrites.

Common findings:

- Shared modules import business-specific dependencies and create circular ownership.
- Migrations require downtime or assume all app instances deploy at once.
- External API calls are inside request paths without timeout or fallback.
- State ownership is split between root entity and per-attempt entity without clear overwrite rules.

## 3. UI/UX Audit

UI/UX audit answers: "Can the intended user complete the flow efficiently, accessibly, and consistently across devices and states?"

Evidence sources:

- Running app, screenshots, video, design files, Storybook, component docs.
- Routes, components, CSS, design tokens, accessibility tree, browser console.
- Product analytics, user feedback, support tickets, research notes.

Checklist:

- [ ] The primary user flow is visible without a marketing detour when the task is an app/tool.
- [ ] Navigation hierarchy matches user goals and expected frequency of use.
- [ ] Important actions are discoverable and have clear affordances.
- [ ] Destructive actions require appropriate confirmation or undo.
- [ ] Loading states preserve layout and explain progress only when useful.
- [ ] Empty states help the user take the next meaningful action.
- [ ] Error states identify the problem, preserve user input, and provide recovery.
- [ ] Form labels, validation, help text, and required fields are clear.
- [ ] Keyboard navigation reaches all interactive controls in logical order.
- [ ] Focus indicators are visible and not suppressed.
- [ ] Dialogs, popovers, menus, and drawers manage focus correctly.
- [ ] Color contrast meets WCAG 2.2 expectations for normal text, large text, and UI controls.
- [ ] Visual information is not conveyed by color alone.
- [ ] Images, icons, and controls have accessible names or alternative text.
- [ ] Tables, lists, charts, and dashboards can be scanned and compared efficiently.
- [ ] Responsive layouts avoid overlap, clipping, horizontal overflow, and hidden primary actions.
- [ ] Touch targets are large enough and spaced for mobile use.
- [ ] Typography scale fits the context and does not overwhelm dense tool surfaces.
- [ ] Design system usage is consistent for spacing, buttons, inputs, alerts, cards, and modals.
- [ ] Copy is concise, task-specific, and avoids explaining the UI in the UI.
- [ ] Visual hierarchy supports repeated work, not just first-time presentation.
- [ ] The UI is tested at realistic data extremes, not only happy-path demo data.

Common findings:

- Modal lacks focus trap or returns focus to the wrong control.
- Responsive layout hides the primary action or overlaps text at tablet width.
- Dashboard cards use hero-scale headings that reduce scan efficiency.
- Error messages describe failure but give no recovery path.

## 4. Code Quality Review

Code quality review answers: "Is the code understandable, maintainable, correct, and consistent with local patterns?"

Evidence sources:

- Diff, changed files, adjacent callers, tests, linters, type checks.
- Existing project conventions, local helpers, framework idioms.
- Static analysis, complexity output, duplicate-code findings.

Checklist:

- [ ] The code follows existing repository patterns rather than inventing unrelated conventions.
- [ ] Names communicate domain meaning and avoid misleading generality.
- [ ] Functions and components have a single clear responsibility.
- [ ] Complex logic is decomposed only where it reduces real complexity.
- [ ] Shared abstractions are justified by reuse, boundary clarity, or risk reduction.
- [ ] Business rules are centralized enough to prevent inconsistent behavior.
- [ ] Control flow is readable and avoids deep nesting where early return is clearer.
- [ ] Error handling is explicit and does not swallow failures silently.
- [ ] Types, schemas, or validators protect external and internal boundaries.
- [ ] Null, undefined, optional, and default values are handled intentionally.
- [ ] Time, money, locale, encoding, precision, and timezone logic are treated carefully.
- [ ] Data access avoids N+1 queries, unbounded loops, and unnecessary round trips.
- [ ] State mutation is localized and avoids hidden side effects.
- [ ] Concurrency and async behavior are safe from races and stale closures.
- [ ] Logging is useful without leaking secrets or noisy internals.
- [ ] Dead code, unused exports, duplicate files, and stale comments are removed.
- [ ] Dependencies are necessary, maintained, and not duplicating existing capabilities.
- [ ] Formatting and lint rules pass without unrelated churn.
- [ ] Tests are close to the behavior they protect and are not brittle snapshots of implementation details.
- [ ] The diff is reviewable in size and unrelated changes are split.

Common findings:

- A helper abstraction hides a single call site and makes the behavior harder to inspect.
- Validation occurs only in UI code while API accepts unsafe payloads.
- A new dependency duplicates an existing local helper.
- Async effects race when the user switches records quickly.

## 5. Security Audit

Security audit answers: "Can a user, attacker, dependency, integration, or operator cross a trust boundary in a way the system did not intend?"

Evidence sources:

- Trust-boundary map, routes, controllers, middleware, auth policies.
- Data models, serializers, file access, outbound requests, templates.
- Dependency manifests, lockfiles, secrets scans, SAST/SCA results.
- Deployment config, environment variables, logs, monitoring, error reports.

Checklist:

- [ ] Authentication is enforced for every protected route, API, job, and websocket/event path.
- [ ] Authorization checks are object-level, tenant-aware, and not only UI-hidden.
- [ ] Privilege escalation paths are blocked for role, group, organization, and ownership changes.
- [ ] Input validation is performed server-side at every trust boundary.
- [ ] SQL/NoSQL/LDAP/command/template injections are prevented by safe APIs and parameterization.
- [ ] XSS is prevented with output encoding, safe rendering, and strict handling of rich text or Markdown.
- [ ] SSRF protections validate scheme, host, redirects, private IP ranges, and metadata endpoints.
- [ ] Path traversal and unsafe file handling are blocked with canonical paths and allowlists.
- [ ] Uploads validate type, size, extension, content, storage location, and malware scanning needs.
- [ ] CSRF, CORS, SameSite cookies, and token handling fit the auth model.
- [ ] Cryptographic choices use maintained libraries, safe algorithms, correct modes, and secure randomness.
- [ ] Secrets are not committed, logged, exposed to clients, or stored in generated artifacts.
- [ ] Sensitive data is minimized, encrypted where appropriate, and redacted in logs/errors.
- [ ] Dependency and container vulnerabilities are scanned and triaged by reachability and severity.
- [ ] Supply-chain integrity includes lockfiles, provenance, dependency pinning, and safe install scripts.
- [ ] Security headers and browser protections fit the application.
- [ ] Error messages avoid leaking stack traces, identifiers, tokens, or private data.
- [ ] Audit logging captures security-relevant actions without leaking sensitive content.
- [ ] Rate limits, abuse controls, and quota checks cover expensive or sensitive operations.
- [ ] Debug endpoints, test accounts, admin tools, and feature flags cannot ship exposed.
- [ ] Data deletion, export, retention, and consent behavior match privacy requirements.
- [ ] Incident response and vulnerability handling have owners and a remediation path.

Common findings:

- Admin UI hides an action, but the API endpoint lacks object-level authorization.
- User-controlled URL fetch can reach internal metadata services.
- Markdown preview renders untrusted HTML.
- Secrets scanner flags committed API keys or private tokens.

## 6. Testing And Exception Handling Audit

Testing and exception handling audit answers: "Do tests and failure behavior prove the system works when reality is not happy-path?"

Evidence sources:

- Test files, coverage reports, CI history, flaky-test records.
- Logs, exception handling, retry logic, timeouts, fallback behavior.
- Incident reports, production metrics, chaos/load tests where available.

Checklist:

- [ ] Core acceptance criteria have direct automated tests.
- [ ] Unit tests cover domain logic without over-mocking behavior under review.
- [ ] Integration tests cover API, database, auth, permissions, and external-boundary contracts.
- [ ] End-to-end tests cover the highest-value user flows.
- [ ] Negative tests cover invalid input, unauthorized access, missing data, and conflicting state.
- [ ] Edge tests cover limits, empty lists, large payloads, duplicates, timezones, and precision.
- [ ] Tests cover migration behavior and backward compatibility when schemas change.
- [ ] Error handling preserves user data and returns useful, safe messages.
- [ ] Exceptions are logged with correlation IDs or trace context.
- [ ] Retry logic is bounded, jittered when useful, and idempotent.
- [ ] Timeouts exist for external calls and long-running operations.
- [ ] Fallback or degraded behavior is intentional and observable.
- [ ] Background jobs handle poison messages, partial failure, duplicate delivery, and replay.
- [ ] Concurrency tests or invariants protect shared mutable state.
- [ ] Security-sensitive paths have regression tests for auth, validation, injection, and data exposure.
- [ ] UI tests cover loading, empty, error, disabled, and permission-denied states.
- [ ] Accessibility checks are included for key UI components or pages.
- [ ] Test data builders are readable, realistic, and avoid hidden dependencies.
- [ ] Flaky tests are quarantined, fixed, or explicitly tracked.
- [ ] CI runs the right test matrix for changed languages, packages, and deployment targets.
- [ ] Coverage gaps are interpreted by risk, not only percentage.
- [ ] Manual test steps are documented for flows that cannot yet be automated.

Common findings:

- Tests validate the happy path but not denied permissions or duplicate submissions.
- External API timeout throws a generic 500 instead of a recoverable state.
- Retry logic can double-charge because idempotency key is missing.
- CI only runs package-level tests and misses cross-package integration.

## Cross-Dimension Review Notes

- Requirements ambiguity usually turns into test ambiguity.
- Architecture boundary mistakes often create authorization or data-leak bugs.
- UI missing states often indicate missing API error cases or tests.
- Code quality issues are most important when they hide correctness, security, or operational risk.
- Security findings should include an exploit path or credible abuse scenario when possible.
- Tool output is evidence, not a conclusion; review false positives and reachability.
