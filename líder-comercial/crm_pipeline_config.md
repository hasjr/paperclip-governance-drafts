# Configuração do Pipeline CRM (Mentoria RNC)

Este documento define os estágios, campos obrigatórios e automações sugeridas para o CRM da AH! Consulting (helvecio.pro/portal).

## 1. Estágios do Funil

| Estágio | Definição | Ação Necessária |
| :--- | :--- | :--- |
| **Lead (Inbox)** | Interesse inicial captado (WhatsApp/LP/Indicação) | Qualificar fit básico |
| **Agendado** | Conversa de Ajuste marcada no calendário | Preparar histórico/contexto do lead |
| **Conversa Realizada** | Reunião de 30min concluída | Mover para 'Proposta' ou 'Perdido' |
| **Proposta Enviada** | PDF/Link enviado ao cliente | Iniciar cadência de follow-up |
| **Negociação** | Objeções sendo tratadas | Executante de Entrega assume 100% |
| **Fechado (Ganho)** | Pagamento confirmado / Contrato assinado | Iniciar Onboarding |
| **Perdido / Standby** | Sem fit ou "não é o momento" | Marcar motivo da perda |

## 2. Campos Obrigatórios por Estágio

### Lead (Inbox)
- **Origem:** (WhatsApp Inbound, WhatsApp Outbound, Indicação, LinkedIn, Instagram)
- **Quem indicou:** (Caso origem seja Indicação)
- **Dor Principal:** (Breve resumo)

### Proposta Enviada
- **Plano:** (Starter, Core, Premium)
- **Valor Final:** (R$)
- **Data Prevista de Fechamento:**

## 3. Lógica de Indicação (Referral Tracking)
- Todo lead vindo de **Indicação** deve ter o campo `Indicador` preenchido com o nome do cliente/parceiro.
- **Automação:** Ao mover um lead de indicação para 'Fechado (Ganho)', gerar uma tarefa para o Líder Comercial: *"Processar recompensa/agradecimento para [Nome do Indicador]"*.

## 4. Cadência de Follow-up (Visão CRM)
- O CRM deve disparar lembretes para o Líder Comercial baseados no tempo desde o envio da proposta:
    - **D+2:** Follow-up 1 (WhatsApp)
    - **D+5:** Follow-up 2 (Valor/Prova Social)
    - **D+10:** Follow-up final / Standby
