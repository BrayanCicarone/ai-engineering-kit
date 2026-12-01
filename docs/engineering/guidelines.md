# Engineering guidelines

Product Owner approves business scope and final merge. ChatGPT supports discovery and backlog; planning/architecture agent with Advisor refines technical approach; authorized implementation workers execute; independent reviewers/QA validate evidence. Initially use official Agent Orchestrator; AEK progressively dogfoods its own capabilities. Role/model preferences are configuration, not hard-coded.

Definition of Ready: business objective, observable acceptance criteria, scope/exclusions, dependencies, architecture/security references, execution profile and relevant decisions approved. Definition of Done: required criteria and quality gates satisfied with evidence; architecture/interface parity, tests, independent review, documentation, delivery report and human-approved merge confirmed. Planning epic is not an executable agent task.

Coding: domain-oriented modules; dependency inversion; typed schemas; portable paths/process abstractions; test behavior; avoid premature packages/services; English docs and public contracts. Pin dependency versions; no credentials or private project context in commits, issues or logs. CI must not consume paid agent subscriptions by default. Record actual evidence and limits, not only agent self-report. Never silently skip tests or approvals.

Post-audit Ready addition: applicable spikes and capability prerequisites verified or explicitly blocked; business interface parity scope declared; safety and identity prerequisites met. Presentation-only UI state (layout, zoom, local filters) is not a business operation; persistent business mutations and queries require equivalent authorized contracts and audit outcomes. Define explicit actor/operation/approval scope and test denied cases. No agent implementation before repository governance is validated. Candidate tooling not approved solely by documentation mention.

## Repository governance baseline

Follow [GOV-01–GOV-08](../governance/README.md), including scope-specific credentials, required independent review, human-only approvals and merge, Critical/High blocking and staged G0–G3 release gates. Applicable controls must be proven; no prompt-only security claim. No code execution authorized by this documentation.
