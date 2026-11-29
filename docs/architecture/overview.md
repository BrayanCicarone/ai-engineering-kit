# Architecture overview

Local-first modular monolith, TypeScript, Node.js LTS, pnpm workspaces, SQLite with Drizzle, Zod contracts. Fastify REST when needed, MCP TypeScript SDK, Commander CLI, React/Vite/Tailwind/shadcn UI, Vitest, Playwright, Pino, progressive OpenTelemetry, GitHub Actions. Pin versions at bootstrap; no dependency is installed by this documentation PR.

Interfaces (CLI, MCP, REST, UI) -> shared authenticated application use cases -> domain invariants -> ports -> infrastructure adapters. Keep domain independent of vendor frameworks and transport. Use pragmatic DDD; no empty packages or unnecessary CRUD abstractions.

Daemon owns scheduling and state, SQLite persists durable runs and transactional outbox; local IPC or authenticated loopback, MCP stdio initially. No mandatory Docker, Redis, PostgreSQL or remote service. Future PostgreSQL requires dedicated adapter/migrations/tests.

Proposed layout: apps/cli, daemon, mcp-server, api, web; packages/core, contracts, workflow-engine, persistence, adapters, security, observability, resource-manager, testing; resources/workflows, profiles, agents, skills, rules, policies, templates. Create packages only when needed.

Domain model: optional Workspace -> Project -> Repository(s); Demand with revisions and dependencies; Workflow Definition/Version -> Workflow Run -> Stage Run -> Task -> Attempt -> Agent Session; snapshots of configuration/resources; approvals, quality findings/evidence, artifacts, Git references, audit events and metrics. Demand and run lifecycle are distinct. A rerun preserves previous history.

Workflow engine: compile versioned YAML/JSON into validated dependency graph; bounded loops and conditional stages; persist transition and dispatch intent before side effects; record external session ID, reconcile ambiguous dispatch before retry, lock/lease scheduling and backoff. Unknown state is not success. No exactly-once external guarantee. Independent runs within the same project use separate context and worker sessions; actual AO capability must be validated.

Adapter contracts: capability discovery, project mapping, session creation, dispatch, status/event monitoring, cancellation and reconciliation. Declare unsupported controls explicitly. Use documented interfaces; fake provider for deterministic CI. Git local and hosting provider operations are separate ports.

Storage: AEK_DATA_DIR config/database/resources/artifacts/logs/backups/cache; repo .aek/ contains shared project configuration, policies and workflow definitions only. Provider-specific directories are generated safely with diff/backup and manifests. Secrets remain in secure stores. Effective policies and snapshots protected from workers.

Testing: unit invariants; SQLite integration; adapter contract tests; parity tests; workflow/recovery/security tests; Playwright E2E; explicit real-agent homologation outside paid-agent-free CI. Windows first; platform paths, processes, IPC and credential mechanisms abstracted for Linux/macOS.
