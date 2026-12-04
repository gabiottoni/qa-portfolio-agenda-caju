# US-05 — Escolher a moeda nas Definições

**Tipo:** Funcionalidade · **Estado:** Implementada — a testar · **Área:** Definições

## User Story

**Como** profissional no Brasil (ou noutro país),
**quero** escolher a moeda do meu salão,
**para** as clientes e eu vermos os preços em reais, e não em euros.

## Regras de negócio

1. Definições → **Moeda**: Euro (€), Real brasileiro (R$), Dólar americano (US$) e Libra (£). Por omissão: Euro.
2. A moeda aparece nos preços da página de marcação, na gestão da marcação, nos Serviços, na Faturação, nos Produtos, nas Despesas e na Importação.
3. Mudar a moeda **não converte** valores já guardados; só muda o símbolo e o formato (€ 25,00 em pt-PT, R$ 25,00 em pt-BR).
4. A conversão enviada ao Google Ads usa a moeda do salão.
5. Com Real, os números de telemóvel sem indicativo, com DDD (10 ou 11 dígitos), recebem o indicativo +55 nos links de WhatsApp.

## Critérios de aceitação

```gherkin
# language: pt
Funcionalidade: Moeda do salão

  Cenário: Mudar para Real
    Dado que estou nas Definições
    Quando escolho a moeda "Real brasileiro (R$)"
    E guardo
    Então o serviço de 25 aparece como "R$ 25,00" na aba Serviços
    E na página de marcação das clientes

  Cenário: Valores não são convertidos
    Dado que o serviço "Sobrancelha" custa 12,00 €
    Quando mudo a moeda para "Real brasileiro (R$)"
    Então o serviço "Sobrancelha" passa a mostrar "R$ 12,00"

  Cenário: Telemóvel brasileiro sem indicativo
    Dado que a moeda do salão é "Real brasileiro (R$)"
    E a cliente tem o telemóvel "(11) 98765-4321"
    Quando abro o WhatsApp da cliente pelo painel
    Então o link usa o número "5511987654321"
```
