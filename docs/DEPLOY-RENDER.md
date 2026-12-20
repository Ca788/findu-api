# Deploy no Render (free, sem cartão)

Substitui o Fly.io enquanto a org `carlos-lima-775` estiver suspensa por falta de
pagamento. Escolhido por eliminação: Northflank e Koyeb passaram a exigir cartão,
e o free do Koyeb ainda dorme em 1h sem tráfego.

Blueprint: [`render.yaml`](../render.yaml).

## Arquitetura

| Peça | Onde | Por quê |
|---|---|---|
| web + Sidekiq | Render, plano free | não há worker gratuito no Render |
| Postgres | **Neon** | o Postgres free do Render expira em 30 dias e é deletado |
| Redis | **Redis Cloud** free (30 MB) | Sidekiq e ActionCable dependem dele |
| Keep-alive | cron-job.org | o serviço free dorme em 15 min |

Nenhum dos três pede cartão.

### Por que não Upstash para o Redis

Free tier de 500 mil comandos/mês. O Sidekiq fica em `BRPOP` contínuo e o
sidekiq-cron faz poll a cada 30s — são milhões de comandos/mês. O Redis Cloud
limita por taxa (100 ops/s), que é o formato certo para fila.

## Sidekiq embutido no Puma

Implementado em [`config/puma.rb`](../config/puma.rb), atrás de `SIDEKIQ_EMBEDDED=true`.
Sem essa variável nada muda: o `docker-compose.yml` e o `fly.toml` seguem com o
worker em processo separado.

As filas são lidas de [`config/sidekiq.yml`](../config/sidekiq.yml), não
hardcoded. Isso é essencial: o padrão do modo embedded escuta **apenas `default`**,
o que faria os jobs de `chat`, `artifacts_ocr`, `receipts`, `mailers` e `insights`
desaparecerem sem erro nenhum.

### Validado localmente

Testado com `SIDEKIQ_EMBEDDED=true` contra a stack de desenvolvimento:

- `Sidekiq running embedded, total process thread count: 17`
- 9 cron jobs do `schedule.yml` carregados, sem duplicatas
- filas registradas: `["chat", "default", "mailers", "artifacts_ocr", "receipts", "insights"]`, concorrência 2
- `Chat::SweepStaleMessagesJob` enfileirado e processado dentro do processo do Puma,
  com o worker dedicado parado

## Serviços externos a criar

1. **Neon** — projeto Postgres, copiar a connection string → `DATABASE_URL`
2. **Redis Cloud** — database free de 30 MB → `REDIS_URL`
3. **cron-job.org** — GET em `https://<app>.onrender.com/health` a cada 10 min

## Variáveis que o blueprint não preenche

Marcadas com `sync: false` no `render.yaml`, para preencher no painel:

| Variável | Sem ela |
|---|---|
| `RAILS_MASTER_KEY` | **o boot falha** |
| `DATABASE_URL` | **o boot falha** |
| `REDIS_URL` | **o boot falha** |
| `GEMINI_API_KEY` | IA, insights e OCR quebram |
| `FCM_SERVICE_ACCOUNT_JSON` | push quebra |
| `SUPABASE_*` | upload de comprovantes quebra |

As três primeiras são obrigatórias. As demais são lidas de forma preguiçosa, dentro
do `initialize` das classes de infraestrutura — a app sobe sem elas e só quebra a
feature correspondente. Os valores já existem em `.env.fly`.

## Depois do deploy

Apontar o front na Vercel:

```
NEXT_PUBLIC_API_BASE_URL=https://<app>.onrender.com/api/v1
```

## Limitações que você vai sentir

**512 MB de RAM.** Rails + Sidekiq embutido é apertado. Um job de OCR ou de IA
rodando junto com requests pode estourar a memória e derrubar o processo.

**Migration no start.** O plano free não tem `preDeployCommand`, então o
`dockerCommand` roda `db:migrate` antes do servidor. Migration que falhar impede
o boot.

**Sono.** Se o keep-alive falhar, o serviço dorme e os crons das 06:00 e 08:00 não
disparam — em silêncio. Manter o ping ligado é o que sustenta os lembretes.

**750 horas/mês.** Manter o serviço acordado 24/7 consome ~744h. Cabe, sem folga.
Dois serviços free acordados não cabem.

**Banda.** Sem cartão no cadastro, estourar a cota suspende os serviços free até o
mês seguinte.

## Lacuna conhecida: e-mail

`config/environments/production.rb` não configura ActionMailer — não há
`delivery_method` nem `smtp_settings` (só o `development.rb` tem, apontando para o
maildev). Em produção o Rails cai no SMTP padrão em `localhost:25`, que não existe
no container.

**"Esqueci minha senha" não envia e-mail em produção.** Isso já valia no Fly, não é
regressão da migração. Para resolver sem custo: SMTP de free tier (Resend, Brevo)
mais `config.action_mailer.smtp_settings` no `production.rb`.

## Latência

Render em Oregon, usuários e crons em `America/Sao_Paulo`. Soma uns 150ms por
request — perceptível no chat, irrelevante nos jobs agendados.
