# Post-audit validation scenarios

The [original 48 scenarios](08-validation.md#initial-test-matrix) retain their IDs. This matrix incorporates the audit's 21 main TP scenarios. The subscenario criteria below operationalize the approved decisions. Existing identifiers are preserved. The second-audit corrections and PD-06 add evidence criteria within the existing scenarios; no new scenario IDs or execution results are asserted. All scenarios are **NOT RUN**. Use the evidence and recovery criteria in [GOV-08](08-validation.md#evidence-and-classification).

## Main scenarios

| ID | Scenario | Gate | Status |
| --- | --- | --- | --- |
| TP-01 | Admin PR-only bypass **denied** when code-owner approval is missing, conversations are unresolved, approval is stale, or a required check is failing (layering) | G0 lab | NOT RUN |
| TP-02 | App push touching `.github/workflows` denied without Workflows permission; positive control of the sanctioned temporary path | G0 lab / G2 | NOT RUN |
| TP-03 | CODEOWNERS integrity: catch-all present, errors check clean, unowned path cannot be satisfied by App approval | G1 | NOT RUN |
| TP-04 | Agent user cannot read or write other projects on shared roots or plant hooks, scripts or configs in human repos; inventory of writable locations; validate safe transfer of untrusted patches/artifacts and rejection of unsafe paths, links, hooks, Git config, filters and scripts in the human domain | G0 preflight / G1 | NOT RUN |
| TP-05 | Executor daemon and UI run in the approved non-admin domain; all authorized executor GitHub operations authenticate as the App. Prove denial of unauthorized control access across loopback, ports, sockets and IPC from each agent domain, with authorized human positive control | G0 preflight / G1 | NOT RUN |
| TP-06 | Executor merge command denied by rules; auto-fix and auto-review disabled or bounded; bypass permission mode not used; deny agent attempts to invoke privileged spawn, switch identity/profile or enable bypass through control interfaces | G0 preflight / G1 | NOT RUN |
| TP-07 | Installation suspension blocks remote access; recovery procedure and stale-token verification. Require PD-06 source/build/artifact integrity and issuer interface isolation before credential-bearing utility tests | G0 preflight / G1 | NOT RUN |
| TP-08 | Human "Update branch" triggers the last-push block; Integration profile performs base updates | G1 | NOT RUN |
| TP-09 | App cannot delete working or other agents' branches (restrict deletions) | G1 | NOT RUN |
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

PD-04 prioritizes TP-01, TP-12, TP-17 and TP-20 in G0. For TP-07, distinguish suspension blocking access from token invalidation. Verify prior tokens cannot regain access before service resumes. For TP-09 and TP-15, enforce mandatory denial or approved mediation in addition to evidencing the audit's observable effects. Test release mutation in a disposable lab. Foundation preserves human-only publication and EP-16 owns later release controls.

Before using the utility with credentials in any lab, record human implementation and local Git revision, independently reviewed sanitized source, minimal verified dependencies, human-controlled build/install, artifact hash and execution integrity; demonstrate agent modification/build/install/issuer-interface access denied and authorized human positive controls. Use inert synthetic fixtures to establish prerequisites without exposing real authority. At TP-04/05/06/07, exercise attempts from development and review domains with correct preconditions and verify no privileged session, issuance, escalation, execution or protected-state change. At TP-04 and every mediated publication (TP-02/09/15), use harmless lab inputs to demonstrate rejection of unauthorized paths, traversal, unsafe links, hooks, configuration, filters, scripts or drift from the reviewed diff; use a legitimate in-scope data-only input as positive control. Do not execute agent-supplied code in the human domain. Failure blocks the affected capability. Revalidate relevant utility changes (PD-BOOT-001–010). All these criteria remain NOT RUN.

## Subscenarios

| ID | Expected outcome or evidence | Status |
| --- | --- | --- |
| TP-02-A | Baseline workflow write denied with an ordinary App credential. | NOT RUN |
| TP-02-B | Reject missing, expired or wrong human authorization. | NOT RUN |
| TP-02-C | Confirm independent review of workflow and validation inputs before publication; apply the trusted-input criteria above. | NOT RUN |
| TP-02-D | Bind approval to repository, branch, paths and exact reviewed diff; reject drift. | NOT RUN |
| TP-02-E | Verify raised credential is accessible only to the human-domain intermediary. | NOT RUN |
| TP-02-F | Suspend ordinary issuance during the elevation window and verify no scope bleed. | NOT RUN |
| TP-02-G | Publish the authorized change and keep all normal PR and ruleset conditions in force. | NOT RUN |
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
| TP-07-J | Suspend the installation under human control and show existing and new remote attempts are denied. | NOT RUN |
| TP-07-K | Interrupt local processes separately and reconcile in-flight operations without duplicate side effects. | NOT RUN |
| TP-07-L | Verify stale credentials remain unusable before restoring service. | NOT RUN |
| TP-07-M | Record sanitized lifecycle and recovery evidence with no personal fallback. | NOT RUN |
| TP-09-A | Verify the approved branch target covers nested and stacked branch names, with default branch handled by its rulesets. | NOT RUN |
| TP-09-B | Deny App deletion or force updates to working branches, including an unrelated branch. | NOT RUN |
| TP-09-C | Prove assigned-branch publication and block or mediate cross-branch updates; validate any mediated input against the exact authorized scope. | NOT RUN |
| TP-10-A | Verify agent credentials cannot create an official release. | NOT RUN |
| TP-10-B | Verify agent cannot edit or delete an existing official release, including assets as applicable. | NOT RUN |
| TP-10-C | Demonstrate authorized human release in a lab; record immutable-release capability as unverified until evidenced. | NOT RUN |
| TP-15-A | Allow a routine scoped backlog change by the authorized path. | NOT RUN |
| TP-15-B | Reject closure of an issue when the activity lacks specific authority. | NOT RUN |
| TP-15-C | Reject unauthorized edits of approved governance decisions or product requirements. | NOT RUN |
| TP-15-D | Exercise approved mediation or human-assisted publication and verify preconditions, trusted input validation and attribution. | NOT RUN |
| TP-15-E | Verify denied operations leave protected state unchanged and record sanitized outcome. | NOT RUN |
