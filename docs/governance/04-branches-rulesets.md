# GOV-04 — Branches and rulesets

Status: Product Owner approved direction (2026-11-29); configuration and validation pending. Documentation only. See [governance index](README.md). No execution authorization.

## Decision
Adaptive GitHub Flow with main as only permanent stable branch; no permanent develop. Temporary branches: feat/*, fix/*, refactor/*, docs/*, chore/*, test/*, spike/*, integration/*, security/*, release/*. Agent branch names include issue ID; e.g. feat/20-initialize-typescript-monorepo. Branch/worktree and integration strategy selected per demand. Preserve unpublished changes and dependent/stacked branches. Squash only on main; linear history; merge commits and rebase merge disabled; auto-merge and automatic head deletion disabled; no merge queue initially. Cleanup controlled and authorized.

## Five planned independent rulesets
All Active after approved bootstrap and lab validation; no agent bypass. Exact names/UI and availability validated at execution. These are specifications, not installed settings.

| Name | Target | Rules | Bypass |
| --- | --- | --- | --- |
| AEK — Main Quality | refs/heads/main | PR required, 1 approving review, dismiss stale approvals, most recent reviewable push approval, resolve conversations, linear history, block force push, restrict deletion; CODEOWNERS after bootstrap; required checks after G2 | None |
| AEK — Main Merge Authority | refs/heads/main | Restrict updates | Repository Admin for pull requests only; no App exception |
| AEK — Working Branches | work branches | Block force push; allow ordinary push; no PR required per push | None |
| AEK — Tag Creation Authority | tags | Restrict creation | Human maintainer only, narrow tag-creation exception |
| AEK — Tag Immutability | tags | Restrict updates and deletions | None |

Use separate quality and authority rulesets so the human's PR-only exception does not bypass quality. Validate combination in disposable lab. Restrict all relevant refs; pattern matching for nested paths and unknown branch names must be checked. Require status checks only once implemented and independently validated; signed commits evaluated later. Tags immutable even for human; release edits via existing tags remain a separate capability requiring enforcement. Do not equate admin exception with proof of exact single-human identity; verify effective actor and role membership. Admin can reconfigure rulesets, a trusted-human boundary, not a guarantee against administrators.

## Single maintainer limitation
App-authored PR with actual agent work can be approved by human. Genuine human-authored PR or last reviewable push by sole maintainer needs another eligible human, otherwise block. Do not spoof author, use agent approval or disable rules to resolve this. Bootstrap of governance docs and CODEOWNERS before active enforcement must be explicitly human-controlled, reviewed and sequenced; no autonomous development before G1. Existing planning PR is not proof of protection.

## Normative rules

- **GOV-BR-001** — Main is the only permanent stable branch.
- **GOV-BR-002** — Temporary branches per activity.
- **GOV-BR-003** — No direct push to main.
- **GOV-BR-004** — Pull requests required.
- **GOV-BR-005** — Formal human approval required.
- **GOV-BR-006** — Invalidate approvals after relevant changes.
- **GOV-BR-007** — Require applicable quality gates.
- **GOV-BR-008** — No force push.
- **GOV-BR-009** — No deletion of main.
- **GOV-BR-010** — Main merge exclusively human.
- **GOV-BR-011** — No protection exception for agents.
- **GOV-BR-012** — Linear main history.
- **GOV-BR-013** — Controlled branch cleanup.
- **GOV-BR-014** — Protect creation, update and deletion of tags.
- **GOV-BR-015** — No auto-merge.
- **GOV-BR-016** — Trace branches to demands.
