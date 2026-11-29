# Discovery 10 — Integrations and MCP

Status: sanitized reconstruction of approved decisions, based on available decision records and conversation summaries; not a verbatim transcript. PO approved the reconstruction approach (D-08); exact source fidelity awaits PO attestation. Unknown original alternative wording is not reconstructed as fact.

## Approved direction
MCP server incoming, client outgoing; business operations share cases/auth/audit across interfaces. GitHub Issues initial bridge; official AO adapter. No unauthenticated local endpoint exposed. Outsider issue creation never authorizes privileged execution.

## Requirements and traceability
- INT-001: Decoupled integration adapters.
- INT-002: Native MCP server for external agents.
- INT-003: MCP client for external servers.
- INT-004: UI/MCP/CLI/API share use cases, authorization and business rules; MCP first-class.
- INT-005: Versioned documented REST API.
- INT-006: GitHub first backlog and code integration.
- INT-007: Configurable bidirectional synchronization with deduplication/conflict handling.
- INT-008: Official Agent Orchestrator first, no fork.
- INT-009: Detect adapter version and capabilities.
- INT-010: Central MCP registry.
- INT-011: Selective MCP distribution by agent, role and project.
- INT-012: Domain-event architecture.
- INT-013: Authenticated inbound/outbound webhooks.
- INT-014: Configurable notification channels.
- INT-015: Shared authentication, authorization and auditing.
- INT-016: Future SDK and community extensions.
- INT-017: Retry, idempotency and reconciliation.
- INT-018: Local first, remote-ready; do not expose local unauthenticated APIs.
- INT-019: Authenticated human approvals through integrations; agent assertion insufficient.
- INT-020: Public versioned contracts.

See [canonical requirements](../product/product-requirements.md), [decision history](../product/discovery-decisions.md), [scope and targets](../backlog/requirements-traceability.md). Post-audit amendments are recorded separately; do not infer historical wording from current scope.
