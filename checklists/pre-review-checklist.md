# Pre-Review Checklist

Use this before starting a serious code audit.

## Scope

- [ ] Repository path or GitHub PR is known.
- [ ] Base and head refs are known.
- [ ] Explicit exclusions are recorded.
- [ ] Requested audit type is clear: full-spectrum, PR review, goals, architecture, UI/UX, code quality, security, testing, or release readiness.

## Context

- [ ] PRD, issue, PR body, roadmap note, or acceptance criteria were read.
- [ ] Business/user goal is understood.
- [ ] Primary users and sensitive data classes are identified.
- [ ] Known constraints, deadlines, rollout requirements, and non-goals are recorded.

## Evidence

- [ ] Changed files and relevant adjacent files are listed.
- [ ] Tests and CI status are available.
- [ ] Dependency manifests and lockfiles are available.
- [ ] Architecture docs, ADRs, diagrams, or deployment config were checked when relevant.
- [ ] UI route, screenshots, Storybook, design file, or browser URL is available for UI work.
- [ ] Logs, incident notes, or production constraints are available for reliability work.

## Tooling

- [ ] Local install/build status is known.
- [ ] Relevant test command is known.
- [ ] Relevant lint/typecheck command is known.
- [ ] Security/dependency/secrets tools are available or marked unavailable.
- [ ] Browser/screenshot tooling is available for UI audit or marked unavailable.

## Reporting

- [ ] Findings will be ordered by severity.
- [ ] Each finding will include evidence, impact, recommendation, and validation.
- [ ] Open questions will be separated from confirmed findings.
- [ ] Tool output will be triaged instead of pasted raw.

