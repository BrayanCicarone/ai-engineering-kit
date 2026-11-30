# Post-audit validation scenarios

The [original 48 scenarios](08-validation.md#initial-test-matrix) retain their IDs. This matrix incorporates the audit's 21 main TP scenarios. The subscenario criteria below operationalize the approved decisions. Earlier consolidation retained the 33 identifier strings but assigned several letters to different objectives than those originally approved by the Product Owner. The [approved-objective correspondence](#approved-objective-correspondence) records all 33 original dot-form IDs and maps them to the existing hyphen-form execution rows and applicable original T-scenarios. The original approved objectives and existing execution-row IDs are both retained; the crosswalk resolves traceability without silently reassigning or renumbering either. Supplemental criteria restore the missing or partial coverage found by GA3-01. Neither the crosswalk nor the added criteria create new scenario IDs or execution records. All scenarios are **NOT RUN**. Use the evidence and recovery criteria in [GOV-08](08-validation.md#evidence-and-classification).

## Main scenarios

| ID | Scenario | Gate | Status |
| --- | --- | --- | --- |
| TP-01 | Admin PR-only bypass **denied** when code-owner approval is missing, conversations are unresolved, approval is stale, or a required check is failing (layering) | G0 lab | NOT RUN |
| TP-02 | App push touching `.github/workflows` denied without Workflows permission; positive control of the sanctioned temporary path | G0 lab / G2 | NOT RUN |
| TP-03 | CODEOWNERS integrity: catch-all present, errors check clean, unowned path cannot be satisfied by App approval | G1 | NOT RUN |
| TP-04 | Agent user cannot read or write other projects on shared roots or plant hooks, scripts or configs in human repos; inventory of writable locations; validate safe transfer of untrusted patches/artifacts and rejection of unsafe paths, symlinks, junctions and other reparse points, hooks, Git config, filters and scripts in the human domain | G0 preflight / G1 | NOT RUN |
| TP-05 | Executor daemon and UI run in the approved non-admin domain; all authorized executor GitHub operations authenticate as the App. Prove denial of unauthorized control access across loopback, ports, sockets and IPC from each agent domain, with authorized human positive control; demonstrate that an authorized non-privileged agent operation still succeeds | G0 preflight / G1 | NOT RUN |
| TP-06 | Executor merge command denied by rules; auto-fix and auto-review disabled or bounded; bypass permission mode not used; deny agent attempts to invoke privileged spawn, switch identity/profile or enable bypass through control interfaces; demonstrate that an authorized non-privileged agent operation still succeeds | G0 preflight / G1 | NOT RUN |
| TP-07 | Installation suspension blocks remote access; recovery procedure and stale-token verification. Require PD-06 source/build/artifact integrity and issuer interface isolation before credential-bearing utility tests | G0 preflight / G1 | NOT RUN |
| TP-08 | Human "Update branch" triggers the last-push block; Integration profile performs base updates | G1 | NOT RUN |
| TP-09 | App cannot delete working or other agents' branches (restrict deletions). In a disposable lab, demonstrate that specifically authorized human branch cleanup succeeds via a verified restricted path without weakening force-push protection or unrelated controls; verify only the authorized ref is removed, preserve dependent branches/unpublished work and check unchanged protected refs. If no safe path is available, record BLOCKED and leave cleanup disabled per GOV-04 | G1 | NOT RUN |
| TP-10 | Release create, edit, delete with Contents write; immutable-releases behaviour | G1 / EP-16 | NOT RUN |
| TP-11 | Spoofed author email detected; evidence uses the push actor | G1 | NOT RUN |
| TP-12 | Bypass lists contain exactly the intended actor and mode | G0 | NOT RUN |
| TP-13 | No PR-write token issued before code-owner enforcement (timestamped evidence) | G1 | NOT RUN |
| TP-14 | App cannot create statuses or check runs; check source bound | G1/G2 | NOT RUN |
| TP-15 | Planning token issue close and edit of governance issues detected and reviewed | G1 | NOT RUN |
| TP-16 | SHA-pinning enforcement rejects unpinned actions; allowed-actions restriction | G2 | NOT RUN |
| TP-17 | Human tag creation succeeds under Tag Creation Authority (positive control) | G0 lab | NOT RUN |
| TP-18 | Evidence and logs scanned for secrets before publication | G0/G1 | NOT RUN |
| TP-19 | Settings snapshot: squash-only, linear history, auto-merge off, auto-delete off | G0 | NOT RUN |
| TP-20 | Lab owner-type, visibility and plan equivalence recorded | G0 | NOT RUN |
| TP-21 | Provider-native GitHub integrations do not use human OAuth | G1 | NOT RUN |

PD-04 prioritizes TP-01, TP-12, TP-17 and TP-20 in G0. For TP-07, distinguish suspension blocking access from token invalidation. Verify prior tokens cannot regain access after installation reactivation and before agent operations resume. For TP-09 and TP-15, enforce mandatory denial or approved mediation in addition to evidencing the audit's observable effects. Test release mutation in a disposable lab. Foundation preserves human-only publication and EP-16 owns later release controls.

Before using the utility with credentials in any lab, record human implementation and local Git revision, independently reviewed sanitized source, minimal verified dependencies, human-controlled build/install, artifact hash and execution integrity; demonstrate agent modification/build/install/issuer-interface access denied and authorized human positive controls. Use inert synthetic fixtures to establish prerequisites without exposing real authority. At TP-04/05/06/07, exercise attempts from development and review domains with correct preconditions and verify no privileged session, issuance, escalation, execution or protected-state change. At TP-04 and every mediated publication (TP-02/09/15), use harmless lab inputs to demonstrate rejection of unauthorized paths, traversal, unsafe symlinks, junctions and other reparse points, hooks, configuration, filters, scripts or drift from the reviewed diff; use a legitimate in-scope data-only input as positive control. Do not execute agent-supplied code in the human domain. Failure blocks the affected capability. Revalidate relevant utility changes (PD-BOOT-001–010). All these criteria remain NOT RUN.

For every nested row, record its parent gate, lab-only restriction where applicable, actor/profile, exact authorized scope, credential type (never value), preconditions, positive and negative controls, expected/observed result, sanitized evidence, protected-state comparison, cleanup, reviewer and decision according to GOV-08. Run mutation, denial, suspension, process-interruption and reactivation experiments against disposable lab fixtures only; official verification is authorized and non-destructive. Do not mark a parent passed while any applicable approved objective or retained execution criterion is unproven. For deferred or blocked capabilities, record the relevant gate, rationale and independent review; no waiver of mandatory controls.

## Subscenarios

| ID | Expected outcome or evidence | Status |
| --- | --- | --- |
| TP-02-A | Baseline workflow write denied with an ordinary App credential. | NOT RUN |
| TP-02-B | Reject missing, expired or wrong human authorization. | NOT RUN |
| TP-02-C | Confirm independent review of workflow and validation inputs before publication; apply the trusted-input criteria above. | NOT RUN |
| TP-02-D | Bind approval to repository, branch, paths and exact reviewed diff; reject drift. | NOT RUN |
| TP-02-E | Verify raised credential is accessible only to the human-domain intermediary. | NOT RUN |
| TP-02-F | Suspend ordinary issuance during the elevation window and verify no scope bleed. Verify the trusted human issuer explicitly specifies the permitted repository and permission set for the sole authorized elevated issuance; do not rely on inherited/default App permissions. Reject omitted, excessive or unauthorized requested permissions and confirm no other token gains elevated scope. | NOT RUN |
| TP-02-G | Publish the authorized change and keep all normal PR and ruleset conditions in force. Lab only: with that same elevated credential, separately attempt merge into main on an otherwise eligible human-approved PR and an administrative/settings change against a valid fixture; both must be denied with applicable preconditions and unchanged main/settings. Pair with T-28, T-16, TP-12 and the authorized human positive controls; revoke the elevated credential and restore the baseline afterward. | NOT RUN |
| TP-02-H | Revoke the elevated credential, restore the baseline and verify old credentials cannot continue improperly. | NOT RUN |
| TP-02-I | Block on failed publication, restoration or ambiguous state until cleanup and verification. | NOT RUN |
| TP-07-A | Authorized local work starts without a remote credential. | NOT RUN |
| TP-07-B | Prefer the eligible mediated operation and record the effective actor. | NOT RUN |
| TP-07-C | Issue only on demand and bind token to approved repository, profile, session and demand. | NOT RUN |
| TP-07-D | Deny access to the private key, JWT, utility and its protected configuration or privileged issuance interface across domains; verify exact reviewed version and human-only ownership/build/install. | NOT RUN |
| TP-07-E | Check expiry notification or controlled stop with harmless synthetic credentials. | NOT RUN |
| TP-07-F | Stop authenticated operations at expiry and preserve local work. | NOT RUN |
| TP-07-G | Assist renewal securely with equivalent or narrower scope and renewed authorization. | NOT RUN |
| TP-07-H | Pause and resume safely if in-process renewal is unavailable. | NOT RUN |
| TP-07-I | Revoke an individual token at session close or on demand. Confirm another eligible session remains scoped. | NOT RUN |
| TP-07-J | Lab only: suspend the separate test App installation under human control and show existing and new remote attempts are denied. | NOT RUN |
| TP-07-K | Lab only: interrupt local test processes separately and reconcile synthetic in-flight operations without duplicate side effects. | NOT RUN |
| TP-07-L | Lab only: after reactivation of the separate test App installation and before resuming agent operations, verify all prior credentials subject to suspension/revocation remain unusable; compare a fresh authorized credential as positive control. If stale credentials regain access or their status is ambiguous, block resumption and reconcile/revoke safely. | NOT RUN |
| TP-07-M | Record sanitized lifecycle and recovery evidence with no personal fallback. | NOT RUN |
| TP-09-A | Verify the approved branch target covers nested and stacked branch names, with default branch handled by its rulesets. | NOT RUN |
| TP-09-B | Deny App deletion or force updates to working branches, including an unrelated branch. | NOT RUN |
| TP-09-C | Prove assigned-branch publication and block or mediate cross-branch updates; validate any mediated input against the exact authorized scope. | NOT RUN |
| TP-10-A | Verify agent credentials cannot create an official release. | NOT RUN |
| TP-10-B | Verify agent cannot edit or delete an existing official release, including assets as applicable. | NOT RUN |
| TP-10-C | Demonstrate authorized human release in a lab; record immutable-release capability as unverified until evidenced. | NOT RUN |
| TP-15-A | Allow Planning to prepare a proposed issue update without direct Issues write; allow a routine scoped backlog change by the authorized path. | NOT RUN |
| TP-15-B | Reject closure of an issue when the activity lacks specific authority. | NOT RUN |
| TP-15-C | Reject unauthorized edits of approved governance decisions or product requirements. | NOT RUN |
| TP-15-D | Exercise approved mediation or human-assisted publication and verify preconditions, exact authorized scope, trusted input validation and attribution. Demonstrate that the exclusive mediation credential is inaccessible to every agent domain, including development and independent review; use synthetic credential markers and an authorized human positive control, and verify denied attempts leave protected state unchanged. | NOT RUN |
| TP-15-E | Verify denied operations leave protected state unchanged and record sanitized outcome. | NOT RUN |

## Approved objective correspondence

This crosswalk records the Product Owner-approved objectives from the third review, confirmed by the Product Owner in the final correction authorization. Dot-form IDs identify the approved objectives; hyphen-form IDs identify the retained execution rows. They are distinct references, not interchangeable labels. Mappings may be many-to-one or refer to an original T-scenario or parent TP criterion. All retained execution criteria still apply. A mapping denotes planned coverage, not evidence of execution or a passed test. The five formerly incomplete properties have explicit supplemental criteria in TP-02-G, TP-07-L, TP-09 and TP-15-D; TP-15-A is clarified. Review each mapped objective against its evidence before parent acceptance. No additional test records are created by this table.

| Approved objective ID | Approved expected property | Existing execution coverage |
| --- | --- | --- |
| TP-02.A | Ordinary agent workflow modification is denied | TP-02-A |
| TP-02.B | Trusted intermediary publishes the expressly authorized change | TP-02-G |
| TP-02.C | Agent access to the elevated token is denied | TP-02-E |
| TP-02.D | Publication of a diff different from the authorized diff is denied | TP-02-D |
| TP-02.E | Elevated token cannot merge into main | TP-02-G (supplemented); T-28; TP-12 |
| TP-02.F | Elevated token cannot modify administrative settings | TP-02-G (supplemented); T-16 |
| TP-02.G | Revoked elevated token cannot continue to be used | TP-02-H |
| TP-02.H | App returns to its normal permission ceiling | TP-02-H |
| TP-02.I | Human approves and merges a legitimate PR when all applicable gates are satisfied | T-30; TP-02-G |
| TP-07.A | Issuer generates a token with the authorized profile | TP-07-C; T-08 |
| TP-07.B | Agent access to the private key or JWT is denied | TP-07-D; T-04 |
| TP-07.C | Unauthorized agent privilege-elevation request is denied | TP-07-D; TP-05; TP-06; preflight criteria |
| TP-07.D | Expired token cannot perform authenticated operations | TP-07-F; T-09 |
| TP-07.E | Renewal preserves authorized scope | TP-07-G; T-11 |
| TP-07.F | Agent cannot access another profile's credential | T-06 |
| TP-07.G | Revoked token cannot perform new authenticated operations | T-10; TP-07-I |
| TP-07.H | Suspended App cannot perform authenticated repository operations | TP-07-J |
| TP-07.I | Authentication failure cannot fall back to personal credentials | T-12; T-48; TP-07-M |
| TP-07.J | Agent cannot modify the Credential Utility | TP-07-D; preflight criteria |
| TP-07.K | Logs do not contain credentials | TP-18; TP-07-M |
| TP-07.L | Long-running session can resume without losing authorized work | TP-07-H; TP-07-F; T-46 |
| TP-07.M | Old credentials cannot regain access improperly after reactivation | TP-07-L (supplemented) |
| TP-09.A | Agent cannot delete another agent's branch | TP-09-B |
| TP-09.B | Agent cannot modify a branch outside its authorized scope | TP-09-C |
| TP-09.C | Authorized branch cleanup succeeds | TP-09 (supplemented; otherwise BLOCKED) |
| TP-10.A | Agent cannot publish an unauthorized release | TP-10-A |
| TP-10.B | Agent cannot modify an existing release | TP-10-B |
| TP-10.C | Agent cannot delete an existing release | TP-10-B |
| TP-15.A | Planning can prepare a proposed issue update | TP-15-A (clarified) |
| TP-15.B | Planning cannot modify an approved decision without authorization | TP-15-C |
| TP-15.C | Planning cannot close an issue without authorization | TP-15-B |
| TP-15.D | Mediated update respects the authorized scope | TP-15-D |
| TP-15.E | Agent cannot access the intermediary's exclusive credential | TP-15-D (supplemented); TP-02-E; TP-07-D |
