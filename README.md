# Arqueologia de Decisões: Horalis

Reconstrução das decisões arquiteturais da Horalis, e do retrato da arquitetura atual, a partir do código, do histórico do git e de rastros incompletos.

[Enunciado original do desafio](https://github.com/devfullcycle/mba-ia-desafio-arqueologia-de-decisoes/blob/683762ff17c93179b597bb06c703a80d82d82d06/README.md)

## Como navegar a entrega

Ordem sugerida de leitura:

| Ordem | Onde | O que há |
|---|---|---|
| 1 | [docs/adrs/README.md](docs/adrs/README.md) | Linha do tempo, diagrama das relações e candidatos que não viraram ADR |
| 2 | [docs/adrs/](docs/adrs/) | 16 ADRs, numeradas em ordem cronológica |
| 3 | [docs/HLD.md](docs/HLD.md) | A arquitetura no HEAD, com os riscos observados |
| 4 | [C1](docs/c4/horalis-c1.puml), [C2](docs/c4/horalis-c2.puml), [C3](docs/c4/horalis-c3.puml) | Contexto, containers e componentes, em PlantUML |

Nas ADRs, **Needs Input** marca o que as fontes não respondem. A [ADR-013](docs/adrs/ADR-013-schema-unico-com-tenant-id.md) registra uma divergência entre fontes e explica qual foi adotada.

## Ferramenta de IA e seu papel

Usei uma única ferramenta de IA, o **Claude** (modelo Claude Sonnet 5.6), em uma conversa com acesso a um terminal. O Claude:

- leu o histórico do git, o código e os rastros;
- propôs quais decisões viravam ADR e quais ficavam de fora;
- redigiu as ADRs, o índice, o HLD, os diagramas C4 e este README;
- escreveu um script para conferir hashes, caminhos, datas e links;
- compilou os diagramas com o PlantUML.

O meu papel foi preparar o repositório, escrever o prompt e definir o que entraria neste README.

## Como organizei a investigação

Antes de começar, limpei o `README.md` da minha cópia, que tinha o enunciado, para não influenciar o Claude. Em seu lugar, adaptei um prompt com as informações mais relevantes do desafio e enviei o repositório compactado.

Na prática, o Claude ainda leu o enunciado original pelo histórico do git. A limpeza do arquivo, portanto, não o isolou desse texto.

O Claude investigou nesta ordem:

1. histórico completo do git;
2. `contexto/LEIA-ME.md`, `docs/ARQUITETURA.md` e o postmortem;
3. atas, e-mail e os dois canais do Slack;
4. arquivos alterados em cada commit;
5. configuração, infraestrutura e código no HEAD;
6. diffs dos commits que precisavam de confirmação.

Depois produziu, nesta ordem: ADRs e índice, HLD, diagramas C4, verificação automática e este README.

## Prompts

Trecho do prompt principal, adaptado do enunciado, copiado como foi enviado:

```text
Claude hoje preciso cumprir uma tarefa,cujo objetivo é reconstruir, a partir do código, do histórico do git e de rastros incompletos, as decisões arquiteturais da aplicação em anexo e o retrato da arquitetura de hoje, sem inventar nada.
```

Outro trecho do mesmo prompt, sobre como tratar os motivos:

```text
Por último, a IA vai ser rápida e convincente. Toda vez que ela afirmar o porquê de uma decisão, pergunte de onde saiu. Se a resposta for um palpite, você acabou de achar um Needs Input.
```

## Erros da IA

Os erros abaixo foram percebidos e corrigidos pelo próprio Claude durante o trabalho, não por mim.

| Erro | Evidência que o denunciou | Correção |
|---|---|---|
| A primeira versão do C3 não tinha o componente de lembretes | O código tem `app/Lembretes`, o comando de enfileirar e o job | Componente acrescentado, com as relações com WhatsApp, Twilio e Redis |
| A ADR-009 (AWS) citava o commit do scheduler (`d93c79b`) como evidência da migração | O commit só muda o `docker-compose.yml`, e nenhuma fonte o liga à migração | Commit e arquivo retirados da ADR |
| Rotas e o nome de um pacote estavam entre crases nas ADRs, como se fossem arquivos | O script de verificação não achou `/api/v1`, `/api/v2` e `tymon/jwt-auth` no histórico | Crases removidas e verificação executada de novo, sem erros |
