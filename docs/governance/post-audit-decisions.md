# Complementary governance decisions — PD-01–PD-05

The Product Owner approved the decisions below during post-audit refinement of PR #48. This record complements the [original governance baseline](README.md). Concrete mechanisms require evidence in the [validation plan](08-validation.md) and independent review before release.

## PD-01 — D · Hybrid trust domains

Protect the human domain for administration, personal credentials, trusted issuance and mediation, formal approval, and merge. Run parallel development in isolated, least-privilege workspaces and run independent review in a separate, read-only-by-default domain. OS and provider isolation must be demonstrated for every admitted executor before G1. A worktree alone separates working files only. Dedicated non-admin Windows identities and VM fallback are options subject to equivalent evidence.

Before G1, demonstrate human credential and administrative isolation, separation across development sessions and profiles, reviewer independence, effective filesystem/process/credential boundaries, preservation of human approval and merge authority, and fail-closed handling when a boundary cannot be proven. These are operational criteria for the approved direction and do not add numbered rules.

## PD-02 — B · Temporary mediated CI elevation

Use the existing App. Normal agents have no workflow-write elevation. An isolated developer prepares the proposed change. An independent reviewer inspects the exact diff and its validation inputs before any elevated publication. Human authorization binds the demand, target, branch, paths and reviewed diff. Changes invalidate the authorization. Only the human-domain intermediary receives the temporary credential and publishes the authorized change. Suspend ordinary issuance while elevated, revoke the elevated token, restore baseline permissions and verify restoration and prior-token behavior. Preserve all rulesets, reviews, quality gates and human merge. Never use the App to obscure human authorship.

Protect inputs that affect the trusted CI result, including validation scripts, dependency manifests and lockfiles, reusable workflows and actions as applicable. Establish the mechanism in the G0 lab before official use or starting #22. G2 applies after the pipeline itself is evidenced. If the mechanism is unavailable or unproven, block the affected modification.

| Rule | Approved policy |
| --- | --- |
| PD-CI-001 | Nenhuma permissão elevada permanente para agentes |
| PD-CI-002 | Elevação exclusivamente autorizada pelo humano |
| PD-CI-003 | Vincular autorização ao escopo e diff revisado |
| PD-CI-004 | Token elevado inacessível aos agentes |
| PD-CI-005 | Publicação por intermediário confiável |
| PD-CI-006 | Revisão independente antes da publicação elevada |
| PD-CI-007 | Revogação e restauração das permissões após uso |
| PD-CI-008 | Nenhum bypass dos rulesets |
| PD-CI-009 | Evidências sanitizadas de todas as elevações |
| PD-CI-010 | Bloquear alterações caso o mecanismo não seja homologado |

## PD-03 — B · On-demand issuance and assisted renewal

The minimal AEK Credential Utility belongs to the Foundation human domain. Keep the App private key, JWT, utility and its configuration outside agent control. Prefer authorized operations mediated on demand. When a direct token is justified and demonstrated safe, bind the shortest effective credential to repository, profile, session and demand. Assist renewal only via a proven secure path or pause and resume with work preserved. Expired credentials stop remote authenticated operations. Local authorized work may continue. Preserve scope, avoid duplicate side effects after an ambiguous interruption and prohibit personal credential fallback.

Maintain safe custody for individual revocation. Human emergency suspension of the App installation is the global kill switch for remote automation. Stop local processes separately, assess in-flight operations and verify that old credentials cannot regain access before resumption. Log lifecycle events with sanitized scope, timing, decision, actor and outcome. #25 coordinates the utility, #27 verifies compatibility, #35 provides the development subset before G1, #37 models threats, and #43 retains the separate product-integration gate. The automated product broker remains an EP-09 deliverable.

| Rule | Approved policy |
| --- | --- |
| PD-CRED-001 | Emissor executado exclusivamente no domínio confiável |
| PD-CRED-002 | Chave privada e JWT inacessíveis aos agentes |
| PD-CRED-003 | Emissão de tokens sob demanda |
| PD-CRED-004 | Token restrito ao repositório e perfil autorizado |
| PD-CRED-005 | Vinculação da emissão à sessão e demanda |
| PD-CRED-006 | Renovação assistida na Foundation |
| PD-CRED-007 | Proibir ampliação automática de permissões |
| PD-CRED-008 | Proibir fallback para credenciais pessoais |
| PD-CRED-009 | Bloquear operações autenticadas após expiração |
| PD-CRED-010 | Revogar credenciais ao encerrar atividades |
| PD-CRED-011 | Permitir suspensão emergencial da instalação |
| PD-CRED-012 | Proteger código e configurações do emissor |
| PD-CRED-013 | Auditoria sanitizada de todo o ciclo de vida |
| PD-CRED-014 | Preferir intermediação quando tokens forem excessivamente abrangentes |
| PD-CRED-015 | Credential Broker automatizado reservado à evolução do produto |

## PD-04 — A · Conditional assessment of a GitHub Organization

Keep the repository in the personal account. Prioritize TP-01, TP-12, TP-17 and TP-20 in an equivalent G0 lab. Record plan, visibility, ruleset and App capability equivalence. If a mandatory control fails, diagnose the cause and repeat the check after controlled correction. Evaluate Organization Free in a disposable lab only if the limitation is shown to be specific to personal ownership. Block G1 while any required protection remains unproven. Transfer or purchase requires specific human authorization. If separately authorized, preserve history and backlog and revalidate ownership, credentials, protective rules, links and integrations before release.

| Rule | Approved policy |
| --- | --- |
| PD-ORG-001 | Manter o repositório pessoal como estratégia inicial |
| PD-ORG-002 | Validar controles em laboratório equivalente |
| PD-ORG-003 | Não enfraquecer controles para permanecer na conta pessoal |
| PD-ORG-004 | Avaliar Organization Free quando houver limitação comprovada do modelo pessoal |
| PD-ORG-005 | Exigir homologação antes de qualquer migração oficial |
| PD-ORG-006 | Exigir autorização humana específica para transferência |
| PD-ORG-007 | Preservar histórico, backlog e rastreabilidade |
| PD-ORG-008 | Revalidar identidades, credenciais, rulesets e integrações após transferência |
| PD-ORG-009 | Exigir aprovação específica para contratação de plano pago |
| PD-ORG-010 | Manter G1 bloqueado enquanto controles obrigatórios não forem comprovados |

## PD-05 — C · Selective mediation by risk

ALLOW permits an operation inside proven limits. ASK requires specific human authorization. DENY blocks operations outside policy or with unproven mandatory protection. MEDIATED describes an execution path after authorization and confers no authority. Use selective mediation when a usable credential would otherwise also permit forbidden operations. If mediation is unavailable, use human-assisted execution where independently allowed, or block. Planning may propose backlog changes without unrestricted Issues write. Protect approved decisions and requirements. Permit direct branch writes only when restriction to an assigned branch is effective. Reserve official release publication to humans in Foundation.

CRITICAL and HIGH findings block. Only eligible MEDIUM or LOW operational risks can be accepted by a human. A mandatory control remains binding at every severity. Record ID, affected scope and gate, severity, impact, rationale, compensating measures, owner, expiry or review trigger, evidence and authorizing human. Reassess on scope, control, provider or threat changes. Monitoring does not replace mandatory prevention.

| Rule | Approved policy |
| --- | --- |
| PD-RISK-001 | Proibir aceitação de riscos CRITICAL e HIGH |
| PD-RISK-002 | Proibir exceções a controles obrigatórios |
| PD-RISK-003 | Distinguir risco operacional de violação de segurança |
| PD-RISK-004 | Exigir autorização humana para aceitação de risco |
| PD-RISK-005 | Registrar justificativa e medidas compensatórias |
| PD-RISK-006 | Delimitar escopo e validade da aceitação |
| PD-RISK-007 | Reavaliar riscos após mudanças relevantes |
| PD-RISK-008 | Intermediar operações com permissões excessivamente abrangentes |
| PD-RISK-009 | Não expor credenciais do intermediário aos agentes |
| PD-RISK-010 | Proteger decisões e requisitos já aprovados |
| PD-RISK-011 | Restringir operações sobre branches não atribuídas |
| PD-RISK-012 | Reservar publicação de releases à autoridade humana na Foundation |
| PD-RISK-013 | Utilizar execução assistida quando a intermediação não estiver disponível |
| PD-RISK-014 | Bloquear operações sem controles comprovados |
| PD-RISK-015 | Não considerar monitoramento como substituto de prevenção obrigatória |
