# code-audit-review

`code-audit-review` is a full-spectrum Markdown skill for AI coding agents. It supports broad code audit work across six dimensions:

1. Development goals review
2. Technical architecture audit
3. UI/UX audit
4. Code quality review
5. Security audit
6. Testing and exception handling audit

The skill is designed for OpenClaw-compatible skill loading while remaining usable by Codex, Claude Code, Cursor, Windsurf, and other agents that read `SKILL.md`.

## Installation

The files are already in:

```bash
~/Desktop/claudespace/code-audit-review
```

To install for OpenClaw-style local skills, copy or link this directory into the local skills folder used by your agent, for example:

```bash
cp -R ~/Desktop/claudespace/code-audit-review ~/.openclaw/skills/code-audit-review
```

For Codex-style local skills:

```bash
cp -R ~/Desktop/claudespace/code-audit-review ~/.codex/skills/code-audit-review
```

If your agent supports direct skill path loading, point it at `~/Desktop/claudespace/code-audit-review/SKILL.md`.

## File Layout

```text
code-audit-review/
├── AGENTS.md
├── SKILL.md
├── README.md
├── SOURCES.md
├── audit-dimensions.md
├── prompts/
│   ├── architecture-audit.md
│   ├── goals-audit.md
│   ├── security-audit.md
│   ├── testing-audit.md
│   └── ui-ux-audit.md
├── checklists/
│   ├── pre-review-checklist.md
│   └── full-audit-checklist.md
└── examples/
    └── sample-audit-report.md
```

## When To Use

Use this skill for:

- Pre-merge GitHub PR reviews.
- Full repository audits before a release or handoff.
- Security reviews that need OWASP, ASVS, SAST, dependency, and secrets coverage.
- Architecture reviews for scalability, boundaries, dependency risk, and failure modes.
- UI/UX reviews for accessibility, responsive behavior, interaction quality, and design consistency.
- Requirements reviews before implementation starts.
- Testing and exception handling audits after a feature works but before it is trusted.

Do not use it as a replacement for specialist audits in regulated or high-risk domains. Use it to organize evidence, identify issues, and drive remediation.

## Quick Invocation

```text
Use the code-audit-review skill to perform a full-spectrum audit of PR #123. Focus on goals, architecture, UI/UX, code quality, security, tests, and exception handling. Use findings-first output with file:line evidence, severity, remediation, and validation commands.
```

Focused pass:

```text
Use code-audit-review for a security-only audit of the current diff against origin/main. Map findings to OWASP Top 10 and ASVS where defensible. Run local SAST/dependency/secrets checks if available.
```

Requirements pass:

```text
Use code-audit-review to audit this PRD before implementation. Check goal clarity, scope, non-goals, acceptance criteria, security/privacy requirements, edge cases, and release metrics.
```

## Research Findings Incorporated

GitHub research showed several useful patterns:

- **Review lanes reduce noise.** The Codex code-review skill pack uses routing lanes and reference files so the agent loads only the relevant review procedure.
- **AI review works best with conventional tooling.** PR-Agent, reviewdog, danger, SonarQube, Semgrep, CodeQL, ESLint, and language test runners are strongest when their outputs are triaged by a reviewer rather than pasted into a report.
- **High-confidence findings matter more than volume.** Gito and similar AI review tools emphasize high-impact, high-confidence bugs over broad commentary.
- **Security audits need proof paths.** DeepAudit-style workflows and security-audit tools emphasize source-code analysis, attack paths, sandbox/PoC validation when safe, and generated reports.
- **Graph or blast-radius context helps large diffs.** code-review-graph style tools use repository structure to reduce irrelevant reading and find affected call paths.
- **OpenClaw-compatible skills are plain Markdown.** Common structure is YAML frontmatter with `name`, `description`, optional `version`, and a `metadata` block, followed by practical workflow instructions.

Representative GitHub references:

- https://github.com/vulkanfry/codex-code-review-skill
- https://github.com/The-PR-Agent/pr-agent
- https://github.com/reviewdog/reviewdog
- https://github.com/danger/danger-js
- https://github.com/lintsinghua/DeepAudit
- https://github.com/Nayjest/Gito
- https://github.com/tirth8205/code-review-graph
- https://github.com/nexscope-ai/Amazon-Skills

## Standards Backbone

The checklists draw from:

- OWASP Top 10:2021 for common web application risk categories.
- OWASP Code Review Guide for manual security review practice.
- OWASP ASVS 5.0 for application security requirements.
- NIST SP 800-218 SSDF for secure development practices across prepare, protect, produce, and respond activities.
- WCAG 2.2 for accessibility requirements.
- ISO/IEC 25010:2023 for software product quality characteristics such as maintainability, reliability, security, usability, compatibility, and portability.

Source links:

- https://owasp.org/Top10/2021/
- https://owasp.org/www-project-code-review-guide/
- https://github.com/OWASP/ASVS
- https://csrc.nist.gov/pubs/sp/800/218/final
- https://www.w3.org/TR/WCAG22/
- https://www.iso.org/standard/78176.html

## Recommended Evidence Pack

Before running a serious audit, gather:

- Repository path and branch/diff range.
- GitHub PR URL or issue links.
- Requirements, PRD, roadmap, or acceptance criteria.
- Architecture docs, ADRs, diagrams, deployment manifests, and threat model if any.
- Screenshots, design links, Storybook, local dev URL, or browser-accessible routes for UI audits.
- CI results, test reports, coverage output, logs, and known flaky tests.
- Dependency manifests and lockfiles.
- Security-sensitive configuration, excluding secrets.

## Suggested Tools

Use what fits the stack:

- GitHub: `gh pr view`, `gh pr diff`, `gh pr checks`, CodeQL, Dependabot.
- General: `rg`, `git diff`, `jq`, `semgrep`, `gitleaks`, `trivy`, `osv-scanner`.
- JavaScript/TypeScript: `eslint`, `tsc`, `jest`, `vitest`, `playwright`, `npm audit`, `pnpm audit`.
- Python: `pytest`, `ruff`, `mypy`, `bandit`, `pip-audit`.
- Go: `go test ./...`, `go vet`, `gosec`.
- Rust: `cargo test`, `cargo clippy`, `cargo audit`.
- Java/JVM: `mvn test`, `gradle test`, SpotBugs, Checkstyle, OWASP Dependency-Check.
- UI: browser screenshots, axe-core, Lighthouse, Playwright, Storybook accessibility checks.

## Output Expectations

A useful report should include:

- Scope and evidence sources.
- Executive verdict: ship, block, rework, or needs follow-up.
- Findings ordered by severity.
- File and line references for code claims.
- Dimension scores or status.
- Tool commands run and their results.
- Open questions.
- Remediation plan with validation steps.

See [examples/sample-audit-report.md](examples/sample-audit-report.md) for a complete example.

See [SOURCES.md](SOURCES.md) for downloaded GitHub reference files and standards links.
