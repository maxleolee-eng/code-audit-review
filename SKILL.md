---
name: code-audit-review
version: 1.0.0
description: "Full-spectrum code audit and GitHub review skill for AI coding agents. Use when auditing development goals, requirements, architecture, UI/UX, code quality, security, test coverage, exception handling, or pull requests. Produces evidence-backed findings, severity ranking, remediation plans, and review prompts grounded in local code, git diffs, CI results, OWASP, NIST SSDF, WCAG, and ISO/IEC 25010."
metadata:
  short-description: "Full-spectrum code audit and review"
  category: "engineering"
  compatible_agents: ["OpenClaw", "Codex", "Claude Code", "Cursor", "Windsurf"]
  tags:
    - code-review
    - code-audit
    - security-audit
    - architecture-review
    - ui-ux-review
    - testing-audit
    - github
  requires:
    optional_bins:
      - git
      - gh
      - rg
      - jq
      - semgrep
      - eslint
      - npm
      - pnpm
      - pytest
      - go
      - cargo
      - gitleaks
      - trivy
      - osv-scanner
      - dependency-check
  standards:
    - "OWASP Top 10:2021"
    - "OWASP Code Review Guide"
    - "OWASP ASVS 5.0"
    - "NIST SP 800-218 SSDF"
    - "WCAG 2.2"
    - "ISO/IEC 25010:2023"
---

# Code Audit Review

Use this skill when the task is broader than a normal line-by-line code review: requirements clarity, architecture risk, UI/UX quality, maintainability, security, testing, exception handling, release readiness, or GitHub PR review.

## Core Rules

- Inspect the real local repository, PR diff, issue, design doc, CI output, and tests before judging.
- Establish scope first: repository, paths, `BASE..HEAD`, GitHub PR, release branch, or document set.
- Prefer findings that are evidence-backed with file and line references. Separate confirmed issues from hypotheses.
- Findings come first, ordered by severity. Summary and compliments come after the risks.
- Do not treat an AI review as a substitute for SAST, dependency scanning, tests, or manual security review. Use tools to reduce blind spots, then interpret results.
- Keep recommendations actionable: impact, evidence, fix direction, validation command, and owner when known.
- For security issues, map to OWASP/CWE only when the mapping is technically defensible.
- For UI/UX findings, include the affected flow, user impact, viewport/device, and accessibility criterion when relevant.
- For requirements/goals reviews, audit ambiguity and acceptance criteria before reviewing implementation quality.

## Audit Dimensions

Load [audit-dimensions.md](audit-dimensions.md) when doing a full audit or when the request names a dimension.

| Dimension | Use When | Primary Evidence |
| --- | --- | --- |
| Development goals review | PRD, issue, project plan, scope, acceptance criteria, roadmap alignment | Requirements, issue/PR body, acceptance tests, release notes |
| Technical architecture audit | System design, scalability, data flow, dependencies, service boundaries | Diagrams, module graph, infra config, dependency manifests, ADRs |
| UI/UX audit | Accessibility, usability, visual consistency, responsive behavior | Screenshots, browser inspection, components, routes, design system |
| Code quality review | Maintainability, complexity, naming, duplication, style, hidden coupling | Diff, static analysis, linters, tests, call sites |
| Security audit | OWASP risks, auth, injection, secrets, dependencies, data exposure | Trust-boundary map, SAST/SCA/secrets tools, code paths, config |
| Testing and exception handling audit | Coverage, edge cases, error handling, resilience, fault tolerance | Test suite, coverage, logs, error paths, CI history |

## Inputs To Ask For Or Discover

- Scope: repo path, PR URL/number, branch pair, feature area, or specific files.
- Intent: full-spectrum audit, focused dimension, pre-merge review, release readiness, or post-incident audit.
- Business goal: user outcome, risk tolerance, compliance needs, target audience.
- Runtime context: frameworks, deployment target, data sensitivity, auth model, traffic scale.
- Evidence: issue/PR text, design docs, screenshots, logs, CI results, test reports, dependency manifests.
- Output preference: inline review, Markdown report, checklist, GitHub comment, remediation plan, or task breakdown.

## Workflow

1. **Lock scope.** Record repo, branch, diff range, PR number, and explicit exclusions.
2. **Inventory the surface.** Use `rg --files`, manifests, routes, services, configs, and tests to identify the relevant files.
3. **Map risk.** Identify trust boundaries, user flows, state ownership, external dependencies, privileged operations, and failure modes.
4. **Run targeted tools.** Choose the smallest useful tool set:
   - JavaScript/TypeScript: `npm test`, `pnpm lint`, `eslint`, `tsc`, `vitest`, `jest`, `npm audit`.
   - Python: `pytest`, `ruff`, `mypy`, `bandit`, `pip-audit`.
   - Go: `go test ./...`, `go vet`, `gosec`.
   - Rust: `cargo test`, `cargo clippy`, `cargo audit`.
   - Cross-stack: `semgrep`, `gitleaks`, `trivy`, `osv-scanner`, OWASP Dependency-Check, CodeQL when available.
5. **Review by dimension.** Use the dimension checklist; do not force every dimension if the user asked for a focused pass.
6. **Verify claims.** Reproduce or inspect enough code to support each issue. Mark unverified tool findings as "needs triage."
7. **Report findings first.** Include severity, evidence, impact, remediation, validation, and residual risk.
8. **Offer the next action.** For implementation tasks, propose or perform fixes only when the user asked for remediation.

## GitHub Review Workflow

Use the GitHub CLI when available:

```bash
gh pr view <number> --json title,body,author,baseRefName,headRefName,files,commits,reviewDecision,statusCheckRollup
gh pr diff <number> --patch
gh pr checks <number>
gh pr checkout <number>
git diff --stat origin/<base>...HEAD
git diff --name-only origin/<base>...HEAD
```

For repository research or tool comparison:

```bash
gh search repos "AI code review" --limit 10 --json name,description,url,stargazersCount
gh search repos "code audit AI agent" --limit 10 --json name,description,url,stargazersCount
gh search code '"code review" filename:SKILL.md' --limit 10 --json repository,path,url
```

## Output Contract

Use this shape unless the user requests a different artifact:

```md
# Code Audit Report

Scope: <repo/path/PR/range>
Date: <YYYY-MM-DD>
Reviewer: <agent/person>
Audit type: <full-spectrum|security|architecture|ui-ux|testing|goals|code-quality>

## Executive Verdict
<merge/block/rework recommendation and one-paragraph rationale>

## Findings
### Critical
- [ID] <title>
  - Evidence: <file:line or command/tool output>
  - Impact: <what can fail or be exploited>
  - Recommendation: <specific fix>
  - Validation: <test/tool/manual check>

### High
...

## Dimension Scores
| Dimension | Score | Rationale |
| --- | ---: | --- |

## Open Questions
- <question that blocks certainty>

## Verification Performed
- <commands, screenshots, review sources>

## Remediation Plan
1. <must fix before merge>
2. <next sprint>
3. <hardening/backlog>
```

## Severity Rubric

- **Critical:** exploitable security issue, data loss, auth bypass, payment/integrity break, production outage risk, or release blocker.
- **High:** serious defect with likely user/security/business impact, missing authorization, unsafe migration, broken core flow, or major test gap.
- **Medium:** correctness, maintainability, UX, accessibility, resilience, or dependency issue with bounded impact.
- **Low:** localized style, naming, minor usability, documentation, or non-blocking cleanup.
- **Info:** observation, optional improvement, or follow-up research item.

## Example Prompts

### Development Goals Review

```text
Use code-audit-review to audit this PRD and issue set before implementation. Check whether goals, non-goals, acceptance criteria, user flows, edge cases, metrics, security/privacy requirements, and rollout constraints are clear enough for engineering. Produce a findings-first report with missing decisions and proposed acceptance tests.
```

### Architecture Audit

```text
Use code-audit-review for a technical architecture audit of this repository. Focus on service boundaries, data ownership, scalability, dependency risk, failure modes, auth architecture, deployment topology, and whether the current design supports the stated roadmap. Cite files and manifests.
```

### UI/UX Audit

```text
Use code-audit-review to audit the UI for accessibility, responsive behavior, design consistency, empty/loading/error states, keyboard navigation, and user-flow friction. Verify with browser screenshots where possible and map issues to WCAG 2.2 when applicable.
```

### Code Quality Review

```text
Review the current diff with code-audit-review. Prioritize behavioral regressions, hidden coupling, complexity, duplication, naming, dead code, type safety, and missing tests. Findings first, with file:line evidence.
```

### Security Audit

```text
Use code-audit-review for an OWASP-oriented security audit of this PR. Map trust boundaries, inspect auth/authz, input validation, injection, SSRF, secrets, dependency exposure, logging, and data handling. Run relevant local tools if available and separate confirmed issues from tool triage.
```

### Testing And Exception Handling Audit

```text
Use code-audit-review to audit tests and exception handling. Check coverage of core flows, failure paths, retries, idempotency, timeouts, concurrency, edge cases, observability, and CI reliability. Recommend exact tests to add.
```

## Supporting Files

- [README.md](README.md): installation, usage, and research summary.
- [audit-dimensions.md](audit-dimensions.md): detailed six-dimension checklists.
- [checklists/pre-review-checklist.md](checklists/pre-review-checklist.md): preparation checklist.
- [checklists/full-audit-checklist.md](checklists/full-audit-checklist.md): master audit checklist.
- [prompts/goals-audit.md](prompts/goals-audit.md): requirements and goal review prompts.
- [prompts/architecture-audit.md](prompts/architecture-audit.md): architecture prompts.
- [prompts/security-audit.md](prompts/security-audit.md): OWASP/ASVS security prompts.
- [prompts/ui-ux-audit.md](prompts/ui-ux-audit.md): UI/UX prompts.
- [prompts/testing-audit.md](prompts/testing-audit.md): testing and exception handling prompts.
- [examples/sample-audit-report.md](examples/sample-audit-report.md): report format example.

## Source Backbone

This skill was shaped by:

- GitHub topic research: https://github.com/topics/code-review, https://github.com/topics/code-audit, https://github.com/topics/security-audit
- AI/code review tooling patterns from PR-Agent, reviewdog, danger, DeepAudit, Gito, code-review-graph, and Codex skill structures.
- OWASP Top 10:2021: https://owasp.org/Top10/2021/
- OWASP Code Review Guide: https://owasp.org/www-project-code-review-guide/
- OWASP ASVS: https://github.com/OWASP/ASVS
- NIST SSDF SP 800-218: https://csrc.nist.gov/pubs/sp/800/218/final
- WCAG 2.2: https://www.w3.org/TR/WCAG22/
- ISO/IEC 25010:2023: https://www.iso.org/standard/78176.html
