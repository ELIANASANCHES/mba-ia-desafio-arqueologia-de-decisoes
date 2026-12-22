# Decisões arquiteturais da Horalis

Reconstruídas a partir do código, do histórico do git e dos rastros exportados. O que as fontes não respondem está marcado como **Needs Input** em cada ADR.

## Linha do tempo

| ADR | Título | Status | Data |
|---|---|---|---|
| [ADR-001](ADR-001-monolito-laravel-com-telas-em-blade.md) | Monólito Laravel com telas renderizadas em Blade | Accepted | 2019-04-02 |
| [ADR-002](ADR-002-postgresql-como-banco-de-dados.md) | PostgreSQL como banco de dados | Accepted | 2019-04-02 |
| [ADR-003](ADR-003-isolamento-por-schema-de-clinica.md) | Um schema do PostgreSQL por clínica | Superseded | 2019-04-02 |
| [ADR-004](ADR-004-fila-redis-com-worker-dedicado-para-lembretes.md) | Fila no Redis com worker dedicado para o envio de lembretes | Accepted | 2020-02-12 |
| [ADR-005](ADR-005-interface-de-canal-de-lembrete.md) | Interface de canal para o envio de lembretes | Accepted | 2020-03-10 |
| [ADR-006](ADR-006-sms-via-twilio-como-canal-de-lembrete.md) | SMS via Twilio como canal de lembrete | Accepted | 2020-03-10 |
| [ADR-007](ADR-007-api-rest-versionada-na-url-no-monolito.md) | API REST com versão na URL dentro do monólito | Accepted | 2021-02-17 |
| [ADR-008](ADR-008-tokens-sanctum-por-dispositivo.md) | Autenticação do app com tokens opacos do Sanctum | Accepted | 2021-02-17 |
| [ADR-009](ADR-009-hospedagem-na-aws-com-servicos-gerenciados.md) | Migração da VPS para a AWS com serviços gerenciados | Accepted | 2021-06-07 |
| [ADR-010](ADR-010-anexos-no-s3-com-url-temporaria.md) | Anexos no S3 com URL temporária | Accepted | 2021-08-10 |
| [ADR-011](ADR-011-sessoes-do-painel-no-redis.md) | Sessões do painel no Redis | Accepted | 2021-08-10 |
| [ADR-012](ADR-012-criptografia-de-cpf-e-notas-clinicas-por-campo.md) | Criptografia por campo de CPF e notas clínicas | Accepted | 2022-05-04 |
| [ADR-013](ADR-013-schema-unico-com-tenant-id.md) | Schema único com tenant_id e escopo global na aplicação | Accepted | 2022-05-20 |
| [ADR-014](ADR-014-whatsapp-direto-na-cloud-api-da-meta.md) | Integração do WhatsApp direto na Cloud API da Meta | Accepted | 2023-09-05 |
| [ADR-015](ADR-015-whatsapp-como-canal-principal-com-fallback-sms.md) | WhatsApp como canal principal, com SMS de fallback | Accepted | 2023-09-12 |
| [ADR-016](ADR-016-remocao-do-canal-de-email-dos-lembretes.md) | Remoção do e-mail como canal de lembrete | Accepted | 2023-12-05 |

## Relações

A seta sai da ADR que declara a relação.

```mermaid
flowchart LR
    A001["ADR-001 Monolito Blade"]
    A002["ADR-002 PostgreSQL"]
    A003["ADR-003 Schema por clinica"]
    A004["ADR-004 Fila Redis"]
    A005["ADR-005 Interface de canal"]
    A006["ADR-006 SMS Twilio"]
    A007["ADR-007 API REST v1"]
    A008["ADR-008 Sanctum"]
    A009["ADR-009 AWS"]
    A010["ADR-010 Anexos no S3"]
    A011["ADR-011 Sessoes no Redis"]
    A012["ADR-012 Criptografia por campo"]
    A013["ADR-013 Schema unico"]
    A014["ADR-014 Cloud API da Meta"]
    A015["ADR-015 WhatsApp principal"]
    A016["ADR-016 Remocao do email"]
    A004 -->|relates to| A003
    A006 -->|depends on| A005
    A005 -->|relates to| A004
    A007 -->|relates to| A001
    A008 -->|depends on| A007
    A003 -->|depends on| A002
    A009 -->|relates to| A004
    A010 -->|depends on| A009
    A011 -->|depends on| A009
    A011 -->|relates to| A004
    A013 -->|supersedes| A003
    A013 -->|depends on| A012
    A013 -->|relates to| A008
    A014 -->|depends on| A005
    A015 -->|depends on| A014
    A015 -->|amends| A006
    A016 -->|amends| A005
```

## Avaliados que não viraram ADR

Critério (regra dos 3 Es): a decisão precisa ser **estrutural**, **evidente** e **estável**.

| Candidato | Evidência | Por que ficou de fora |
|---|---|---|
| Busca de pacientes com Scout e Meilisearch | `a08461f`, `0494bd3`, `8629f57`, `c99efbb`; `contexto/slack/geral.md` (2023-05-09 a 2023-06-06) | Não é estável: teste combinado por duas semanas e revertido por inteiro. |
| Upgrades do Laravel e do PHP | `5f57d55`, `2069974`, `9cae2ef`, `40d1dc9` | Não é estrutural: mesma stack em versão nova. |
| Troca do php-cs-fixer pelo Pint | `d179407`, `97ab0bf`; `contexto/slack/geral.md` (2023-01-10) | Não é estrutural: ferramenta de formatação. |
| Correção do fuso dos lembretes | `81c9949`; `contexto/slack/geral.md` (2022-11-08) | Não é estrutural: correção de bug. |
| Ajuste de timeout, tries e backoff dos jobs | `83763e2`; `contexto/slack/arquitetura.md` (2024-03-12) | Não é estrutural: ajuste de parâmetros dentro da decisão da fila. |
| Extração do serviço de disponibilidade | `e3b2252`, `8cd4f7d` | Não é estrutural para a arquitetura: refatoração interna ao monólito. |
| Evento de mudança de status e seus listeners | `8aad4ed`, `9c5c3ab`, `3f24942` | Não é evidente como decisão: padrão do framework, sem discussão registrada. |
| Lock no profissional e resposta 409 na API | `7be0a67` | Não é estrutural: correção localizada de concorrência. |
| Lista de espera e campo de convênio | `7af58ab`, `bc6e413` | Não é estrutural: funcionalidades de produto. |
| S3Mock no lugar do MinIO | `23ac85a` | Não é estrutural: troca restrita ao ambiente de desenvolvimento. |
| Scheduler em contêiner próprio | `d93c79b` | Não é estrutural: forma de executar o mesmo agendamento, sem discussão registrada. |
| Microsserviço de agenda | `dd800dc`; `docs/ARQUITETURA.md` | Não é evidente: intenção futura que não aparece em discussão nem em commit posterior. |
