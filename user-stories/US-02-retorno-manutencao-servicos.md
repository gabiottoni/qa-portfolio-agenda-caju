# US-02 — Campo de retorno/manutenção nos serviços

**Tipo:** Funcionalidade · **Estado:** Implementada — a testar · **Área:** Serviços

## User Story

**Como** profissional,
**quero** definir em cada serviço se ele tem manutenção ou um retorno sugerido, e ao fim de quantas semanas,
**para** o app saber quando cada cliente deve voltar.

## Situação atual

Os serviços não guardam nenhum intervalo de retorno.

## Regras de negócio

1. Cada serviço tem um campo **Tipo de retorno** com três opções:
   - **Manutenção:** o serviço tem uma manutenção própria (ex.: Manutenção da Madeixa, Luzes, extensão de pestanas, manutenção da extensão de unhas).
   - **Retorno sugerido:** o serviço não tem manutenção, mas recomenda-se voltar depois de um tempo mínimo (ex.: lash lifting e brow lamination, 6 semanas, para não prejudicar os fios).
   - **Nenhum** (valor por omissão).
2. Com Manutenção ou Retorno sugerido, o campo **Intervalo (semanas)** é obrigatório: um número inteiro de 1 a 52.
3. Com Manutenção, a profissional pode indicar o serviço de manutenção que a cliente deve marcar (ex.: "Extensão de pestanas" → "Manutenção da extensão de pestanas"). Se não indicar, sugere-se o próprio serviço.
4. As mensagens à cliente usam a palavra que corresponde ao tipo: "manutenção" ou "retorno".
5. Mudar o intervalo de um serviço afeta só os cálculos futuros. Não altera mensagens que já foram enviadas.

## Critérios de aceitação

```gherkin
# language: pt
Funcionalidade: Retorno e manutenção nos serviços

  Contexto:
    Dado que estou autenticada como profissional
    E estou a editar um serviço na aba "Serviços"

  Cenário: Serviço com retorno sugerido
    Quando escolho o tipo de retorno "Retorno sugerido" no serviço "Lash lifting"
    E escrevo 6 no intervalo em semanas
    E guardo
    Então o serviço "Lash lifting" fica com retorno sugerido de 6 semanas

  Cenário: Serviço com manutenção ligada a outro serviço
    Quando escolho o tipo de retorno "Manutenção" no serviço "Extensão de pestanas"
    E escrevo 3 no intervalo em semanas
    E escolho o serviço de manutenção "Manutenção da extensão de pestanas"
    E guardo
    Então o serviço fica com manutenção a cada 3 semanas
    E a manutenção sugerida é "Manutenção da extensão de pestanas"

  Esquema do Cenário: Intervalo inválido
    Quando escolho o tipo de retorno "<tipo>"
    E escrevo "<intervalo>" no intervalo em semanas
    E guardo
    Então vejo a mensagem "<mensagem>"
    E o serviço não é guardado

    Exemplos:
      | tipo             | intervalo | mensagem                                   |
      | Manutenção       |           | Indique o intervalo em semanas             |
      | Retorno sugerido | 0         | O intervalo tem de ser entre 1 e 52 semanas |
      | Retorno sugerido | 53        | O intervalo tem de ser entre 1 e 52 semanas |
      | Manutenção       | 2,5       | Use um número inteiro de semanas            |

  Cenário: Serviço sem retorno
    Quando escolho o tipo de retorno "Nenhum"
    Então o campo de intervalo fica escondido
    E o serviço nunca entra na lista de clientes a contactar
```

## Implementação

- Novos campos em `services`: `return_kind` (none, maintenance, return), `return_weeks` e `maintenance_service_id`.
- A base de dados não aceita um tipo de retorno sem o intervalo (restrição `services_return_weeks_required`).
- A lista de serviços mostra, por exemplo, "retorno 6 sem." ou "manutenção 3 sem.".
