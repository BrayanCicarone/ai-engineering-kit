# Security model

Default: controlled autonomy. Policy engine evaluates identity, operation, arguments, resource, scope and mandatory policy -> Allow/Ask/Deny. Enforcement is a distinct technical layer; prompts and worktrees are not security boundaries. Deny overrides lower-level permissions. Unsupported enforcement requires fail-closed or explicit assisted low-risk use, not claims of safety.

Profiles: read-only, workspace write, controlled autonomous, privileged temporary, custom. Routine low-risk operations within validated boundaries may proceed. Sensitive operations need scoped human approval; production access separate, specific and temporary. Bind approval to actual operation, identity, resource, relevant commit and expiry. Agents cannot grant themselves authority, alter security rules, bypass hooks, invent Git identities, push directly to stable branch or merge without human approval.

Restrict filesystem, processes, network, Git, database, MCP tools, credentials and external integrations. Prefer secure OS storage and scoped credentials; never log secret values. External issues, PRs, scripts, skills and tool results are untrusted. Public issues cannot trigger privileged sessions. Apply independent review, secret detection, dependency checks, protected branches and provider-native enforcement where available. No global permission bypass.

Local API must be authenticated and not externally exposed by default. stdio alone is not human-authentication proof. Kill switch stops scheduling, requests cancellation and revokes temporary access when possible; report unconfirmed termination and preserve evidence. Audit is scoped, protected from workers, redacted, retention-configurable and local-first. Validate isolation before real/private workloads.

See SEC requirements and ADR-010. Initial setup must verify rather than assume repository protection and executor capabilities.
