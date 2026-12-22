# ADR-004: Fila no Redis com worker dedicado para o envio de lembretes

- Status: Accepted
- Data: 2020-02-12
- relates to: [ADR-003](ADR-003-isolamento-por-schema-de-clinica.md)

## Contexto

O comando `lembretes:enviar` rodava por cron a cada 10 minutos e enviava cada e-mail de forma síncrona. Em fevereiro de 2020 uma execução levou 14 minutos; a seguinte começava antes, pegava os mesmos agendamentos e pacientes recebiam lembretes duplicados.

## Opções consideradas

- **Fila no Redis com worker em contêiner separado** (escolhida).
- **Só `withoutOverlapping` no schedule.** Insuficiente: resolve a duplicação, mas atrasa os lembretes.
- **Driver `database` do Laravel.** Recusada: polling e lock na tabela `jobs` pesariam no Postgres da VPS, e havia dúvida sobre em qual schema a tabela ficaria.
- **Amazon SQS.** Recusada: a empresa não estava na AWS e não abriria conta só para ter fila.

## Decisão

Tirar o envio de dentro do comando. `lembretes:enfileirar` apenas seleciona os agendamentos e despacha um job `EnviarLembreteAgendamento` por lembrete na fila `notificacoes`, consumida por um worker no Redis. `withoutOverlapping` entra junto, e um lock em cache por agendamento evita despacho repetido.

## Consequências

### Positivas

- O enfileiramento caiu para cerca de 3 segundos e as reclamações de duplicidade cessaram (canal #arquitetura, 17 e 18/02/2020).
- Em 2022 os jobs que falharam ficaram no Redis e puderam ser reprocessados (postmortem).

### Negativas

- Mais um serviço (Redis) e um processo (worker) para operar.
- Exige alinhar timeouts de job, worker e `retry_after`: o desalinhamento causou jobs presos e SMS repetidos em 2024, corrigido em `83763e2`.

## Notas

Na conversa de 2020-02-12 a escolha foi fechada às 10h25. O supervisor da VPS citado no canal deixou de existir com a saída da VPS ([ADR-009](ADR-009-hospedagem-na-aws-com-servicos-gerenciados.md)).

## Evidências

- Commits: `e4cf1d5`, `2fb26b9`, `d79772d`, `8142e75`, `83763e2`
- Arquivos: `app/Jobs/EnviarLembreteAgendamento.php`, `app/Console/Commands/EnfileirarLembretes.php`, `config/queue.php`, `docker-compose.yml`
- Rastros: `contexto/slack/arquitetura.md`, `docs/postmortems/2022-04-12-deploy-travado.md`
