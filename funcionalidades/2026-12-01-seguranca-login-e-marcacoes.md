# Segurança: login com código e limite de marcações por IP

| Campo | Valor |
|---|---|
| Data | 01/12/2026 |
| Tipo | Melhoria de segurança |
| Áreas | Login das profissionais · Página pública de marcação · Banco (Supabase) |
| PR | [Caju-Agenda#1](https://github.com/gabiottoni/Caju-Agenda/pull/1) |
| Estado | Banco: em produção · Login: aguarda configuração do e-mail no Supabase |

## 1. Requisitos

**RF-01: Login com código por e-mail**
A profissional entra e cria conta só com o e-mail. Recebe um código de 6 dígitos e não usa palavra-passe.

**RF-02: Limite de tentativas de login**
Depois de 5 códigos errados em 15 minutos, novas tentativas ficam bloqueadas até a janela de 15 minutos terminar. A tela mostra quantas tentativas restam e quanto tempo falta.

**RF-03: Reenvio de código**
Só dá para pedir um código novo 60 segundos depois do anterior.

**RF-04: Limite de marcações online por IP**
O mesmo IP pode fazer no máximo 3 marcações por hora e 10 em 24 horas. Ao passar do limite, a cliente vê uma mensagem clara e a marcação não é criada.

**RF-05: Funções internas fechadas**
Funções internas do banco (triggers e a `create_booking` antiga) não podem ser chamadas pela API pública.

### Decisões e justificativa
- **5 tentativas a cada 15 min:** está dentro da faixa recomendada para bloqueio (3 a 10 tentativas, com 15 a 30 minutos de bloqueio). Com um código de 6 dígitos que expira em 10 minutos, a chance de acertar por tentativa é desprezível.
- **Limitação conhecida:** no plano gratuito do Supabase não há limite por conta, só por IP; o limite por conta existe apenas nos planos Teams/Enterprise. O bloqueio de 5 tentativas fica no aparelho, e o servidor depende do limite por IP do Supabase e da expiração do código.
- **Só marcações concluídas contam para o limite por IP.** Se o horário estiver ocupado ou os dados forem inválidos, a tentativa não entra na conta.
- **Como o IP é obtido:** primeiro pelo cabeçalho `cf-connecting-ip`, do Cloudflare, que a cliente não consegue falsificar. Depois por `x-real-ip` e, em último caso, pelo primeiro valor de `x-forwarded-for`.

## 2. Casos de teste

| ID | Cenário | Passos | Resultado esperado | Estado |
|---|---|---|---|---|
| CT-01 | Login com código válido | Entrar → e-mail → "Enviar código" → digitar código recebido | Abre o painel | ⏳ Pendente (template de e-mail) |
| CT-02 | E-mail sem conta em "Entrar" | Digitar e-mail não registado | "Não encontrámos uma conta com este e-mail…" | ⏳ Pendente |
| CT-03 | Criar conta | Criar conta → e-mail novo → código | Conta criada e vai para "Vamos criar o seu espaço" | ⏳ Pendente |
| CT-04 | Código errado | Digitar 000000 | "Código incorreto ou expirado. Restam 4 tentativas." | ⏳ Pendente |
| CT-05 | 5 códigos errados | Errar 5 vezes seguidas | Botão "Bloqueado — tente em 15 min"; campo desativado | ⏳ Pendente |
| CT-06 | Bloqueio expira | Esperar 15 min após CT-05 | Volta a permitir tentativas | ⏳ Pendente |
| CT-07 | Reenvio antes de 60 s | Clicar "Reenviar código" logo após enviar | Botão desativado com contagem decrescente | ⏳ Pendente |
| CT-08 | Código expirado | Usar código com mais de 10 min | "Código incorreto ou expirado" | ⏳ Pendente |
| CT-09 | 4.ª marcação na mesma hora (mesmo IP) | Simulado no banco com 3 registos para o IP 203.0.113.9 | Marcação recusada | ✅ Passou (SQL) |
| CT-10 | Outro IP não é afetado | Mesmo teste com IP 203.0.113.10 | Marcação permitida | ✅ Passou (SQL) |
| CT-11 | Marcação pelo painel | Profissional cria marcação no calendário | Não conta para o limite | ✅ Por desenho (não passa por `create_booking`) |
| CT-12 | `create_booking` antiga pela API | Chamar como `anon` | Sem permissão | ✅ Passou (`anon_v1 = false`) |
| CT-13 | Página pública continua a funcionar | `create_booking_v2` como `anon` | Chega à validação ("Salão não encontrado." com slug falso) | ✅ Passou |
| CT-14 | Marcação real pelo link | Fazer uma marcação pelo telemóvel | Marcação criada; IP registado com origem `cf` ou `xff` | ⏳ Pendente |

## 3. Configuração necessária (antes do CT-01)
1. Supabase → Authentication → Emails → Templates: colocar `{{ .Token }}` nos modelos "Magic Link" e "Confirm signup".
2. Supabase → Authentication → Providers → Email: definir "Email OTP Expiration" em 600 segundos.
3. Configurar um SMTP próprio com o domínio agendacaju.com. O envio padrão só entrega a membros da equipa do Supabase.

## 4. Achados do Security Advisor do Supabase

| Achado | Severidade | Ação |
|---|---|---|
| Funções de trigger chamáveis pela API (`_bookings_push`, `_product_stock`, `rls_auto_enable` e outras) | Aviso | ✅ Permissão removida |
| `create_booking` antiga pública | Aviso | ✅ Permissão removida (a v2 continua a usá-la internamente) |
| 3 funções sem `search_path` | Aviso | ✅ Corrigido |
| `pg_net` no schema `public` | Aviso | Mantido: mudar a extensão de lugar pode quebrar os envios agendados |
| Proteção contra palavras-passe vazadas desligada | Aviso | Deixa de se aplicar com o login sem palavra-passe |
| Tabelas com RLS e sem políticas | Info | Sem risco: ficam fechadas para a API |
