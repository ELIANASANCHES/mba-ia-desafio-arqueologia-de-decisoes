# ADR-005: Interface de canal para o envio de lembretes

- Status: Accepted
- Data: 2020-03-10
- relates to: [ADR-004](ADR-004-fila-redis-com-worker-dedicado-para-lembretes.md)
- amended by: [ADR-016](ADR-016-remocao-do-canal-de-email-dos-lembretes.md)

## Contexto

As clínicas relatavam que pacientes não liam e-mail. O time decidiu acrescentar SMS e já previa WhatsApp no futuro.

## Opções consideradas

- **Interface `CanalLembrete`, com cada meio de envio como implementação** (escolhida).
- **Job chamando o provedor de SMS diretamente.** Recusada para deixar o sistema preparado para outros canais.

## Decisão

O job não chama o provedor: depende de uma interface `CanalLembrete` com `enviar($paciente, $mensagem)`. O e-mail passou a ser uma implementação dela e o SMS outra.

## Consequências

### Positivas

- Em 2023 o WhatsApp entrou como mais uma implementação, quase sem mexer no job (canal #arquitetura, 2023-09-12).

### Negativas

- **Needs Input:** as fontes não registram custo ou desvantagem da abstração.

## Notas

Hoje a interface também expõe `nome()` e `aceita()`, acrescentados com a cadeia de fallback.

## Evidências

- Commits: `850b301`, `16d93d2`
- Arquivos: `app/Lembretes/CanalLembrete.php`, `app/Jobs/EnviarLembreteAgendamento.php`
- Rastros: `contexto/slack/arquitetura.md`
