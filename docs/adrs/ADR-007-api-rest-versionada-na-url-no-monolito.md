# ADR-007: API REST com versão na URL dentro do monólito

- Status: Accepted
- Data: 2021-02-17
- relates to: [ADR-001](ADR-001-monolito-laravel-com-telas-em-blade.md)

## Contexto

O app do paciente precisava ver horários livres, marcar, listar e cancelar agendamentos. Até então tudo era Blade. Apps de loja não podem ser atualizados à força, então o contrato não podia quebrar.

## Opções consideradas

- **REST em /api/v1, no mesmo monólito** (escolhida).
- **Versão no cabeçalho HTTP.** Recusada: na URL é mais fácil de ver no log e de rotear, e no app é só a base URL.
- **API GraphQL**, prevista nos "Próximos passos" do documento de 2019. **Needs Input:** nenhuma fonte registra por que foi abandonada; ela não aparece na discussão de 2021.

## Decisão

Expor a API em `routes/api.php`, no próprio monólito, em REST com a versão na URL. Mudanças incompatíveis iriam para /api/v2, mantendo a v1 enquanto houver app antigo.

## Consequências

### Positivas

- O app 3.0 continuava na v1 em 2023, sem precisar de v2.

### Negativas

- O contrato v1 precisa ser preservado enquanto houver instalações antigas.
- **Needs Input:** as fontes não registram outras desvantagens avaliadas.

## Evidências

- Commits: `4381c6b`, `c1f87bc`, `5d1b376`, `b267361`, `4f09b9c`
- Arquivos: `routes/api.php`, `app/Http/Controllers/Api/V1/AgendamentoController.php`, `app/Http/Resources/AgendamentoResource.php`
- Rastros: `contexto/slack/arquitetura.md`, `docs/ARQUITETURA.md`
