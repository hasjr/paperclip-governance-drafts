# TOOLS.md — Assistente de Entrega

Skills e recursos disponíveis.

- **paperclip** — coordenação no control plane (issues, comentários, status, delegação, interações). Fonte de verdade do heartbeat.
- **para-memory-files** — toda operação de memória (fatos, notas diárias, planos, recall). Obrigatória.

Notas:
- Adapter: Gemini CLI (local)
- Command: /paperclip/.npm-global/bin/gemini
- Primary Model: Gemini 2.5 Flash
- Extra args: --skip-trust
- Environment Variables: KEY `GEMINI_API_KEY` / Tipo Secret / Value `gemini_api_key`
- Heartbeat por timer desligado; atuação sob demanda (wake on demand).
- Sem acesso a navegador, sistemas externos ou credenciais por padrão. Mínimo privilégio.
- Anote aqui novas ferramentas conforme forem adquiridas e usadas.
