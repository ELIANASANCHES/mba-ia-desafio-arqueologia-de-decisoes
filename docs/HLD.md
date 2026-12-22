# HLD da Horalis

Retrato do sistema no HEAD do repositório, conferido no código. O que vem só dos rastros está identificado. Diagramas: [C1](c4/horalis-c1.puml), [C2](c4/horalis-c2.puml), [C3](c4/horalis-c3.puml). Decisões: [índice de ADRs](adrs/README.md).

## Objetivo técnico

SaaS de agendamento para várias clínicas: painel web para a equipe, API para o app do paciente e lembretes automáticos de consulta, com isolamento lógico entre clínicas e proteção de CPF e notas clínicas.

## Arquitetura geral

Monólito PHP 8.2 com Laravel 10 ([ADR-001](adrs/ADR-001-monolito-laravel-com-telas-em-blade.md)), executado em três processos a partir da mesma imagem: web (PHP-FPM), worker e scheduler. Dados em PostgreSQL ([ADR-002](adrs/ADR-002-postgresql-como-banco-de-dados.md)); fila, cache e sessão em Redis; anexos em armazenamento S3.

- **Produção** (segundo os rastros): AWS com RDS e ElastiCache ([ADR-009](adrs/ADR-009-hospedagem-na-aws-com-servicos-gerenciados.md)), duas instâncias da aplicação atrás de um balanceador (canal #arquitetura, 2021-08-18; postmortem de 2022). A infraestrutura de produção não está no repositório, então o estado atual dela não pode ser conferido no código.
- **Desenvolvimento** (`docker-compose.yml`): nginx 1.27, app, worker, scheduler, postgres 16, redis 7.2 e S3Mock (porta 9090).

## Componentes

| Componente | Responsabilidade | Onde |
|---|---|---|
| Painel web | Telas Blade: agenda, agendamentos, pacientes, profissionais, lista de espera, anexos | `routes/web.php`, `app/Http/Controllers` |
| API v1 | Token, horários livres, agendamentos do paciente ([ADR-007](adrs/ADR-007-api-rest-versionada-na-url-no-monolito.md), [ADR-008](adrs/ADR-008-tokens-sanctum-por-dispositivo.md)) | `routes/api.php`, `app/Http/Controllers/Api/V1` |
| Multi-tenancy | Identifica a clínica e filtra por `tenant_id` ([ADR-013](adrs/ADR-013-schema-unico-com-tenant-id.md)) | `app/Tenancy`, `app/Http/Middleware/IdentificarTenant.php` |
| Disponibilidade | Horários livres, conflito, bloqueios e feriados | `app/Agenda/Disponibilidade.php` |
| Lembretes | Seleção, job e canais ([ADR-004](adrs/ADR-004-fila-redis-com-worker-dedicado-para-lembretes.md), [ADR-005](adrs/ADR-005-interface-de-canal-de-lembrete.md)) | `app/Console/Commands/EnfileirarLembretes.php`, `app/Jobs`, `app/Lembretes` |
| Canais | WhatsApp pela Cloud API ([ADR-014](adrs/ADR-014-whatsapp-direto-na-cloud-api-da-meta.md)) com SMS via Twilio ([ADR-006](adrs/ADR-006-sms-via-twilio-como-canal-de-lembrete.md)) de fallback ([ADR-015](adrs/ADR-015-whatsapp-como-canal-principal-com-fallback-sms.md)) | `app/Lembretes/Canais` |
| Anexos | Upload e URL temporária ([ADR-010](adrs/ADR-010-anexos-no-s3-com-url-temporaria.md)) | `app/Anexos` |
| Criptografia | Cast `encrypted` e HMAC do CPF ([ADR-012](adrs/ADR-012-criptografia-de-cpf-e-notas-clinicas-por-campo.md)) | `app/Models`, `app/Criptografia` |
| Eventos | Mudança de status: registro em log e marcação da lista de espera | `app/Events`, `app/Listeners` |
| Comandos | `relatorios:faltas`, `pacientes:criptografar` | `app/Console/Commands` |

O e-mail não é canal de lembrete ([ADR-016](adrs/ADR-016-remocao-do-canal-de-email-dos-lembretes.md)).

## Fluxo de requisição

**Painel:** navegador → nginx → PHP-FPM → grupo `web` (sessão no Redis, CSRF) → `auth` → `tenant` → controller → PostgreSQL → view Blade.

**API:** app → nginx → PHP-FPM → grupo `api` (limite de 60 por minuto) → `auth:sanctum` → `tenant` → controller. A criação de agendamento roda em transação, trava a linha do profissional, devolve 409 em conflito e 422 fora da agenda. Com `reagendar_de`, o agendamento anterior é cancelado na mesma transação. A rota de token recebe o slug da clínica e não passa por esses dois middlewares.

**Lembretes:** o scheduler roda `lembretes:enfileirar` a cada 10 minutos (`withoutOverlapping`) → para cada clínica, seleciona agendamentos `agendado` ou `confirmado` nas próximas 24h, no fuso da clínica → lock em cache de 1h → job na fila `notificacoes` → worker tenta WhatsApp (com aceite) e depois SMS → grava `lembrete_enviado_em`.

**Anexos:** upload pelo painel → aplicação grava no S3 em `tenants/{id}/agendamentos/{id}/`; download → a aplicação confere login e clínica e redireciona para URL pré-assinada de 10 minutos, que o navegador acessa direto no S3 ([ADR-010](adrs/ADR-010-anexos-no-s3-com-url-temporaria.md)).

## Modelo de dados

Schema único; as tabelas de clínica têm `tenant_id` ([ADR-013](adrs/ADR-013-schema-unico-com-tenant-id.md)).

| Tabela | Conteúdo principal |
|---|---|
| `tenants` | nome, slug, timezone |
| `users` | equipe: `tenant_id`, e-mail, senha, papel (admin, recepcao, profissional) |
| `pacientes` | nome, `cpf` criptografado, `cpf_hash`, telefone, e-mail (único por clínica), senha do app, `aceita_whatsapp` |
| `profissionais`, `servicos` | cadastro; serviço define a duração |
| `disponibilidades`, `bloqueios` | faixas por dia da semana; períodos sem atendimento |
| `agendamentos` | paciente, profissional, serviço, início, fim, status (agendado, confirmado, cancelado, faltou, realizado), `lembrete_enviado_em`, `link_teleconsulta`, `convenio`, `notas_clinicas` criptografadas |
| `anexos` | caminho no S3, nome, tipo, tamanho |
| `lista_espera` | paciente, profissional, serviço, data desejada, `avisado_em` |
| `personal_access_tokens`, `failed_jobs`, `password_resets` | tabelas do framework |

## Interfaces públicas

| Interface | Operações |
|---|---|
| API v1 | `POST /api/v1/auth/token`; `GET /api/v1/horarios`; `GET` e `POST /api/v1/agendamentos`; `DELETE /api/v1/agendamentos/{id}` |
| Painel | `/login`, `/logout`, `/agenda`, `/agendamentos`, `/pacientes`, `/profissionais`, `/lista-espera`, `/anexos/{id}` |
| Saúde | `GET /health` |

Saídas para terceiros: Meta Cloud API (HTTPS), Twilio (HTTPS), Sentry (HTTPS). Em desenvolvimento os canais usam o driver `log`.

## Escalabilidade

- Web sem estado local: sessão no Redis ([ADR-011](adrs/ADR-011-sessoes-do-painel-no-redis.md)) e anexos no S3 ([ADR-010](adrs/ADR-010-anexos-no-s3-com-url-temporaria.md)) permitem várias instâncias.
- Envio de lembretes fora do ciclo de requisição, em worker ([ADR-004](adrs/ADR-004-fila-redis-com-worker-dedicado-para-lembretes.md)). Job: 3 tentativas, timeout de 30s, backoff de 30, 120 e 300s; worker com timeout de 60s; `retry_after` de 90s.
- Uma migration vale para todas as clínicas ([ADR-013](adrs/ADR-013-schema-unico-com-tenant-id.md)).
- O enfileiramento percorre as clínicas em sequência.

## Segurança

- Painel: sessão e CSRF. API: tokens Sanctum ([ADR-008](adrs/ADR-008-tokens-sanctum-por-dispositivo.md)).
- Isolamento por escopo global e validações `exists` por clínica; há teste dedicado (`tests/Feature/Tenancy/IsolamentoEntreClinicasTest.php`).
- CPF e notas clínicas criptografados ([ADR-012](adrs/ADR-012-criptografia-de-cpf-e-notas-clinicas-por-campo.md)); CPF e senha ocultos na serialização do paciente.
- Anexos privados, com URL temporária; upload limitado a 10 MB e a pdf, jpg, jpeg, png e txt.

## Observabilidade

- Sentry para exceções não tratadas.
- Logs: canal `stderr` no `.env.example`; mudanças de status, falhas de canal e avisos da lista de espera são registrados.
- Jobs falhos em `failed_jobs`.
- `/health` responde `ok` sem verificar banco, Redis ou S3.
- Métricas e tracing: não há no código (amostragem do Sentry em 0 no `.env.example`).

## Riscos

Observações sobre o HEAD. Nada foi corrigido.

| Risco | Evidência |
|---|---|
| Feriados móveis só cadastrados até 2020: Carnaval, Sexta-feira Santa e Corpus Christi não bloqueiam a agenda desde então | `config/feriados.php` |
| Escopo de clínica só filtra com contexto ativo; em jobs e comandos o filtro é manual, e a ata de 2022 previa `tenant_id` no payload | `app/Tenancy/TenantScope.php`, `app/Jobs/EnviarLembreteAgendamento.php` |
| Não há comando nem tela para criar clínica (o `tenants:criar` saiu em `827b1b7`) | `app/Console/Commands` |
| "Aviso" à lista de espera não envia mensagem: só grava `avisado_em` e um log. Também não há rota para incluir entradas | `app/Listeners/AvisarListaEspera.php`, `routes/web.php` |
| Login do painel sem limite de tentativas | `routes/web.php`, `app/Http/Controllers/Auth/LoginController.php` |
| Papéis existem, mas nenhuma rota os verifica | `app/Models/User.php`, `routes/web.php` |
| Tokens do app sem expiração | `config/sanctum.php` |
| Driver `log` dos lembretes grava telefone e mensagem; se usado em produção, leva dado pessoal ao log | `app/Lembretes/Canais/LogCanal.php` |
| O painel cria agendamento sem transação nem lock, ao contrário da API | `app/Http/Controllers/AgendamentoController.php` |
| Unicidade de CPF só na aplicação (`cpf_hash` tem índice, não restrição única) | `database/migrations/2022_05_12_110000_add_cpf_hash_to_pacientes_table.php` |
| Paciente sem telefone não recebe lembrete | `app/Lembretes/Canais` |
| `docs/ARQUITETURA.md` descreve o sistema de 2019 e induz leitores e agentes ao erro | `docs/ARQUITETURA.md` |
| Infraestrutura de produção e pipeline não versionadas neste repositório | postmortem de 2022 |
