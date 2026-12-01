# GOV-05 — Reviews, approvals and merge

Status: Product Owner approved direction (2026-11-29); configuration and validation pending. Documentation only. See [governance index](README.md). No execution authorization.

## Decision
Independent adaptive review, formal human approval and human squash merge. Implementer -> initial checks -> App-authored PR -> independent review and QA -> bounded corrections and revalidation -> delivery report -> human review/approval -> human merge. Applies to docs, code, architecture, configuration and security; depth proportional to risk. Different provider preferred, not required. Reviewer not implementer, read-only, QA tests isolated; no reviewer token that can approve formally. Preferred pairs Codex/Claude, Cursor/Claude or Codex, Claude/Codex; architecture Sonnet + Advisor, security independent specialist; preferences not fixed product dependencies.

| Profile | Review depth | Default correction cycles | Human gates |
| --- | --- | --- | --- |
| Quick | Objective independent review, applicable tests | 1 | Final |
| Standard | Full independent review, acceptance evidence, integration checks | 2 | Plan and final |
| Advanced | Architecture/Advisor, independent technical/security review, integration/regression | 3 | Plan and final |

Exhausted cycles block for human evaluation; never bypass mandatory security. The Foundation implements the policy using supervised/manual evidence until technical gates exist. No claim that a manual review is automatic enforcement.

## Severity policy — approved clarification of R-01 (#38)
CRITICAL and HIGH block until corrected and revalidated, no exceptions. MEDIUM corrected or explicitly accepted by authorized human with justified, audited residual backlog. LOW may be deferred under policy with recorded justification; INFO informational. No exception to mandatory gates. Supersedes ambiguous older wording about noncritical exceptions; QLT-016 does not authorize waiver of HIGH. Align canonical documents on review of this PR; no change to existing requirement IDs.

## Human approval
CODEOWNERS required after bootstrap; initial proposed default owner is the authorized repository maintainer (exact account verified at execution). Base branch CODEOWNERS and required owner review, stale approval dismissal, most recent reviewable push approval, resolved conversations. Verify a write-token agent review cannot satisfy human requirement; deny submission itself via validated mediation where necessary. Actual review/approval must be bound to reviewed head and relevant base/integration evidence. Revalidate after head/base changes, conflict resolutions and stale test evidence. Do not allow human self-approval or agent impersonation. Sole maintainer authored PR / most recent reviewable push requires another eligible authorized human, otherwise block. Urgency changes priority, not gates.

## Required delivery report
Demand/PR, execution profile, actors and models (verified or unknown), head/base SHAs, changed files and decisions, requirements and acceptance evidence, actual commands/check results and exit status, integration/review/security findings by severity, corrections used, resource consumption if available, residual risks and debt, proposed outcome. Not executed is not passed. Human performs formal GitHub approval and merge; agent recommendation never substitutes.

## Normative rules

- **GOV-REV-001** — Independent review required.
- **GOV-REV-002** — Implementer cannot be sole reviewer.
- **GOV-REV-003** — Prefer independent cross-provider review.
- **GOV-REV-004** — Review depth proportional to risk/profile.
- **GOV-REV-005** — CRITICAL and HIGH block delivery.
- **GOV-REV-006** — MEDIUM/LOW exceptions justified and audited.
- **GOV-REV-007** — Bound correction cycles.
- **GOV-REV-008** — Bind evidence to reviewed commit.
- **GOV-REV-009** — Revalidate after relevant changes.
- **GOV-REV-010** — Formal approval exclusively human.
- **GOV-REV-011** — Require CODEOWNERS review after bootstrap.
- **GOV-REV-012** — No self-approval.
- **GOV-REV-013** — Merge exclusively human.
- **GOV-REV-014** — Delivery report mandatory.
- **GOV-REV-015** — Integrated validation for multiple contributors.
- **GOV-REV-016** — No approval or merge with mandatory gates pending.

## Post-audit application

[PD-01, PD-02 and PD-05](post-audit-decisions.md) require isolated independent review, review before elevated CI publication, and formal records only for human-accepted eligible MEDIUM/LOW operational risks. No severity permits an exception to a mandatory control.

Before issuing PR-write tokens, verify an eligible human catch-all CODEOWNER, valid syntax and effective code-owner review, including cases with unmatched paths and automation-origin PRs. Record the authenticated push actor separately from displayed commit metadata. Hold a genuine human-authored PR or a PR last pushed by the sole maintainer until there is another eligible human. The Integration profile may update the base only through the verified authorized path.
