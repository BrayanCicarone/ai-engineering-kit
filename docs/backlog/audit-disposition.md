# Post-audit disposition

D-01–D-09 approved by Product Owner. Original audit covered 37 findings (0 critical, 9 high, 18 medium, 5 low, 5 info per register). This is a correction plan and evidence index, not independent revalidation. Use the register IDs, not inconsistent narrative references. PR #2 delivers documentation for #18/#19; closure only after independent review and PO acceptance/attestation.

| Finding | Treatment / remaining gate |
| --- | --- |
| F-01 | Expanded accepted ADRs and template; re-review #19. |
| F-02 | CLI/MCP v0.2; ADR-005 and roadmap. |
| F-03 | Threat model and operational policy/audit/kill switch scheduled; real implementation pending. |
| F-04 | Distinct identities required; S-02, proposed ADR-019; unresolved mechanism. |
| F-05 | Sole daemon writer and prerequisite; S-03, ADR-017/018 proposed. |
| F-06 | AEK control plane and executor capability verification; S-01/S-06, ADR-020. |
| F-07 | Governance #25 pending actual protection and automation identity; blocks agent code. |
| F-08 | Sanitized discovery and source limitations; PO attestation still needed. |
| F-09 | DEF IDs and normative defaults. |
| F-10 | Per-ID traceability with ADR context; review mapping accuracy. |
| F-11 | Complementary stack candidates; proposed ADR-022. |
| F-12 | Scope/target matrix; partial/later boundaries to confirm at refinement. |
| F-13 | Historical MVP-001/013 superseded, MVP-017–021 new. |
| F-14 | Roadmap dependencies and early events/metrics/REST consumer. |
| F-15 | Glossary and discovery records. |
| F-16 | State model refinement before affected modules. |
| F-17 | S-05 build-vs-embed; ADR-007. |
| F-18 | One resolver; task budget execution scope. |
| F-19 | Capability classification, lab limitations. |
| F-20 | Epic dependencies/outcomes refine progressively. |
| F-21 | PR delivers #18/#19 documentation, no auto closure. |
| F-22 | S-04 before v0.2; transport hypothesis. |
| F-23 | S-01 dedupe hypothesis/reconciliation. |
| F-24 | v0.5 minimum controls, v0.6 real delivery. |
| F-25 | Per-milestone exit gates and scope mapping. |
| F-26 | Assisted mode/low-risk definitions; S-06 evidence. |
| F-27 | S-01 supported version and adapter tests. |
| F-28 | Commit identity metadata: future noreply configuration; do not rewrite history without separate approval. |
| F-29 | README navigation. |
| F-30 | Ready prerequisites and parity scope. |
| F-31 | Business versus presentation parity definition. |
| F-32 | Use actual issue links during refinement. |
| F-33 | LICENSE/templates/CI/native milestones/labels pending Foundation. |
| F-34 | Vendor-neutral roles retained. |
| F-35 | Sanitized public docs, independent review pending. |
| F-36 | No implementation claimed. |
| F-37 | Guidance not enforcement. |

## Technical investigation issue index

- S-01: [#28](https://github.com/BrayanCicarone/ai-engineering-kit/issues/28) — Executor control plane
- S-02: [#29](https://github.com/BrayanCicarone/ai-engineering-kit/issues/29) — Human approval identity
- S-03: [#30](https://github.com/BrayanCicarone/ai-engineering-kit/issues/30) — Daemon/IPC/SQLite
- S-04: [#31](https://github.com/BrayanCicarone/ai-engineering-kit/issues/31) — MCP transport
- S-05: [#32](https://github.com/BrayanCicarone/ai-engineering-kit/issues/32) — Engine build-vs-embed
- S-06: [#33](https://github.com/BrayanCicarone/ai-engineering-kit/issues/33) — Enforcement matrix
- S-07: [#34](https://github.com/BrayanCicarone/ai-engineering-kit/issues/34) — Telemetry availability
- S-08: [#35](https://github.com/BrayanCicarone/ai-engineering-kit/issues/35) — Credential storage
- S-09: [#36](https://github.com/BrayanCicarone/ai-engineering-kit/issues/36) — Editor round-trip
- [#37](https://github.com/BrayanCicarone/ai-engineering-kit/issues/37) — Foundation threat model and readiness gates.
