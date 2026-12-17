# QA Portfolio — Agenda Caju

Documentação de qualidade da **Agenda Caju** ([agendacaju.com](https://agendacaju.com)), um app de agenda de marcações para profissionais de estética, cabeleireiros e unhas. Uso o app no meu próprio negócio, o Caju Studio.

Aqui fica registado tudo o que muda no produto: funcionalidades novas, melhorias, alterações e bugs. Cada item tem a sua User Story, as regras de negócio e os critérios de aceitação em Gherkin.

## Estrutura

```
user-stories/   Funcionalidades e melhorias (US-XX)
bugs/           Relatórios de defeitos (BUG-XX)
```

## Backlog

| ID | Título | Tipo | Estado |
| --- | --- | --- | --- |
| [US-01](user-stories/US-01-criar-grupo-clientes.md) | Botão para criar grupos na aba Clientes | Melhoria | Implementada — a testar |
| [US-02](user-stories/US-02-retorno-manutencao-servicos.md) | Campo de retorno/manutenção nos serviços | Funcionalidade | Implementada — a testar |
| [US-03](user-stories/US-03-clientes-a-contactar-retorno.md) | Lista de clientes a contactar para retorno (modo manual e automático) | Funcionalidade | Implementada — a testar |
| [US-04](user-stories/US-04-ligar-whatsapp-profissional.md) | A profissional liga o próprio WhatsApp ao app | Funcionalidade | Implementada — a testar com uma conta nova |
| [US-05](user-stories/US-05-moeda.md) | Escolher a moeda nas Definições | Funcionalidade | Implementada — a testar |
| [US-06](user-stories/US-06-limite-tentativas-login.md) | Bloquear o login após 5 tentativas falhadas em 15 min | Segurança | Implementada — a testar |
| [US-07](user-stories/US-07-limite-marcacoes-ip.md) | Limite de marcações por IP na página pública | Segurança | Implementada — a testar |
| [US-08](user-stories/US-08-agente-seguranca-github.md) | Agente de segurança no GitHub | Segurança | Implementada — falta a chave da API |
| [US-09](user-stories/US-09-trocar-cliente-marcacao.md) | Trocar a cliente numa marcação | Melhoria | Implementada — a testar |
| [US-10](user-stories/US-10-replicar-bloqueios.md) | Repetir/replicar bloqueios e cor mais visível na agenda | Melhoria | Implementada — a testar |

## Bugs

| ID | Título | Severidade | Estado |
| --- | --- | --- | --- |
| [BUG-01](bugs/BUG-01-bloqueios-repetidos-sem-hora.md) | Bloqueios repetidos ficavam sem hora (00:00–00:00) | Alta | Corrigido |

## Glossário

- **Brow:** brow lamination.
- **Manutenção:** serviço que mantém um procedimento anterior (madeixas, luzes, extensão de pestanas, extensão de unhas).
- **Retorno sugerido:** novo procedimento recomendado depois de um intervalo mínimo, para não prejudicar os fios (lash lifting e brow lamination: 6 semanas).
- **Retorno ideal:** a data da última visita mais o intervalo do serviço.
