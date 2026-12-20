> **Não viável:** o Northflank passou a exigir cartão no plano Sandbox. Substituído por [DEPLOY-RENDER.md](DEPLOY-RENDER.md). Mantido como referência.

# Deploy no Northflank (plano Sandbox / free)

Substitui o Fly.io enquanto a org `carlos-lima-775` estiver suspensa.
O Sandbox é **always on, sem sleep** — requisito do `sidekiq-cron`, que roda 7 jobs
agendados em [`config/schedule.yml`](../config/schedule.yml), incluindo lembretes
diários às 06:00 e 08:00 (`America/Sao_Paulo`).

## Cota do plano Sandbox

| Recurso | Cota |
|---|---|
| Serviços | 2 |
| Jobs | 2 |
| Banco (addon) | 1 |
| Teto de recursos | ~US$20/mês na Northflank Cloud |
| Sleep | não dorme |

> O Northflank passou a pedir método de pagamento no Sandbox para conter abuso
> (confirmar em northflank.com/pricing). Verifica o cartão; só cobra se passar do teto.

## Arranjo escolhido

Como o plano dá **1 banco** e o findu precisa de Postgres **e** Redis, o Redis fica fora:

| Peça | Onde |
|---|---|
| web (Rails) | Serviço 1 — Northflank |
| sidekiq | Serviço 2 — Northflank |
| Postgres | Addon de banco — Northflank |
| Redis | **Redis Cloud free** (30 MB, 100 ops/s) |

Redis é obrigatório, não opcional: além do Sidekiq, o
[`config/cable.yml`](../config/cable.yml) usa `adapter: redis` em produção — sem ele o
streaming do chat para de funcionar entre processos.

**Não usar Upstash free aqui.** São 500 mil comandos/mês; o Sidekiq fica em `BRPOP`
contínuo e o sidekiq-cron faz poll a cada 30s, o que queima milhões/mês. O Redis Cloud
limita por taxa (100 ops/s), não por cota mensal — formato certo para fila.

## Build

O [`Dockerfile`](../Dockerfile) já serve sem alteração: `ruby:3.3.5-slim`, bundle sem
`development`/`test`, tini como entrypoint, expõe 8080.

- **Serviço web** — comando padrão do Dockerfile
  (`bundle exec rails server -b 0.0.0.0 -p 8080`), porta 8080, health check em `/health`.
- **Serviço sidekiq** — mesma imagem, comando sobrescrito para `bundle exec sidekiq`,
  sem porta exposta.

Migrations: rodar `bundle exec rails db:migrate` como **job** do Northflank, disparado
no deploy (equivalente ao `release_command` do [`fly.toml`](../fly.toml)).

## Variáveis de ambiente

### Obrigatórias

| Variável | Observação |
|---|---|
| `RAILS_MASTER_KEY` | de `config/master.key`; sem ela o boot falha |
| `DATABASE_URL` | o addon do Northflank injeta |
| `REDIS_URL` | string do Redis Cloud |
| `RAILS_ENV` | `production` |
| `RAILS_LOG_TO_STDOUT` | `true` |
| `RAILS_SERVE_STATIC_FILES` | `true` |
| `PORT` | `8080` |
| `FRONTEND_ORIGIN` | `https://findu-front-end.vercel.app` — ver nota de CORS abaixo |

### Recomendadas (dimensionamento no free tier)

`RAILS_MAX_THREADS=2`, `SIDEKIQ_CONCURRENCY=2`, `WEB_CONCURRENCY=1`, `DB_POOL=5`

### Por feature — o app sobe sem elas

Todas são lidas de forma preguiçosa, dentro do `initialize` das classes de
infraestrutura, não no boot. Faltando, só quebra a feature correspondente:

| Variável | Quebra |
|---|---|
| `GEMINI_API_KEY`, `GEMINI_MODEL*` | extração por IA, insights, OCR |
| `FCM_SERVICE_ACCOUNT_JSON` | push (`Push::FcmClient`) |
| `TWILIO_*` / `WHATSAPP_*` | ingestão por mensageria (conforme `MESSAGING_PROVIDER`) |
| `SUPABASE_*` + `STORAGE_SERVICE=supabase` | upload de comprovantes |
| `DD_*` | Datadog |

Os valores já existem em `.env.fly` — dá para reaproveitar.

## CORS: o detalhe que quebra o login

O [`config/initializers/cors.rb`](../config/initializers/cors.rb) libera
`*.vercel.app` por regex **apenas fora de produção**. Em produção vale só o que
estiver em `FRONTEND_ORIGIN`. Se esquecer essa variável, o preflight do `/login`
é bloqueado e o sintoma é exatamente "não consigo logar" — com a API no ar e saudável.

Depois do deploy, apontar o front:

```
NEXT_PUBLIC_API_BASE_URL=https://<url-do-northflank>/api/v1
```

## Lacuna conhecida: e-mail

`config/environments/production.rb` **não configura ActionMailer** — não há
`delivery_method` nem `smtp_settings` (só o `development.rb` tem, apontando para o
maildev). Em produção o Rails cai no SMTP padrão em `localhost:25`, que não existe no
container.

Consequência: **"Esqueci minha senha" não envia e-mail em produção.** Isso já valia no
Fly; não é regressão da migração. Para resolver sem custo, um SMTP de free tier
(Resend, Brevo) mais `config.action_mailer.smtp_settings` no `production.rb`.

## Latência

Northflank e Vercel ficam nos EUA; usuários e crons em `America/Sao_Paulo`. Soma uns
120–150ms por request — perceptível no chat, irrelevante nos jobs agendados.

## Checklist pós-deploy

1. `curl https://<url>/health` → `{"status":"ok"}`
2. Login pelo front da Vercel
3. Logs do serviço sidekiq: confirmar que os 7 jobs do `schedule.yml` foram carregados
4. Aguardar o `sweep_stale_chat_messages` (a cada 5 min) para provar que o cron roda
