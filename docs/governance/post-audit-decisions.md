# Complementary governance decisions — PD-01–PD-06

The Product Owner approved the decisions below during post-audit refinement of PR #48. This record complements the [original governance baseline](README.md). Concrete mechanisms require evidence in the [validation plan](08-validation.md) and independent review before release.

## PD-01 — D · Hybrid trust domains

Protect the human domain for administration, personal credentials, trusted issuance and mediation, formal approval, and merge. Run parallel development in isolated, least-privilege workspaces and run independent review in a separate domain with enforced remote read-only access and no access to developer write credentials or writable development workspaces; authorized test execution may write only to an isolated disposable local workspace. OS and provider isolation must be demonstrated for every admitted executor before G1. A worktree alone separates working files only. Dedicated non-admin Windows identities and VM fallback are options subject to equivalent evidence.

Before G1, demonstrate human credential and administrative isolation, separation across development sessions and profiles, reviewer independence, effective filesystem/process/credential boundaries, preservation of human approval and merge authority, and fail-closed handling when a boundary cannot be proven. These are operational criteria for the approved direction and do not add numbered rules.

The executor's privileged control plane is part of the trust boundary. Agents must be unable to reach or invoke privileged daemon/UI/service interfaces, including loopback ports, sockets and IPC, or use them to spawn privileged sessions, switch accounts/profiles, enable bypass or escalate privileges. An explicitly authorized, narrowly scoped non-privileged interface is permitted only after its boundary has been demonstrated. A separate OS user or worktree alone does not isolate local interfaces. If isolation cannot be proven, deny the affected capability. Validate positive and negative controls before G1 and before admitting the relevant executor to any credential-bearing operation.

## PD-02 — B · Temporary mediated CI elevation

Use the existing App. Normal agents have no workflow-write elevation. An isolated developer prepares the proposed change. An independent reviewer inspects the exact diff and its validation inputs before any elevated publication. Human authorization binds the demand, target, branch, paths and reviewed diff. Changes invalidate the authorization. Only the human-domain intermediary receives the temporary credential and publishes the authorized change. Suspend ordinary issuance while elevated. The trusted issuer must explicitly specify the authorized repository and exact least-privilege permission set for the temporary elevation; no omitted/default permission set or broader issuance is permitted. Revoke the elevated token, restore baseline permissions and verify restoration and prior-token behavior. Preserve all rulesets, reviews, quality gates and human merge. Never use the App to obscure human authorship.

Protect inputs that affect the trusted CI result, including validation scripts, dependency manifests and lockfiles, reusable workflows and actions as applicable. Establish the mechanism in the G0 lab before official use or starting #22. G2 applies after the pipeline itself is evidenced. If the mechanism is unavailable or unproven, block the affected modification. A separately and specifically human-authorized fallback may use another eligible human through an independently verified, genuinely human-authored procedure with the normal required independent human approval, review and merge gates; no disguised authorship, agent elevation or bypass. If that path is also unproven or unavailable, keep the modification blocked.

| Rule | Approved policy |
| --- | --- |
| PD-CI-001 | No permanent elevated permissions for agents. |
| PD-CI-002 | Privilege elevation may be authorized only by the human. |
| PD-CI-003 | Bind authorization to the scope and reviewed diff. |
| PD-CI-004 | Keep elevated tokens inaccessible to agents. |
| PD-CI-005 | Publish through a trusted intermediary. |
| PD-CI-006 | Require independent review before elevated publication. |
| PD-CI-007 | Revoke elevated credentials and restore permissions after use. |
| PD-CI-008 | Do not bypass rulesets. |
| PD-CI-009 | Keep sanitized evidence of every elevation. |
| PD-CI-010 | Block changes if the mechanism has not been validated. |

## PD-03 — B · On-demand issuance and assisted renewal

The minimal AEK Credential Utility belongs to the Foundation human domain. Keep the App private key, JWT, utility and its configuration outside agent control. Prefer authorized operations mediated on demand. When a direct token is justified and demonstrated safe, bind the shortest effective credential to repository, profile, session and demand. Assist renewal only via a proven secure path or pause and resume with work preserved. Expired credentials stop remote authenticated operations. Local authorized work may continue. Preserve scope, avoid duplicate side effects after an ambiguous interruption and prohibit personal credential fallback.

Maintain safe custody for individual revocation. Human emergency suspension of the App installation is the global kill switch for remote automation. Stop local processes separately, assess in-flight operations and verify that old credentials cannot regain access before resumption. Log lifecycle events with sanitized scope, timing, decision, actor and outcome. #25 coordinates the utility, #27 verifies compatibility, #35 provides the development subset before G1, #37 models threats, and #43 retains the separate product-integration gate. The automated product broker remains an EP-09 deliverable.

The issuance, renewal, elevation, revocation and mediation control interfaces remain under human control: no agent-accessible issuance API, local socket, port, IPC or arbitrary command interface may confer trusted-domain authority. No agent can invoke issuance or elevation; the human authorizes and operates the utility. Prove the interface boundary and the PD-06 integrity prerequisite before any credential-bearing use. If the boundary is unproven, deny issuance or the affected operation.

| Rule | Approved policy |
| --- | --- |
| PD-CRED-001 | Run the issuer exclusively in the trusted domain. |
| PD-CRED-002 | Keep the private key and JWT inaccessible to agents. |
| PD-CRED-003 | Issue tokens on demand. |
| PD-CRED-004 | Restrict tokens to the authorized repository and profile. |
| PD-CRED-005 | Bind issuance to the session and demand. |
| PD-CRED-006 | Use assisted renewal in Foundation. |
| PD-CRED-007 | Prohibit automatic expansion of permissions. |
| PD-CRED-008 | Prohibit fallback to personal credentials. |
| PD-CRED-009 | Block authenticated operations after expiration. |
| PD-CRED-010 | Revoke credentials when activities end. |
| PD-CRED-011 | Enable emergency suspension of the installation. |
| PD-CRED-012 | Protect the issuer's code and configuration. |
| PD-CRED-013 | Maintain sanitized audit records throughout the lifecycle. |
| PD-CRED-014 | Prefer mediation when tokens are excessively broad. |
| PD-CRED-015 | Reserve the automated Credential Broker for product evolution. |

## PD-04 — A · Conditional assessment of a GitHub Organization

Keep the repository in the personal account. Prioritize TP-01, TP-12, TP-17 and TP-20 in an equivalent G0 lab. Record plan, visibility, ruleset and App capability equivalence. If a mandatory control fails, diagnose the cause and repeat the check after controlled correction. Evaluate Organization Free in a disposable lab only if the limitation is shown to be specific to personal ownership. Block G1 while any required protection remains unproven. Transfer or purchase requires specific human authorization. If separately authorized, preserve history and backlog and revalidate ownership, credentials, protective rules, links and integrations before release.

| Rule | Approved policy |
| --- | --- |
| PD-ORG-001 | Retain the personal repository as the initial strategy. |
| PD-ORG-002 | Validate controls in an equivalent laboratory. |
| PD-ORG-003 | Do not weaken controls to remain in the personal account. |
| PD-ORG-004 | Evaluate Organization Free when a limitation of personal ownership is demonstrated. |
| PD-ORG-005 | Require validation before any official migration. |
| PD-ORG-006 | Require specific human authorization for transfer. |
| PD-ORG-007 | Preserve history, backlog and traceability. |
| PD-ORG-008 | Revalidate identities, credentials, rulesets and integrations after transfer. |
| PD-ORG-009 | Require specific approval before purchasing a paid plan. |
| PD-ORG-010 | Keep G1 blocked while mandatory controls remain unproven. |

## PD-05 — C · Selective mediation by risk

ALLOW permits an operation inside proven limits. ASK requires specific human authorization. DENY blocks operations outside policy or with unproven mandatory protection. MEDIATED describes an execution path after authorization and confers no authority. Use selective mediation when a usable credential would otherwise also permit forbidden operations. If mediation is unavailable, use human-assisted execution where independently allowed, or block. Planning may propose backlog changes without unrestricted Issues write. Protect approved decisions and requirements. Permit direct branch writes only when restriction to an assigned branch is effective. Reserve official release publication to humans in Foundation.

Treat all agent-produced content crossing into the human domain as untrusted data: patches, artifacts, metadata, paths, symlinks and repository content. The trusted intermediary must use a separately controlled workspace and trusted executable/configuration, validate repository, branch, exact authorized diff and permitted paths, reject traversal, unsafe symlinks, junctions and other reparse points and out-of-scope input, and prevent inherited Git hooks, Git configuration, filter drivers or scripts from executing. Never open or execute an agent's worktree, Git metadata, commands or received code in the human domain. Do not build or test agent content there. Verify the boundary before any mediated publication; deny on ambiguity. Genuine agent authorship and human approval remain distinct. Direct operations are still permitted only where all mandatory scope controls are demonstrated.

CRITICAL and HIGH findings block. Only eligible MEDIUM or LOW operational risks can be accepted by a human. A mandatory control remains binding at every severity. Record ID, affected scope and gate, severity, impact, rationale, compensating measures, owner, expiry or review trigger, evidence and authorizing human. Reassess on scope, control, provider or threat changes. Monitoring does not replace mandatory prevention.

| Rule | Approved policy |
| --- | --- |
| PD-RISK-001 | Prohibit acceptance of CRITICAL and HIGH risks. |
| PD-RISK-002 | Prohibit exceptions to mandatory controls. |
| PD-RISK-003 | Distinguish operational risk from a security violation. |
| PD-RISK-004 | Require human authorization to accept risk. |
| PD-RISK-005 | Record the rationale and compensating measures. |
| PD-RISK-006 | Define the scope and validity period of acceptance. |
| PD-RISK-007 | Reassess risks after relevant changes. |
| PD-RISK-008 | Mediate operations with excessively broad permissions. |
| PD-RISK-009 | Do not expose intermediary credentials to agents. |
| PD-RISK-010 | Protect previously approved decisions and requirements. |
| PD-RISK-011 | Restrict operations on unassigned branches. |
| PD-RISK-012 | Reserve release publication to human authority in Foundation. |
| PD-RISK-013 | Use assisted execution when mediation is unavailable. |
| PD-RISK-014 | Block operations without proven controls. |
| PD-RISK-015 | Do not treat monitoring as a substitute for mandatory prevention. |

## PD-06 — A · Trusted Credential Utility bootstrap

The human maintainer implements the initial minimal Credential Utility in a separate local Git repository inside the trusted human domain. No remote publication is authorized by this decision. The source, build tooling, configuration and resulting artifact are under human control and inaccessible for agent modification. Agents must not author, edit, build, install or run the trusted utility; independent static AI review may examine only a sanitized copy in an isolated read-only environment without credentials. Conceptual guidance does not authorize agent implementation. The human makes corrections, verifies minimal dependencies and build inputs, builds and installs the reviewed version, records the source revision and artifact hash, and verifies integrity before execution. Store credentials outside source control. If an additional human reviewer is required, an agent cannot substitute for that human.

After this documentation is reviewed and manually merged, separately authorized G0 may include this human-led bootstrap. The utility must exist, pass independent integrity review and have its trusted interfaces and input boundary verified before any lab test that relies on real utility authority; harmless synthetic preflight tests may establish these prerequisites. Use only a separate test App and synthetic data in the lab. Validate the utility before official use; revalidate relevant changes. No agent implementation, environment setup, homologation or actual issuance is authorized by this document. Fail closed if integrity or isolation cannot be demonstrated. #25 owns the human-led bootstrap; #37 models the utility and incoming content as trust boundaries. The complete product Credential Broker remains future work.

| Rule | Approved policy |
| --- | --- |
| PD-BOOT-001 | Keep the Credential Utility under human ownership and control. |
| PD-BOOT-002 | Require the human maintainer to implement the initial utility. |
| PD-BOOT-003 | Version the source separately in a trusted-domain Git repository. |
| PD-BOOT-004 | Prohibit agents from modifying, building or installing the utility. |
| PD-BOOT-005 | Require independent review of sanitized content. |
| PD-BOOT-006 | Keep dependencies minimal and verified. |
| PD-BOOT-007 | Verify the integrity of the exact version being executed. |
| PD-BOOT-008 | Validate the utility in the laboratory before official use. |
| PD-BOOT-009 | Revalidate relevant changes to the utility. |
| PD-BOOT-010 | Block credential issuance if integrity cannot be demonstrated. |
