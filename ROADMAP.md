# Roadmap — expanded MVP (post-audit)
Approved Discovery 14 and D-01–D-09. Ten release targets, not dates. Gates are prerequisites, not optional promises. All scope remains subject to progressive refinement and the approved expanded MVP.

| Version | Deliverable | Exit gate / dependency |
| --- | --- | --- |
| v0.1.0 | Foundation: discovery, ADRs, minimal monorepo, CI, threat model, repository governance and identity plan | Reviewed baseline; required protection and distinct automation identity proven before agent implementation; record security gaps; approve scope before coding |
| v0.2.0 | Resource Management + initial CLI and MCP, shared contracts, basic auth and persistence | S-02/S-04 before relevant auth/MCP operations; S-03 before shared persistence; safe sync/diff/backup and parity tests. No concurrent direct database writers |
| v0.3.0 | Project & Demand Management, daemon operational, SQLite, identity/scopes, dependency state, minimal event/outbox and GitHub backlog sync | S-03 and state/config specs; single daemon writer for shared state; authenticated use cases, dedupe/reconcile and parity |
| v0.4.0 | Execution & Agent Management, fake provider, AO adapter, operational Policy Engine, audit, kill switch, scoped credentials, initial events/metrics | S-01/S-06/S-08; capability verification, security gate, no unverified autonomous real agents; S-07 initial telemetry |
| v0.5.0 | Workflow Engine, persistence/recovery, human approvals, minimal Git and quality contracts/controls | S-05; S-02 before approval; fake scenarios for unavailable controls, no real delivery bypass; independent runs and failure recovery demonstrated |
| v0.6.0 | Quality & Delivery, independent reviews, Git integration, criteria evidence/reports | Integrated validation, required gates and human merge; dogfooding only if safety and real delivery verified |
| v0.7.0 | Advanced Agent Management, accounts, quotas, cost and adaptive routing | S-07; provenance/unknown values, eligibility and budget policies |
| v0.8.0 | Engineering Dashboard, authenticated REST/events where needed | Shared use cases and MCP parity; UI-specific presentation exempt; real approval mechanism only if validated |
| v0.9.0 | Visual Workflow Editor | S-09; round-trip validation, immutable publication and shared declarative schema |
| v1.0.0 | Expanded MVP Release | Install/recovery/security/concurrency/real provider homologation, documented MCP connectivity or blocker, independent review and human approval |

REST is added when an accepted consumer requires it (no duplicate business logic); minimal contracts from v0.2. Security, tests, interface parity and observability are cross-cutting. The [traceability matrix](docs/backlog/requirements-traceability.md) maps targets; partial scopes require refinement. No native milestone is implied by this file.
