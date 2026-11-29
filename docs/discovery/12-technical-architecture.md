# Discovery 12 — Technical architecture

Status: sanitized reconstruction of approved decisions, based on available decision records and conversation summaries; not a verbatim transcript. PO approved the reconstruction approach (D-08); exact source fidelity awaits PO attestation. Unknown original alternative wording is not reconstructed as fact.

## Approved direction
Local-first modular, TS/Node LTS/pnpm, SQLite/Drizzle, Zod, persistent daemon/scheduler, transactional outbox, ports/adapters, fake provider, Windows first, React/Vite/Tailwind/shadcn UI, Apache 2.0 and English docs. Complementary packages candidates, not accepted selections.

## Requirements and traceability
- ARC-001: TypeScript.
- ARC-002: Node.js LTS.
- ARC-003: pnpm workspace monorepo.
- ARC-004: Modular monolith.
- ARC-005: Pragmatic hexagonal architecture, DDD and Clean Architecture.
- ARC-006: Domain-oriented module boundaries.
- ARC-007: SQLite initial persistence.
- ARC-008: Future PostgreSQL adapter with migrations and tests.
- ARC-009: Drizzle ORM.
- ARC-010: Validated versioned schemas/contracts.
- ARC-011: Shared use cases for MCP, CLI, REST and UI.
- ARC-012: Incremental custom workflow engine.
- ARC-013: Persistent local daemon.
- ARC-014: Persistent scheduler.
- ARC-015: Domain events and transactional outbox.
- ARC-016: Checkpoints, idempotency, retry and reconciliation; no exactly-once assumption for external effects.
- ARC-017: Ports and adapters.
- ARC-018: Official Agent Orchestrator initial execution provider.
- ARC-019: Independent concurrent workflow runs.
- ARC-020: Local-first without mandatory external services.
- ARC-021: Authenticated local communication, least privilege.
- ARC-022: Unit, integration, contract, parity and E2E tests.
- ARC-023: Fake provider for CI; real-provider homologation separately opt-in.
- ARC-024: Installable versioned CLI.
- ARC-025: Windows first; progressive Linux/macOS support, portable adapters.
- ARC-026: React, Vite, Tailwind and shadcn/ui.
- ARC-027: English documentation, ADRs and public contracts.
- ARC-028: Apache 2.0 license.
- ARC-029: Pinned, checked, updateable dependencies.
- ARC-030: Extract services only when justified.

See [canonical requirements](../product/product-requirements.md), [decision history](../product/discovery-decisions.md), [scope and targets](../backlog/requirements-traceability.md). Post-audit amendments are recorded separately; do not infer historical wording from current scope.
