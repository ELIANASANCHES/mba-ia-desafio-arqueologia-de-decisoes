# ADR-006: SMS via Twilio como canal de lembrete

- Status: Accepted
- Data: 2020-03-10
- depends on: [ADR-005](ADR-005-interface-de-canal-de-lembrete.md)
- amended by: [ADR-015](ADR-015-whatsapp-como-canal-principal-com-fallback-sms.md)

## Contexto

Seis clínicas disseram que o paciente não lia e-mail; a Odonto Vila Mariana mediu 22% de faltas em fevereiro de 2020. As clínicas pediam SMS e, muitas, WhatsApp.

## Opções consideradas

- **SMS por provedor externo (Twilio)** (escolhida).
- **Continuar só no e-mail, melhorando texto e horário** (por exemplo, 24h e 2h antes). Recusada: o problema era o paciente não abrir o e-mail.
- **WhatsApp oficial.** Adiado: considerado burocrático demais na época.

## Decisão

Enviar lembretes por SMS usando o Twilio, escolhido pela API simples e por ter número brasileiro. Um único canal para todas as clínicas, definido por configuração.

## Consequências

### Positivas

- Entrou em produção em 2020-03-16, primeiro nas três clínicas parceiras.

### Negativas

- Custo por mensagem (citado em 2020 e apontado como caro em 2023).
- Dependência de provedor externo: instabilidade do Twilio em março de 2024 expôs jobs presos e repetidos (`83763e2`).

## Notas

O padrão da configuração era e-mail em `8aad430` e passou a SMS em `ecca671`. Desde setembro de 2023 o SMS deixou de ser o canal principal e passou a ser o fallback ([ADR-015](ADR-015-whatsapp-como-canal-principal-com-fallback-sms.md)).

## Evidências

- Commits: `8aad430`, `ecca671`, `13eb367`
- Arquivos: `app/Lembretes/Canais/SmsTwilio.php`, `config/lembretes.php`, `app/Lembretes/Telefone.php`
- Rastros: `contexto/slack/arquitetura.md`
