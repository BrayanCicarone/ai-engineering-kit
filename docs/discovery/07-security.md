# Discovery 07 — Security and permissions

Status: sanitized reconstruction of approved decisions, based on available decision records and conversation summaries; not a verbatim transcript. PO approved the reconstruction approach (D-08); exact source fidelity awaits PO attestation. Unknown original alternative wording is not reconstructed as fact.

## Approved direction
Default controlled autonomy. Read Only, Workspace Write, Controlled Autonomous, Privileged temporary, Custom. Allow/Ask/Deny distinct from enforcement. No global bypass, no agent self-authorization, no direct main or unauthorized production access. Worktrees not sandbox; fail closed or assisted low risk only.

## Requirements and traceability
- SEC-001: Least privilege and defense in depth.
- SEC-002: Central provider-independent policy engine separate from enforcement.
- SEC-003: Built-in and custom permission profiles.
- SEC-004: Granular operation/resource/argument permissions.
- SEC-005: Four-level inheritance.
- SEC-006: Lower levels cannot weaken mandatory policies.
- SEC-007: Scoped temporary and persistent approvals; high-risk actions cannot receive blanket approval.
- SEC-008: Configurable and verified isolation strategies; worktrees are not a security boundary.
- SEC-009: Secure secret storage and scoped credentials; never expose secrets in logs or prompts.
- SEC-010: Audit decisions and operations.
- SEC-011: External content untrusted; prevent prompt injection from granting authority.
- SEC-012: Kill switch at task/demand/project/workspace/global levels; report unconfirmed termination.
- SEC-013: Production access restricted and explicitly authorized.
- SEC-014: Workers cannot modify their own policies.
- SEC-015: Adapters declare actual security capabilities.
- SEC-016: Fail closed or assisted mode when protection is unavailable; no claim of secure autonomy without enforcement.
- SEC-017: Dependency and secret checks.

See [canonical requirements](../product/product-requirements.md), [decision history](../product/discovery-decisions.md), [scope and targets](../backlog/requirements-traceability.md). Post-audit amendments are recorded separately; do not infer historical wording from current scope.
