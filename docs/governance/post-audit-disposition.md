# PR #48 audit disposition

Source: `AEK-governance-audit-PR48.md`, §§15–19, dated 2026-11-29. Audited head `72720bf9f7d4e26c00e7674d00f0094020e49b2d`, base `f03ab7af5007c718967a5075a908dbf41af5557e`. Severity distribution: 0 CRITICAL, 5 HIGH, 9 MEDIUM, 5 LOW, 5 INFO.

The dispositions document the planned treatment. Operational verification and independent review remain pending. Findings that block execution, including all five HIGH findings, retain their applicable gates.

| Finding | Severity | Audit finding | Gate / target | Owner or decision | Documented disposition |
| --- | --- | --- | --- | --- | --- |
| GA-01 | HIGH | Human-only merge and tag authority depend on an unverified admin bypass on a user-owned repo | G0 lab → G1 | PD-04 and GOV-04 | Prioritize TP-01/12/17/20 and pair with T-21/23/28/30. Verify owner type, exact actors and overlapping rulesets. Apply the conditional Organization decision on an owner-type failure. |
| GA-02 | HIGH | Workflow changes deadlock for a sole maintainer | Before #22 / G2 | PD-02 and GOV-06 | TP-02 A–I and T-31 cover mediated publication, restoration and review of CI inputs. The mechanism must be established before #22. |
| GA-03 | HIGH | Shared filesystem ACLs defeat human↔agent isolation | G1 | PD-01 and GOV-02 | T-03/04 and TP-04 cover shared roots, credential surfaces and integrity of human execution paths. #37 tracks the threat and recovery. |
| GA-04 | HIGH | Agent↔agent isolation infeasible under one OS user | G0 design → G1 | PD-01 and GOV-02/03 | T-06/15 confirm effective isolation across profiles, sessions and isolated review. A shared OS identity alone cannot satisfy this control. |
| GA-05 | HIGH | Executor runs under the human account; its GitHub-capable features are untested at G1 | G1 | PD-01 and GOV-08 | T-43–48 and TP-05/06 cover executor placement and guarded automation capabilities. Track the applicable S-01 #28 subset. |
| GA-06 | MEDIUM | CODEOWNERS fails silently; pre-activation approval window | G0 activation / G1 | GOV-04/05/08 | T-27 and TP-03/13 verify catch-all ownership, valid owner authority, active enforcement and issuance sequencing. |
| GA-07 | MEDIUM | Token renewal, revocation and kill-switch mechanism undefined | G1 | PD-03 and GOV-02 | T-10/11/46/47 and TP-07 A–M cover assisted renewal, individual revocation, global suspension and recovery. |
| GA-08 | MEDIUM | Working Branches ruleset incomplete | G1 | PD-05 and GOV-04 | T-19 and TP-09 A–C verify target coverage, ref protection and assigned-branch boundaries. |
| GA-09 | MEDIUM | Release and issue mutation not natively restrictable | G1 / EP-16 | PD-05 and GOV-03/07 | T-18/23 and TP-10 A–C / TP-15 A–E cover release and protected backlog operations. Mediate, use authorized human assistance or deny when scope cannot be enforced. |
| GA-10 | MEDIUM | CI check integrity limited to "reported by Actions" | G2 | PD-02 and GOV-06 | T-33/34 and TP-14 cover source assurance separately from trusted-input review. Fail closed on missing, invalidly skipped, failed or cancelled required checks. |
| GA-11 | MEDIUM | Single-maintainer operational traps not documented | G0 / G1 | GOV-04/05/08 | T-29/30 and TP-08 distinguish eligible Integration updates, second-human cases, lab positives and genuine authorship. |
| GA-12 | MEDIUM | Bootstrap order not explicit | G0 activation | GOV-08 and #25/#37 | Sequence the lab, governance files, valid CODEOWNERS, threat model, evidence location, native settings, rulesets and token issuance before official release. |
| GA-13 | MEDIUM | Test-design gaps | G0/G1 and later applicable tests | GOV-08 | Refine T-01–48 in place. TP-18/21 cover evidence scanning and provider integrations. Retain lab-only scope and positive controls. |
| GA-14 | MEDIUM | S-08 deferred past first credential use | G1 and first authenticated product integration | PD-03, #35 and #43 | Require the S-08 development credential subset before G1. Retain the distinct S-08 product integration and G3 requirements. |
| GA-15 | LOW | #25 too broad for one story | G0 tracking | Issue #25 | Track six verifiable work packages in #25 with gate and evidence conditions. |
| GA-16 | LOW | Native controls planned as procedural; current settings permissive | G0 settings / G2 effects | GOV-04/06/07/08 | Define the native settings snapshot and qualify platform availability. TP-16/19 verify pinning, approved actions and merge settings at the applicable gates. |
| GA-17 | LOW | Severity wording not aligned in one canonical doc | Documentation | GOV-05, PD-05 and #38 | Align workflow-engine wording on CRITICAL/HIGH and eligible MEDIUM/LOW treatment without changing product requirement text. |
| GA-18 | LOW | Commit metadata spoofing | G1 | GOV-01 and TP-11 | Distinguish repository push actor, authenticated App identity and commit metadata. Signing evaluation remains future work. |
| GA-19 | LOW | Related issues not aligned | Backlog / G1 | Issues #28, #33 and #37 | Track governance subsets and threats from shared filesystem paths, executor placement and unsafe automation controls. |
| GA-20 | INFO | Audit environment ran with admin-capable maintainer credentials | Informational | Audit §4 | Preserve the limitation that the baseline audit's read-only conduct was procedural. Treat that session as insufficient proof of an enforced review boundary. |
| GA-21 | INFO | Platform facts UNVERIFIED | G0 / G1 | PD-04 and GOV-04 | Track unknown platform behaviors in the lab, including exact actor/mode, rule stacking, targets, personal-plan features, CODEOWNERS behavior and release capabilities. |
| GA-22 | INFO | Vendor preferences in GOV-05 | Informational | GOV-05 | Keep reviewer/model choices as preferences subject to proven independence and capabilities. |
| GA-23 | INFO | Integrity checks clean | Informational | Documentation integrity | Preserve rules, requirements and original validation IDs. Recheck counts, scope and links on the updated branch. |
| GA-24 | INFO | R-06 credential gate preserved; G0 non-authorizing | G0 authorization / product integration | GOV-08 and #43 | Keep explicit authorization for execution. Evidence for product credential access precedes the earliest authenticated integration, including v0.3 sync. |

See [PD-01–PD-06](post-audit-decisions.md), [GOV-08](08-validation.md) and the [TP matrix](post-audit-validation.md). Execution blockers remain open until independently evidenced and released by the authorized human. The previous audit's document-only verdict belongs to its original head. A new independent review is pending for this revision.

## Second incremental audit corrections

Source: the auditor's supplied summary for head `563cc28ca8397af1cb4eacd075361e73b9e8fe04` (verdict CHANGES REQUIRED). Full detailed second report and its finding IDs were not supplied; this record uses the four reported descriptions, not invented IDs. The auditor reported 15 prior findings resolved in documentation, 3 partial, 2 deferred with gates and 4 informational. The original 24-finding register above is preserved. The Product Owner approved these four corrections and PD-06. Independent targeted re-review of the new revision is pending; no operational finding is considered validated.

| Reported blocker | Severity | Planned documentary correction | Evidence / gate |
| --- | --- | --- | --- |
| Privileged trusted-service interfaces | HIGH | PD-01/03 explicitly deny unauthorized daemon/issuer control interfaces, including local IPC and loopback; GOV-02 and validation criteria aligned. | T-03/04/06/43–45, TP-05/06/07; pre-use and G1 |
| Agent content entering the human domain | HIGH | PD-05 requires untrusted-data handling, exact authorized scope, trusted workspace and no execution of received code; selective mediation retained. | T-40, TP-04/02/09/15; before mediation and G1 |
| PD rule language | MEDIUM | 50 existing PD rule statements translated into English with identifiers and normative meaning preserved; independent equivalence check remains pending. | Targeted documentary re-review |
| Decision precedence | MEDIUM | Governance index clarifies narrowly scoped supplementary precedence; GOV-02 explicitly identifies PD-01's refined implementation strategy. | Targeted documentary re-review |

PD-06 A adds 10 human-trust bootstrap rules and pre-use integrity criteria; see [decision record](post-audit-decisions.md), [validation plan](08-validation.md), #25 and #37. The 69 main and 33 nested scenario identifiers remain unchanged and NOT RUN. No settings, credentials, source implementation or operational evidence are authorized or created by this correction.

## Third targeted review corrections

Source: the third independent review of `088180bea0f46512e0c21d198174e0da5941a192`, dated 2026-11-30. The reviewer reported the four previous documentation blockers resolved, PD-06 faithful, 49 equivalent translations and one minor wording issue, and one remaining MEDIUM documentation blocker GA3-01. The Product Owner approved its recommended crosswalk and supplemental criteria, the four LOW fixes and limited clarification of GA2-06–GA2-11. The correction below is documentary; independent verification of this revision remains pending.

| Finding | Documentary treatment | Remaining evidence or condition |
| --- | --- | --- |
| GA3-01 (MEDIUM) | [33 approved objectives mapped to retained execution criteria](post-audit-validation.md#approved-objective-correspondence); five missing/partial properties explicitly covered by additions to TP-02-G, TP-07-L, TP-09 and TP-15-D; disclose prior reassignment of letters. | Targeted re-review; all tests NOT RUN; safe cleanup remains BLOCKED if no verified path. |
| GA3-02 (LOW) | PD-CI-002 clarifies exclusive human authority to authorize elevation. | Targeted wording check. |
| GA3-03 (LOW) | Clarify that maintainer obtains independent sanitized review from someone other than implementer. | PD-BOOT-005 evidence during authorized G0. |
| GA3-04 (LOW) | TP-05/06 include positive authorized non-privileged agent operation. | G0 preflight/G1 evidence. |
| GA3-05 (LOW) | Explicitly cover symlinks, junctions and other reparse points in trusted input handling and tests. | G0 preflight/G1 evidence. |
| GA2-06 | Preserve human-assisted mediation and measure operational burden during authorized homologation; no autonomous renewal or waiver. | #25 G0/G1 operational observation, no risk accepted. |
| GA2-07 | Explicit repository and permission set on elevated issuance; deny missing/excessive parameters; utility integrity criteria retained. | TP-02-F, TP-07 and preflight. |
| GA2-08 | Document conditional, specifically authorized second eligible human fallback without bypass or false authorship. | PD-02; no official workflow change before proven approved path. |
| GA2-09 | Explicit enforced remote read-only independent review; no developer credentials/workspace writes. | PD-01; T-06/T-15 before G1. |
| GA2-10 | Update stale governance inventory references. | Documentary check. |
| GA2-11 | Apply GOV-08 evidence fields to nested rows; explicitly confine suspension/interruption/reactivation to disposable lab. | TP-07-J/K/L and all applicable rows; NOT RUN. |

GA3-06 and GA3-07 remain informational observations: human-operated issuance is consistent with the approved assisted model; the audit reported public unauthenticated access and read-only conduct, not proven OS isolation. No operational risk is accepted, no new decision or scenario ID is created, and G0–G3 release conditions are unchanged.
