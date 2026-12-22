# ADR-010: Anexos no S3 com URL temporária

- Status: Accepted
- Data: 2021-08-10
- depends on: [ADR-009](ADR-009-hospedagem-na-aws-com-servicos-gerenciados.md)

## Contexto

Com a segunda instância atrás do balanceador, um anexo enviado em uma instância dava 404 quando o download caía na outra, porque os arquivos ficavam no disco local.

## Opções consideradas

- **Armazenamento de objetos (S3) com URL pré-assinada** (escolhida).
- **Voltar a uma única instância.** Usada só como paliativo até a correção.
- **Needs Input:** as fontes não registram outras opções (por exemplo, disco compartilhado ou afinidade de sessão no balanceador).

## Decisão

Gravar anexos no S3 e entregar o download por URL pré-assinada com expiração de poucos minutos, sem tornar o arquivo público. Bucket com bloqueio de acesso público e criptografia; a aplicação só com permissão de put/get.

## Consequências

### Positivas

- Upload e download funcionam com mais de uma instância (testado em 2021-08-18).
- O arquivo nunca fica público.

### Negativas

- Foi preciso copiar cerca de 41 mil arquivos com um comando próprio (`220dd2e`, removido em `d7a7363`).
- O ambiente de desenvolvimento precisa de um serviço compatível com S3 (hoje S3Mock).

## Notas

No HEAD a URL vale 10 minutos.

## Evidências

- Commits: `72295a3`, `1eec607`, `220dd2e`, `d7a7363`, `23ac85a`
- Arquivos: `app/Anexos/ArmazenamentoAnexos.php`, `app/Http/Controllers/AnexoController.php`, `config/filesystems.php`, `docker-compose.yml`
- Rastros: `contexto/slack/arquitetura.md`, `docs/ARQUITETURA.md`
