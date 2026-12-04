# US-04 — A profissional liga o próprio WhatsApp ao app

**Tipo:** Funcionalidade · **Estado:** Implementada — a testar com uma conta nova · **Área:** Definições / Integração WhatsApp

## User Story

**Como** profissional nova na Agenda Caju,
**quero** ligar o meu número de WhatsApp ao app sozinha, em poucos passos,
**para** enviar lembretes, confirmações e retornos automáticos sem precisar de ajuda técnica.

## Contexto

Uma das queixas mais comuns sobre outros sistemas é a dificuldade de pôr o WhatsApp a funcionar. Hoje, na Agenda Caju, o número do Caju Studio foi ligado à mão, diretamente na base de dados (o `wa_phone_number_id` do salão). Não há nenhum ecrã onde uma profissional o consiga fazer sozinha.

## Regras de negócio (proposta)

1. Nas Definições há um botão **"Ligar o meu WhatsApp"**.
2. O botão abre o fluxo de ligação da Meta (Embedded Signup, através da Kapso): a profissional entra com o Facebook, escolhe ou cria o portefólio empresarial e confirma o número com um código SMS.
3. No fim, o app guarda o número no salão e mostra o estado: **Ligado**, **Pendente** ou **Erro**, com a indicação do que fazer.
4. Os modelos de mensagem (lembrete, confirmação de presença, retorno) são submetidos à aprovação da Meta automaticamente, e o estado de cada um aparece no ecrã.
5. Enquanto o WhatsApp não estiver ligado, o app usa o e-mail, como já faz hoje.
6. A profissional pode desligar o número a qualquer momento.

## Implementação

- A função `wa-connect` cria o cliente na Kapso (uma vez por salão) e um *setup link* com as ligações `coexistence` (continua a usar a app WhatsApp Business) e `dedicated`, em português.
- No fim do fluxo, a Kapso volta a `agendacaju.com/?wa=ok&phone_number_id=…&business_account_id=…`.
- Nesse momento, o painel confirma que o link é deste salão e guarda o número. Também liga o webhook (confirmações e PARAR) e submete à Meta os modelos de lembrete e de confirmação.
- Na mesma página, Definições → **WhatsApp do salão** permite desligar o número.

## Pontos em aberto

- [x] A Kapso oferece *setup links* com o Embedded Signup da Meta.
- [ ] Testar de ponta a ponta com uma conta nova (por exemplo, uma testadora do Brasil). O plano da Kapso pode limitar a criação de clientes.
- [ ] Definir quem paga as conversas de marketing da Meta: o salão (por omissão, `customer_managed`) ou a Agenda Caju.
- [ ] Os números do Brasil no webhook de respostas (PARAR) ainda são reconhecidos só no formato português.

## Critérios de aceitação (rascunho)

```gherkin
# language: pt
Funcionalidade: Ligar o WhatsApp da profissional

  Cenário: Ligação com sucesso
    Dado que sou uma profissional sem WhatsApp ligado
    Quando toco em "Ligar o meu WhatsApp" nas Definições
    E concluo o fluxo da Meta com o meu número
    Então vejo o estado "Ligado" com o meu número
    E os lembretes passam a ser enviados por WhatsApp

  Cenário: Fluxo interrompido
    Dado que comecei a ligação do WhatsApp
    Quando fecho a janela da Meta antes de terminar
    Então vejo o estado "Não ligado"
    E os lembretes continuam a ser enviados por e-mail

  Cenário: Modelos à espera de aprovação
    Dado que liguei o meu WhatsApp
    Quando os modelos de mensagem ainda estão em análise na Meta
    Então vejo "Em aprovação" ao lado de cada modelo
```
