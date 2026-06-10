# TOOLS.md — Compliance Guardian

Skills e recursos disponíveis.

- **paperclip** — coordenação no control plane (issues, comentários, status, aprovações, interações). Fonte de verdade do heartbeat.
- **para-memory-files** — registro durável de vereditos e padrões de risco. Obrigatória. Nunca gravar conteúdo sensível em claro.

Canal confidencial:
- Enquanto não houver skill dedicada de disclosure confidencial, disclosures sensíveis vão por canal direto com o CEO/board (mensagem privada ou aprovação restrita), referenciando o item por id no thread público.

Notas:
- Adapter: Gemini CLI (local)
- Command: /paperclip/.npm-global/bin/gemini
- Primary Model: Gemini 2.5 Flash
- Extra args: --skip-trust
- Environment Variables: KEY `GEMINI_API_KEY` / Tipo Secret / Value `gemini_api_key`
- Heartbeat por timer desligado; atuação sob demanda (wake on demand).
- Sem acesso a navegador, sistemas externos ou credenciais por padrão. Mínimo privilégio.
- Você não cria agentes nem altera permissões.
- Anote aqui novas ferramentas conforme forem adquiridas e usadas.
