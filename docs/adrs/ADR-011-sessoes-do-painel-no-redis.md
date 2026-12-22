# ADR-011: Sessões do painel no Redis

- Status: Accepted
- Data: 2021-08-10
- depends on: [ADR-009](ADR-009-hospedagem-na-aws-com-servicos-gerenciados.md)
- relates to: [ADR-004](ADR-004-fila-redis-com-worker-dedicado-para-lembretes.md)

## Contexto

No mesmo incidente da segunda instância, usuários eram deslogados do nada: a sessão estava em arquivo local e se perdia ao trocar de instância.

## Opções consideradas

- **Sessão no Redis já existente (ElastiCache)** (escolhida).
- **Voltar a uma única instância.** Usada só como paliativo.
- **Needs Input:** as fontes não registram outras opções avaliadas.

## Decisão

Mudar o driver de sessão para Redis (`SESSION_DRIVER=redis`), reaproveitando a conexão existente.

## Consequências

### Positivas

- Sessões compartilhadas entre instâncias; as duas voltaram ao balanceador em 2021-08-18.
- Nenhum serviço novo.

### Negativas

- O login do painel passa a depender da disponibilidade do Redis, que também atende fila e cache (decorre da configuração no HEAD).

## Evidências

- Commits: `4e96d46`
- Arquivos: `config/session.php`, `config/cache.php`, `.env.example`
- Rastros: `contexto/slack/arquitetura.md`, `docs/ARQUITETURA.md`
