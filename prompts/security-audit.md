# Security Audit Prompts

Use these prompts for OWASP-oriented security review, ASVS-style verification, dependency and secrets review, or GitHub PR security gates.

## OWASP Web Application Security Audit

```text
Use code-audit-review to perform an OWASP-oriented security audit.

Scope:
- Repository/path: <path>
- Diff/range/PR: <base..head or PR URL>
- App type: <web/API/mobile/backend/worker>
- Auth model: <cookie/JWT/OAuth/OIDC/session/API key>
- Data sensitivity: <public/internal/PII/payment/health/etc>

Map trust boundaries first:
- Entrypoints: routes, controllers, GraphQL resolvers, webhooks, jobs, file uploads.
- Identities: anonymous, user, admin, service account, tenant, integration.
- Data stores: databases, caches, object storage, queues, logs.
- External calls: APIs, webhooks, URL fetchers, email/SMS/payment providers.

Review against OWASP Top 10:2021:
- Broken Access Control
- Cryptographic Failures
- Injection
- Insecure Design
- Security Misconfiguration
- Vulnerable and Outdated Components
- Identification and Authentication Failures
- Software and Data Integrity Failures
- Security Logging and Monitoring Failures
- SSRF

Output:
- Confirmed findings first with file:line evidence.
- Tool findings needing triage in a separate section.
- Impact, exploit path, remediation, validation test.
```

## ASVS-Inspired Verification Prompt

```text
Use code-audit-review for an ASVS-inspired security verification pass.

Target:
- App/service: <name>
- Security level expectation: <baseline/high risk/regulated>
- Sensitive capabilities: <admin, billing, file upload, tenant data, webhooks>

Verify:
- Architecture, threat model, and trust boundaries.
- Authentication, session management, password/OAuth/OIDC flows.
- Access control at route, object, tenant, and operation levels.
- Input validation, output encoding, and injection defense.
- Cryptography, secrets, key rotation, randomness, and token handling.
- Error handling, logging, audit trails, and privacy-preserving observability.
- Data protection at rest, in transit, in backups, exports, and logs.
- SSRF, file upload, deserialization, template, command, and path handling.
- Dependency and supply-chain controls.

For each gap:
- State whether it is a confirmed vulnerability, best-practice gap, or requires manual verification.
- Cite code/config evidence.
- Recommend a precise control and a regression test.
```

## GitHub PR Security Gate

```text
Use code-audit-review as a security gate for PR <number>.

Run if available:
- gh pr view <number> --json title,body,files,commits,statusCheckRollup
- gh pr diff <number> --patch
- semgrep --config auto <changed paths>
- gitleaks detect --source .
- npm audit --audit-level=moderate OR pnpm audit OR pip-audit OR cargo audit OR go list -m -u all

Review changed code for:
- New unauthenticated endpoints.
- Authorization checks removed or weakened.
- Server-side validation gaps.
- User-controlled query, command, path, template, HTML, Markdown, URL, or regex input.
- Secrets, tokens, or sensitive data in logs, docs, snapshots, fixtures, or generated artifacts.
- Dangerous config defaults.
- Dependency additions and install-time scripts.

Output:
- "Block merge" or "No blocking security issues found" with caveats.
- Findings with exact file:line evidence.
- Tool output summary and false-positive notes.
```

## Secrets And Sensitive Data Prompt

```text
Use code-audit-review to audit secrets and sensitive data handling.

Scope:
- Files/paths: <paths>
- Secret classes: API keys, OAuth tokens, DB URLs, signing keys, webhooks, private certs.
- Sensitive data: PII, payment, health, internal IDs, customer content.

Review:
- Search history/diff/docs/tests/fixtures for committed secrets.
- Check logs, error messages, analytics events, screenshots, and generated reports.
- Check client bundles and environment variable exposure.
- Check redaction in structured logs and exception handling.
- Check rotation and revocation steps if exposure is found.

Suggested commands:
- rg -n "api[_-]?key|secret|token|password|private_key|BEGIN .*PRIVATE|Authorization|Bearer"
- gitleaks detect --source .
- trivy fs --scanners secret .

Output:
- Exposure status.
- Exact paths and line evidence, without repeating full secret values.
- Immediate containment steps.
- Long-term prevention.
```

## Dependency And SCA Prompt

```text
Use code-audit-review for dependency and software composition analysis.

Scope:
- Manifests and lockfiles: <list>
- Runtime image or deployment target: <image/platform>
- Newly added dependencies: <list>

Run relevant tools if available:
- osv-scanner -r .
- trivy fs .
- dependency-check
- npm audit / pnpm audit / yarn npm audit
- pip-audit
- cargo audit
- govulncheck ./...

Review:
- Direct and transitive vulnerabilities.
- Reachability and exploitability.
- Maintainer activity and release health.
- License and policy risk.
- Postinstall scripts, native binaries, downloaded artifacts.
- Dependency confusion or unpinned source risks.

Output:
- Separate "Must fix before merge" from "Track and schedule."
- Include version, vulnerability ID, affected path, exploitability, and fix version.
```

## Secure Design Threat Modeling Prompt

```text
Use code-audit-review for a lightweight threat model of <feature/system>.

Context:
- Actors: <list>
- Assets: <data/money/reputation/infrastructure>
- Trust boundaries: <list>
- Entry points: <routes/APIs/jobs/webhooks/uploads>

Use STRIDE-style prompts:
- Spoofing: can an actor pretend to be another user/service?
- Tampering: can request, state, event, or stored data be modified unexpectedly?
- Repudiation: are security actions auditable?
- Information disclosure: can data leak through API, logs, errors, UI, cache, or exports?
- Denial of service: can expensive operations be abused?
- Elevation of privilege: can roles, tenants, ownership, or service permissions be bypassed?

Output:
- Abuse cases.
- Required controls.
- Tests and monitoring.
- Residual risks.
```

## Security Report Skeleton

```md
# Security Audit Report

Scope:
Date:
Data sensitivity:
Tools:

## Verdict
<block/conditional pass/pass>

## Trust Boundary Map
| Boundary | Inputs | Controls | Findings |
| --- | --- | --- | --- |

## Confirmed Findings
### Critical
### High
### Medium
### Low

## Tool Findings Requiring Triage
| Tool | Finding | Path | Status | Next Step |
| --- | --- | --- | --- | --- |

## OWASP/ASVS Coverage Notes

## Remediation Plan
```
