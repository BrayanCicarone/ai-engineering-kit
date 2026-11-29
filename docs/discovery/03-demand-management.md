# Discovery 03 — Demand management

Status: sanitized reconstruction of approved decisions, based on available decision records and conversation summaries; not a verbatim transcript. PO approved the reconstruction approach (D-08); exact source fidelity awaits PO attestation. Unknown original alternative wording is not reconstructed as fact.

## Approved direction
Demand types: Feature, Bug Fix, Refactoring, Architecture, Code Review, Security Audit, Technical Debt, Documentation, Research/Spike, Custom. Demand distinct from run/task; independent IDs, criteria and context. Lifecycle: Draft, Refining, Ready, Queued, In Progress, Blocked, Awaiting Approval, Completed, Cancelled. Run/attempt failure states to be specified; external sync ownership configurable.

## Requirements and traceability
- DEM-001: Built-in and custom demand types.
- DEM-002: Manual and AI-assisted refinement; already refined demands may bypass redundant refinement.
- DEM-003: Manual or policy-controlled automatic start.
- DEM-004: Dependencies within and across projects; detect cycles.
- DEM-005: Configurable concurrency, with independent context and state per run.
- DEM-006: Own backlog with configurable external synchronization.
- DEM-007: Version changes during execution and replan affected work.

See [canonical requirements](../product/product-requirements.md), [decision history](../product/discovery-decisions.md), [scope and targets](../backlog/requirements-traceability.md). Post-audit amendments are recorded separately; do not infer historical wording from current scope.
