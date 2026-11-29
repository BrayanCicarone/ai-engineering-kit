# Workflow engine and delivery

Definitions use validated declarative YAML/JSON; visual editor edits the same model. Immutable published versions and snapshots bind workflow, relevant configuration and resources; critical revocations still apply. Support agent tasks, commands, approvals, reviews, quality gates, integrations, artifacts, events, conditions, parallelism, bounded loops and subworkflows incrementally.

Feature Development: exploration -> planning (Advisor when available) -> approval (Standard/Advanced) -> contracts as needed -> independent implementation tasks -> automated tests and independent reviews -> bounded corrections -> integrated QA -> acceptance evidence -> delivery report -> human merge approval. Quick is proportionate; Advanced adds deeper risk/security and regression checks. Suggested correction budgets: 1/2/3 by profile; mandatory gates always apply.

Demand states: Draft, Refining, Ready, Queued, In Progress, Blocked, Awaiting Approval, Completed, Cancelled. Run state is separate. Start/pause/resume/cancel/retry/replan/skip optional stages/restart; rollback means explicit compensating actions, not magic reversal. Pause stops new scheduling; cancel may not immediately terminate external work. Persist attempts and reconcile uncertain outcomes before retry.

Git: choose independent PRs, demand integration branch or stacked PRs in approved plan. Worker implementation branch/worktree per task, trace IDs, authorized identity, no destructive actions without approval. Revalidate changed commits or base; cross-repo delivery is coordinated, not atomic. Preserve developer local changes and unpublished work. Never direct push or unauthorized merge to stable branch.

Quality: evidence tied to commit, required criteria and independent review; classify Critical/High/Medium/Low/Info. Missing evidence means unverified. Baseline existing problems without permitting new regressions or mandatory security exceptions. Noncritical exceptions justified, authorized and audited. Delivery report: scope, decisions, agents/models, commits/PRs, gates, criteria evidence, findings, corrections, time/usage, limitations and merge/deploy instructions.

## Sequencing and ownership
AEK owns transitions, mandatory gates and correction budgets; executor owns session execution. v0.5 introduces minimum Git and quality ports/controls; use fake provider for unavailable controls, never bypass a real mandatory gate. v0.6 validates integrated real delivery. Define distinct Demand, Run, Stage, Task and Attempt transition specs (including failure, blocked, cancelled and unknown/reconciliation) before affected implementation; snapshot subworkflow version and resource bindings. Exact transition table is a refinement deliverable, not approved implementation yet.
