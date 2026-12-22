# ADR-001: Monólito Laravel com telas renderizadas em Blade

- Status: Accepted
- Data: 2019-04-02

## Contexto

O MVP para três clínicas parceiras tinha prazo inegociável de três meses (começo de julho de 2019). O time era Rafael e Juliana, e as telas previstas eram formulários e listagens.

## Opções consideradas

- **Monólito PHP/Laravel com Blade, sem front-end separado** (escolhida).
- **Back-end em Node com SPA em React.** Descartada: ninguém do time tinha experiência real com a combinação e o prazo não comportava a curva de aprendizado.

## Decisão

Construir um monólito em PHP com Laravel, com telas renderizadas no servidor em Blade. Motivos registrados em ata: o time domina PHP/Laravel; não há espaço para aprender stack nova nem manter dois projetos (API e front); as telas do MVP não pedem interface muito dinâmica. Rafael registrou que poderia fazer sentido rever no futuro, se houvesse app ou front mais rico.

## Consequências

### Positivas

- Um único projeto, sem build de JavaScript: cada tela é uma view Blade com CSS simples (documento de arquitetura de 2019).
- O skeleton de frontend foi removido no primeiro dia (`92b00f0`). Em 2021 a API do app foi acrescentada ao mesmo monólito ([ADR-007](ADR-007-api-rest-versionada-na-url-no-monolito.md)).

### Negativas

- As telas renderizadas no servidor não atendem o app do paciente: em 2021 foi preciso criar uma API à parte no mesmo código (canal #arquitetura, 2021-02-17).
- **Needs Input:** as fontes não registram outras desvantagens avaliadas nem se a escolha do Blade foi revisitada quando o app surgiu. Falta saber o que o time considera hoje o custo desse modelo.

## Notas

O item "Próximos passos" do documento de 2019 previa separar a agenda em um microsserviço em 2020. Não há commit nem discussão posterior que mostre essa separação: o sistema segue monólito no HEAD.

## Evidências

- Commits: `c5c258b`, `92b00f0`, `5a498bb`
- Arquivos: `composer.json`, `routes/web.php`, `resources/views/layouts/painel.blade.php`, `public/css/painel.css`
- Rastros: `contexto/atas/2019-04-02-kickoff-tecnico.md`, `docs/ARQUITETURA.md`, `contexto/slack/arquitetura.md`
