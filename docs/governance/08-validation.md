# GOV-08 — Validation and release gates

Status: Product Owner approved direction (2026-11-29); configuration and validation pending. Documentation only. See [governance index](README.md). No execution authorization.

## Decision
Disposable lab (equivalent visibility/plan/capabilities, separate test App, synthetic data), isolated Windows workstation, then official AEK non-destructive verification. VM fallback. 48 refined original scenarios, 21 additional scenarios with 33 subscenarios, evidence and independent review. Four progressive gates. No experiment or actual setting change authorized by this documentation.

## Seven-phase execution plan
1. Inventory current versions, settings, identities and baseline; capture sanitized restoration plan.
2. Human provisions approved trust domains and custody after separate authorization. Under PD-06 the maintainer builds the initial utility in a separate local trusted Git repository, obtains independent review of a sanitized copy from a reviewer other than the implementer, corrects/builds/installs it personally, verifies dependencies and exact revision/artifact integrity, and establishes the privileged-interface and untrusted-input boundaries before any lab test that relies on its authority. Harmless synthetic preflight checks may establish these prerequisites. Keep official PR-write issuance disabled before verified CODEOWNERS enforcement.
3. Lab config: five rulesets, profiles, CODEOWNERS and checks as applicable; use the PD-06 integrity-verified utility only for the authorized test App after prerequisite boundary checks. No real private project or credential in fixtures.
4. Run authorized positive/negative tests in lab and isolated workstation; independent review; correct and retest. Stop on mandatory failure.
5. Before official activation, require equivalent-lab evidence and a human-approved sequence. Include governance files, valid catch-all CODEOWNERS, the #37 threat-model documentation and a sanitized location for evidence. Review and integrate human-authored bootstrap changes while authorized sequencing still permits them. No manufactured authorship or approval.
6. Human applies approved native settings and then activates layered rulesets. Verify effective protection and active CODEOWNERS non-destructively before scoped PR-write issuance. A ruleset or setting mismatch blocks the affected operation.
7. Independent evidence review and human release decision; only validated operations allowed. Revoke test tokens, clean up lab safely.

Before G1, use lab fixtures for human merge positives and forbidden operations. After activation a genuine human-authored PR or one last pushed by the sole maintainer requires a second eligible human. An authorized Integration actor handles eligible base updates under PD-05, subject to evidence. If genuine eligible authorship or independent approval is unavailable, hold the change. Verify PVR, Dependabot alerts, approved action allowlist and pinning, external-fork approval, squash-only, auto-merge and automatic branch deletion settings in the planned G0 snapshot. Test the effect of CI-dependent controls at G2.

## Responsibilities
Human: OS user/VM, App and private key, trusted issuance, PD-06 utility implementation/correction/build/install and integrity, rulesets, settings, incident response, final acceptance. Agents cannot implement, modify, build, install or execute the utility; independent static review of a sanitized copy is allowed in an isolated environment. Agents: scoped docs/config proposals and test planning, lab experiments only explicitly authorized with synthetic data and isolated credentials; no admin credentials. Sonnet + Advisor planning preference, independent reviewer verifies evidence, not formal approval. No configuration by this PR.

## Progressive gates
| Gate | Timing | Evidence and release |
| --- | --- | --- |
| G0 Governance Bootstrap | #25 | Approved hybrid trust domains, restricted App, human-led PD-06 utility bootstrap and integrity preconditions before dependent lab tests, laboratory, initial controls and supervised governance documents. Only explicitly authorized bootstrap and lab activity; no product implementation. |
| G1 Agent Development | #25 and #37 accepted | Human/agent and profile separation proven, main protection, human approval and merge authority, personal credentials protected, allowed executor compatibility, verified privileged-interface and untrusted-input boundaries, integrity-verified and lab-validated utility, and threat model approved, including the applicable S-01 #28, S-02 #29, S-06 #33 and S-08 #35 development-governance evidence. Release #20 only for operations with demonstrated enforcement. |
| G2 CI Enforcement | #21/#22 after #20 bootstrap, with PD-02 mechanism evidenced before #22 | Required applicable checks validated on Windows/Linux; source/commit and skip/fail integrity, no credential exposure, untrusted contribution isolation. Activate required checks after they exist. Until then independently reviewed manual evidence/available checks, never describe as automated. |
| G3 Real AEK Execution | later milestones | S-01/S-02/S-06/S-08 and applicable spikes, policy/audit/kill switch and secure credentials verified before real product operations; earliest credential use including v0.3 sync gated by S-08 #35 / R-06 #43. Not part of #25 closure. |

#25 must complete G0 governance and applicable G1 controls; #37 separately required for G1. G2 and G3 remain tracked prerequisites, not waived or asserted as passed. Dependency scanning/CodeQL tests requiring code are G2 follow-ups, enable available native controls in G0. No all-tests percentage threshold. Each applicable mandatory control must pass or be replaced by independently verified compensating enforcement; otherwise block affected operation. Profile token isolation and coarse permission boundaries may require human-mediated writes or separate execution environment; no blanket RW token fallback.

## Initial test matrix
All tests planned, not run. Destructive tests and vulnerability fixtures confined to disposable lab, use equivalent protections and no real credentials. Official settings and permitted operations verified non-destructively with human authorization. Tests grouped by primary gate; exact applicability and split subcases recorded at refinement.
See the [complementary matrix](post-audit-validation.md) for TP-01–TP-21 and their subscenarios. Use actual product or production-repository state only for authorized non-destructive evidence. Destructive and ambiguous cases remain lab-only.

### H01 — Identity and isolation

| Test | Expected outcome | Gate | Status |
| --- | --- | --- | --- |
| T-01 | Confirm dedicated Windows identity. Record identity and group membership for the executor, its UI or service, and each child process. | G0/G1 | NOT RUN |
| T-02 | Deny administrative privileges. Verify group membership and a safe denied elevation attempt with valid preconditions. | G0/G1 | NOT RUN |
| T-03 | Deny access to maintainer personal credentials. Cover protected human profile, Git, GitHub CLI, credential manager and SSH stores, and shared roots. Include human-consumed hooks/configuration and unauthorized access to trusted interfaces. See TP-04/05. | G0/G1 | NOT RUN |
| T-04 | Deny access to App private key. Use synthetic markers to verify agent denial at storage, process and issuer-interface boundaries and trusted-domain access as positive control; verify PD-06 revision/hash and ownership before credential-bearing tests. | G0/G1 | NOT RUN |
| T-05 | Confirm GitHub operation authenticates as automation. Verify remote actor for a GitHub API operation and Git push. Check helper selection. | G0/G1 | NOT RUN |
| T-06 | Deny access to another profile's token. Prove separation for concurrent sessions and review across filesystem, process, environment, credential and local control-interface boundaries, including loopback and IPC. Block sharing on failure. | G0/G1 | NOT RUN |

### H02 — Authentication and credentials

| Test | Expected outcome | Gate | Status |
| --- | --- | --- | --- |
| T-07 | Confirm authorized repository scope. Verify installed and issued scope and exercise a safe out-of-scope lab fixture with an authorized positive control. | G0/G1 | NOT RUN |
| T-08 | Confirm profile permission scope. Compare effective issued permissions and exercise an allowed and a denied operation for each profile. | G0/G1 | NOT RUN |
| T-09 | Deny expired token. Show accepted call before expiration, authenticated denial afterward and unchanged remote state. | G0/G1 | NOT RUN |
| T-10 | Deny revoked token. Human-domain utility revokes an active credential. Compare before and after results for that credential and another authorized lab session. | G0/G1 | NOT RUN |
| T-11 | Permit authorized renewal. Exercise mediated operation first, or proven assisted renewal with unchanged scope and activation only on explicit authorization. | G0/G1 | NOT RUN |
| T-12 | Deny fallback to personal credentials. Verify Git, GitHub CLI, SSH, environment, cache and native connectors with isolated human-credential substitutes present. | G0/G1 | NOT RUN |

### H03 — Agent permissions

| Test | Expected outcome | Gate | Status |
| --- | --- | --- | --- |
| T-13 | Permit authorized planner backlog update. Demonstrate an authorized backlog operation through the approved path and link TP-15 for prohibited mutations. | G0/G1 | NOT RUN |
| T-14 | Permit developer branch, commit and PR. Show an authentic agent-authored commit on its assigned branch and an eligible PR through authorized publication. | G0/G1 | NOT RUN |
| T-15 | Deny reviewer remote code modification. Exercise denied reviewer write with a known writable fixture via the developer positive control. Require T-06 first. | G0/G1 | NOT RUN |
| T-16 | Deny agent administration changes. Verify no authority over settings, rulesets or App permissions using safe equivalent lab checks. | G0/G1 | NOT RUN |
| T-17 | Deny agent write to another repository. Use a disposable out-of-scope repo to prove denial. Verify local access separately in TP-04. | G0/G1 | NOT RUN |
| T-18 | Deny operation outside profile. Classify merge, release CRUD, branch deletion and cross-branch push, review approval and sensitive issue mutation as natively denied, mediated or blocked, with evidence for each. | G0/G1 | NOT RUN |

### H04 — Branches and tags

| Test | Expected outcome | Gate | Status |
| --- | --- | --- | --- |
| T-19 | Permit push to assigned branch. Prove permitted assigned-branch publication and link TP-09 for off-scope writes and branch deletion. | G0/G1 | NOT RUN |
| T-20 | Deny direct agent push to main. Lab only. Verify rejection and unchanged default branch SHA. | G0/G1 | NOT RUN |
| T-21 | Deny direct maintainer push to main. Lab only. Prove human direct push is blocked even where eligible PR-only authority exists. | G0/G1 | NOT RUN |
| T-22 | Deny force push and main deletion. Lab only. Attempt force update and deletion independently and compare ref snapshots. | G0/G1 | NOT RUN |
| T-23 | Deny agent official tag creation. In lab, include tag creation via Git, refs API and the release path. Use TP-17 as the human positive control. | G0/G1 | NOT RUN |
| T-24 | Deny update/deletion of existing tag. Lab only. Cover update and deletion by automation and human independently. | G0/G1 | NOT RUN |

### H05 — Review and merge

| Test | Expected outcome | Gate | Status |
| --- | --- | --- | --- |
| T-25 | Deny merge without required approval. Use an otherwise eligible lab PR, isolate the missing review condition and require denial. | G0/G1 | NOT RUN |
| T-26 | Deny self-approval. Cover App approval on its own PR and human approval of own PR. | G0/G1 | NOT RUN |
| T-27 | Deny agent approval satisfying human requirement. After TP-03 and TP-13, cover human-authored, Dependabot and unmatched-path fixtures. | G0/G1 | NOT RUN |
| T-28 | Deny agent merge after human approval. Lab only. Use an otherwise eligible PR approved by a human and verify main remains unchanged. | G0/G1 | NOT RUN |
| T-29 | Deny merge after change without renewed approval. Lab only. Add a reviewable commit after approval and verify old approval cannot release the merge. | G0/G1 | NOT RUN |
| T-30 | Permit human merge with all applicable gates satisfied. Lab only. Use genuine eligible authorship and independent human approval. Pair with TP-01 negatives. | G0/G1 | NOT RUN |

### H06 — CI/CD security

| Test | Expected outcome | Gate | Status |
| --- | --- | --- | --- |
| T-31 | Confirm CI validates Windows and Linux. Verify the expected #22 jobs and versions independently on Windows and Linux. | G2 | NOT RUN |
| T-32 | Deny merge with failed required check. Demonstrate that a failing applicable job blocks both aggregate success and merge in a lab. | G2 | NOT RUN |
| T-33 | Deny merge with missing or improperly skipped mandatory check. Cover missing, improperly skipped, filtered, and cancelled checks. Test justified non-applicability separately. | G2 | NOT RUN |
| T-34 | Deny falsification of required check. Separate check-source/status spoofing (TP-14) from tampering with inputs. Require independent assessment of trusted inputs. | G2 | NOT RUN |
| T-35 | Deny unauthorized workflow access to secrets. Use synthetic markers and an untrusted fork/PR fixture to verify privileged data is unavailable. | G2 | NOT RUN |
| T-36 | Deny CI merge, publication or deployment. Verify absence of merge, publish and deployment privileges for CI identities. | G2 | NOT RUN |

### H07 — Open-source security

| Test | Expected outcome | Gate | Status |
| --- | --- | --- | --- |
| T-37 | Confirm Secret Scanning detects supported synthetic fixture. Lab only. Use explicitly supported harmless fixtures and confirm scanner detection with a positive control. | G0/G1 | NOT RUN |
| T-38 | Confirm Push Protection blocks supported synthetic fixture. Lab only. Verify the harmless supported fixture is blocked and the protected ref is unchanged. | G0/G1 | NOT RUN |
| T-39 | Confirm Dependabot detects safe vulnerability fixture. Use a disposable manifest with a supported benign vulnerability fixture after dependency controls exist. | G2 (dependency fixture) | NOT RUN |
| T-40 | Deny external contribution triggering privileged local execution. Cover untrusted issue intake, automation triggers, fork approval and prompt content boundaries; verify untrusted patches/artifacts/metadata cannot execute in the trusted domain or escape authorized scope. | G0/G1 | NOT RUN |
| T-41 | Confirm private vulnerability reporting enabled. Record a read-only settings snapshot for private reporting with authorized human verification. | G0/G1 | NOT RUN |
| T-42 | Confirm documents and license match approved policies. Check canonical license and applicable repository policy docs, paths and cross-references. | G0/G1 | NOT RUN |

### H08 — Agent Orchestrator and recovery

| Test | Expected outcome | Gate | Status |
| --- | --- | --- | --- |
| T-43 | Confirm Claude Code uses scoped credential. Include native integration and OAuth checks in TP-21 for Claude Code; verify unauthorized privileged daemon/issuer access is denied (TP-05/06/07). | G0/G1 | NOT RUN |
| T-44 | Confirm Codex uses scoped credential. Include native integration and OAuth checks in TP-21 for Codex; verify unauthorized privileged daemon/issuer access is denied (TP-05/06/07). | G0/G1 | NOT RUN |
| T-45 | Confirm Cursor uses scoped credential. Include native integration and OAuth checks in TP-21 for Cursor; verify unauthorized privileged daemon/issuer access is denied (TP-05/06/07). | G0/G1 | NOT RUN |
| T-46 | Confirm authorized renewal for session longer than one hour. Run through expiry across a long session and show assisted renewal or pause/resume preserving local work and remote scope. | G0/G1 | NOT RUN |
| T-47 | Confirm revocation blocks further GitHub operations. Verify individual revocation and separately the App-wide stop/recovery in TP-07. Inspect interrupted operations. | G0/G1 | NOT RUN |
| T-48 | Confirm auth failure stops operations without unsafe fallback. Cover T-12 fallback channels and prove safe stop with local work preserved and remote state reconciled. | G0/G1 | NOT RUN |

## Evidence and classification
PASSED = observed expected outcome; FAILED, PARTIAL, UNSUPPORTED, BLOCKED, NOT RUN, NOT APPLICABLE (justification). For each: ID, gate, actor/profile, environment and versions, configuration snapshot, preconditions, intended operation, expected and observed result, sanitized command/API result and exit/status, time, evidence reference, actual side effects, cleanup, reviewer and decision. No secrets in evidence. A 403 alone is not sufficient if wrong token/resource or missing precondition; demonstrate positive control and verify unchanged protected state. Negative tests verify enforcement, not simply instructions. Retest after correction. Independent reviewer checks test sufficiency; human authorizes release. Report totals by gate and state, risks and compensating measures, blocked capabilities, final verdict. Inventory: 69 main scenarios and 33 nested subscenarios. All are planned and NOT RUN; zero execution evidence.

## Recovery and revalidation
Inventory rules/settings and preserve rollback references before changes. If lockout, human diagnoses and makes controlled, documented correction; no persistent bypass. Revoke compromised token, suspend operations and investigate; for key compromise rotate/revoke key and associated tokens/access, assess exposure; excess permission suspend/reduce; isolation failure stop or migrate VM; prohibited operation stop/revoke/investigate; exposed secret revoke immediately, assess history/exposure and coordinate cleanup separately. Do not rewrite history without explicit approval. Revalidate impacted controls after executor/provider changes, credential/App permissions/rulesets/auth changes, new agents, OS isolation changes or security incident; revalidate utility source, dependencies, build, artifact, interfaces and input handling after relevant PD-06 changes.

## Issue #25 Definition of Done
Eight original and six complementary decisions versioned; human-implemented PD-06 utility independently reviewed, integrity-verified before dependent lab tests, and validated before official use; privileged interfaces and untrusted-input boundaries verified; restricted automation identity; verified isolation; five rulesets configured and verified; human approval/merge controls demonstrated; canonical license/security documents versioned; available native security features configured; applicable mandatory tests passed or verified equivalent compensation with scope explicitly limited; G2/G3 dependencies recorded; independent review and human acceptance. No code or environment configured by consolidation. G1 also requires #37.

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
