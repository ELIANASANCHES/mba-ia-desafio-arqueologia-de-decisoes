# ADR-002: PostgreSQL como banco de dados

- Status: Accepted
- Data: 2019-04-02

## Contexto

O sistema precisava persistir agenda, pacientes e, desde o kickoff, dados de saúde isolados por clínica. A ata registra o banco como item já encaminhado.

## Opções consideradas

- **PostgreSQL** (escolhida).
- **Needs Input:** nenhuma fonte cita alternativa de banco avaliada.

## Decisão

Usar PostgreSQL. A ata do kickoff diz apenas que o Rafael já o tinha configurado.

**Needs Input:** o motivo da escolha não está registrado. Falta saber por que PostgreSQL e se algum recurso dele (como schemas) pesou antes da conversa com o advogado.

## Consequências

### Positivas

- O recurso de schemas do PostgreSQL sustentou o isolamento por clínica de 2019 a 2022 ([ADR-003](ADR-003-isolamento-por-schema-de-clinica.md)).
- O banco acompanhou a ida para a nuvem como serviço gerenciado (RDS, [ADR-009](ADR-009-hospedagem-na-aws-com-servicos-gerenciados.md)).

### Negativas

- Havia preocupação registrada com a carga no Postgres na VPS (2020-02-12) e com o limite de conexões do RDS (2022-05-20).
- **Needs Input:** as fontes não registram desvantagens avaliadas no momento da escolha.

## Notas

A versão no ambiente de desenvolvimento subiu ao longo do tempo (11 no commit inicial, 16 no HEAD). Upgrades de versão não mudam esta decisão.

## Evidências

- Commits: `c5c258b`, `3962b4f`, `c83bd4a`, `989d7cc`
- Arquivos: `docker-compose.yml`, `config/database.php`, `.env.example`
- Rastros: `contexto/atas/2019-04-02-kickoff-tecnico.md`, `contexto/slack/arquitetura.md`, `contexto/atas/2022-05-20-reuniao-tenancy.md`
