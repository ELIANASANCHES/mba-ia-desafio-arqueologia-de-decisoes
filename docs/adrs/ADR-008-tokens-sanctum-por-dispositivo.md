# ADR-008: Autenticação do app com tokens opacos do Sanctum

- Status: Accepted
- Data: 2021-02-17
- depends on: [ADR-007](ADR-007-api-rest-versionada-na-url-no-monolito.md)

## Contexto

A API precisava autenticar pacientes, e a clínica precisa conseguir derrubar o acesso (por exemplo, celular perdido). O painel continua usando login por sessão.

## Opções consideradas

- **Laravel Sanctum, token opaco no banco, um por dispositivo** (escolhida).
- **JWT com tymon/jwt-auth** (blacklist em cache ou token curto com refresh). Recusada: revogar é difícil em token stateless e o time acabaria reinventando sessão sobre JWT.

## Decisão

Usar Sanctum: token opaco guardado no banco, um por dispositivo; revogar é apagar a linha.

## Consequências

### Positivas

- Revogação simples.
- Solução oficial do Laravel, uma dependência de terceiro a menos.

### Negativas

- Toda requisição autenticada consulta o token no banco (decorre do modelo de token opaco escolhido).
- **Needs Input:** as fontes não dizem qual deve ser a validade dos tokens. No HEAD, `config/sanctum.php` não define expiração.

## Notas

Em 2021-02-18 ficou definido que a tabela de tokens ficaria no schema da clínica, com o slug enviado no cabeçalho `X-Clinica`. Com o schema único ([ADR-013](ADR-013-schema-unico-com-tenant-id.md)) isso mudou: hoje a clínica vem do dono do token (`9356b12`). A escolha do Sanctum permanece.

## Evidências

- Commits: `4381c6b`, `e75f608`, `9356b12`
- Arquivos: `config/sanctum.php`, `app/Http/Controllers/Api/V1/AuthController.php`, `routes/api.php`
- Rastros: `contexto/slack/arquitetura.md`
