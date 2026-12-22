# ADR-015: WhatsApp como canal principal, com SMS de fallback

- Status: Accepted
- Data: 2023-09-12
- depends on: [ADR-014](ADR-014-whatsapp-direto-na-cloud-api-da-meta.md)
- amends: [ADR-006](ADR-006-sms-via-twilio-como-canal-de-lembrete.md)

## Contexto

O SMS era caro por mensagem e menos lido que o WhatsApp. No piloto com 40 clínicas (julho e agosto de 2023) as faltas caíram de 18% (SMS) para 11%.

## Opções consideradas

- **WhatsApp como principal e SMS como fallback** (escolhida).
- **Ficar só no SMS.** Recusada: custo por mensagem e menor leitura.

## Decisão

WhatsApp passa a ser o canal principal em todas as clínicas. Só recebe por WhatsApp o paciente com `aceita_whatsapp`; sem aceite, ou se a mensagem falhar, sai SMS.

## Consequências

### Positivas

- Queda de faltas de 18% para 11% nas clínicas do piloto.
- Entrou como cadeia sobre a interface existente, quase sem mexer no job.

### Negativas

- Depende do aceite do paciente, registrado no painel (no app, ficou para a versão seguinte).
- Duas integrações externas para manter.

## Notas

A ordem dos canais está fixa em `config/lembretes.php`.

## Evidências

- Commits: `e1dc55f`, `16d93d2`, `0e38e8f`
- Arquivos: `app/Lembretes/CanalComFallback.php`, `app/Lembretes/FabricaDeCanais.php`, `config/lembretes.php`
- Rastros: `contexto/slack/arquitetura.md`
