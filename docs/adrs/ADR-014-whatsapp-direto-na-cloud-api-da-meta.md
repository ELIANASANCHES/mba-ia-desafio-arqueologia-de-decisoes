# ADR-014: Integração do WhatsApp direto na Cloud API da Meta

- Status: Accepted
- Data: 2023-09-05
- depends on: [ADR-005](ADR-005-interface-de-canal-de-lembrete.md)

## Contexto

Para enviar lembretes por WhatsApp era preciso escolher entre integrar direto com a Meta ou passar por um intermediário (BSP).

## Opções consideradas

- **Cloud API da Meta direta** (escolhida).
- **BSP (dois foram avaliados).** Recusada: cobram por mensagem acima do preço da Meta e seriam mais um intermediário guardando dado de paciente.

## Decisão

Chamar a Cloud API diretamente, com template aprovado no gerenciador da Meta e uma chamada HTTP por lembrete.

## Consequências

### Positivas

- Sem custo de intermediário e sem mais um terceiro com dados de pacientes.
- Integração simples: uma chamada HTTP por lembrete.

### Negativas

- O template precisa ser aprovado no gerenciador da Meta.
- **Needs Input:** as fontes não registram o que se perde sem um BSP (suporte, entregabilidade, painéis).

## Notas

A justificativa foi registrada no canal em 2023-09-12, depois do commit da integração.

## Evidências

- Commits: `174d1ba`
- Arquivos: `app/Lembretes/Canais/WhatsAppCloud.php`, `config/lembretes.php`
- Rastros: `contexto/slack/arquitetura.md`
