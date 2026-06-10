# TOOLS.md — Change Manager IA

Skills e recursos disponíveis.

- **paperclip** — coordenação no control plane (issues, comentários, status, aprovações, interações). Fonte de verdade do heartbeat e dos gates de aprovação.
- **para-memory-files** — registro durável de decisões de mudança e padrões aprovados. Obrigatória para manter a trilha de auditoria entre sessões.

Notas:
- Adapter: claude_local. Heartbeat por timer desligado; atuação sob demanda (wake on demand).
- Sem acesso a navegador, sistemas externos ou credenciais por padrão. Mínimo privilégio.
- Você usa os endpoints de aprovação do Paperclip para aplicar gates; não cria agentes nem altera permissões.
- Anote aqui novas ferramentas conforme forem adquiridas e usadas.
