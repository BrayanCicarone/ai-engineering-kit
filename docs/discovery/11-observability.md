# Discovery 11 — Observability

Status: sanitized reconstruction of approved decisions, based on available decision records and conversation summaries; not a verbatim transcript. PO approved the reconstruction approach (D-08); exact source fidelity awaits PO attestation. Unknown original alternative wording is not reconstructed as fact.

## Approved direction
Adaptive controlled observability. Subscription vs actual API vs estimated API vs allocated vs infrastructure costs; wall clock vs summed active and wait; provenance/uncertainty; unknown not zero. No false hard cap if unavailable.

## Requirements and traceability
- OBS-001: Central provider-independent observability.
- OBS-002: Account, quota and reset monitoring when available.
- OBS-003: Detailed tokens including cache; avoid double counting.
- OBS-004: Agent, Advisor, subagent, task and run granularity when available.
- OBS-005: Separate actual charges, subscription, allocated and estimated cost.
- OBS-006: Configurable budgets at global/workspace/project/demand/task levels.
- OBS-007: Concurrency and capacity monitoring.
- OBS-008: Historical performance by agent/model/task.
- OBS-009: Link quality gate outcomes.
- OBS-010: Identify waiting, interruptions and bottlenecks; distinguish wall clock and summed agent time.
- OBS-011: End-to-end execution tracing.
- OBS-012: Source, timestamp, unit and reliability for each metric.
- OBS-013: Missing data is unknown, not zero.
- OBS-014: Metrics-assisted routing within policies.
- OBS-015: Explain and audit routing decisions.
- OBS-016: Configurable alerts via domain events.
- OBS-017: Consolidated dashboard and filters.
- OBS-018: Local-first; external telemetry opt-in.
- OBS-019: Configurable retention, export and audit; redact secrets.
- OBS-020: Extensible external observability integrations.
- OBS-021: Contextualize comparisons by task complexity/type and sufficient samples.
- OBS-022: Consumption projections with uncertainty.

See [canonical requirements](../product/product-requirements.md), [decision history](../product/discovery-decisions.md), [scope and targets](../backlog/requirements-traceability.md). Post-audit amendments are recorded separately; do not infer historical wording from current scope.
