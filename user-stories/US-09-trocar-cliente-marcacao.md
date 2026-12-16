# US-09 — Trocar a cliente numa marcação

**Tipo:** Melhoria · **Estado:** Implementada — a testar · **Área:** Marcações

## User Story

**Como** profissional,
**quero** trocar a cliente de uma marcação quando escolhi a cliente errada,
**para** não ter de apagar o atendimento e criar outro.

## Regras de negócio

1. Em **Editar marcação** há a secção **Cliente**, com o botão "Trocar cliente".
2. A pesquisa procura pelo nome ou pelo telemóvel (a partir de 2 letras ou 3 dígitos), só entre as clientes do salão, e não mostra a cliente atual.
3. Antes de guardar, aparece "~~Cliente antiga~~ → Cliente nova", com a opção "Desfazer".
4. Ao guardar, a marcação passa para a cliente nova (nome, telemóvel e e-mail). O dia, a hora, os serviços e os valores ficam iguais.
5. O estado do lembrete e a confirmação de presença são limpos, porque eram da cliente antiga. A cliente nova recebe o seu próprio lembrete.
6. A cliente certa tem de existir em Clientes. Se não existir, aparece um aviso para a criar primeiro.

## Critérios de aceitação

```gherkin
# language: pt
Funcionalidade: Trocar a cliente da marcação

  Contexto:
    Dado que a marcação de 16/12 às 15:00 está em nome de "Jessica"

  Cenário: Trocar para a cliente certa
    Quando abro "Editar marcação"
    E toco em "Trocar cliente"
    E pesquiso "Jéssica S" e escolho "Jéssica Santos"
    E guardo
    Então a marcação de 16/12 às 15:00 fica em nome de "Jéssica Santos"
    E aparece no histórico de "Jéssica Santos" e não no de "Jessica"

  Cenário: Pesquisar pelo telemóvel
    Quando pesquiso "912"
    Então vejo as clientes cujo telemóvel contém "912"

  Cenário: Desfazer antes de guardar
    Dado que escolhi outra cliente
    Quando toco em "Desfazer"
    Então a marcação continua em nome de "Jessica"

  Cenário: Lembrete volta a ser enviado
    Dado que o lembrete já tinha sido enviado à cliente errada
    Quando troco a cliente e guardo
    Então a cliente nova recebe o lembrete na véspera
```
