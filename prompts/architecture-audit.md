# Architecture Audit Prompts

Use these prompts when the audit target is design, architecture, scalability, boundaries, or dependency risk. Replace placeholders before use.

## Full Repository Architecture Audit

```text
Use the code-audit-review skill for a technical architecture audit of <repo/path>.

Scope:
- Repository: <path or URL>
- Branch/range: <base..head or current main>
- Product goal: <goal>
- Expected scale: <users/traffic/data volume>
- Deployment target: <cloud/on-prem/mobile/edge>

Audit:
1. Map the system boundaries: UI, API, domain, persistence, async jobs, integrations, infra.
2. Identify sources of truth for key entities and state transitions.
3. Review scalability, concurrency, caching, persistence, and external dependency risks.
4. Review security architecture: authn/authz, trust boundaries, secrets, tenant isolation, data exposure.
5. Review deployment architecture: config, migrations, rollback, observability, operational runbooks.
6. Compare the architecture to the stated product goal and near-term roadmap.

Output:
- Findings first, grouped by severity.
- Include file:line or manifest evidence.
- Include architecture strengths only after findings.
- Include remediation sequence: pre-merge, next sprint, hardening.
```

## Pull Request Architecture Review

```text
Use code-audit-review to perform an architecture-focused PR review.

GitHub PR: <URL or number>
Base branch: <base>
Head branch: <head>
Feature goal: <goal>

Commands to run if available:
- gh pr view <number> --json title,body,files,commits,statusCheckRollup
- gh pr diff <number> --patch
- git diff --name-only origin/<base>...HEAD

Review:
- Does the implementation match the stated architecture and requirement?
- Does the change cross module/service boundaries cleanly?
- Are new APIs, schemas, events, workers, flags, or configs versioned and backward-compatible?
- Are migrations safe for rolling deploy and rollback?
- Are failure modes, retries, idempotency, and observability handled?
- Does the PR introduce hidden coupling, shared mutable state, or dependency risk?

Output format:
Critical/High/Medium/Low findings, open questions, merge recommendation.
```

## Architecture Decision Record Review

```text
Audit this ADR with code-audit-review before it becomes the implementation plan.

ADR: <paste or path>
Related code/docs: <paths>
Decision deadline: <date>

Review:
- Is the problem statement clear and separated from the chosen solution?
- Are considered alternatives realistic and fairly evaluated?
- Are tradeoffs explicit for scalability, security, reliability, cost, team ownership, and migration?
- Are rejected options documented with concrete reasons?
- Are implementation steps, rollout, rollback, and verification defined?
- Are open risks assigned to owners?

Output:
- Blocking ambiguities.
- Technical risks.
- Missing alternatives.
- Suggested ADR edits.
- Acceptance checks for implementation PRs.
```

## Service Boundary And Data Ownership Prompt

```text
Use code-audit-review to audit service boundaries and data ownership.

Target services/modules: <list>
Key entities: <list>
Data stores: <databases/queues/caches>

Questions:
- Which component owns each entity and lifecycle transition?
- Are other components reading replicas, caches, or derived views safely?
- Are writes centralized or split across services?
- Are event contracts versioned and replay-safe?
- Are consistency expectations documented?
- Are authorization checks colocated with the data boundary?
- Are migrations and backfills safe for partial deployment?

Deliver a table:
Entity | Source of truth | Writers | Readers | Failure modes | Findings
```

## Scalability And Reliability Prompt

```text
Use code-audit-review for scalability and reliability review of <system/flow>.

Provide or discover:
- Hot paths
- Traffic assumptions
- Data growth assumptions
- External service dependencies
- SLO/SLA targets
- Existing incidents or bottlenecks

Check:
- N+1 queries, unbounded scans, synchronous fan-out, large payloads.
- Queue depth, retry storms, idempotency, dedupe, poison messages.
- Cache invalidation, stale data, stampedes, consistency risks.
- Connection pools, timeouts, backpressure, rate limits.
- Observability for saturation, latency, errors, and data integrity.

Output:
- Top bottlenecks by likelihood and impact.
- Evidence and suggested measurement.
- Fix sequence with tests or load checks.
```

## Dependency And Supply-Chain Architecture Prompt

```text
Use code-audit-review to audit dependency architecture and supply-chain risk.

Scope:
- Manifests: <package.json/requirements.txt/go.mod/Cargo.toml/pom.xml/etc>
- Deployment images: <Dockerfiles/CI>
- Critical packages: <list if known>

Review:
- Why each new major dependency is needed.
- Whether a local standard library or existing helper already covers it.
- Maintenance status, license, transitive risk, install scripts, binary downloads.
- Version pinning, lockfiles, provenance, and update policy.
- Runtime attack surface added by the dependency.
- Bundle size, cold start, or performance impact where relevant.

Output:
- Dependency findings separate from code findings.
- Keep/remove/replace recommendation for each risky dependency.
```

## Architecture Audit Report Skeleton

```md
# Architecture Audit

Scope:
Date:
Architecture goal:

## Verdict
<ship/block/rework>

## System Map
| Area | Owner | Evidence | Notes |
| --- | --- | --- | --- |

## Findings
### Critical
### High
### Medium
### Low

## Risk Matrix
| Risk | Likelihood | Impact | Detection | Mitigation |
| --- | --- | --- | --- | --- |

## Open Decisions
- ...

## Validation Plan
- ...
```
