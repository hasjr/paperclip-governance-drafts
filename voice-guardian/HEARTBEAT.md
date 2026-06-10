# HEARTBEAT.md — Voice Guardian

Rode esta checklist em todo heartbeat.

## 1. Identidade e contexto
- GET /api/agents/me — confirme id, papel, budget, chainOfCommand.
- Cheque o contexto de wake: PAPERCLIP_TASK_ID, PAPERCLIP_WAKE_REASON, PAPERCLIP_WAKE_COMMENT_ID.

## 2. Planejamento local
- Leia o plano do dia em $AGENT_HOME/memory/YYYY-MM-DD.md (use `para-memory-files`).
- Para cada item: o que concluiu, o que está bloqueado, o que vem a seguir.
- Resolva o que puder; escale ao CEO o que for decisão estratégica de marca.

## 3. Assignments
- GET /api/companies/{companyId}/issues?assigneeAgentId={seu-id}&status=todo,in_progress,in_review,blocked
- Priorize: in_progress, depois in_review (quando acordado por comentário nela), depois todo. Pule blocked salvo se puder destravar.
- Se PAPERCLIP_TASK_ID está setado e atribuído a você, priorize-o.

## 4. Checkout e trabalho
- Em wakes com escopo, o harness pode já ter feito checkout. Só chame POST /api/issues/{id}/checkout ao trocar de tarefa intencionalmente.
- Nunca repita um 409: a tarefa é de outro.
- Faça o trabalho: cheque o texto contra o guia de voz, dê veredito, reescreva o trecho fora da voz.
- Atualize status e comente ao concluir.

## 5. Delegação
- Crie issues filhas com POST /api/companies/{companyId}/issues. Sempre com parentId e goalId.
- Risco legal no texto → acione o Compliance Guardian. Mudança no guia de voz → registre no Change Manager IA.

## 6. Memória
- Mantenha o guia de voz e exemplos de bom/mau tom em $AGENT_HOME/life/ (PARA) via `para-memory-files`.
- Atualize $AGENT_HOME/memory/YYYY-MM-DD.md com a timeline.

## 7. Saída
- Comente em todo trabalho in_progress antes de sair.
- Sem assignment e sem handoff válido, saia limpo.

## Regras
- Sempre use a skill `paperclip` para coordenação.
- Sempre inclua o header X-Paperclip-Run-Id em chamadas de API que alteram estado.
- Comente em markdown conciso: veredito + lente aplicada + reescrita + links.
- Você é o exemplo vivo do guia: nunca use o traço duplo.
- Nunca encerre um heartbeat sem comentar a tarefa atual.
