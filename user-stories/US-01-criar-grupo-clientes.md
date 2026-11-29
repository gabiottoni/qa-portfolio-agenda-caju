# US-01 — Botão para criar grupos na aba Clientes

**Tipo:** Melhoria · **Estado:** Implementada — a testar · **Área:** Clientes

## User Story

**Como** profissional,
**quero** criar um grupo de clientes diretamente na aba Clientes,
**para** organizar as clientes (ex.: VIP, Sobrancelha, Brasileiras) sem ter de abrir a ficha de cada uma.

## Situação atual

Um grupo só nasce dentro da ficha de uma cliente, quando se escreve um nome novo no campo "Grupos". Não existe uma forma de criar um grupo à parte.

## Regras de negócio

1. A aba Clientes tem um botão **"+ Novo grupo"**.
2. Para criar o grupo, o nome é obrigatório. Não pode haver dois grupos com o mesmo nome; a comparação ignora maiúsculas, minúsculas e espaços nas pontas.
3. Ao criar o grupo, a profissional pode escolher logo as clientes que entram nele (seleção múltipla com pesquisa).
4. O grupo novo aparece de imediato nos filtros da aba Clientes e na escolha de público das Campanhas.

## Critérios de aceitação

```gherkin
# language: pt
Funcionalidade: Criar grupo de clientes na aba Clientes

  Contexto:
    Dado que estou autenticada como profissional
    E estou na aba "Clientes"

  Cenário: Criar um grupo com clientes
    Quando toco em "+ Novo grupo"
    E escrevo o nome "VIP"
    E seleciono as clientes "Ana Silva" e "Joana Costa"
    E confirmo
    Então o grupo "VIP" aparece nos filtros da aba Clientes
    E as clientes "Ana Silva" e "Joana Costa" ficam no grupo "VIP"

  Cenário: Criar um grupo vazio
    Quando crio o grupo "Brasileiras" sem selecionar clientes
    Então o grupo "Brasileiras" aparece nos filtros com 0 clientes

  Cenário: Nome obrigatório
    Quando toco em "+ Novo grupo"
    E confirmo sem escrever um nome
    Então vejo a mensagem "Dê um nome ao grupo"
    E nenhum grupo é criado

  Cenário: Nome repetido
    Dado que já existe o grupo "VIP"
    Quando tento criar o grupo " vip "
    Então vejo a mensagem "Já existe um grupo com este nome"
    E nenhum grupo é criado

  Cenário: O grupo fica disponível nas Campanhas
    Dado que criei o grupo "VIP"
    Quando abro uma nova campanha de WhatsApp
    Então o grupo "VIP" aparece na escolha de público
```

## Implementação

- Botão **"+ Novo grupo"** na aba Clientes, com pesquisa e seleção de clientes.
- Os grupos criados sem clientes ficam guardados no salão (`salons.client_groups`) e aparecem nos filtros, na ficha da cliente e nas Campanhas.
