# BUG-01 — Bloqueios repetidos ficavam sem hora (00:00–00:00)

**Severidade:** Alta · **Prioridade:** Alta · **Estado:** Corrigido (17/12/2026) · **Relacionado:** [US-10](../user-stories/US-10-replicar-bloqueios.md)

## Ambiente

- agendacaju.com, painel → Bloqueios. Versão publicada no commit `2d57bc0`.

## Passos para reproduzir

1. Em "Bloqueios", desmarcar "Dia(s) inteiro(s)".
2. Escolher o dia 22/03/2027, das 13:00 às 14:00.
3. Repetir: "Todas as semanas", até 12/04/2027.
4. Carregar em "Bloquear".

## Resultado esperado

Quatro bloqueios às segundas, das 13:00 às 14:00.

## Resultado obtido

Os bloqueios eram criados com início e fim à meia-noite, ou seja, com duração zero. Na prática, não bloqueavam nenhum horário.

## Causa

O cálculo das repetições usava a função `addDays`, que devolve a data à meia-noite e perde a hora.

## Correção

Passou a usar uma função que soma os dias e mantém a hora e os minutos (commit `67422bd`). Verificado com o fuso Europe/Lisbon, incluindo a mudança para a hora de verão a 28/03/2027.

## Como foi encontrado

Na revisão do código, logo depois de publicar. Ficou no ar cerca de um minuto, sem bloqueios afetados.
