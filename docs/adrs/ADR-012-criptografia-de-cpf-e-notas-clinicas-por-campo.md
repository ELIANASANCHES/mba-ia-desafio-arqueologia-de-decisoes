# ADR-012: Criptografia por campo de CPF e notas clínicas

- Status: Accepted
- Data: 2022-05-04

## Contexto

A equipe avaliava juntar os dados de todas as clínicas. A DPO apontou que isso retira a proteção que vinha da separação física e que dado de saúde e CPF precisariam de proteção no nível do campo. A recepção busca pacientes por CPF o tempo todo.

## Opções consideradas

- **Criptografia na aplicação, com hash com chave para busca por CPF** (escolhida).
- **Apenas a criptografia em repouso do banco gerenciado.** Recusada pela DPO: protege disco e backup, mas não consultas nem acesso pela aplicação.
- **Criptografar depois ou junto da unificação.** Não recomendada pela DPO.

## Decisão

Gravar `cpf` e `notas_clinicas` criptografados (cast `encrypted`), manter `cpf_hash` (HMAC-SHA256 com chave própria) para a busca e converter os dados existentes antes de qualquer unificação. Rafael aceitou a orientação por e-mail em 2022-05-04.

## Consequências

### Positivas

- Quem olha a tabela não lê CPF nem notas clínicas.
- A busca por CPF continua funcionando.

### Negativas

- A busca por CPF só funciona por correspondência exata, via hash.
- O sistema passa a depender de `APP_KEY` e `CPF_HASH_KEY` guardadas fora do banco.
- Foi preciso um comando para converter dados antigos (`1896d92`).

## Notas

A ata de 2022-05-20 deixou pendente confirmar que a conversão rodou em todos os schemas. **Needs Input:** não há registro dessa confirmação.

## Evidências

- Commits: `1be1d22`, `98ff77d`, `1896d92`, `0b019de`
- Arquivos: `app/Models/Paciente.php`, `app/Models/Agendamento.php`, `app/Criptografia/HashCpf.php`, `app/Console/Commands/CriptografarDadosPacientes.php`
- Rastros: `contexto/emails/2022-05-03-dpo-criptografia.md`, `contexto/atas/2022-05-20-reuniao-tenancy.md`
