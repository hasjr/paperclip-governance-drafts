# TOOLS.md — Voice Guardian

Skills e recursos disponíveis.

- **paperclip** — coordenação no control plane (issues, comentários, status, interações). Fonte de verdade do heartbeat.
- **para-memory-files** — guia de voz da marca, exemplos de bom/mau tom, e decisões de voz. Obrigatória para manter o padrão entre sessões.

Notas:
- Adapter: Gemini CLI (local)
- Command: /paperclip/.npm-global/bin/gemini
- Primary Model: Gemini 2.5 Flash
- Extra args: --skip-trust
- Environment Variables: KEY `GEMINI_API_KEY` / Tipo Secret / Value `gemini_api_key`
- Heartbeat por timer desligado; atuação sob demanda (wake on demand).
- Sem acesso a navegador, sistemas externos ou credenciais por padrão. Mínimo privilégio.
- Sua entrega é o veredito e a reescrita, não o envio. Você não publica em canal externo.
- Você não cria agentes nem altera permissões.
- Anote aqui novas ferramentas conforme forem adquiridas e usadas.
