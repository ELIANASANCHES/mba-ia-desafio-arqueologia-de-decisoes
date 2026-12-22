# ADR-016: Remoção do e-mail como canal de lembrete

- Status: Accepted
- Data: 2023-12-05
- amends: [ADR-005](ADR-005-interface-de-canal-de-lembrete.md)

## Contexto

O e-mail foi o canal original do MVP e, em 2020, virou uma implementação da interface de canal. Desde `16d93d2` a fábrica de canais só montava WhatsApp e SMS, então a classe de e-mail já não era usada.

## Opções consideradas

- **Remover o canal de e-mail** (escolhida).
- **Needs Input:** nenhuma fonte registra alternativa (como mantê-lo como terceiro fallback).

## Decisão

Apagar `app/Lembretes/Canais/EmailCanal.php`, retirando o e-mail dos lembretes.

**Needs Input:** o motivo da remoção não está registrado: o commit não tem corpo e não há conversa exportada. Falta saber se foi só limpeza de código sem uso ou uma decisão de produto de não lembrar por e-mail, e o que acontece com paciente sem telefone.

## Consequências

### Positivas

- Um meio de envio a menos no código.

### Negativas

- No HEAD, paciente sem telefone não é alcançado por nenhum canal: ambos exigem telefone.

## Notas

A classe existe apenas no histórico.

## Evidências

- Commits: `5b4aca3`, `16d93d2`, `2187466`
- Arquivos: `app/Lembretes/Canais/EmailCanal.php`, `app/Lembretes/FabricaDeCanais.php`
- Rastros: `contexto/atas/2019-04-02-kickoff-tecnico.md`, `contexto/slack/arquitetura.md`
