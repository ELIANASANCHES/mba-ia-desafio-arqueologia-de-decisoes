# ADR-009: Migração da VPS para a AWS com serviços gerenciados

- Status: Accepted
- Data: 2021-06-07
- relates to: [ADR-004](ADR-004-fila-redis-com-worker-dedicado-para-lembretes.md)

## Contexto

Desde o kickoff, produção rodava em uma única VPS com nginx, PHP-FPM, PostgreSQL e cron, administrada pelo Rafael.

## Opções consideradas

- **AWS, com RDS e ElastiCache** (escolhida).
- **Permanecer na VPS** (situação anterior).
- **Needs Input:** nenhuma fonte registra se outros provedores ou formatos foram avaliados.

## Decisão

Migrar aplicação, worker, banco (RDS) e Redis (ElastiCache) para a AWS e desligar a VPS. A migração terminou na sexta anterior a 2021-06-07.

**Needs Input:** o motivo da migração não está registrado. Falta saber o que a disparou (capacidade, disponibilidade, operação, custo ou outro) e quem decidiu. Mensagens de 2020 sobre a VPS apertada e sobre "um dia ir para lá" são anteriores e não são registro do motivo.

## Consequências

### Positivas

- Banco e Redis passaram a ser serviços gerenciados.
- Depois dela vieram a segunda instância atrás do balanceador e os anexos no S3 ([ADR-010](ADR-010-anexos-no-s3-com-url-temporaria.md)).

### Negativas

- Scripts de deploy, crontab e supervisor da VPS deixaram de valer (`cad4e26`).
- **Needs Input:** não há no repositório a definição da infraestrutura de produção nem a pipeline de deploy citada no postmortem. Falta saber onde vivem.

## Notas

`scripts/deploy.sh` existe apenas no histórico. A preparação para balanceador aparece antes do anúncio (`69b2887`, 2021-05-11).

## Evidências

- Commits: `69b2887`, `cad4e26`
- Arquivos: `app/Http/Middleware/TrustProxies.php`, `scripts/deploy.sh`
- Rastros: `contexto/slack/arquitetura.md`, `contexto/atas/2019-04-02-kickoff-tecnico.md`, `docs/ARQUITETURA.md`, `docs/postmortems/2022-04-12-deploy-travado.md`
