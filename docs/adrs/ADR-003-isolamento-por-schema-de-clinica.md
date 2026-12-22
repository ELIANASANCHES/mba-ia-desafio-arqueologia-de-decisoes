# ADR-003: Um schema do PostgreSQL por clínica

- Status: Superseded
- Data: 2019-04-02
- depends on: [ADR-002](ADR-002-postgresql-como-banco-de-dados.md)
- superseded by: [ADR-013](ADR-013-schema-unico-com-tenant-id.md)

## Contexto

O sistema guarda dados de saúde, sensíveis pela LGPD. O advogado da empresa recomendou isolar os dados de cada clínica da forma mais forte que fosse viável, para que um erro de programação não expusesse pacientes de uma clínica para outra.

## Opções consideradas

- **Um schema por clínica** (`clinica_<slug>`) (escolhida).
- **Banco único com coluna `clinica_id` filtrada nas consultas.** Descartada: bastaria uma consulta sem o filtro para mostrar dados de outra clínica.

## Decisão

Cada clínica ganha um schema com as mesmas tabelas; `public` guarda o que é comum. A aplicação identifica a clínica pelo usuário logado e ajusta o `search_path` por requisição. Migrations das clínicas rodam schema a schema com `tenants:migrate`.

## Consequências

### Positivas

- Uma consulta esquecida não enxerga dados de outra clínica (ata de 2019 e documento de arquitetura).

### Negativas

- Foi preciso manter comandos próprios para migrar todos os schemas e criar schema de clínica nova (`797ec44`, `47031f4`).
- O tempo de migration cresceu com o número de clínicas. Em 12/04/2022, 380 schemas levaram cerca de 5h30, com erro 500 nas clínicas ainda não migradas (postmortem).

## Notas

Esta decisão não vale mais. O documento de arquitetura de 2019 ainda a descreve como vigente.

## Evidências

- Commits: `3b304c1`, `7a4da6a`, `797ec44`, `47031f4`, `827b1b7`
- Arquivos: `app/Tenancy/GerenciadorSchemas.php`, `app/Http/Middleware/DefinirSchemaTenant.php`, `app/Console/Commands/TenantsMigrate.php`
- Rastros: `contexto/atas/2019-04-02-kickoff-tecnico.md`, `docs/ARQUITETURA.md`, `docs/postmortems/2022-04-12-deploy-travado.md`
