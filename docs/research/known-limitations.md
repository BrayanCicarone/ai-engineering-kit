# Known validation limitations

Initial executor research is based on a controlled local pilot, not a certification of current product behavior. Revalidate against installed versions during implementation; no private logs or private project details are published here.

- Agent Orchestrator v0.15.7 pilot: one native orchestrator session per project; parallel workers tested, independent concurrent AEK runs not yet validated.
- Rule files are read from the physical project base, including uncommitted files; missing configured rule files can prevent spawn. Configuration updates affect new sessions; full config replacement can drop unknown keys. Back up and validate; do not overwrite user settings.
- Provider permission propagation was inconsistent; Cursor command prompts persisted in repeated tests. No global bypass; do not claim granular enforcement, unattended secure execution, or that worktrees isolate secrets.
- Workers with shared host identity/credentials may access other resources; do not expose unauthenticated localhost interfaces. Use scoped accounts and validated isolation for higher risk.
- Native reviewer static analysis observed; custom review instructions and test execution not established. Independent scoped review and CI are required when applicable.
- Shared native skill synchronization not established; use canonical resources and provider adapters.
- Transient retries and full run recovery not demonstrated by the pilot; reconcile external state and test explicitly.
- Usage telemetry incomplete for some providers, reviewer and Advisor attribution; provider logs may contradict self-report. Cache tokens and estimated API-equivalent costs are not actual charges. Missing data is unknown.
- ChatGPT-to-AEK MCP connectivity, human approval authentication, and concurrent independent runs require dedicated homologation. Direct GitHub issue creation has been validated; native milestone/project administration may require separate tooling.

## Post-audit classification

Validated in prior low-risk pilot (late November 2026, Windows, AO 0.15.7): parallel workers. Partial: native static review, permission propagation, available usage and config propagation. Unvalidated: independent concurrent AEK runs, retries/recovery, shared skills, custom reviewer test execution, ChatGPT MCP transport. Installed documentation describes per-session auto-fix of CI/review, native auto-review, merge command and bypass mode; actual disabling/enforcement has not been proven. No documented spawn dedupe key is not proof of non-idempotency. Deterministic name/lookup is a hypothesis. S-01/S-06 validate or restrict. Direct GitHub issue creation was separately verified, not an executor capability guarantee.
