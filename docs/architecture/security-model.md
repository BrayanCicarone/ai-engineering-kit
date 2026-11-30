# Security model

Default: controlled autonomy. Policy engine evaluates identity, operation, arguments, resource, scope and mandatory policy -> Allow/Ask/Deny. Enforcement is a distinct technical layer; prompts and worktrees are not security boundaries. Deny overrides lower-level permissions. Unsupported enforcement requires fail-closed or explicit assisted low-risk use, not claims of safety.

Profiles: read-only, workspace write, controlled autonomous, privileged temporary, custom. Routine low-risk operations within validated boundaries may proceed. Sensitive operations need scoped human approval; production access separate, specific and temporary. Bind approval to actual operation, identity, resource, relevant commit and expiry. Agents cannot grant themselves authority, alter security rules, bypass hooks, invent Git identities, push directly to stable branch or merge without human approval.

Restrict filesystem, processes, network, Git, database, MCP tools, credentials and external integrations. Prefer secure OS storage and scoped credentials; never log secret values. External issues, PRs, scripts, skills and tool results are untrusted. Public issues cannot trigger privileged sessions. Apply independent review, secret detection, dependency checks, protected branches and provider-native enforcement where available. No global permission bypass.

Local API must be authenticated and not externally exposed by default. stdio alone is not human-authentication proof. Kill switch stops scheduling, requests cancellation and revokes temporary access when possible; report unconfirmed termination and preserve evidence. Audit is scoped, protected from workers, redacted, retention-configurable and local-first. Validate isolation before real/private workloads.

See SEC requirements and ADR-010. Initial setup must verify rather than assume repository protection and executor capabilities.

## Post-audit readiness gates

Foundation threat model, distinct human/automation Git identities and main protection must be verified before agent implementation. S-02 validates human approval identity before applicable authenticated operations; S-06/S-08 validate enforcement and credentials before real agents. A same-user token or ordinary confirmation dialog is not sufficient evidence. Assisted mode means explicitly authorized, supervised, low-risk lab operations only with no privileged writes, private credentials, production or unverified approvals; abort or block when boundaries cannot be enforced. Risk classes: read-only bounded, reversible low-risk sandbox, sensitive/high-risk (requires verified enforcement and specific human approval), prohibited bypass. These operational definitions are planning constraints pending negative-test evidence.

## Foundation repository governance

See [approved GOV-01–GOV-08](../governance/README.md) and [G0–G3 validation](../governance/08-validation.md). These repository controls do not establish product isolation or authorize real execution. S-08 applies before the first authenticated integration credential use (including v0.3 GitHub sync), not only agent access. Human approval and effective identity separation remain mandatory. No configuration or test result is asserted.

The Foundation [post-audit decisions](../governance/post-audit-decisions.md) separate human, development and review trust domains. The S-08 development subset gates G1. S-08 product credential evidence separately gates the earliest authenticated integration and applicable G3 activities.

PD-06 places the Foundation Credential Utility's initial implementation, separate local source repository, build/install and custody under the human maintainer. The maintainer obtains independent review of a sanitized copy from a reviewer other than the implementer and verifies exact source/artifact integrity before dependent lab use. Trusted-service control interfaces and untrusted content entering the human domain are explicit trust boundaries: deny unauthorized agent access to privileged daemon/issuance interfaces, and never execute agent-produced code or inherited Git configuration/hooks/filters in the human domain. Validate the exact authorized input in a controlled workspace. #37 and #25 must track these threats and fail closed; this is not a claim of implemented product security.
