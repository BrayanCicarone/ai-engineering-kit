# Architecture overview

Local-first modular monolith, TypeScript, Node.js LTS, pnpm workspaces, SQLite with Drizzle, Zod contracts. React/Vite/Tailwind/shadcn UI are approved. Candidate complementary libraries (not accepted implementation choices): Fastify REST, MCP TypeScript SDK, Commander CLI, Vitest, Playwright, Pino; OpenTelemetry for later evaluation. GitHub Actions is planned for Foundation; YAML/JSON concrete serialization is subject to refinement. Pin versions at bootstrap; no dependency is installed by this documentation PR.

Interfaces (CLI, MCP, REST, UI) -> shared authenticated application use cases -> domain invariants -> ports -> infrastructure adapters. Keep domain independent of vendor frameworks and transport. Use pragmatic DDD; no empty packages or unnecessary CRUD abstractions.

Daemon owns scheduling and shared persistent state as sole writer; land before shared multi-process persistence (v0.2 if required, operational v0.3). SQLite persists durable runs and external-effect transactional outbox. IPC and MCP transport candidates require S-03/S-04 validation; stdio is not a human approval mechanism. No mandatory Docker, Redis, PostgreSQL or remote service. Future PostgreSQL requires dedicated adapter/migrations/tests.

Proposed layout: apps/cli, daemon, mcp-server, api, web; packages/core, contracts, workflow-engine, persistence, adapters, security, observability, resource-manager, testing; resources/workflows, profiles, agents, skills, rules, policies, templates. Create packages only when needed.

Domain model: optional Workspace -> Project -> Repository(s); Demand with revisions and dependencies; Workflow Definition/Version -> Workflow Run -> Stage Run -> Task -> Attempt -> Agent Session; snapshots of configuration/resources; approvals, quality findings/evidence, artifacts, Git references, audit events and metrics. Demand and run lifecycle are distinct. A rerun preserves previous history.

Workflow engine: compile versioned YAML/JSON into validated dependency graph; bounded loops and conditional stages; persist transition and dispatch intent before side effects; record external session ID, reconcile ambiguous dispatch before retry, lock/lease scheduling and backoff. Unknown state is not success. No exactly-once external guarantee. Independent runs within the same project use separate context and worker sessions; actual AO capability must be validated.

Adapter contracts: capability discovery, project mapping, session creation, dispatch, status/event monitoring, cancellation and reconciliation. Declare unsupported controls explicitly. Use documented interfaces; fake provider for deterministic CI. Git local and hosting provider operations are separate ports.

Storage: AEK_DATA_DIR config/database/resources/artifacts/logs/backups/cache; repo .aek/ contains shared project configuration, policies and workflow definitions only. Provider-specific directories are generated safely with diff/backup and manifests. Secrets remain in secure stores. Effective policies and snapshots protected from workers.

Testing: unit invariants; SQLite integration; adapter contract tests; parity tests; workflow/recovery/security tests; Playwright E2E; explicit real-agent homologation outside paid-agent-free CI. Windows first; platform paths, processes, IPC and credential mechanisms abstracted for Linux/macOS.

AEK is authoritative for workflow decisions; AO is a session executor. Verify effective settings that would allow competing auto-fix, review, merge or bypass; restrict or block unsupported controls. One effective-configuration resolver with mandatory deny precedence; task-level budget is execution scope, not a fifth configuration inheritance level. State-machine specs and subworkflow snapshot bindings are required before related implementation. See proposed ADR-017–024.
