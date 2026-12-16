# US-07 — Limite de marcações por IP na página pública

**Tipo:** Segurança · **Estado:** Implementada — a testar · **Área:** Página de marcação

## User Story

**Como** dona do salão,
**quero** limitar quantas marcações o mesmo aparelho consegue fazer,
**para** que ninguém encha a agenda de marcações falsas.

## Regras de negócio

1. No máximo **3 marcações por hora** e **8 por dia** a partir do mesmo IP. Os valores mudam-se em `app_config` (`booking_ip_max_hora`, `booking_ip_max_dia`).
2. Acima do limite, a cliente vê: "Já fez várias marcações seguidas a partir deste aparelho. Tente mais tarde ou contacte o salão."
3. A dona do salão, com sessão iniciada, não tem limite.
4. O IP é guardado só em hash e é apagado ao fim de 2 dias.

## Implementação

- O limite fica na função `create_booking_v2` (a única que a página pública pode chamar). O IP vem do cabeçalho `x-forwarded-for`.
- Teste feito no servidor: com 3 marcações registadas para um IP, a 4.ª é recusada com a mensagem acima.

## Critérios de aceitação

```gherkin
# language: pt
Funcionalidade: Limite de marcações por IP

  Cenário: Quarta marcação na mesma hora
    Dado que fiz 3 marcações na última hora a partir do mesmo telemóvel
    Quando tento fazer outra marcação
    Então vejo "Já fez várias marcações seguidas a partir deste aparelho"
    E a marcação não é criada

  Cenário: Outra pessoa noutra rede
    Dado que um aparelho atingiu o limite
    Quando outra cliente marca a partir de outra rede
    Então a marcação é criada normalmente
```
