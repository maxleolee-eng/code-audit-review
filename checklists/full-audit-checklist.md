# Full Audit Checklist

Use this as the master checklist for full-spectrum reviews. For detailed prompts and evidence guidance, load `audit-dimensions.md` and the focused prompt files under `prompts/`.

## Development Goals

- [ ] Primary user, buyer, operator, or stakeholder is explicitly named.
- [ ] Problem statement is separate from the proposed solution.
- [ ] Business objective and success metric are measurable.
- [ ] Goals, non-goals, and explicit out-of-scope behavior are documented.
- [ ] Acceptance criteria are testable and traceable to requirements.
- [ ] Primary happy path is described end to end.
- [ ] Error, empty, loading, degraded, and permission-denied states are defined.
- [ ] Edge cases include invalid input, duplicate actions, retries, concurrency, and boundary values.
- [ ] Security, privacy, compliance, and data-retention expectations are stated.
- [ ] Accessibility, localization, and responsive requirements are stated for user-facing UI.
- [ ] Performance, latency, scale, and availability expectations are stated.
- [ ] Data migration, backward compatibility, and rollout constraints are documented.
- [ ] External dependencies on APIs, teams, infrastructure, or feature flags are listed.
- [ ] Analytics and observability requirements map to success metrics.
- [ ] Test expectations cover unit, integration, e2e, security, accessibility, visual, or load checks as applicable.
- [ ] Documentation, support, and release-note impact are identified.
- [ ] Open decisions have owners, deadlines, and merge/release impact.
- [ ] Implementation diff maps back to the stated goal without hidden unrelated scope.

## Technical Architecture

- [ ] System boundaries between UI, API, domain, persistence, jobs, and integrations are clear.
- [ ] Ownership of core entities and lifecycle transitions is unambiguous.
- [ ] Domain logic is not duplicated across unrelated layers or services.
- [ ] State transitions prevent impossible or conflicting states.
- [ ] APIs, schemas, events, and contracts are versioned or backward-compatible where needed.
- [ ] Database migrations are safe for deploy order, rollback, and large data sets.
- [ ] Read/write paths handle concurrency, idempotency, and duplicate delivery.
- [ ] Queue, worker, cron, and event flows include dedupe and poison-message handling.
- [ ] External services have timeouts, retries, rate-limit handling, and fallback behavior.
- [ ] Caches define invalidation, TTL, consistency, and stampede controls.
- [ ] Scalability assumptions are supported by expected traffic, data volume, and cost.
- [ ] Critical paths avoid N+1 queries, unbounded scans, synchronous fan-out, and large payloads.
- [ ] Trust boundaries and authorization checks align with the architecture.
- [ ] Secrets and privileged operations are isolated from broad application code.
- [ ] Dependency choices are justified, maintained, licensed, and not redundant.
- [ ] Build, deployment, runtime config, and environment topology are consistent.
- [ ] Observability covers logs, metrics, traces, alerts, and operational dashboards for key flows.
- [ ] Failure modes have documented graceful degradation and recovery behavior.

## UI/UX

- [ ] Primary user flow is immediately available in app/tool surfaces.
- [ ] Navigation hierarchy matches user goals and repeated-use frequency.
- [ ] Primary, secondary, and destructive actions have clear affordances.
- [ ] Destructive or irreversible actions require confirmation, undo, or recovery.
- [ ] Loading states preserve layout and do not create avoidable layout shift.
- [ ] Empty states help the user take the next meaningful action.
- [ ] Error states identify the problem, preserve input, and explain recovery.
- [ ] Disabled and permission-denied states explain what changed or what is required.
- [ ] Form labels, validation, help text, and required fields are clear.
- [ ] Keyboard navigation reaches all interactive controls in logical order.
- [ ] Focus indicators are visible and focus is trapped/released correctly in modals.
- [ ] Color contrast and visual cues meet WCAG 2.2 expectations.
- [ ] Images, icons, buttons, inputs, menus, and charts have accessible names or text alternatives.
- [ ] Tables, lists, charts, and dashboards support scanning and comparison.
- [ ] Responsive layouts avoid clipping, overlap, hidden actions, and horizontal overflow.
- [ ] Touch targets are sized and spaced for mobile use.
- [ ] Typography scale fits the density and context of the surface.
- [ ] Design system usage is consistent for spacing, color, radius, shadows, icons, and components.
- [ ] Copy is concise, domain-specific, and does not over-explain the interface.
- [ ] UI is tested with realistic data extremes, not only happy-path demo data.

## Code Quality

- [ ] Code follows existing repository patterns and framework idioms.
- [ ] Names communicate domain meaning and avoid misleading generality.
- [ ] Functions, classes, modules, and components have clear responsibilities.
- [ ] Complex logic is decomposed where it reduces real complexity.
- [ ] Shared abstractions are justified by reuse, boundary clarity, or risk reduction.
- [ ] Business rules are centralized enough to prevent inconsistent behavior.
- [ ] Control flow is readable and avoids avoidable deep nesting.
- [ ] Error handling is explicit and does not silently swallow failures.
- [ ] Types, schemas, validators, or parsers protect external and internal boundaries.
- [ ] Null, optional, default, and missing values are handled intentionally.
- [ ] Time, money, locale, encoding, precision, and timezone logic are treated carefully.
- [ ] Data access avoids N+1 queries, unbounded loops, and unnecessary round trips.
- [ ] State mutation is localized and avoids hidden side effects.
- [ ] Async and concurrency behavior avoids races, stale closures, and orphaned work.
- [ ] Logging is useful without exposing secrets, tokens, PII, or noisy internals.
- [ ] Dead code, unused exports, duplicate files, and stale comments are removed.
- [ ] Dependencies are necessary, maintained, pinned where appropriate, and not duplicating local helpers.
- [ ] Formatting, lint, typecheck, and generated-file workflows pass without unrelated churn.
- [ ] Tests are close to behavior and avoid brittle implementation snapshots.
- [ ] Diff size and module boundaries remain reviewable; unrelated changes are split.

## Security

- [ ] Authentication is enforced for every protected route, API, job, socket, and event path.
- [ ] Authorization is object-level, tenant-aware, and enforced server-side.
- [ ] Privilege escalation paths are blocked for role, group, organization, ownership, and admin changes.
- [ ] Input validation runs server-side at every trust boundary.
- [ ] SQL, NoSQL, LDAP, command, template, and expression injection risks use safe APIs and parameterization.
- [ ] XSS is prevented through output encoding, safe rendering, and strict rich-text/Markdown handling.
- [ ] SSRF protections validate scheme, host, redirects, private IP ranges, and metadata endpoints.
- [ ] Path traversal and unsafe file handling use canonical paths, allowlists, and safe storage.
- [ ] Uploads validate type, size, extension, content, storage location, and malware-scanning needs.
- [ ] CSRF, CORS, SameSite cookies, session storage, and token handling fit the auth model.
- [ ] Cryptography uses maintained libraries, safe algorithms, correct modes, and secure randomness.
- [ ] Secrets are not committed, logged, exposed to clients, or written to generated artifacts.
- [ ] Sensitive data is minimized, encrypted where appropriate, and redacted in logs/errors.
- [ ] Dependency, container, and supply-chain vulnerabilities are scanned and triaged by reachability.
- [ ] Lockfiles, provenance, dependency pinning, and install scripts are reviewed.
- [ ] Security headers and browser protections fit the application.
- [ ] Error messages avoid exposing stack traces, identifiers, tokens, or private data.
- [ ] Audit logging captures security-relevant actions without leaking sensitive content.
- [ ] Rate limits, quota checks, and abuse controls cover expensive or sensitive operations.
- [ ] Debug endpoints, test accounts, admin tools, and feature flags cannot ship exposed.
- [ ] Data deletion, export, retention, consent, and privacy behavior match requirements.
- [ ] Incident response, vulnerability reporting, and remediation ownership are documented where relevant.

## Tests And Exception Handling

- [ ] Core acceptance criteria have direct automated tests.
- [ ] Unit tests cover domain logic without excessive mocking.
- [ ] Integration tests cover API, database, auth, permissions, and external-boundary contracts.
- [ ] End-to-end tests cover highest-value user flows.
- [ ] Negative tests cover invalid input, unauthorized access, missing data, and conflicting state.
- [ ] Edge tests cover limits, empty lists, large payloads, duplicates, timezones, and precision.
- [ ] Migration and backward-compatibility behavior is tested when schemas or contracts change.
- [ ] Error handling preserves user data and returns useful, safe messages.
- [ ] Exceptions are logged with correlation IDs or trace context.
- [ ] Retry logic is bounded, jittered when useful, and idempotent.
- [ ] Timeouts exist for external calls and long-running operations.
- [ ] Fallback or degraded behavior is intentional, observable, and tested.
- [ ] Background jobs handle poison messages, partial failure, duplicate delivery, and replay.
- [ ] Concurrency tests or invariants protect shared mutable state.
- [ ] Security-sensitive paths have regression tests for auth, validation, injection, and data exposure.
- [ ] UI tests cover loading, empty, error, disabled, and permission-denied states.
- [ ] Accessibility checks cover key components or pages.
- [ ] Test data builders are readable, realistic, and avoid hidden dependencies.
- [ ] Flaky tests are tracked, quarantined, or fixed rather than ignored.
- [ ] CI runs the right matrix for changed languages, packages, browsers, and deployment targets.
- [ ] Coverage gaps are interpreted by risk, not just percentage.
- [ ] Manual test steps are documented for flows that cannot yet be automated.

## Closeout

- [ ] Findings are reproducible or clearly marked unverified.
- [ ] Each finding includes evidence, impact, recommendation, and validation.
- [ ] Tool findings are triaged rather than pasted raw.
- [ ] Commands run and unavailable commands are listed.
- [ ] Open questions identify what blocks certainty.
- [ ] Release verdict is explicit.
- [ ] Remediation is prioritized into block/rework/follow-up.
