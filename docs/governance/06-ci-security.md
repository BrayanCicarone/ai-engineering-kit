# GOV-06 — CI/CD security

Status: Product Owner approved direction (2026-11-29); configuration and validation pending. Documentation only. See [governance index](README.md). No execution authorization.

## Decision
GitHub Actions; GitHub-hosted runners only in Foundation, Windows and Linux required, macOS progressive before applicable homologation. CI validates, not publishes. Fake Provider default, real provider tests separately authorized with bounded budget. No self-hosted runner, automated publication or deployment. Issue #25 plans/administers security, #21 selects/configures local validation tools, #22 implements and homologates CI, #37 threat model. No candidate library preapproved.

| Check | Target |
| --- | --- |
| format, lint, typecheck, unit-tests, build, secret-scan, dependency-scan | Foundation as applicable to code |
| integration-tests | when applicable |
| architecture, e2e-tests | progressive |
| contract-tests, mcp-parity | v0.2 onwards |

Stable required aggregate check AEK / Quality Gate; name and expected source verified after #22. Adaptive documentation/code/security/dependency/CI change validation, fail closed for missing, skipped inappropriately, cancelled or failed applicable gates. Distinguish justified not-applicable from skipped. Validate actual check name and commit, expected GitHub Actions source where supported, updated base before merge. Avoid workflow-level filters that leave required checks pending or let a skipped job pass. Protect the trusted validation logic, not just the result name. Mandatory checks only activated after implemented/tested G2. Before G2 use independently reviewed manual evidence and available checks; no claim of completed CI.

## Workflow permissions
Default GITHUB_TOKEN read-only; explicitly minimize per workflow/job (Contents read, other permissions none unless separately approved). Disable Actions creation/approval of PRs. No CI access to App private key, personal credentials, secrets for ordinary PR jobs, OIDC, deployments or package publication. Native Actions reports checks without Checks write on job token. Workflow definitions can change token permissions, so trust/control their changes. Use pull_request for untrusted PR code; no pull_request_target initially. Most restrictive available contributor approval setting, no fork secrets/write tokens. Treat all PR metadata/content untrusted; no local privileged execution. Use isolated ephemeral runners; avoid untrusted cache/artifact poisoning, pin actions by full SHA and restrict allowed actions. Avoid persisting checkout credentials unnecessarily. Lockfile versioned; pnpm install --frozen-lockfile. Timeouts and cancellation of obsolete runs; controlled cache. Independent review of dependency changes.

## Sensitive paths
.github/workflows/**, .github/actions/**, .github/CODEOWNERS, .github/dependabot.yml, scripts/ci/**, test/lint/build configs, security policies and other inputs to validation. App lacks Workflows write; other paths need additional controls (trusted policy, specific human review and verified mediation). A green check on modified validation is not proof. Changes require authorization and review; if enforcement insufficient, block operation or use verified assisted process. Source binding is not enough if workflow itself is compromised.

## Normative rules

- **GOV-CI-001** — GitHub Actions initial platform.
- **GOV-CI-002** — GitHub-hosted runners in Foundation.
- **GOV-CI-003** — Windows and Linux required in CI.
- **GOV-CI-004** — Least-privilege GITHUB_TOKEN.
- **GOV-CI-005** — No CI approval or merge.
- **GOV-CI-006** — No exposure of human or App credentials.
- **GOV-CI-007** — Protect workflows, scripts and validation configs.
- **GOV-CI-008** — Pin external Actions to full commit SHA.
- **GOV-CI-009** — Reproducible lockfile installs.
- **GOV-CI-010** — Consolidated mandatory Quality Gate.
- **GOV-CI-011** — Validate check origin and commit.
- **GOV-CI-012** — No falsification or suppression of mandatory tests.
- **GOV-CI-013** — Isolate external contributions.
- **GOV-CI-014** — No untrusted code in privileged environment.
- **GOV-CI-015** — Fake Provider default for automated tests.
- **GOV-CI-016** — Real AI runs only with authorization.
- **GOV-CI-017** — Control timeouts, concurrency and resource use.
- **GOV-CI-018** — No automated publication or deployment in Foundation.

## Post-audit application

[PD-02](post-audit-decisions.md#pd-02--b--temporary-mediated-ci-elevation) applies before starting #22. Validate the temporary elevation in an equivalent lab, independently review the exact workflow and validation inputs before publication, supply only the authorized diff through the human-domain intermediary, and verify credential revocation and restoration. Retain ordinary PR gates and formal human merge.

A verified check source and commit establish provenance of the reported result. They do not establish integrity of PR-controlled tests, scripts, configuration or dependency inputs. Independently review changes to these inputs. Verify native action pinning, action allowlists and external contributor approval at the applicable gates. Any unsupported mandatory control blocks the affected capability unless independent evidence establishes equivalent enforcement.
