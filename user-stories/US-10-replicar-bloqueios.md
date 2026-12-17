# US-10 — Repetir e replicar bloqueios; cor mais visível na agenda

**Tipo:** Melhoria · **Estado:** Implementada — a testar · **Área:** Bloqueios / Agenda

## User Story

**Como** profissional,
**quero** repetir um bloqueio (por exemplo, todas as quartas no outro salão) sem o criar um a um, e ver os bloqueios bem destacados na agenda,
**para** poupar tempo e não marcar clientes por engano nesses horários.

## Regras de negócio

1. Num bloqueio novo há o campo **Repetir**, com as opções: Não repetir, Todos os dias, Todas as semanas ou A cada 2 semanas.
2. Com repetição, o campo **Até** é obrigatório e não pode ser anterior ao primeiro dia.
3. Cada repetição mantém a mesma hora (também na mudança de hora de verão/inverno) e a mesma duração. Os dias inteiros também se repetem.
4. Cada repetição é um bloqueio independente, que se pode editar ou remover sozinho.
5. No máximo 120 bloqueios de uma vez.
6. Cada bloqueio da lista tem o botão **Replicar**: abre o formulário como bloqueio novo, igual ao original, a começar na semana seguinte e a repetir semanalmente durante 8 semanas. Tudo pode ser ajustado antes de confirmar.
7. Na agenda, os bloqueios aparecem com riscas castanho-escuras, borda mais grossa e o motivo a branco. Na vista de mês, o símbolo ⦸ fica mais escuro.

## Critérios de aceitação

```gherkin
# language: pt
Funcionalidade: Repetir e replicar bloqueios

  Cenário: Bloqueio semanal
    Dado que estou em "Bloqueios"
    Quando bloqueio segunda-feira 22/03/2027 das 13:00 às 14:00
    E escolho "Repetir: Todas as semanas" até 12/04/2027
    E confirmo
    Então são criados 4 bloqueios às segundas, das 13:00 às 14:00
    E o de 29/03 (depois da mudança para a hora de verão) também fica das 13:00 às 14:00

  Cenário: Data "Até" anterior ao início
    Quando escolho repetir até uma data anterior ao primeiro bloqueio
    Então vejo a mensagem "A data \"Repetir até\" tem de ser depois do primeiro bloqueio."

  Cenário: Replicar um bloqueio existente
    Dado que existe um bloqueio na quarta 06/01 das 09:00 às 19:00 com o motivo "SGART"
    Quando toco em "Replicar"
    Então o formulário abre com a quarta 13/01, das 09:00 às 19:00, motivo "SGART", a repetir todas as semanas

  Cenário: Bloqueio visível na agenda
    Quando abro a agenda na vista de dia ou de semana
    Então os bloqueios aparecem com riscas escuras e o motivo legível
```
