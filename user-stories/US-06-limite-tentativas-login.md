# US-06 — Bloquear o login após 5 tentativas falhadas em 15 minutos

**Tipo:** Segurança · **Estado:** Implementada — a testar · **Área:** Login do painel

## User Story

**Como** dona do salão,
**quero** que o login fique bloqueado depois de várias tentativas erradas,
**para** que ninguém consiga adivinhar a minha palavra-passe por tentativa e erro.

## Regras de negócio

1. Cinco tentativas falhadas em 15 minutos, pelo mesmo e-mail **ou** pelo mesmo IP, bloqueiam o login.
2. Durante o bloqueio, aparece "Muitas tentativas… Tente de novo daqui a X minutos", mesmo que a palavra-passe esteja certa.
3. Depois de cada erro, a mensagem diz quantas tentativas restam.
4. Um login certo apaga as falhas desse e-mail.
5. O IP é guardado só em forma de hash, e as tentativas são apagadas ao fim de 1 dia (RGPD).

## Implementação

- O painel entra pela função `login` (Supabase Edge), que verifica a palavra-passe no servidor e devolve a sessão.
- A função `login_attempt_begin` regista cada tentativa com um *advisory lock*. Assim, pedidos em paralelo não passam do limite.
- Teste feito no servidor: 7 pedidos em paralelo → 5 verificados e 2 bloqueados (HTTP 429).
- **Limitação conhecida:** a API de autenticação do Supabase continua acessível diretamente. Nesse caminho valem os limites do próprio Supabase. Para fechar este caminho de vez, seria preciso o *Password Verification Hook* do Supabase, que só existe nos planos pagos.

## Critérios de aceitação

```gherkin
# language: pt
Funcionalidade: Limite de tentativas de login

  Cenário: Aviso das tentativas que restam
    Quando entro com o e-mail certo e a palavra-passe errada
    Então vejo "E-mail ou palavra-passe incorretos. Restam 4 tentativas."

  Cenário: Bloqueio à 6.ª tentativa
    Dado que errei a palavra-passe 5 vezes nos últimos 15 minutos
    Quando tento entrar com a palavra-passe certa
    Então vejo "Muitas tentativas. Por segurança, o login está bloqueado."
    E não entro no painel

  Cenário: Fim do bloqueio
    Dado que o login foi bloqueado há 15 minutos
    Quando entro com a palavra-passe certa
    Então entro no painel

  Cenário: Bloqueio por IP
    Dado que, do mesmo aparelho, falhei 5 vezes com e-mails diferentes
    Quando tento entrar com outro e-mail
    Então vejo a mensagem de bloqueio
```
