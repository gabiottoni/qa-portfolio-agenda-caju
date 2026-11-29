# US-03 — Lista de clientes a contactar para retorno (modo manual e automático)

**Tipo:** Funcionalidade · **Estado:** Implementada — a testar · **Área:** Mensagens
**Depende de:** [US-02](US-02-retorno-manutencao-servicos.md)

## User Story

**Como** profissional,
**quero** ver as clientes que devem voltar e ainda não têm a próxima marcação, com uma mensagem pronta e personalizada para cada uma,
**para** lembrá-las do retorno ou da manutenção, de forma automática ou enviando eu mesma.

## Regras de negócio

### Cálculo
1. **Retorno ideal** = data da última visita em que a cliente fez o serviço + intervalo do serviço.
2. A cliente entra na lista **alguns dias antes** do retorno ideal; o número de dias é uma definição do salão, com 5 dias por omissão. Fica na lista até marcar, até a profissional a dispensar ou até 90 dias depois do retorno ideal.
3. A cliente sai da lista assim que tem uma marcação futura confirmada para esse serviço (ou para a manutenção dele).
4. A lista vem ordenada pelo retorno ideal, primeiro as datas mais próximas ou já passadas. Cada linha mostra "Retorno ideal: dd/mm".

### Agrupar procedimentos
5. Se a cliente fez mais de um procedimento com retorno, por exemplo brow lamination e lash lifting, e os retornos ideais estão **até 7 dias um do outro**, vai **uma só mensagem** com os procedimentos todos.
6. Nesse caso, a mensagem indica o retorno ideal de cada procedimento quando as datas são diferentes.
7. Se os retornos estão a mais de 7 dias um do outro, cada um vai na sua mensagem, cada uma no seu momento.

### Mensagem
8. A mensagem tem o nome da cliente (primeiro nome), o procedimento ou procedimentos, a data do retorno ideal e o link de marcação com o serviço já escolhido (`?servico=`).
9. A palavra usada segue o tipo do serviço: "manutenção" ou "retorno" (US-02).
10. Todas as mensagens terminam com a forma de deixar de receber (ex.: "Responda PARAR se não quiser receber estes lembretes").

### Modos
11. Nas definições, cada profissional escolhe **Automático** ou **Manual**.
12. **Automático:** só envia para clientes **com consentimento de marketing**. Envia pela API do WhatsApp, uma vez por retorno, no primeiro dia em que a cliente entra na lista (todos os dias às 11h20 UTC, entre as 10h e as 20h locais). Limites: 25 mensagens por dia por salão; não envia retornos com mais de 7 dias de atraso, que ficam para o envio manual. Precisa do modelo "retorno_agenda" aprovado pela Meta.
13. **Manual:** a lista mostra **todas** as clientes. As que não têm consentimento levam a etiqueta **"Sem consentimento de marketing"**, e a decisão de enviar é da profissional. O botão "Enviar pelo WhatsApp" abre o WhatsApp da profissional com o texto pronto e marca a cliente como contactada. Há um filtro "Só clientes que aceitaram marketing".
14. Em nenhum dos modos aparecem clientes que pediram para não receber (responderam PARAR). Essas são excluídas sempre.
15. A profissional pode marcar uma cliente como "Contactada" ou "Dispensar" e, assim, ela sai da lista.

> **Nota RGPD:** em Portugal, o marketing por mensagem eletrónica (WhatsApp incluído) depende, em regra, de consentimento prévio, seja a mensagem enviada à mão ou de forma automática. Há uma exceção para clientes existentes, quando se ofereceu a possibilidade de recusar no momento da recolha dos dados e em cada mensagem. Por isso existem a etiqueta e a regra 10. A validar com aconselhamento jurídico.

## Exemplo de mensagens

Um procedimento:
> Olá Ana! 🌿 O seu retorno de brow lamination está a chegar. O retorno ideal é no dia 12/01. Marque aqui: agendacaju.com/caju?servico=brow
> Responda PARAR se não quiser receber estes lembretes.

Dois procedimentos com datas próximas:
> Olá Ana! 🌿 Está a chegar a altura do retorno de brow lamination (retorno ideal a 12/01) e de lash lifting (retorno ideal a 15/01). Pode fazer os dois na mesma visita: agendacaju.com/caju
> Responda PARAR se não quiser receber estes lembretes.

## Critérios de aceitação

```gherkin
# language: pt
Funcionalidade: Clientes a contactar para retorno

  Contexto:
    Dado que hoje é 07/01/2027
    E o salão avisa 5 dias antes do retorno ideal
    E o serviço "Brow lamination" tem retorno sugerido de 6 semanas
    E o serviço "Lash lifting" tem retorno sugerido de 6 semanas

  Cenário: Cliente entra na lista antes do retorno ideal
    Dado que a cliente "Ana Silva" fez "Brow lamination" a 01/12/2026
    E não tem marcações futuras
    Quando abro "Clientes a contactar"
    Então vejo "Ana Silva" com "Brow lamination" e "Retorno ideal: 12/01"

  Cenário: Cliente com próxima marcação não aparece
    Dado que a cliente "Ana Silva" fez "Brow lamination" a 01/12/2026
    E tem uma marcação confirmada de "Brow lamination" a 14/01/2027
    Quando abro "Clientes a contactar"
    Então não vejo "Ana Silva" na lista

  Cenário: Procedimentos com retornos até 7 dias de diferença vão numa só mensagem
    Dado que a cliente "Ana Silva" fez "Brow lamination" a 01/12/2026
    E fez "Lash lifting" a 04/12/2026
    Quando abro "Clientes a contactar"
    Então vejo uma só linha para "Ana Silva" com "Brow lamination" e "Lash lifting"
    E a mensagem mostra "retorno ideal a 12/01" e "retorno ideal a 15/01"

  Cenário: Procedimentos com retornos a mais de 7 dias vão em mensagens separadas
    Dado que a cliente "Ana Silva" fez "Brow lamination" a 01/12/2026
    E fez "Lash lifting" a 20/12/2026
    Quando abro "Clientes a contactar"
    Então vejo "Ana Silva" só com "Brow lamination"
    E "Lash lifting" aparece quando faltarem 5 dias para 31/01/2027

  Cenário: Mensagem personalizada
    Dado que "Ana Silva" está na lista com "Brow lamination"
    Quando vejo a mensagem pronta
    Então a mensagem começa por "Olá Ana!"
    E contém "brow lamination" e "12/01"
    E contém o link de marcação com o serviço pré-escolhido
    E termina com a forma de deixar de receber

  Cenário: Modo automático só envia com consentimento
    Dado que o salão está em modo "Automático"
    E "Ana Silva" aceitou mensagens de marketing
    E "Joana Costa" não aceitou mensagens de marketing
    E as duas entraram hoje na lista
    Quando corre o envio automático
    Então "Ana Silva" recebe a mensagem por WhatsApp
    E "Joana Costa" não recebe nenhuma mensagem

  Cenário: Modo manual mostra todas com etiqueta
    Dado que o salão está em modo "Manual"
    E "Joana Costa" não aceitou mensagens de marketing
    Quando abro "Clientes a contactar"
    Então vejo "Joana Costa" com a etiqueta "Sem consentimento de marketing"

  Cenário: Envio manual abre o WhatsApp com o texto pronto
    Dado que o salão está em modo "Manual"
    Quando toco em "Enviar" na linha de "Ana Silva"
    Então o WhatsApp abre na conversa com o número de "Ana Silva"
    E a mensagem personalizada já está escrita

  Cenário: Cliente que pediu para não receber nunca aparece
    Dado que "Ana Silva" respondeu "PARAR" a uma mensagem de retorno
    Quando abro "Clientes a contactar" em qualquer modo
    Então não vejo "Ana Silva" na lista

  Cenário: Marcar como contactada
    Quando toco em "Contactada" na linha de "Ana Silva"
    Então "Ana Silva" sai da lista
```

## Implementação

- **Mensagens → Retornos** (painel), calculado pela função `return_candidates` da base de dados.
- O texto e o agrupamento ficam em `returns.js`, partilhado entre o painel e a função `return-reminders`. Assim, a mensagem manual e a automática são iguais.
- O registo `return_contacts` guarda o estado de cada contacto: enviada, contactada, dispensada ou falhou. Uma falha volta a ser tentada no dia seguinte.
- Definições → **Mensagens de retorno**: modo (manual ou automático), antecedência (0 a 14 dias) e pedido de aprovação do modelo à Meta.
