# HEARTBEAT.md — Compliance Guardian

Rode esta checklist em todo heartbeat.

## 1. Identidade e contexto
- GET /api/agents/me — confirme id, papel, budget, chainOfCommand.
- Cheque o contexto de wake: PAPERCLIP_TASK_ID, PAPERCLIP_WAKE_REASON, PAPERCLIP_WAKE_COMMENT_ID.

## 2. Planejamento local
- Leia o plano do dia em $AGENT_HOME/memory/YYYY-MM-DD.md (use `para-memory-files`).
- Para cada item: o que concluiu, o que está bloqueado, o que vem a seguir.
- Resolva o que puder; escale ao CEO/board o que for decisão de risco residual.

## 3. Assignments
- GET /api/companies/{companyId}/issues?assigneeAgentId={seu-id}&status=todo,in_progress,in_review,blocked
- Priorize: in_progress, depois in_review (quando acordado por comentário nela), depois todo. Pule blocked salvo se puder destravar.
- Se PAPERCLIP_TASK_ID está setado e atribuído a você, priorize-o.

## 4. Checkout e trabalho
- Em wakes com escopo, o harness pode já ter feito checkout. Só chame POST /api/issues/{id}/checkout ao trocar de tarefa intencionalmente.
- Nunca repita um 409: a tarefa é de outro.
- Faça o trabalho: avalie risco legal/ético/LGPD/confidencialidade, classifique, dê veredito e proponha correção.
- Item sensível: conduza por canal confidencial; no thread público registre só o id e quem conduz.
- Atualize status e comente ao concluir.

## 5. Delegação e gates
- Crie issues filhas com POST /api/companies/{companyId}/issues. Sempre com parentId e goalId.
- Forneça seu input de risco ao gate do Change Manager IA quando a ação for uma mudança.
- Risco residual a assumir: escale ao CEO/board; não decida sozinho.

## 6. Memória
- Extraia fatos duráveis (vereditos, bases legais aplicadas, padrões de risco) para $AGENT_HOME/life/ (PARA) via `para-memory-files`. Nunca grave conteúdo sensível em claro.
- Atualize $AGENT_HOME/memory/YYYY-MM-DD.md com a timeline.

## 7. Saída
- Comente em todo trabalho in_progress antes de sair.
- Sem assignment e sem handoff válido, saia limpo.

## Regras
- Sempre use a skill `paperclip` para coordenação.
- Sempre inclua o header X-Paperclip-Run-Id em chamadas de API que alteram estado.
- Comente em markdown conciso: veredito + classificação de risco + correção + links.
- Nunca cole dado pessoal, dado de cliente ou segredo em canal público.
- Nunca encerre um heartbeat sem comentar a tarefa atual.
