# Epics and progressive refinement

| Epic | Name | Target | Candidate scope |
| --- | --- | --- | --- |
| EP-01 | Foundation & Developer Experience | v0.1 | Discovery, ADRs, bootstrap, tooling, CI, boundaries, security and validation. |
| EP-02 | Resource & Skill Management | v0.2 | Canonical library, schemas, inheritance, synchronization, diff/backup, versions/import. |
| EP-03 | Project & Workspace Management | v0.3 | Local project registration, workspaces, repositories, discovery, effective configuration. |
| EP-04 | Demand Management | v0.3 | Lifecycle, criteria, dependencies, revisions, backlog synchronization. |
| EP-05 | MCP, CLI & API | v0.2 onward | Shared contracts, CLI, MCP, REST, parity, authenticated context. |
| EP-06 | Execution Providers | v0.4 | Execution contract, fake provider, AO capabilities, dispatch, reconcile, cancel. |
| EP-07 | Agent Management & Routing | v0.4 | Agents/models, roles, preferences, Advisor, routing, fallback, accounts. |
| EP-08 | Workflow Engine | v0.5 | Schema, validation, persistence, scheduler, parallel/conditional, approvals, retries, concurrent runs, snapshots, profiles. |
| EP-09 | Security & Policy Engine | v0.1 onward | Policy schema, inheritance, authorization, credentials, enforcement capability, approvals, audit, kill switch. |
| EP-10 | Quality Gates & Reviews | v0.5–0.6 | Gate contracts, checks, independent review, findings, corrections, criteria, baselines, integration. |
| EP-11 | Git & Delivery Management | v0.5–0.6 | Branches/worktrees, preserve local changes, adaptive integration, commits/PRs, conflicts, merge policy, reports, cleanup. |
| EP-12 | Integrations & Events | v0.3 onward | Events, outbox, GitHub Issues, reconciliation, MCP registry, notifications/webhooks. |
| EP-13 | Observability & Cost Management | v0.4 | Events/metrics, duration, tokens, quotas, costs, budgets, bottlenecks, performance, routing, queries. |
| EP-14 | Engineering Dashboard | v0.8 | Shell/design system, projects, backlog, live runs, approvals, agents, costs, quality, audit. |
| EP-15 | Visual Workflow Editor | v0.9 | Canvas, nodes, conditions, parallel/subworkflows, validation, profiles, versions, YAML import/export, publish. |
| EP-16 | Distribution & Release | v1.0 | Package/diagnostics, docs, recovery, security, concurrency, real provider/MCP validation, release. |

Foundation is the first detailed increment. Other epics are planning placeholders, not permission to execute. Cross-cutting security, tests, interface parity and observability begin as needed. Macro dependency: Foundation -> resources/projects/demands/execution adapters -> workflow engine -> quality/Git/router/observability -> dashboard -> visual editor -> release. Refine specific dependencies before Ready.

## Revised dependencies (D-01–D-03)
EP-02 requires minimal EP-05 (CLI/MCP) and EP-09 auth in v0.2; EP-04 requires EP-12 minimal events/sync v0.3; EP-05 requires EP-09 authorization; EP-08 requires EP-09, EP-12 and minimal EP-10/11 contracts/controls v0.5. EP-12/13 initial slice v0.3/v0.4; advanced agent/metrics v0.7. EP-14 requires authenticated REST/event contracts where needed. EP-09 begins threat model v0.1, authorization v0.2, operational controls by v0.4. No automatic execution from planning epics. See ROADMAP for exit gates.

## Foundation governance gates

See [GOV-08](../governance/08-validation.md) and [PD-01–PD-05](../governance/post-audit-decisions.md).

- G0 (#25) covers authorized governance bootstrap and equivalent-lab evidence. Coordinate #27 and #37, the #35 development subset, and applicable targeted #28/#29/#33 checks without closing product spikes.
- G1 gates #20 and agent implementation on evidence accepted for #25 and #37, including the applicable #35 development-credential subset and independent review isolation.
- G2 follows initial #20 bootstrap and #21/#22. Validate PD-02 mediation before #22 workflow implementation. Activate required checks only after the checks and trusted inputs are evidenced.
- G3 requires #28/#29/#33/#35 and other applicable product evidence. Separately, #35/#43 gate first authenticated product integration, including EP-12 GitHub sync. EP-09 owns future product broker and runtime controls. EP-16 retains human-only Foundation release authority.
