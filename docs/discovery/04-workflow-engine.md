# Discovery 04 — Workflow engine

Status: sanitized reconstruction of approved decisions, based on available decision records and conversation summaries; not a verbatim transcript. PO approved the reconstruction approach (D-08); exact source fidelity awaits PO attestation. Unknown original alternative wording is not reconstructed as fact.

## Approved direction
Hybrid deterministic gates + AI proposals. Stage types: agent task, parallel, sequential, condition, human approval, AI review, command, quality gate, subworkflow, wait event, integration, artifact and bounded loop. Quick/Standard/Advanced/custom; state persistence, bounded retry, explicit compensation, no blind retries.

## Requirements and traceability
- WFL-001: Hybrid execution: deterministic mandatory transitions and bounded AI decisions.
- WFL-002: Built-in and custom workflows with import/export.
- WFL-003: Built-in Quick, Standard, Advanced and custom profiles.
- WFL-004: Published immutable versions and execution snapshots; critical security revocations override snapshots.
- WFL-005: Sequential, parallel, conditional, bounded loops and subworkflows.
- WFL-006: Configurable retries/backoff, replanning and human escalation.
- WFL-007: Persistent state and restart recovery/reconciliation.
- WFL-008: Declarative schema and visual editor.
- WFL-009: AI may propose new tasks and replans within policy; no unilateral removal of gates.

See [canonical requirements](../product/product-requirements.md), [decision history](../product/discovery-decisions.md), [scope and targets](../backlog/requirements-traceability.md). Post-audit amendments are recorded separately; do not infer historical wording from current scope.
