# Engineering guidelines

Product Owner approves business scope and final merge. ChatGPT supports discovery and backlog; planning/architecture agent with Advisor refines technical approach; authorized implementation workers execute; independent reviewers/QA validate evidence. Initially use official Agent Orchestrator; AEK progressively dogfoods its own capabilities. Role/model preferences are configuration, not hard-coded.

Definition of Ready: business objective, observable acceptance criteria, scope/exclusions, dependencies, architecture/security references, execution profile and relevant decisions approved. Definition of Done: required criteria and quality gates satisfied with evidence; architecture/interface parity, tests, independent review, documentation, delivery report and human-approved merge confirmed. Planning epic is not an executable agent task.

Coding: domain-oriented modules; dependency inversion; typed schemas; portable paths/process abstractions; test behavior; avoid premature packages/services; English docs and public contracts. Pin dependency versions; no credentials or private project context in commits, issues or logs. CI must not consume paid agent subscriptions by default. Record actual evidence and limits, not only agent self-report. Never silently skip tests or approvals.
