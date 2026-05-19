# Development Goals And Requirements Audit Prompts

Use these prompts before or during implementation to determine whether the team is building the right thing and whether the scope is reviewable.

## PRD / Requirements Audit

```text
Use code-audit-review to audit this PRD before implementation.

PRD/source: <paste or path>
Target users: <if known>
Release target: <if known>

Review:
- Problem statement versus proposed solution.
- Goals, non-goals, and success metrics.
- Personas, user journeys, and primary workflows.
- Functional requirements and edge cases.
- Security, privacy, compliance, accessibility, performance, and localization requirements.
- Data model, migration, integration, and operational requirements.
- Acceptance criteria and testability.
- Rollout, monitoring, rollback, and documentation needs.
- Open decisions and owner assignments.

Output:
- Blocking ambiguities.
- Missing requirements.
- Scope risks.
- Proposed acceptance criteria.
- Questions to resolve before implementation.
```

## Issue And PR Alignment Audit

```text
Use code-audit-review to check whether PR <number> matches its linked issue/requirements.

Inputs:
- PR: <URL or number>
- Linked issue/epic: <URL or number>
- Base branch: <base>

Review:
- Which requirements are implemented.
- Which requirements are missing.
- Which code changes are unrelated to the stated scope.
- Whether acceptance criteria have tests.
- Whether docs, migrations, flags, telemetry, and rollout notes are included where needed.

Output:
- Requirement traceability table.
- Findings by severity.
- Suggested split or follow-up issues.
```

## Scope Creep Audit

```text
Use code-audit-review to audit scope creep in this branch.

Scope baseline:
- Requirement: <link/paste>
- Intended files/modules: <if known>
- Branch/range: <base..head>

Check:
- Changed files unrelated to the requirement.
- New dependencies or infrastructure not justified by the goal.
- Behavior changes not described in the PR.
- Tests/docs/config changes that imply hidden scope.
- Migration or data model changes without requirement coverage.

Output:
- In-scope changes.
- Out-of-scope changes.
- Risk of keeping them in the same PR.
- Recommended split plan.
```

## Acceptance Criteria Builder

```text
Use code-audit-review to convert these goals into testable acceptance criteria.

Goal:
<paste goal>

Context:
- User type:
- Primary flow:
- Platforms:
- Data sensitivity:
- Dependencies:

Produce:
- Functional acceptance criteria.
- Negative/error-state criteria.
- Accessibility criteria.
- Security/privacy criteria.
- Performance/reliability criteria.
- Observability criteria.
- Test plan mapped to each criterion.
```

## Launch Readiness Goals Audit

```text
Use code-audit-review to audit launch readiness for <feature/release>.

Inputs:
- Release notes:
- Feature flags:
- Metrics:
- Support docs:
- Known risks:

Check:
- Goals and metrics are measurable after launch.
- Rollout and rollback are documented.
- Monitoring and alerting cover the critical flows.
- Support and documentation are ready.
- Privacy/security approvals are complete if required.
- Known limitations are disclosed.
- Post-launch review plan exists.

Output:
- Launch blockers.
- Conditional go items.
- Post-launch monitoring checklist.
```
