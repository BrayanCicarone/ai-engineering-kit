# AEK repository governance — approved baseline

Status: GOV-01–GOV-08 approved by Product Owner on 2026-11-29. Scope: Foundation repository governance (#25), not product implementation or configuration authorization. All controls and validation scenarios are pending. This policy supplements the merged [discovery baseline](../discovery/README.md), D-01–D-09 and the [security model](../architecture/security-model.md). Preserve product IDs and expanded MVP.

| Decision | Approved direction |
| --- | --- |
| [GOV-01](01-agent-identity.md) | One AEK Automation GitHub App; distinct human authority |
| [GOV-02](02-authentication-credentials.md) | Dedicated non-admin Windows user, VM fallback; OS storage and temporary tokens; future broker |
| [GOV-03](03-permissions.md) | Six profiles, per-profile downscoped tokens; read-only reviewers |
| [GOV-04](04-branches-rulesets.md) | Adaptive GitHub Flow, five rulesets, squash only, no agent bypass or auto-merge/deletion |
| [GOV-05](05-reviews-approval-merge.md) | Adaptive independent review, CODEOWNERS, human approval/merge, Critical/High block |
| [GOV-06](06-ci-security.md) | Hosted Actions, Windows/Linux, progressive macOS, aggregate gate, fake provider |
| [GOV-07](07-open-source-security.md) | Apache 2.0, private reporting, dependency risk review, progressive release security, opt-in telemetry |
| [GOV-08](08-validation.md) | Three environments, 48 original plus 21 additional primary scenarios, 33 nested subscenarios, four progressive gates |

112 numbered governance rules (12 credentials, 14 permissions, 16 branch, 16 review, 18 CI, 18 OSS, 18 validation), six role profiles, five planned rulesets and 48 original validation cases (69 primary scenarios and 33 nested subscenarios after refinement). GOV-01 is an approved identity decision without additional numbered rules. These are not additional product requirement IDs.

## Post-audit refinement

[PD-01–PD-06](post-audit-decisions.md) add 60 approved rules to the 112 GOV rules for 172 governance rules (50 existing PD rules translated faithfully into English, plus 10 PD-BOOT rules). The 211 product requirements retain their original IDs and text. See the [24-finding disposition](post-audit-disposition.md), [48 refined original scenarios](08-validation.md) and [21 additional scenarios with 33 subscenarios and the approved-objective crosswalk](post-audit-validation.md). The audit concerns documentation and operational prerequisites. Evidence and gate release remain pending.

## Scope and precedence
GOV-01–GOV-08 establish the original approved baseline. PD-01–PD-06 supplement and refine it; where an explicitly approved supplementary decision modifies an earlier implementation strategy, the supplementary decision takes precedence only within its approved scope. In particular, PD-01's hybrid trust domains supersede GOV-02's initial single dedicated Windows user strategy, not its isolation or non-administration obligations. All other original requirements, mandatory controls, prohibitions and identifiers remain binding unless explicitly superseded by a recorded Product Owner decision. Supplementary decisions never authorize weakening security boundaries, waiving gates or expanding privileges. PD-06 establishes the human-led utility integrity prerequisite before dependent lab use, not permission to execute G0.

GOV-05 clarifies severity ambiguity (R-01 #38): Critical and High always block; Medium/Low exceptions only explicitly authorized and audited; mandatory gates cannot be waived. No scope reduction. The approved matrices distinguish native GitHub permissions from policy: broad write tokens cannot be treated as per-operation isolation. No self-elevation. No bypass for agents. Any unresolved implementation mechanism remains proposed and gated. Decisions are based on the approved conversation; concrete settings and evidence must be checked during authorized execution. No assertion that App, rulesets, CODEOWNERS, CI, Windows accounts or scanners are configured.

## Dependencies and handoff
- #18/#19 baseline PR #2 already merged; closure separately verified by PO.
- #25: governance implementation after this planning PR is reviewed, accepted, merged manually and execution explicitly authorized. PD-06 requires the human-built, separately versioned utility and verified integrity before dependent laboratory activity.
- #37: threat model, required along with #25 for G1; coordinate S-01 #28, S-02 #29, S-06 #33, the S-08 #35 development subset before G1, and R-06 #43 for product integration.
- #20: blocked until G1 accepted. #21/#22: G2 pipeline/quality gates after bootstrap. PD-02 validation precedes #22.
- #23/#24/#26/#27: module/contracts, agent guidance, issue/PR templates and environment validation aligned with approved policies. #17 owns distribution controls before public release.
- S-01 #28, S-02 #29, S-06 #33, S-08 #35 and other applicable spikes precede G3. R-06 before first authenticated integration. No execution implied by tracking.
- R-01 #38 clarified by GOV-05; retain open until canonical wording and acceptance verified. Other audit follow-ups remain tracked.
- G0/G1/G2/G3 evidence and human acceptance in [validation plan](08-validation.md).

This PR is a planning deliverable only, not a substitute for implementation or proof. No administrative changes, secrets, operational config files, test runs, formal approval or merge.
