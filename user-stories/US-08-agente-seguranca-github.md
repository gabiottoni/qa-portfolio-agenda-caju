# US-08 — Agente de segurança no GitHub

**Tipo:** Segurança · **Estado:** Implementada — falta a chave da API · **Área:** Repositório

## User Story

**Como** responsável pela Agenda Caju,
**quero** que o código seja analisado automaticamente à procura de falhas de segurança,
**para** receber propostas de melhoria sem ter de pedir.

## Implementação

| Ferramenta | O que faz | Quando |
| --- | --- | --- |
| **CodeQL** (`.github/workflows/codeql.yml`) | Análise estática de JavaScript/TypeScript com as regras `security-extended`. Resultados em Security → Code scanning. | Em cada push para main, em cada pull request e às segundas-feiras |
| **Dependabot** (`.github/dependabot.yml`) | Abre pull requests quando uma dependência tem uma falha conhecida | Semanal (npm) e mensal (Actions) |
| **Claude** (`.github/workflows/security-review.yml`) | Revê o código (RGPD, funções Edge, XSS, limites de abuso, dependências) e abre uma issue com problemas, gravidade e correções propostas, sem alterar o código | Às segundas-feiras às 7h30 UTC, ou à mão em Actions |

## Pendente

- [ ] Adicionar o segredo `ANTHROPIC_API_KEY` em Settings → Secrets and variables → Actions. Sem ele, a revisão com o Claude não corre. A chave tem custo por utilização.
- [ ] Confirmar que o Code scanning está ativo no repositório (é gratuito em repositórios públicos).

## Critérios de aceitação

```gherkin
# language: pt
Funcionalidade: Agente de segurança

  Cenário: Revisão semanal
    Dado que o segredo ANTHROPIC_API_KEY está configurado
    Quando chega segunda-feira às 7h30 UTC
    Então é aberta uma issue "Revisão de segurança — <data>" com os problemas encontrados

  Cenário: Sem chave
    Dado que o segredo ANTHROPIC_API_KEY não está configurado
    Quando o workflow corre
    Então termina sem erro e sem abrir issues
```
