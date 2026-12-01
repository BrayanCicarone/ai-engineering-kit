# GOV-01 — Agent identity

Status: Product Owner approved direction (2026-11-29); configuration and validation pending. Documentation only. See [governance index](README.md). No execution authorization.

## Decision
Use one dedicated GitHub App, proposed name AEK Automation, installed only on the AEK repository. Human maintainer retains administration, formal review and merge authority. Do not use the maintainer's personal GitHub credentials in an agent session. Git commit author/committer metadata is not authentication; record authenticated actor separately and use noreply for future commits where supported, without rewriting history.

## Alternatives
Personal account rejected for lack of separation; dedicated machine user account and fork-based operation considered but not chosen. App scoped installation and short-lived tokens suit the intended workflow, conditional on effective isolation.

## Boundary
App identity is not a security sandbox. Contents/Pull Requests write can authorize more operations than policy permits; [permissions](03-permissions.md), [rulesets](04-branches-rulesets.md) and [validation](08-validation.md) must enforce the prohibited effects. One App does not create a distinct GitHub identity per worker. The user owns App creation/installation, credentials and administrative changes. No organization or account-wide permission grant. No private repository access beyond explicitly approved installation. Laboratory uses a separate test App and only synthetic content. Neither App exists by virtue of this decision.

## References
D-05, D-09, SEC-009/014/015, GIT-009/014/015; ADR-010/013/019. Issue #25; S-02 #29 and S-08 #35.
