# Product requirements — approved discovery baseline

Status: approved product direction; not a claim of implemented capabilities. IDs are stable. MVP scope is defined separately; requirements outside the expanded MVP remain roadmap capabilities. All examples are generic. Decisions below are concise normalized English descriptions of the approved requirement tables.

## Project management

- **PRJ-001** — Optional workspaces; standalone projects remain supported.
- **PRJ-002** — Configuration inheritance: global > workspace > project > demand; mandatory policies cannot be weakened.
- **PRJ-003** — Support monorepo and multirepo projects.
- **PRJ-004** — Manual and intelligent onboarding, with approval before modifications.
- **PRJ-005** — Local projects first; remote execution is a future capability.

## Demand management

- **DEM-001** — Built-in and custom demand types.
- **DEM-002** — Manual and AI-assisted refinement; already refined demands may bypass redundant refinement.
- **DEM-003** — Manual or policy-controlled automatic start.
- **DEM-004** — Dependencies within and across projects; detect cycles.
- **DEM-005** — Configurable concurrency, with independent context and state per run.
- **DEM-006** — Own backlog with configurable external synchronization.
- **DEM-007** — Version changes during execution and replan affected work.

## Workflow engine

- **WFL-001** — Hybrid execution: deterministic mandatory transitions and bounded AI decisions.
- **WFL-002** — Built-in and custom workflows with import/export.
- **WFL-003** — Built-in Quick, Standard, Advanced and custom profiles.
- **WFL-004** — Published immutable versions and execution snapshots; critical security revocations override snapshots.
- **WFL-005** — Sequential, parallel, conditional, bounded loops and subworkflows.
- **WFL-006** — Configurable retries/backoff, replanning and human escalation.
- **WFL-007** — Persistent state and restart recovery/reconciliation.
- **WFL-008** — Declarative schema and visual editor.
- **WFL-009** — AI may propose new tasks and replans within policy; no unilateral removal of gates.

## Agents, models and roles

- **AGT-001** — Open provider adapter architecture.
- **AGT-002** — Existing authorized subscriptions and optional API credentials; honor provider constraints.
- **AGT-003** — Built-in and custom roles.
- **AGT-004** — Dynamic configurable role-to-model mapping.
- **AGT-005** — Manual, fixed and intelligent routing.
- **AGT-006** — Policy-controlled automatic or manual fallback; checkpoint transfer, never bypass a denial.
- **AGT-007** — Native and external cross-provider Advisor.
- **AGT-008** — Native subagents and AEK-managed delegation.
- **AGT-009** — Multiple authorized accounts per provider.
- **AGT-010** — Configurable usage limits and budgets.
- **AGT-011** — Historical performance informs routing.
- **AGT-012** — Independent reviewer separate from implementer.
- **AGT-013** — Four-level configuration inheritance.

## Resources and shared context

- **SKL-001** — Canonical provider-independent library.
- **SKL-002** — Built-in, custom and external resources.
- **SKL-003** — Automated distribution through capability-aware adapters.
- **SKL-004** — Global/workspace/project/demand inheritance.
- **SKL-005** — Immutable versions and execution snapshots.
- **SKL-006** — Selective, intelligent, configurable context loading; mandatory policies always apply.
- **SKL-007** — Persistent structured shared context per run.
- **SKL-008** — Task, run, project and global memory, isolated by authorization.
- **SKL-009** — Diff, backup, rollback and conflict resolution.
- **SKL-010** — Preserve pre-existing user configuration; never silently overwrite.
- **SKL-011** — Future community marketplace.
- **SKL-012** — Review and authorize external resources as untrusted content.
- **SKL-013** — Import and export.
- **SKL-014** — Track origin and version of each resource.

## Security

- **SEC-001** — Least privilege and defense in depth.
- **SEC-002** — Central provider-independent policy engine separate from enforcement.
- **SEC-003** — Built-in and custom permission profiles.
- **SEC-004** — Granular operation/resource/argument permissions.
- **SEC-005** — Four-level inheritance.
- **SEC-006** — Lower levels cannot weaken mandatory policies.
- **SEC-007** — Scoped temporary and persistent approvals; high-risk actions cannot receive blanket approval.
- **SEC-008** — Configurable and verified isolation strategies; worktrees are not a security boundary.
- **SEC-009** — Secure secret storage and scoped credentials; never expose secrets in logs or prompts.
- **SEC-010** — Audit decisions and operations.
- **SEC-011** — External content untrusted; prevent prompt injection from granting authority.
- **SEC-012** — Kill switch at task/demand/project/workspace/global levels; report unconfirmed termination.
- **SEC-013** — Production access restricted and explicitly authorized.
- **SEC-014** — Workers cannot modify their own policies.
- **SEC-015** — Adapters declare actual security capabilities.
- **SEC-016** — Fail closed or assisted mode when protection is unavailable; no claim of secure autonomy without enforcement.
- **SEC-017** — Dependency and secret checks.

## Quality and review

- **QLT-001** — Built-in and custom quality gates.
- **QLT-002** — Configurable per project, workflow and profile.
- **QLT-003** — Independent reviews; implementer is not sole reviewer.
- **QLT-004** — Cross-provider review preferred, configurable.
- **QLT-005** — Configurable multi-reviewer support.
- **QLT-006** — Critical, High, Medium, Low, Info severity.
- **QLT-007** — Bounded automatic correction cycles (Quick 1, Standard 2, Advanced 3 proposed defaults).
- **QLT-008** — Mandatory combined validation for multiple workers.
- **QLT-009** — Automated and agent-assisted functional tests.
- **QLT-010** — Acceptance criteria linked to verifiable evidence.
- **QLT-011** — External CI/CD integration.
- **QLT-012** — Quality baseline for legacy projects; no new regressions; mandatory security remains enforced.
- **QLT-013** — Evidence required for gate approval; unknown is not passed.
- **QLT-014** — Revalidate affected gates when approved commits change.
- **QLT-015** — Persistent standardized delivery reports.
- **QLT-016** — Authorized, justified and audited noncritical exceptions; no mandatory-security waiver.
- **QLT-017** — Human approval and mandatory gates before merge.
- **QLT-018** — Track nonblocking findings as technical debt.
- **QLT-019** — Stack-independent tool integrations.

## Git and delivery

- **GIT-001** — Multiple built-in/custom branching strategies.
- **GIT-002** — Branch and worktree per implementation task.
- **GIT-003** — Demand integration branch when needed.
- **GIT-004** — Configurable traceable branch naming.
- **GIT-005** — Independent, grouped and stacked PRs.
- **GIT-006** — Proactive conflict detection and assisted resolution.
- **GIT-007** — Coordinated multirepo delivery; no atomic cross-repo merge guarantee.
- **GIT-008** — Configurable commit conventions and traceability.
- **GIT-009** — Preserve explicitly authorized Git identity.
- **GIT-010** — Prohibit bypassing mandatory hooks.
- **GIT-011** — Standard PR templates and evidence.
- **GIT-012** — Detect base branch changes.
- **GIT-013** — Revalidate relevant changes to approved commits.
- **GIT-014** — Human approval mandatory for merge into main/stable branch.
- **GIT-015** — Integrate provider branch protection.
- **GIT-016** — Safe configurable cleanup; preserve uncommitted/unpublished work.
- **GIT-017** — Persistent history independent of worktrees.
- **GIT-018** — Extensible Git provider adapters.
- **GIT-019** — GitHub first.
- **GIT-020** — Preserve developer local modifications; no reset/stash/discard without approval.
- **GIT-021** — Checkpoints and controlled compensating actions.
- **GIT-022** — Keep stable branch healthy; block direct push and force push by default.

## Integrations and MCP

- **INT-001** — Decoupled integration adapters.
- **INT-002** — Native MCP server for external agents.
- **INT-003** — MCP client for external servers.
- **INT-004** — UI/MCP/CLI/API share use cases, authorization and business rules; MCP first-class.
- **INT-005** — Versioned documented REST API.
- **INT-006** — GitHub first backlog and code integration.
- **INT-007** — Configurable bidirectional synchronization with deduplication/conflict handling.
- **INT-008** — Official Agent Orchestrator first, no fork.
- **INT-009** — Detect adapter version and capabilities.
- **INT-010** — Central MCP registry.
- **INT-011** — Selective MCP distribution by agent, role and project.
- **INT-012** — Domain-event architecture.
- **INT-013** — Authenticated inbound/outbound webhooks.
- **INT-014** — Configurable notification channels.
- **INT-015** — Shared authentication, authorization and auditing.
- **INT-016** — Future SDK and community extensions.
- **INT-017** — Retry, idempotency and reconciliation.
- **INT-018** — Local first, remote-ready; do not expose local unauthenticated APIs.
- **INT-019** — Authenticated human approvals through integrations; agent assertion insufficient.
- **INT-020** — Public versioned contracts.

## Observability and consumption

- **OBS-001** — Central provider-independent observability.
- **OBS-002** — Account, quota and reset monitoring when available.
- **OBS-003** — Detailed tokens including cache; avoid double counting.
- **OBS-004** — Agent, Advisor, subagent, task and run granularity when available.
- **OBS-005** — Separate actual charges, subscription, allocated and estimated cost.
- **OBS-006** — Configurable budgets at global/workspace/project/demand/task levels.
- **OBS-007** — Concurrency and capacity monitoring.
- **OBS-008** — Historical performance by agent/model/task.
- **OBS-009** — Link quality gate outcomes.
- **OBS-010** — Identify waiting, interruptions and bottlenecks; distinguish wall clock and summed agent time.
- **OBS-011** — End-to-end execution tracing.
- **OBS-012** — Source, timestamp, unit and reliability for each metric.
- **OBS-013** — Missing data is unknown, not zero.
- **OBS-014** — Metrics-assisted routing within policies.
- **OBS-015** — Explain and audit routing decisions.
- **OBS-016** — Configurable alerts via domain events.
- **OBS-017** — Consolidated dashboard and filters.
- **OBS-018** — Local-first; external telemetry opt-in.
- **OBS-019** — Configurable retention, export and audit; redact secrets.
- **OBS-020** — Extensible external observability integrations.
- **OBS-021** — Contextualize comparisons by task complexity/type and sufficient samples.
- **OBS-022** — Consumption projections with uncertainty.

## Technical architecture

- **ARC-001** — TypeScript.
- **ARC-002** — Node.js LTS.
- **ARC-003** — pnpm workspace monorepo.
- **ARC-004** — Modular monolith.
- **ARC-005** — Pragmatic hexagonal architecture, DDD and Clean Architecture.
- **ARC-006** — Domain-oriented module boundaries.
- **ARC-007** — SQLite initial persistence.
- **ARC-008** — Future PostgreSQL adapter with migrations and tests.
- **ARC-009** — Drizzle ORM.
- **ARC-010** — Validated versioned schemas/contracts.
- **ARC-011** — Shared use cases for MCP, CLI, REST and UI.
- **ARC-012** — Incremental custom workflow engine.
- **ARC-013** — Persistent local daemon.
- **ARC-014** — Persistent scheduler.
- **ARC-015** — Domain events and transactional outbox.
- **ARC-016** — Checkpoints, idempotency, retry and reconciliation; no exactly-once assumption for external effects.
- **ARC-017** — Ports and adapters.
- **ARC-018** — Official Agent Orchestrator initial execution provider.
- **ARC-019** — Independent concurrent workflow runs.
- **ARC-020** — Local-first without mandatory external services.
- **ARC-021** — Authenticated local communication, least privilege.
- **ARC-022** — Unit, integration, contract, parity and E2E tests.
- **ARC-023** — Fake provider for CI; real-provider homologation separately opt-in.
- **ARC-024** — Installable versioned CLI.
- **ARC-025** — Windows first; progressive Linux/macOS support, portable adapters.
- **ARC-026** — React, Vite, Tailwind and shadcn/ui.
- **ARC-027** — English documentation, ADRs and public contracts.
- **ARC-028** — Apache 2.0 license.
- **ARC-029** — Pinned, checked, updateable dependencies.
- **ARC-030** — Extract services only when justified.

## Expanded MVP

- **MVP-001** — Historical original: seven incremental milestones. Superseded for release sequencing by MVP-017 (Discovery 14); retained for history.
- **MVP-002** — CLI and MCP initial operational interfaces; REST/UI evolve on shared use cases.
- **MVP-003** — Official Agent Orchestrator executor.
- **MVP-004** — Feature Development first workflow.
- **MVP-005** — Quick, Standard and Advanced profiles.
- **MVP-006** — Initial skills and roles library.
- **MVP-007** — SQLite persistence.
- **MVP-008** — Hybrid engine with mandatory stages enforced.
- **MVP-009** — Independent concurrent demands; real adapter scenario requires validation.
- **MVP-010** — Quality gates and independent reviews.
- **MVP-011** — Human approvals and minimum security controls.
- **MVP-012** — GitHub first Git provider.
- **MVP-013** — Historical original: dashboard and visual workflow editor excluded from the functional MVP. Superseded by MVP-018 and MVP-019 after selection of expanded MVP; retained for history.
- **MVP-014** — Homologate in a disposable low-risk lab.
- **MVP-015** — No fork of Agent Orchestrator.
- **MVP-016** — Public open source.

## Approved operating defaults

- Agent Router: autonomy controlled by policies.
- Learning: intelligent, policy-controlled; durable knowledge changes require human approval or explicit authorized policy.
- Security: controlled autonomy, no global bypass.
- Quality: adaptive controlled; mandatory gates and critical findings block delivery.
- Git: adaptive controlled integration, selected in planning.
- MCP: first-class interface.
- Observability: adaptive controlled.
- Infrastructure: local-first modular.
- MVP: expanded; backlog: progressive refinement.

## Post-audit and expanded-scope records

- **MVP-017** — Ten incremental milestones through v1.0, approved in Discovery 14; sequencing revised by D-01–D-03.
- **MVP-018** — Engineering Dashboard included before v1.0.
- **MVP-019** — Visual Workflow Editor included before v1.0.
- **MVP-020** — Advanced agent/account management and adaptive routing included before v1.0.
- **MVP-021** — Advanced available quota, cost and metrics management included before v1.0.

## Normative operating decisions

- **DEF-001** — Controlled autonomy is the default; no global permission bypass, including during recovery.
- **DEF-002** — Policy-controlled learning; durable knowledge updates require authorized approval or explicit policy.
- **DEF-003** — Dogfooding only after applicable real-delivery safety and quality gates; target v0.6 or later.
- **DEF-004** — Policy-controlled agent routing; permissions and eligibility cannot be bypassed.
- **DEF-005** — Adaptive controlled quality; critical/high findings and mandatory gates block delivery.
- **DEF-006** — Adaptive controlled Git integration; choose strategy at planning, human merge approval.
- **DEF-007** — Adaptive controlled observability; provenance, missing data unknown and explainable choices.
- **DEF-008** — Progressive backlog refinement; planning epics are not execution authorization.
- **DEF-009** — Zod for validated schemas, as recorded in Discovery 12; pin compatible version at refinement.
- **DEF-010** — AEK owns workflow decisions; executor owns session execution only. Verify or block competing autonomy controls (D-02/D-03).
- **DEF-011** — Human and agent identities must be effectively separated; prove approval provenance before accepting approvals (D-05/D-09).
- **DEF-012** — CLI and MCP expose initial business operations together from v0.2, through shared authorized use cases (D-01).

## Governance clarification (GOV-05, R-01)

For DEF-005 and QLT-016, CRITICAL and HIGH findings always block delivery until corrected and revalidated; no exception to mandatory gates. Authorized, justified and audited exceptions are limited to MEDIUM/LOW, consistent with GOV-REV-005/006. This approved clarification controls earlier ambiguous operating-default wording; existing requirement IDs and historical text are retained. See [review policy](../governance/05-reviews-approval-merge.md).
