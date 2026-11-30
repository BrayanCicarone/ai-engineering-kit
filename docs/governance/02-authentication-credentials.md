# GOV-02 — Authentication and credentials

Status: Product Owner approved direction (2026-11-29); configuration and validation pending. Documentation only. See [governance index](README.md). No execution authorization.

## Decision
Original strategy: run the executor and workers under a dedicated non-administrator Windows user; VM fallback if required isolation or provider compatibility fails. Under the approved precedence in the [governance index](README.md#scope-and-precedence), PD-01 refines this to hybrid trust domains with dedicated non-admin identities or VMs selected by evidence; all credential and isolation obligations below remain binding. Protected Windows storage under a separate trusted identity, short-lived installation tokens issued by trusted utility or assisted human procedure for Foundation. An automated Credential Broker is future work, not Foundation implementation. The App private key must never be accessible to workers. Human credentials remain outside their environment.

## Flow
Trusted key -> App JWT -> scoped installation access token (nominal one-hour expiration; verify) -> explicitly authorized process. GitHub CLI uses GH_TOKEN; Git HTTPS needs an independently configured credential helper (gh helper candidate). Validate actual Git and gh authentication and renewal, including long-running sessions, inherited environment, configuration, GCM, SSH and credential caches; never silently fall back to human credentials. Do not store secrets in repository, logs, prompts, arguments, reports or persistent agent settings. Do not share private key via chat. Keep tokens in memory where practical, redact evidence and revoke after use. DPAPI/credential storage alone under the same OS identity is not a boundary. A dedicated user separates human identity, not necessarily workers from one another; isolate profiles or use supervised human writes if tests fail.

## Foundation and future
Foundation: trusted issuance/assisted renewal, OS-protected storage, scoped AEK tokens and manual revocation/evidence. Future: automated broker, per-project and run scopes, policy-controlled renewal/revocation and audit. No new broker or infrastructure is authorized here.

## References
GOV-01, SEC-009, GIT-009, INT-015/019; S-02 #29, S-08 #35, R-06 #43 (integration credential validation before v0.3 or earlier first use).

## Normative rules

- **GOV-CRED-001** — Do not share personal credentials with agents.
- **GOV-CRED-002** — Deny agents access to the App private key.
- **GOV-CRED-003** — Use temporary least-privilege tokens.
- **GOV-CRED-004** — Scope tokens to authorized repositories.
- **GOV-CRED-005** — Never store secrets in Git.
- **GOV-CRED-006** — Never record tokens in logs, prompts or reports.
- **GOV-CRED-007** — Validate expiration, renewal and revocation.
- **GOV-CRED-008** — No automatic fallback to personal credentials.
- **GOV-CRED-009** — Run agents without administrative privileges.
- **GOV-CRED-010** — Block operations when secure authentication is unavailable.
- **GOV-CRED-011** — Keep human credentials and authorizations outside the agent environment.
- **GOV-CRED-012** — Require verifiable isolation, not prompt instructions alone.

## Post-audit application

[PD-01 and PD-03](post-audit-decisions.md) govern the hybrid isolation design and the Foundation utility. Prioritize mediation, on-demand issuance, assisted renewal, individual revocation and global App suspension. The applicable S-08 development subset is a G1 prerequisite.

Inventory shared roots and inherited access. Use separate protected workspace roots and prove agents cannot read or modify human projects or human-consumed hooks, scripts and configuration. Verify the effective identity and boundaries of the executor service, UI and child processes. Prove cross-profile isolation before enabling parallel execution and independent review.

PD-01/03/06 explicitly require isolation of privileged executor and issuer interfaces (including local ports, loopback, sockets and IPC); no unauthorized agent access to session spawn, bypass, account/profile switching or issuance/elevation. The human-built, separately versioned Credential Utility must pass independent sanitized static review, human build/install and revision/hash integrity verification before dependent lab tests and official use. No agent builds, installs or changes it. Agent-produced inputs crossing into the human domain are untrusted; follow PD-05's controlled mediation boundary. Deny on unproven controls.
