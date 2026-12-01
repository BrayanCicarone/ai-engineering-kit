# GOV-03 — Permission matrix

Status: Product Owner approved direction (2026-11-29); configuration and validation pending. Documentation only. See [governance index](README.md). No execution authorization.

## Decision
One App with downscoped installation tokens per role/activity, contingent on isolation tests. Six reusable profiles independent of model/vendor. Reviewers read only and deliver reports outside formal GitHub approval. No token exposure across profiles. Audit identity, session, task, profile and operation without logging tokens. App-wide cap is not a grant to every token.

R = read, RW = read/write, — = no access. App metadata read is inherent. No account/organization permission. Issues RW cap supersedes GOV-01 initial proposal of read-only for authorized Planning use.

| Repository permission | App cap | Read Only | Planning | Development | Review | QA | Integration |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Metadata | R | R | R | R | R | R | R |
| Contents | RW | R | R | RW | R | R | RW |
| Pull requests | RW | R | R | RW | R | R | RW |
| Issues | RW | R | RW | R | R | R | R |
| Checks | R | R | R | R | R | R | R |
| Commit statuses | R | R | R | R | R | R | R |
| Actions | R | R | R | R | R | R | R |
| Workflows, Administration, Secrets, Variables, Environments, Deployments, other permissions | — | — | — | — | — | — | — |

| Operation | Read Only | Planning | Dev | Review | QA | Integration | Human |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Read code | yes | yes | yes | yes | yes | yes | yes |
| Create/refine issues | no | yes | no | no | no | no | yes |
| Close issues | no | specific | no | no | no | no | yes |
| Create branch, modify authorized files, commit and push | no | no | yes | no | no | yes | yes |
| Create PR | no | no | yes | no | no | yes | yes |
| Run local tests | no | no | yes | specific | yes | yes | yes |
| Review code | read analysis | yes | no self-review | yes | yes | yes | yes |
| Submit formal approval / merge main | no | no | no | no | no | no | yes |
| Force push | no | no | no | no | no | no | no |
| Change CI/CD controls | no | no | specific | no | no | specific | yes |
| Change rulesets / manage credentials / publish releases | no | no | no | no | no | no | yes |
| Deploy | no | no | no | no | no | no | specific |

Specific = separate explicit human authorization and a validated restricted mechanism, not self-elevation. Human access remains subject to quality protections. Developer and Integration branches must be within assigned scope. Reviewer and QA reports are supplied to orchestrator/maintainer, not formal approvals. Independent reviewer cannot alter reviewed code. No automatic closure of issues.

## Enforcement limitations
Contents RW can enable merges, tags, release changes and writes to other branches; PR RW can submit reviews and modify PRs; Issues RW may close issues; Actions R may expose logs/artifacts. Permissions do not by themselves distinguish endpoints, branch ownership or individual workers sharing an App. GitHub App permissions and rulesets, operating-system isolation and an independently verified intermediary/assisted human workflow must jointly enforce scope. If mandatory restrictions cannot be demonstrated, withhold the offending token/capability; an instruction or recorded policy is not enforcement. Any temporary elevation is separately authorized, scoped, revoked and audited; CI workflow publication uses the independently validated PD-02 human-domain mediation path. Workflows write is outside the normal App cap. Do not claim that the App itself can prohibit release changes or PR approval with broad RW. Use distinct profiles/isolated environments or human-mediated writes when required.

## Normative rules

- **GOV-PERM-001** — Least privilege per activity.
- **GOV-PERM-002** — Access profiles independent of AI model.
- **GOV-PERM-003** — No self-elevation.
- **GOV-PERM-004** — Restrict tokens to necessary operations at supported granularity.
- **GOV-PERM-005** — Independent reviewers do not modify reviewed code.
- **GOV-PERM-006** — Formal approval exclusively human.
- **GOV-PERM-007** — Main merge exclusively human.
- **GOV-PERM-008** — Administrative changes exclusively human.
- **GOV-PERM-009** — Temporary elevations authorized and auditable.
- **GOV-PERM-010** — No force push.
- **GOV-PERM-011** — Block operations when mandatory enforcement is insufficient.
- **GOV-PERM-012** — Restrict release publication and deployments.
- **GOV-PERM-013** — Separate credentials between execution profiles.
- **GOV-PERM-014** — Trace identity, session, task, profile and operation without secrets.

## Post-audit application

[PD-02, PD-03 and PD-05](post-audit-decisions.md) constrain effective permissions. The six baseline profiles remain. A profile row describes intended authority. Any direct grant with unproven operation-level limits remains blocked or subject to separately authorized mediation. No agent receives the elevated CI credential.

Any human-domain mediation must treat agent input as untrusted and use a trusted workspace and validated exact authorized operation, without inheriting agent hooks, Git configuration, filters, scripts or unsafe paths/links. Never execute received code in the human domain. PD-06 governs trusted utility provenance; interface and input boundaries are prerequisites to credential-bearing use. Direct tokens remain possible only where all mandatory limits are demonstrated.
