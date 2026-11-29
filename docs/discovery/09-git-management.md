# Discovery 09 — Git and delivery

Status: sanitized reconstruction of approved decisions, based on available decision records and conversation summaries; not a verbatim transcript. PO approved the reconstruction approach (D-08); exact source fidelity awaits PO attestation. Unknown original alternative wording is not reconstructed as fact.

## Approved direction
Adaptive controlled integration, independent/grouped/stacked PRs, branch/worktree per task, integration branch when needed; preserve identities, hooks, local changes and unpublished work. Human merge. Multirepo not atomic.

## Requirements and traceability
- GIT-001: Multiple built-in/custom branching strategies.
- GIT-002: Branch and worktree per implementation task.
- GIT-003: Demand integration branch when needed.
- GIT-004: Configurable traceable branch naming.
- GIT-005: Independent, grouped and stacked PRs.
- GIT-006: Proactive conflict detection and assisted resolution.
- GIT-007: Coordinated multirepo delivery; no atomic cross-repo merge guarantee.
- GIT-008: Configurable commit conventions and traceability.
- GIT-009: Preserve explicitly authorized Git identity.
- GIT-010: Prohibit bypassing mandatory hooks.
- GIT-011: Standard PR templates and evidence.
- GIT-012: Detect base branch changes.
- GIT-013: Revalidate relevant changes to approved commits.
- GIT-014: Human approval mandatory for merge into main/stable branch.
- GIT-015: Integrate provider branch protection.
- GIT-016: Safe configurable cleanup; preserve uncommitted/unpublished work.
- GIT-017: Persistent history independent of worktrees.
- GIT-018: Extensible Git provider adapters.
- GIT-019: GitHub first.
- GIT-020: Preserve developer local modifications; no reset/stash/discard without approval.
- GIT-021: Checkpoints and controlled compensating actions.
- GIT-022: Keep stable branch healthy; block direct push and force push by default.

See [canonical requirements](../product/product-requirements.md), [decision history](../product/discovery-decisions.md), [scope and targets](../backlog/requirements-traceability.md). Post-audit amendments are recorded separately; do not infer historical wording from current scope.
