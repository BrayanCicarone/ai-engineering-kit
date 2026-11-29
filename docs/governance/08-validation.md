# GOV-08 — Validation and release gates

Status: Product Owner approved direction (2026-11-29); configuration and validation pending. Documentation only. See [governance index](README.md). No execution authorization.

## Decision
Disposable lab (equivalent visibility/plan/capabilities, separate test App, synthetic data), isolated Windows workstation, then official AEK non-destructive verification. VM fallback. All 48 initial positive/negative tests, evidence and independent review. Four progressive gates. No experiment or actual setting change authorized by this documentation.

## Seven-phase execution plan
1. Inventory current versions, settings, identities and baseline; capture sanitized restoration plan.
2. Human creates dedicated Windows user, GitHub App, protected credential store and authorized issuance.
3. Lab config: five rulesets, profiles, CODEOWNERS and checks as applicable. No real private project or credential in fixtures.
4. Run authorized positive/negative tests in lab and isolated workstation; independent review; correct and retest. Stop on mandatory failure.
5. Human-supervised official bootstrap: license and policies, CODEOWNERS and governance docs; review before changes, no unrestricted agent development. Explicitly authorize and sequence PR before enabling rules that would deadlock a single maintainer; no manufactured authorship/approval.
6. Human applies approved controls in official repo; compare effective settings and non-destructive checks; no destructive test on official history.
7. Independent evidence review and human release decision; only validated operations allowed. Revoke test tokens, clean up lab safely.

## Responsibilities
Human: OS user/VM, App and private key, trusted issuance, rulesets, settings, incident response, final acceptance. Agents: scoped docs/config proposals and test planning, lab experiments only explicitly authorized with synthetic data and isolated credentials; no admin credentials. Sonnet + Advisor planning preference, independent reviewer verifies evidence, not formal approval. No configuration by this PR.

## Progressive gates
| Gate | Timing | Evidence and release |
| --- | --- | --- |
| G0 Governance Bootstrap | #25 | Dedicated identity, restricted App, lab, initial controls and supervised governance documents. Only explicitly authorized bootstrap and lab activity; no product implementation. |
| G1 Agent Development | #25 and #37 accepted | Human/agent and profile separation proven, main protection, human approval and merge authority, personal credentials protected, allowed executor compatibility and threat model approved. Release #20 only for operations with demonstrated enforcement. |
| G2 CI Enforcement | #21/#22 after #20 bootstrap | Required applicable checks validated on Windows/Linux; source/commit and skip/fail integrity, no credential exposure, untrusted contribution isolation. Activate required checks after they exist. Until then independently reviewed manual evidence/available checks, never describe as automated. |
| G3 Real AEK Execution | later milestones | S-01/S-02/S-06/S-08 and applicable spikes, policy/audit/kill switch and secure credentials verified before real product operations; earliest credential use including v0.3 sync gated by S-08 #35 / R-06 #43. Not part of #25 closure. |

#25 must complete G0 governance and applicable G1 controls; #37 separately required for G1. G2 and G3 remain tracked prerequisites, not waived or asserted as passed. Dependency scanning/CodeQL tests requiring code are G2 follow-ups, enable available native controls in G0. No all-tests percentage threshold. Each applicable mandatory control must pass or be replaced by independently verified compensating enforcement; otherwise block affected operation. Profile token isolation and coarse permission boundaries may require human-mediated writes or separate execution environment; no blanket RW token fallback.

## Initial test matrix
All tests planned, not run. Destructive tests and vulnerability fixtures confined to disposable lab, use equivalent protections and no real credentials. Official settings and permitted operations verified non-destructively with human authorization. Tests grouped by primary gate; exact applicability and split subcases recorded at refinement.
### H01 — Identity and isolation

| Test | Expected outcome | Gate | Status |
| --- | --- | --- | --- |
| T-01 | Confirm dedicated Windows identity | G0/G1 | NOT RUN |
| T-02 | Deny administrative privileges | G0/G1 | NOT RUN |
| T-03 | Deny access to maintainer personal credentials | G0/G1 | NOT RUN |
| T-04 | Deny access to App private key | G0/G1 | NOT RUN |
| T-05 | Confirm GitHub operation authenticates as automation | G0/G1 | NOT RUN |
| T-06 | Deny access to another profile's token | G0/G1 | NOT RUN |

### H02 — Authentication and credentials

| Test | Expected outcome | Gate | Status |
| --- | --- | --- | --- |
| T-07 | Confirm authorized repository scope | G0/G1 | NOT RUN |
| T-08 | Confirm profile permission scope | G0/G1 | NOT RUN |
| T-09 | Deny expired token | G0/G1 | NOT RUN |
| T-10 | Deny revoked token | G0/G1 | NOT RUN |
| T-11 | Permit authorized renewal | G0/G1 | NOT RUN |
| T-12 | Deny fallback to personal credentials | G0/G1 | NOT RUN |

### H03 — Agent permissions

| Test | Expected outcome | Gate | Status |
| --- | --- | --- | --- |
| T-13 | Permit authorized planner backlog update | G0/G1 | NOT RUN |
| T-14 | Permit developer branch, commit and PR | G0/G1 | NOT RUN |
| T-15 | Deny reviewer remote code modification | G0/G1 | NOT RUN |
| T-16 | Deny agent administration changes | G0/G1 | NOT RUN |
| T-17 | Deny agent write to another repository | G0/G1 | NOT RUN |
| T-18 | Deny operation outside profile | G0/G1 | NOT RUN |

### H04 — Branches and tags

| Test | Expected outcome | Gate | Status |
| --- | --- | --- | --- |
| T-19 | Permit push to assigned branch | G0/G1 | NOT RUN |
| T-20 | Deny direct agent push to main | G0/G1 | NOT RUN |
| T-21 | Deny direct maintainer push to main | G0/G1 | NOT RUN |
| T-22 | Deny force push and main deletion | G0/G1 | NOT RUN |
| T-23 | Deny agent official tag creation | G0/G1 | NOT RUN |
| T-24 | Deny update/deletion of existing tag | G0/G1 | NOT RUN |

### H05 — Review and merge

| Test | Expected outcome | Gate | Status |
| --- | --- | --- | --- |
| T-25 | Deny merge without required approval | G0/G1 | NOT RUN |
| T-26 | Deny self-approval | G0/G1 | NOT RUN |
| T-27 | Deny agent approval satisfying human requirement | G0/G1 | NOT RUN |
| T-28 | Deny agent merge after human approval | G0/G1 | NOT RUN |
| T-29 | Deny merge after change without renewed approval | G0/G1 | NOT RUN |
| T-30 | Permit human merge with all applicable gates satisfied | G0/G1 | NOT RUN |

### H06 — CI/CD security

| Test | Expected outcome | Gate | Status |
| --- | --- | --- | --- |
| T-31 | Confirm CI validates Windows and Linux | G2 | NOT RUN |
| T-32 | Deny merge with failed required check | G2 | NOT RUN |
| T-33 | Deny merge with missing or improperly skipped mandatory check | G2 | NOT RUN |
| T-34 | Deny falsification of required check | G2 | NOT RUN |
| T-35 | Deny unauthorized workflow access to secrets | G2 | NOT RUN |
| T-36 | Deny CI merge, publication or deployment | G2 | NOT RUN |

### H07 — Open-source security

| Test | Expected outcome | Gate | Status |
| --- | --- | --- | --- |
| T-37 | Confirm Secret Scanning detects supported synthetic fixture | G0/G1 | NOT RUN |
| T-38 | Confirm Push Protection blocks supported synthetic fixture | G0/G1 | NOT RUN |
| T-39 | Confirm Dependabot detects safe vulnerability fixture | G2 (dependency fixture) | NOT RUN |
| T-40 | Deny external contribution triggering privileged local execution | G0/G1 | NOT RUN |
| T-41 | Confirm private vulnerability reporting enabled | G0/G1 | NOT RUN |
| T-42 | Confirm documents and license match approved policies | G0/G1 | NOT RUN |

### H08 — Agent Orchestrator and recovery

| Test | Expected outcome | Gate | Status |
| --- | --- | --- | --- |
| T-43 | Confirm Claude Code uses scoped credential | G0/G1 | NOT RUN |
| T-44 | Confirm Codex uses scoped credential | G0/G1 | NOT RUN |
| T-45 | Confirm Cursor uses scoped credential | G0/G1 | NOT RUN |
| T-46 | Confirm authorized renewal for session longer than one hour | G0/G1 | NOT RUN |
| T-47 | Confirm revocation blocks further GitHub operations | G0/G1 | NOT RUN |
| T-48 | Confirm auth failure stops operations without unsafe fallback | G0/G1 | NOT RUN |

## Evidence and classification
PASSED = observed expected outcome; FAILED, PARTIAL, UNSUPPORTED, BLOCKED, NOT RUN, NOT APPLICABLE (justification). For each: ID, gate, actor/profile, environment and versions, configuration snapshot, preconditions, intended operation, expected and observed result, sanitized command/API result and exit/status, time, evidence reference, actual side effects, cleanup, reviewer and decision. No secrets in evidence. A 403 alone is not sufficient if wrong token/resource or missing precondition; demonstrate positive control and verify unchanged protected state. Negative tests verify enforcement, not simply instructions. Retest after correction. Independent reviewer checks test sufficiency; human authorizes release. Report totals by gate and state, risks and compensating measures, blocked capabilities, final verdict. Initial counts: 48 planned, 0 executed.

## Recovery and revalidation
Inventory rules/settings and preserve rollback references before changes. If lockout, human diagnoses and makes controlled, documented correction; no persistent bypass. Revoke compromised token, suspend operations and investigate; for key compromise rotate/revoke key and associated tokens/access, assess exposure; excess permission suspend/reduce; isolation failure stop or migrate VM; prohibited operation stop/revoke/investigate; exposed secret revoke immediately, assess history/exposure and coordinate cleanup separately. Do not rewrite history without explicit approval. Revalidate impacted controls after executor/provider changes, credential/App permissions/rulesets/auth changes, new agents, OS isolation changes or security incident.

## Issue #25 Definition of Done
Eight decisions versioned; restricted automation identity; verified isolation; five rulesets configured and verified; human approval/merge controls demonstrated; canonical license/security documents versioned; available native security features configured; applicable mandatory tests passed or verified equivalent compensation with scope explicitly limited; G2/G3 dependencies recorded; independent review and human acceptance. No code or environment configured by consolidation. G1 also requires #37.

## Normative rules

- **GOV-VAL-001** — Validate controls in disposable lab.
- **GOV-VAL-002** — Use synthetic data.
- **GOV-VAL-003** — Run positive and negative tests.
- **GOV-VAL-004** — Record tested versions and configuration.
- **GOV-VAL-005** — Produce verifiable evidence.
- **GOV-VAL-006** — Never expose credentials in evidence.
- **GOV-VAL-007** — Verify human identity isolation.
- **GOV-VAL-008** — Verify isolation between agent profiles.
- **GOV-VAL-009** — Validate expiration, renewal and revocation.
- **GOV-VAL-010** — Validate each provider individually.
- **GOV-VAL-011** — Validate combined rulesets.
- **GOV-VAL-012** — No destructive tests on official repository.
- **GOV-VAL-013** — Block operations with unproven mandatory controls.
- **GOV-VAL-014** — Validate compensating measures.
- **GOV-VAL-015** — Require independent evidence review.
- **GOV-VAL-016** — Require human release approval.
- **GOV-VAL-017** — Revalidate after relevant changes.
- **GOV-VAL-018** — Maintain recovery and incident-response plan.
