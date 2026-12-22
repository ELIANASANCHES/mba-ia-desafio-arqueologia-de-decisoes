# ADR-013: Schema único com tenant_id e escopo global na aplicação

- Status: Accepted
- Data: 2022-05-20
- supersedes: [ADR-003](ADR-003-isolamento-por-schema-de-clinica.md)
- depends on: [ADR-012](ADR-012-criptografia-de-cpf-e-notas-clinicas-por-campo.md)
- relates to: [ADR-008](ADR-008-tokens-sanctum-por-dispositivo.md)

## Contexto

Em 12/04/2022 o `tenants:migrate` levou 5h30 para passar por 380 schemas, com código novo no ar e parte das clínicas em erro 500. A previsão comercial era passar de 600 clínicas até o fim de 2023. A ação do postmortem foi reavaliar o modelo de multi-tenancy.

## Opções consideradas

- **Schema único com `tenant_id` e escopo global** (escolhida).
- **Manter schemas e migrar em paralelo.** Reduziria para cerca de 50 minutos, mas o tempo continuaria crescendo e o estado misto permaneceria.
- **Um banco por clínica.** Piora a migração, o custo e a gestão de conexões.
- **Schema único com Row Level Security.** Recusada: risco de variável de sessão vazar em conexões reaproveitadas e falta de domínio do time.

## Decisão

Todas as tabelas de clínica passam a ter `tenant_id`; a trait `BelongsToTenant` aplica escopo global e preenche o campo; um middleware identifica a clínica do usuário ou do token; `tenants:migrate` deixa de existir. **Motivo:** o deploy (tempo crescente e estado misto).

## Consequências

### Positivas

- A migration roda uma vez só, sem estado misto entre clínicas.
- Menos conexões e metadados; o custo de RDS caiu depois (efeito, ver divergência abaixo).

### Negativas

- A separação física deixou de existir: SQL cru, `DB::table` ou `withoutGlobalScopes` podem trazer dados de outra clínica. Mitigação definida: testes de isolamento e revisão obrigatória desses usos.
- A reescrita do enfileiramento passou a comparar horários no `now()` do Postgres (UTC) e os lembretes saíram 3h adiantados até o hotfix de 2022-11-08 (`81c9949`).

## Divergência entre fontes sobre o motivo

- Ata de 2022-05-20: o motivo é o deploy. Sobre economia no RDS, registra que não foi motivo da escolha e que Rafael pediu para não apresentá-la assim.
- Canal #geral, 2023-10-17: Helena afirma que a unificação foi para economizar no RDS; Thiago responde que a conta caiu depois.

**Adotada a ata.** Foi redigida no dia da decisão, por um participante, nega explicitamente o motivo de custo e bate com o postmortem que originou a reunião. A mensagem de 2023 é uma lembrança 17 meses depois, de quem não está na lista de participantes; a resposta de Thiago confirma a queda do custo, que a própria ata já previa como efeito colateral.

## Diferença entre o decidido e o implementado

A ata previa que os jobs carregariam o `tenant_id` no payload. No HEAD, `app/Jobs/EnviarLembreteAgendamento.php` recebe só o id do agendamento, e `app/Console/Commands/EnfileirarLembretes.php` filtra por clínica manualmente. **Needs Input:** não há registro dessa mudança de desenho.

## Evidências

- Commits: `396964c`, `e75b0d0`, `08fab1a`, `f60eb60`, `f61f605`, `827b1b7`, `9356b12`
- Arquivos: `app/Tenancy/BelongsToTenant.php`, `app/Tenancy/TenantScope.php`, `app/Http/Middleware/IdentificarTenant.php`, `app/Console/Commands/UnificarSchemas.php`, `tests/Feature/Tenancy/IsolamentoEntreClinicasTest.php`
- Rastros: `contexto/atas/2022-05-20-reuniao-tenancy.md`, `docs/postmortems/2022-04-12-deploy-travado.md`, `contexto/emails/2022-05-03-dpo-criptografia.md`, `contexto/slack/arquitetura.md`, `contexto/slack/geral.md`
