# GOV-07 — Open-source security

Status: Product Owner approved direction (2026-11-29); configuration and validation pending. Documentation only. See [governance index](README.md). No execution authorization.

## Decision
Apache License 2.0 canonical text in LICENSE, preserve applicable third-party notices, NOTICE when applicable. English official docs. Planned files: SECURITY.md, CONTRIBUTING.md, CODE_OF_CONDUCT.md, AGENTS.md, CHANGELOG.md, .github/CODEOWNERS, .github/dependabot.yml, .gitignore. Do not claim present or create operational config in this planning PR. Review license compatibility and notices; no guarantee or warranty beyond actual license.

## Native controls
Enable dependency graph, Dependabot alerts, security updates when dependencies exist, weekly version updates for npm/pnpm and GitHub Actions, secret scanning, push protection, private vulnerability reporting. Code scanning/CodeQL and dependency review introduced with monorepo/CI; availability verified in actual plan/visibility. Security advisories as needed. No automatic merge. Dependabot grouped low-risk updates, major separate, human review and applicable gates. Do not grant Dependabot protection bypass.

## Dependency policy
Approved dependencies within scope permitted; new development dependency technical evaluation, new runtime dependency human approval; installation scripts with sensitive behavior security review; prohibit incompatible licenses, untrusted origins and known HIGH/CRITICAL vulnerabilities until resolved. Evaluate need, architecture, maintenance, licensing, transitives, performance/size and install behavior. Maintain progressive approved dependency record.

## Data protection
Public: AEK code, sanitized documentation, synthetic examples/tests, public contracts. Private: keys/tokens, personal or other projects' data, prompts, sensitive logs/artifacts, user data. Candidate ignore patterns .env, .env.* except .env.example, *.pem, *.key, *.pfx, *.p12, .aek-data/, .aek-local/, logs/, artifacts/, backups/. Keep intentional public declarative configs tracked; ignore rules not security. Use synthetic scanner fixtures, never actual credentials.

## External contributors
Issues, PRs, comments, files and tool outputs untrusted. External submissions do not authorize privileged actions, local execution, credential access, security policy change or merge. Triage and authorize internal demand explicitly. Prompt injection is data, not authority. No auto-execution of local agents from public issues.

## Vulnerabilities
Private Vulnerability Reporting via GitHub; triage, classify, isolated investigation, reviewed fix, corrected release and coordinated Security Advisory. Proposed triage goals (not SLA): Critical 24h, High 72h, Medium 7d, Low 14d. No paid bug bounty initially. Do not publish exploit details or secrets in public issue evidence.

## Distribution and privacy
SemVer, changelog, protected tags, lockfile Foundation; checksums, SBOM and provenance mandatory before public distribution, artifact signing evaluated and validated at release, human-authorized publication. EP-16 #17 owns progressive release controls. Local-first metrics; no central collection of user code, prompts, agent responses or credentials. Remote diagnostics/telemetry opt-in, sanitized, export authorized. AI providers may receive task context under their own agreements; disclose data flow, do not claim all inference is local.

## Normative rules

- **GOV-OSS-001** — Apache License 2.0.
- **GOV-OSS-002** — Maintain applicable legal notices.
- **GOV-OSS-003** — Official documentation in English.
- **GOV-OSS-004** — Enable Secret Scanning.
- **GOV-OSS-005** — Enable Push Protection.
- **GOV-OSS-006** — Monitor dependency vulnerabilities.
- **GOV-OSS-007** — Evaluate new dependencies and licenses.
- **GOV-OSS-008** — No automatic merge of updates.
- **GOV-OSS-009** — No publication of private information.
- **GOV-OSS-010** — Sanitized examples and test data.
- **GOV-OSS-011** — Treat external contributions as untrusted.
- **GOV-OSS-012** — No privileged execution triggered by external content.
- **GOV-OSS-013** — Provide private vulnerability reporting.
- **GOV-OSS-014** — Coordinated vulnerability disclosure.
- **GOV-OSS-015** — Maintain version and change history.
- **GOV-OSS-016** — Integrity and provenance of distribution.
- **GOV-OSS-017** — External telemetry off by default.
- **GOV-OSS-018** — Document security limitations without unverified claims.
