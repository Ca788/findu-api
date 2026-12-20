# finDu — investigação e plano incremental

Investigação somente leitura. Nenhuma implementação foi feita. Nenhuma métrica de latência foi inventada.

Fonte: código Rails em `findu` e frontend Next.js/Capacitor em `findu-front-end`.

**Achado principal:** o chat **já faz streaming**. A lentidão sentida está no trabalho **antes** do primeiro token — não na ausência de stream, e ainda sem evidência para culpar o Gemini.

A prioridade inicial é entender e melhorar a performance da experiência com IA. A Fase 0 (instrumentação) é o único trabalho autorizado até nova aprovação.

---

## Princípios desta reformulação

- Antes de propor uma solução, entender o fluxo atual no código.
- Não assumir a causa de um problema sem evidência.
- Reutilizar código e abstrações existentes.
- Não refatorar só por preferência arquitetural.
- Não alterar contratos sem necessidade.
- Preferir mudanças pequenas e incrementais.
- Identificar riscos e dependências antes de implementar.
- IA auxilia o sistema; regras financeiras determinísticas não dependem de IA.
- Performance deve ser medida antes de ser otimizada.

Não fazer nesta reformulação, de propósito:

- grande reescrita de arquitetura
- troca de provider/modelo de IA só porque parece o gargalo
- streaming “do zero” antes de entender o fluxo (já existe)
- abstrações novas sem verificar as existentes
- resolver tudo num único PR

---

## 1. Como o sistema funciona hoje

São dois repositórios:

| Camada | Stack | Papel |
|--------|--------|--------|
| `/home/erural/Documents/findu` | Rails 7 API, PostgreSQL, Redis, Sidekiq, Action Cable, RubyLLM | Domínio, persistência, IA, WhatsApp |
| `/home/erural/Documents/findu-front-end/findu-front-end` | Next.js 16, MUI, Capacitor Android | UI web/mobile |

Arquitetura do backend (DDD já existente):

```
app/
├── controllers/         → HTTP boundary (api/v1/*)
├── domain/use_case/     → orquestração de regras de negócio
├── models/              → Active Record
├── infrastructure/      → LLM, OCR, mensageria
├── serializers/         → Blueprinter (V1::*)
└── jobs/                → Sidekiq
```

### Domínio financeiro

O domínio gira em torno de `Financial::Transaction` com `transaction_type` (`income` / `expense`) e competência mensal (`competency_month`).

Não existe salário como conceito de primeira classe. Receita é genérica. O campo `users.settings` (jsonb) existe e **não é lido** em nenhum lugar do app.

Orçamento, extrato, categorias, parcelamentos e recorrências estão maduros. Metas (`goals`) e investimentos existem na API e nas tools do chat, **mas não têm tela no frontend**. No mobile, a aba “Metas” aponta para `/budgets`.

Extrato (`Statement`) é struct em memória, não tabela. Agregação em:

- `UseCase::Financial::Statements::ShowMonthlyStatementUseCase`
- `UseCase::Financial::Statements::ListStatementsUseCase`

Inconsistência importante: extrato usa `competency_month`; orçamento (`Budget#spent_amount`) soma despesas por `occurred_at`.

### Chat in-app vs WhatsApp

O chat in-app é assíncrono: `POST` devolve **202**, o job na fila `:chat` processa, e o cliente acompanha por Action Cable (`message.upserted` e `message.delta`).

WhatsApp (`POST /api/v1/inbound/messages`) é outro pipeline: LLM **síncrono** na request, sem Cable.

Insights: cron diário 06:00, fila `:insights`, geração 100% LLM.

---

## 2. Diagrama do fluxo atual da IA

Confirmado em `ProcessMessageUseCase` e `AnswerConversationallyUseCase`. Não é um fluxo presumido.

```
Frontend
  POST /api/v1/chat/conversations/:id/messages  (JWT)
       │
       ▼
MessagesController#create
  CreateMessageUseCase
    persist chat_messages (status=pending)
    broadcast message.upserted
    Chat::ProcessMessageJob.perform_later     fila :chat
       │
  HTTP 202 Accepted ──────────────────────────────────► UI otimista
       │
       ▼  Sidekiq
ProcessMessageUseCase
  status=processing + broadcast
  [áudio]  TranscribeMessageUseCase      LLM #1  (sem stream)
  [imagem] ExtractReceiptUseCase         LLM #2..N por imagem (sem stream)
  status=completed (user) + broadcast
  SelectAgentUseCase
    se conversation.agent_id  → Registry, SEM LLM
    senão                     → ClassifyIntentUseCase   LLM (sem stream)
       │
       ▼
AnswerConversationallyUseCase
  BuildUserContextUseCase (cache 15 min)
  ChatAgentPromptBuilder + histórico 20 msgs
  cria reply assistant status=processing body=""
  broadcast upserted
  GeminiChat + with_tools + chat.ask { chunk }
       │
       ├─► broadcast_delta!  (throttle 24 chars E 0,35s)
       │         │
       │         ▼
       │   Action Cable → frontend concatena body
       │
       ▼
  persist body final + status completed/failed
  broadcast message.upserted
```

### Arquivos envolvidos

**HTTP / persistência**

- `app/controllers/api/v1/chat/messages_controller.rb`
- `app/domain/use_case/chat/create_message_use_case.rb`
- `app/models/chat/message.rb`
- `app/models/chat/conversation.rb`

**Job**

- `app/jobs/chat/process_message_job.rb` (fila `:chat`, retry 3, sem uniqueness)
- `app/jobs/application_job.rb`

**Pipeline**

- `app/domain/use_case/chat/process_message_use_case.rb`
- `app/domain/use_case/chat/transcribe_message_use_case.rb`
- `app/domain/use_case/chat/extract_receipt_use_case.rb`
- `app/domain/use_case/chat/select_agent_use_case.rb`
- `app/domain/use_case/chat/classify_intent_use_case.rb`
- `app/domain/use_case/chat/answer_conversationally_use_case.rb`
- `app/domain/use_case/chat/build_user_context_use_case.rb`

**LLM**

- `app/infrastructure/llm/gemini_chat.rb`
- `app/infrastructure/llm/models.rb` (`CURRENT = "gemini-3.5-flash"`)
- `app/infrastructure/llm/model_fallback.rb`
- `app/infrastructure/llm/response_parsing.rb`
- `app/infrastructure/llm/agents/registry.rb`
- `app/infrastructure/llm/prompts/chat_agent_prompt_builder.rb`
- `app/infrastructure/llm/prompts/chat_intent_prompt_builder.rb`
- `app/infrastructure/llm/tools/*`

**Cable**

- `app/channels/chat/conversation_channel.rb`
- `broadcast_message!` / `broadcast_delta!` em `Chat::Conversation`

**Frontend**

- `src/features/chat/hooks/useSendMessage.ts`
- `src/features/chat/hooks/useConversationMessages.ts`
- `src/features/chat/components/messages/ThinkingStatus.tsx`
- `src/infrastructure/cable.client.ts`

**Fora do chat in-app (mesmo stack Gemini)**

- WhatsApp: `UseCase::Messaging::ProcessInboundMessageUseCase`
- Insights: `UseCase::Intelligence::GenerateInsightsUseCase`
- OCR artifacts: `Artifacts::ProcessOcrJob`

---

## 3. Problemas encontrados

| Item | Tipo | Evidência |
|------|------|-----------|
| Classificação de intenção **sempre** antes da resposta útil (salvo agente forçado) | performance | `SelectAgentUseCase` → `ClassifyIntentUseCase` |
| `AnswerQueryUseCase` existe e **não é chamado** | dívida técnica | nenhum caller no app |
| Contexto carrega o extrato **inteiro** do mês, mas o prompt só usa totais | performance | `ShowMonthlyStatementUseCase` vs `ChatAgentPromptBuilder` |
| Fingerprint do cache dispara **7 `MAX(updated_at)`** em todo request de contexto | performance | `BuildUserContextUseCase#cache_key` |
| `Budget#spent_amount` é 1 query por orçamento, por `occurred_at` (extrato usa `competency_month`) | performance + dívida | `budget.rb` vs statement |
| Agente DEFAULT carrega **~18 tools** | hipótese de TTFT | `Llm::Agents::Registry` |
| Deltas **não persistem** o body parcial | dívida técnica | `flush_delta!` só faz broadcast |
| Job de chat **não é idempotente**; retry cria nova mensagem assistant | bug / risco | `ProcessMessageJob` retry 3 |
| Insights 100% LLM; mobile mostra **1** card, sem ação | melhoria de UX | `DashboardInsights` `limit={1}` |
| Não dá para excluir categoria com histórico / recorrência, mesmo parcela quitada em vários casos reais | bug | `standalone_activity?` |
| Erro de exclusão em inglês no snackbar | melhoria de UX | `ArgumentError` cru |
| Sem salário, % de reserva ou saúde financeira | nova funcionalidade | `users.settings` vazio |
| Goals/Investments sem UI; aba “Metas” = orçamentos | melhoria de UX | `appNavItems.ts` |
| Push inexistente | nova funcionalidade | sem token/FCM |
| `ThinkingStatus` rotaciona frases genéricas | melhoria de UX | `ThinkingStatus.tsx` |
| ExtractCategory/Budget/Installment sem caller | dívida técnica | use cases mortos |

---

## 4. Hipóteses de gargalo

Não são medições. São hipóteses a confirmar na Fase 0.

1. **TTFT do Gemini na chamada do agente** — incluindo function calling com dezenas de tools — provavelmente domina o tempo total.
2. **LLM de intenção** adiciona uma ida e volta completa **antes** de qualquer token visível.
3. **Áudio/imagem** empilham 1–N chamadas Gemini antes do agente.
4. **Rounds de tools** (listar → registrar) ficam escondidos dentro do `ask` e alongam a geração.
5. **Carga de contexto** (extrato completo + 7 MAX) pode parecer “lentidão de IA” em cache miss, mas deve ser milissegundos a centenas de ms, não segundos — só medindo.
6. **Fila Sidekiq** (`concurrency` default 3) pode inflar espera se OCR/insights competirem; chat tem prioridade 4, mas não há métrica de queue wait.
7. **Throttle de delta** (24 chars **e** 350 ms) atrasa a percepção mesmo depois do primeiro token.

Não trocar o modelo com base nisso.

Breakdown conceitual desejado (números de exemplo, **não medidos**):

```
POST /chat/messages
  controller                ?
  persistência              ?
  enqueue                   ?

Sidekiq
  queue wait                ?
  transcribe / receipt      ?
  intent LLM                ?
  context loading           ?
  prompt building           ?

AI Provider
  time to first token       ?
  generation                ?
  tool rounds               ?

Parsing                     ?
Persistence                 ?
ActionCable                 ?

Frontend até pintar         ?
TOTAL                       ?
```

---

## 5. Métricas que já conseguimos obter

| Fonte | O que cobre | O que não cobre |
|-------|-------------|-----------------|
| Datadog APM (`config/initializers/datadog.rb`) se `DD_API_KEY` | request Rails, SQL, HTTP outbound, Redis, Sidekiq | spans nomeados por estágio LLM, TTFT, tokens, tools |
| Logs `ApplicationJob` enqueue/START/END | ordem dos jobs | duração, queue wait |
| Logs de erro/rate limit no answerer | falhas | latência de sucesso |
| Sweep stale (15 min) | mensagens presas | tempo real do turno |

Não há, no código, nenhum timer por estágio. Por isso não há números reais no formato acima.

Timeout HTTP da gem: `RUBY_LLM_TIMEOUT` (default 60s). Comentário em `SweepStaleMessagesUseCase` documenta a **expectativa** de duração (transcrição + extração + intenção + agente × timeout), mas não há timer implementado.

---

## 6. Instrumentações a adicionar

Objetivo da Fase 0: chegar ao breakdown sem mudar comportamento.

### Backend

Gravar em `chat_messages.payload["timings"]` e emitir `ActiveSupport::Notifications` (spans Datadog se a chave existir):

- `http_ms` da create
- `queue_wait_ms` (`enqueued_at` → `perform`)
- `transcribe_ms`, `receipt_ms`, `intent_ms`
- `context_ms` (fingerprint + cache hit/miss + queries)
- `prompt_chars` (e tokens se a API Gemini devolver)
- `provider_connect_ms`, `ttft_ms`, `generation_ms`
- `tool_rounds`, `tool_ms`
- `parse_ms`, `persist_ms`, `broadcast_ms`
- `total_job_ms`

Não logar o prompt completo (PII). Só durações, tamanhos e modelo.

### Frontend

- `post_to_first_delta_ms`
- `first_delta_to_complete_ms`
- estágio visível vs real (quando a Fase 3 existir)

### Critério de aceite da instrumentação

Um turno de chat deixa um breakdown reproduzível. Zero mudança de prompt, modelo ou UX.

---

## 7. Análise das chamadas ao LLM

Provider único: **Gemini** via `Llm::GeminiChat` / `ruby_llm 1.14.1`. Default `gemini-3.5-flash`. Sem `temperature` / `max_tokens`. Cadeia de fallback hoje tem um único modelo.

### Caminho principal (texto, agente automático)

```
request → intent LLM → espera → agente LLM (+ tools, stream)
```

Não há extração estruturada de texto no meio. Extração de transação no chat é **tool** dentro do agente, não uma terceira chamada sequencial de schema.

| # | Local | Modelo (env) | Streaming | Precisa de IA? | Sequência |
|---|--------|--------------|-----------|----------------|-----------|
| Intent | `ClassifyIntentUseCase` | `CHAT_INTENT_MODEL` | Não | Só para roteamento. **Não** se `agent_id` estiver setado | Bloqueia o agente |
| Agente | `AnswerConversationallyUseCase` | `CHAT_AGENT_MODEL` | Sim | Sim, para linguagem e ações ambíguas | Útil |
| Recibo | `ExtractReceiptUseCase` | `CHAT_RECEIPT_MODEL` | Não | Sim (visão) | Antes do agente, 1× por imagem |
| Áudio | Gemini STT | `GEMINI_AUDIO_MODEL` | Não | Sim | Antes do agente |
| Insights | `GenerateInsightsUseCase` | `INSIGHTS_MODEL` | Não | Só a narração | Cron |
| WhatsApp texto | `ExtractTransactionFromMessageUseCase` | `MESSAGING_LLM_MODEL` | Não | Sim, parse NL | Síncrono |
| ExtractCategory/Budget/Installment | — | — | Não | Código morto | — |

Paralelismo: apenas Sidekiq entre usuários/mensagens. Dentro de um turno, as chamadas LLM são **sequenciais**.

Intent classificado **não é gravado** em `chat_messages.intent` no pipeline atual (coluna existe, serializer expõe, sem writes).

### Trade-off de consolidar intent + agente

Não consolidar automaticamente. Primeiro medir quanto o intent realmente custa.

- **Juntar:** economiza 1 round-trip; o DEFAULT já tem todas as tools; o classificador só escolhe persona.
- **Manter:** launcher/cleaner/analyst restringem tools e reduzem erro destrutivo.
- **Meio-termo (preferível depois de medir):** heurística barata (`gastei 50`, `quanto gastei`) + LLM só em `unknown`; consultas `query_balance` / `query_budget` saem da IA via `AnswerQueryUseCase` já escrito.

---

## 8. Streaming

**Já existe** na resposta conversacional. Gemini + RubyLLM + bloco `chat.ask` + `broadcast_delta!` + frontend `appendDelta`.

Throttle atual:

- `CHAT_STREAM_FLUSH_SECONDS` default `0.35`
- `CHAT_STREAM_FLUSH_MIN_CHARS` default `24`

O que **não** existe:

- stream nas extrações (intent, recibo, áudio, insights) — e não deveriam: são JSON curto
- persistência incremental do body
- cancelamento do turno
- estágio no Cable (`transcribing`, `classifying`, …)
- recuperação de delta após reconexão (só o upsert final reconstitui o texto)

| Tema | Estado atual | Impacto |
|------|----------------|---------|
| Percepção | Melhora **depois** do TTFT do agente | Não reduz latência real das etapas anteriores |
| Action Cable | `message.delta` `{ id, delta }` | Encaixa; não precisa de canal novo |
| Jobs | Stream vive **dentro** do job | Worker ocupado até o fim; concurrency 3 é risco |
| Persistência | Só no finalize | Reconexão no meio perde o texto parcial |
| Erro no meio | Rate limit com stream iniciado → `StreamAlreadyStartedError` | Parcial só na memória do job |
| Cancelamento | Inexistente | — |
| Duplicidade | Upsert por `id` / `client_message_id` | OK no frontend |
| Testes | `answer_conversationally_use_case_spec` já simula chunks | Faltam testes de reconexão e persistência parcial |

**Streaming extra não é a primeira otimização.** Ele já está lá. O ganho de percepção maior é **começar a transmitir mais cedo** (depois de medir) e **mostrar o estágio real** enquanto intent/OCR rodam.

Distinção obrigatória:

- **Latência real:** soma de fila + pré-processamento + TTFT + geração + persistência.
- **Latência percebida:** tempo até o usuário ver a primeira informação útil.

Streaming ataca a segunda. As Fases 1–2 atacam a primeira.

---

## 9. Responsabilidades que podem sair da IA

O próprio código já separa isso — e não usa.

### Candidatos imediatos (cálculo no domínio)

- Totais do mês, saldo previsto/realizado — `ShowMonthlyStatementUseCase`
- “Quanto posso gastar?” — `ListCurrentBudgetsUseCase` + `AnswerQueryUseCase#budget_reply`
- Consumo de orçamento ≥80% / >100% — `CheckBudgetConsumptionUseCase`
- Totais por categoria — `ListCategoryTotalsUseCase` (SQL agregado, bom padrão)
- Progresso de meta / retorno de investimento — já no model
- % da renda, disponível, meta de reserva, comprometimento — **a criar** em `FinancialHealth`

### IA deve ficar com

- intenção ambígua
- categorização de texto/imagem
- confirmação conversacional de recibo
- narração (“seu ritmo atual não fecha a meta”)
- chat livre

Exemplo alvo, depois da Fase 4:

```ruby
UseCase::Financial::Health::ComputeFinancialHealthUseCase.call(user: user)
# {
#   income: 5000,
#   expenses: 3900,
#   available: 1100,
#   savings_target: 1000,
#   committed_percentage: 78,
#   status: "attention"
# }
```

A IA recebe esse JSON e fala. Não recalcula.

---

## 10. Mudanças de domínio necessárias

### Salário

Não criar tabela agora. `users.settings` jsonb já existe e não é lido. Evolução mínima:

```json
{
  "monthly_income": "5000.00",
  "income_source": "manual",
  "savings_rate_percent": 20
}
```

Opcional depois: apontar para uma `RecurrenceRule` de `income` como renda principal. Transações `income` avulsas continuam existindo (Freelance, 13º) e **não** substituem a referência.

### Despesas

Permanecem `expense`. O elo é: salário de referência → soma de expenses da competência → disponível → meta `salary * savings_rate`.

### Reserva / investimento mensal

Não confundir com `Financial::Investment` (carteira de ativos). A reserva mensal é uma **regra de poupança**, mais próxima de settings + um `Goal` opcional. Reusar `Goal` só se o usuário quiser um alvo nomeado; o cálculo mensal não depende disso.

Cálculos (determinísticos, sem IA):

- valor recebido (renda de referência)
- total gasto
- valor ainda disponível
- meta mensal de economia/investimento
- quanto já foi reservado
- quanto ainda precisa ser reservado
- percentual do salário comprometido

A IA interpreta esses dados e gera recomendações, por exemplo:

> Você definiu uma meta de guardar 20% da sua renda. Neste mês, seus gastos já comprometem 87% do salário. Mantendo esse ritmo, sua meta provavelmente não será atingida.

### Saúde financeira (regras propostas, determinísticas)

| Status | Regra inicial (ajustável depois de dados reais) |
|--------|--------------------------------------------------|
| saudável | comprometimento ≤ 70% e meta de reserva ainda cabível |
| atenção | 70–90%, ou meta de reserva em risco, ou orçamento ≥ 80% |
| crítico | gastos > renda, orçamento estourado, ou disponível < meta de reserva |

Sinais extras (ainda determinísticos): categoria com crescimento vs mês anterior (`ListCategoryTotals` em dois períodos); parcela grande no mês.

### Categorias e parcelas

Hoje `DestroyCategoryUseCase` bloqueia se:

1. existem parcelas **pendentes** (`pending_installments?`)
2. existe “atividade avulsa”: qualquer transação **sem** `installment_plan_id` **ou** **qualquer** `recurrence_rule` (ativa ou cancelada)

O spec permite destroy quando só restam parcelas **pagas** — o histórico fica com `category_id` nullificado (`dependent: :nullify`). Isso apaga a classificação histórica, o que é ruim.

Causas reais do “não consigo excluir mesmo com parcelas terminadas”:

- recorrência cancelada ainda na categoria
- lançamentos manuais na mesma categoria
- parcelas futuras ainda `pending` (o usuário percebe a compra como “terminada”)
- plano `active` com parcelas pagas — o status `completed` só é gravado no cron diário `MaterializeFutureEntriesJob`, e **não é o que bloqueia o destroy**; o que bloqueia é pendência ou avulso/recorrência

Solução adequada ao domínio: **arquivar** (`archived_at`), no mesmo espírito das conversas. Histórico **mantém** `category_id`. Sem cascade delete.

---

## 11. O que pode ser reutilizado

- Extrato e totais: `ShowMonthlyStatementUseCase`, `ListCategoryTotalsUseCase`, `ListStatementsUseCase`
- Orçamento e alerta: `Budget`, `CheckBudgetConsumptionUseCase`
- Contexto de chat: `BuildUserContextUseCase` (depois de emagrecer)
- Respostas determinísticas: `AnswerQueryUseCase`
- Metas/investimentos API + tools
- Streaming Cable + frontend `message.delta`
- Soft-archive de conversa como padrão para categoria
- Cron/jobs de insights como gancho para um job determinístico
- `User.settings` jsonb
- Seleção forçada de agente no frontend (`AgentSegmentedControl`) — já pula o LLM de intent

---

## 12. O que realmente precisa ser criado

- Instrumentação do pipeline (Fase 0)
- `ComputeFinancialHealthUseCase` + serializer + endpoint `GET /financial/health`
- Campos em `settings` (renda, % reserva) e PATCH no user já existente
- `archived_at` em categories + filtro nas listagens
- Insights híbridos: fatos calculados + texto opcional da IA
- UI de saúde/reserva (dashboard mobile) — sem inventar módulo paralelo de investimentos
- Push (device token, FCM, eventos) — **depois** da saúde financeira

Não criar:

- novo provider LLM
- nova gem de agentes
- nova tabela de salário
- cascade delete
- streaming do zero

---

## 13. Riscos de regressão

- Pular intent e mandar tudo no DEFAULT aumenta chance de tool destrutiva (`destroy_*`)
- Mudar contexto/prompt altera qualidade das respostas sem teste de conversa
- Unificar `occurred_at` vs `competency_month` mexe em orçamento vs extrato
- Arquivar categoria quebra clientes que filtram só `deleted`/ausência
- Persistência parcial de stream + upsert pode duplicar texto se o frontend concatenar de novo
- Retry do job já pode duplicar assistant; qualquer mudança no pipeline precisa de idempotência
- WhatsApp não deve ser acoplado ao refactor do chat in-app

---

## 14. Arquitetura simples proposta

Não é uma reescrita. É o desenho alvo em camadas que **já existem**:

```
HTTP / Cable
    → use cases de aplicação
        → FinancialHealth (determinístico, SQL agregado)
        → Chat pipeline
              1. pré-processamento (áudio/imagem, se houver)
              2. atalho determinístico (consulta óbvia)
              3. agente LLM (stream + tools) só quando precisar
        → Insights: fatos do Health + narração LLM opcional
```

IA consome o snapshot do Health. Não é a fonte dos números.

Contexto enviado ao modelo deve ser o snapshot + poucos lançamentos recentes, não o extrato inteiro serializado.

---

## 15. Plano de implementação por fases

### Fase 0 — Instrumentar o pipeline de IA

- **Tipo:** performance (observabilidade)
- **Objetivo:** medir onde o tempo vai
- **Motivação:** sem isso, qualquer otimização é chute
- **Arquivos:** `ProcessMessageUseCase`, `AnswerConversationallyUseCase`, `BuildUserContextUseCase`, `ProcessMessageJob`, `ClassifyIntentUseCase`, `ExtractReceiptUseCase`, `GeminiChat` / `ResponseParsing`, opcional hook no frontend `useConversationMessages`
- **Mudanças:** `ActiveSupport::Notifications` + gravar `payload["timings"]`; spans Datadog se a chave existir. Sem mudança de UX
- **Testes:** unitários de que timings são gravados; spec do job com stub de LLM
- **Riscos:** payload um pouco maior; PII em logs — gravar durações, não o prompt completo
- **Aceite:** um turno texto/áudio/imagem produz breakdown no payload; nenhum comportamento visível muda

### Fase 1 — Atalho determinístico para consultas

- **Tipo:** performance + dívida técnica
- **Objetivo:** `quanto gastei` / `quanto posso gastar` não esperam o agente
- **Motivação:** `AnswerQueryUseCase` já existe
- **Arquivos:** `ProcessMessageUseCase`, `SelectAgentUseCase`, `AnswerQueryUseCase`, frontend só se houver payload extra
- **Mudanças:** se intent heurístico ou classificado for `query_balance` / `query_budget`, responder na hora
- **Testes:** specs do pipeline com essas frases; regressão do agente para o resto
- **Riscos:** falso positivo (“gastei 50” não é query). Heurística conservadora
- **Aceite:** essas perguntas retornam em tempo de DB+formatador, com números iguais ao extrato

### Fase 2 — Intent LLM só quando necessário

- **Tipo:** performance
- **Objetivo:** não pagar um Gemini só para escolher agente
- **Motivação:** frontend já permite forçar agente; DEFAULT já tem as tools
- **Arquivos:** `SelectAgentUseCase`, `ClassifyIntentUseCase`, `Registry`
- **Mudanças (depois da medição da Fase 0):** pular classificador se heurística bater, se `agent_id` existir, ou se a confiança histórica mostrar que DEFAULT ≈ INTENT_MAP
- **Testes:** launcher/cleaner ainda disparam em frases explícitas de create/delete
- **Riscos:** mais tools no DEFAULT. Mitigar: confirmação já exigida nas tools de destroy
- **Aceite:** % de turnos sem intent LLM sobe; qualidade de roteamento medida por golden cases

### Fase 3 — UX durante a espera

- **Tipo:** melhoria de UX
- **Objetivo:** substituir o spinner de frases genéricas
- **Motivação:** mesmo com Fases 1–2, áudio/visão/agente continuam levando segundos
- **Arquivos:** `conversation.rb` (evento `message.stage`), `ThinkingStatus`, `MessagesList`
- **Mudanças:** estágios reais (`transcrevendo`, `lendo recibo`, `consultando extrato`, `escrevendo`); atalho determinístico imediato; stream como já existe. Sem optimistic persist de lançamento financeiro
- **Testes:** contrato do evento; UI mostra o estágio
- **Riscos:** barulho no Cable. Manter payload mínimo
- **Aceite:** nenhuma espera longa só com “Quase lá…”

### Fase 4 — Salário + saúde financeira

- **Tipo:** nova funcionalidade
- **Objetivo:** renda de referência, % de reserva, snapshot determinístico
- **Motivação:** base para insights, alertas e (depois) push
- **Arquivos:** `User` / `UserSerializer` / `settings`, novo use case Health, statements (composição), `BuildUserContextUseCase` (passar o snapshot, não o extrato inteiro), dashboard
- **Mudanças:** settings; `GET /api/v1/financial/health`; card no mobile com disponível / meta / status. Sem tabela nova
- **Testes:** escopo por `user_id`; campos selecionados no serializer; casos saudável/atenção/crítico
- **Riscos:** usuários sem renda configurada — status `unknown`, não inventar salário a partir de incomes
- **Aceite:** números batem com o extrato; IA não é chamada nesse endpoint

### Fase 5 — Arquivar categoria

- **Tipo:** bug
- **Objetivo:** desativar categoria com histórico, inclusive parcelas quitadas
- **Motivação:** destroy atual anula `category_id` ou bloqueia; o usuário precisa do histórico
- **Arquivos:** `Financial::Category`, `DestroyCategoryUseCase` (virar archive ou conviver), listagens, tool, `DeleteCategoryDialog`
- **Mudanças:** `archived_at`; listar ativas por padrão; mensagens em PT; **não** cascade
- **Testes:** parcela paga não impede arquivo; transações continuam com `category_id`; recorrência cancelada não prende para sempre
- **Riscos:** chat/tools ainda tentam usar categoria arquivada — filtrar
- **Aceite:** dá para “excluir” (arquivar) categoria só com histórico; lançamentos antigos seguem categorizados

### Fase 6 — Insights híbridos

- **Tipo:** melhoria de UX + performance
- **Objetivo:** fatos acionáveis primeiro; LLM só narra
- **Motivação:** cron 06:00 + 1 card no mobile + texto solto
- **Arquivos:** `GenerateInsightsUseCase`, `InsightPromptBuilder`, `DashboardInsights`
- **Mudanças:** gerar insights a partir do Health (estouro, meta em risco, categoria em alta); IA opcional para o texto; CTA (“ver extrato”, “ajustar reserva”)
- **Testes:** período vazio → empty; criticidade alinhada às regras, não ao humor do modelo
- **Riscos:** duplicar fatos se LLM e regras emitirem o mesmo. Deduplicar por `kind`
- **Aceite:** mobile mostra o insight mais acionável do mês, com número e próximo passo

### Fase 7 — Mobile concreto (sem redesign)

- **Tipo:** melhoria de UX
- **Objetivo:** correções pontuais
- **Arquivos:** bottom nav, forms em dialog, `AccountBalanceCard`, composer, empty/error states
- **Mudanças:** alvos de toque ≥44px; “Metas” deixa de ser orçamento ou o rótulo muda; Health no dashboard no lugar de um único insight genérico; erros de categoria em PT
- **Testes:** viewport mobile + teclado no chat (bottom nav some — já existe)
- **Riscos:** mexer na nav quebra hábitos. Mudança mínima de rótulo antes de redesenhar
- **Aceite:** lista curta de issues de usabilidade fechada; sem redesign global

### Fase 8 — Push notifications

- **Tipo:** nova funcionalidade
- **Objetivo:** poucos eventos, só os que pedem ação
- **Dependência:** Fase 4 (senão não há regra confiável)
- **Arquivos novos:** device tokens, job de avaliação diária, FCM no Capacitor (`google-services.json` hoje ausente)

Eventos que justificam:

| Evento | Por quê | Frequência máx. |
|--------|---------|------------------|
| Orçamento ≥ 80% / estouro | Já existe a regra | 1× por período |
| Meta de reserva em risco | Núcleo do produto | 1× por semana |
| Meta mensal atingida | Reforço positivo | 1× |
| Parcela relevante nos próximos 3 dias | Evita susto | 1× por parcela |
| Despesa incomum (ex. > 2× mediana da categoria) | Exceção | 1× por evento |

Não notificar: cada insight diário, cada mensagem de chat, cada lançamento.

- **Riscos:** spam; permissão no Android. Opt-in explícito
- **Aceite:** user sem token não quebra; eventos acima têm fixture e não disparam em massa

---

## Ordem recomendada

Ordenado por impacto × esforço × risco × dependências. Prioridade inicial: performance da IA.

1. **Fase 0** — instrumentar (prioridade absoluta)
2. **Fase 1** — atalho determinístico
3. **Fase 2** — intent só quando preciso *(depende da 0)*
4. **Fase 3** — estágios na UI
5. **Fase 4** — salário + Health
6. **Fase 5** — arquivar categoria (pode paralelo à 4)
7. **Fase 6** — insights híbridos *(depende da 4)*
8. **Fase 7** — mobile pontual
9. **Fase 8** — push *(depende da 4)*

---

## Banco, N+1 e tamanho de contexto (evidências, sem otimizar ainda)

Evidências encontradas, não otimizações:

- `ShowMonthlyStatementUseCase` carrega **todas** as entries do mês com `includes(:category, :installment_plan, :recurrence_rule)`, calcula `by_category`, e o prompt do agente **não usa** a lista de entries — só totais, counts e tamanhos de parcelas/recorrências.
- `BuildUserContextUseCase#cache_key` roda 7 `maximum(:updated_at)` **antes** do `Rails.cache.fetch`, inclusive em cache hit.
- Cache serializa structs ActiveRecord por 15 minutos.
- `Budget#spent_amount` é query por instância (N+1 na listagem / no prompt).
- Histórico do LLM: últimas 20 mensagens `completed` user/assistant com body.
- Transações no prompt: 10. Metas/investimentos: 8 cada.
- Tools podem puxar até 100 transações (`ListTransactionsTool`).
- `MessagesController#index` pagina sem `includes` de attachments — possível N+1 na listagem.

Oportunidade: enviar snapshot de Health + 10 lançamentos, não o mês inteiro.

---

## UX durante processamento (hoje vs alvo)

Hoje:

- UI otimista na mensagem do usuário (`useSendMessage`)
- `ThinkingStatus` rotaciona “Processando… / Preparando… / Organizando… / Quase lá…”
- Stream do agente com ponto animado no bubble
- Empty: “Envie a primeira mensagem…”
- Erro: `status === 'failed'`

Alvo (Fase 3, depois de medir):

- estágios reais do pipeline
- resposta determinística imediata quando a pergunta for consulta
- streaming já existente para a narração
- processamento complementar em background só para insights, não para o turno de chat

Não: spinner genérico de vários segundos. Não: optimistic persist de lançamento financeiro.

---

## Como validar este mapa (sem código novo)

1. Enviar uma mensagem de texto no chat com o Cable aberto e confirmar `message.delta` antes do `upserted` final.
2. Forçar um agente na UI e confirmar que `ClassifyIntentUseCase` não roda (`SelectAgentUseCase` com `forced_agent`).
3. Tentar `DELETE` numa categoria só com parcelas pagas vs. com recorrência cancelada — comparar com as regras de `standalone_activity?`.
4. Abrir o dashboard mobile e notar 1 insight + aba “Metas” = orçamentos.
5. Se Datadog estiver ligado, olhar um job `:chat` existente: há span Sidekiq/HTTP, mas não TTFT nomeado.

---

## Próximo passo

Aguardar aprovação da **Fase 0** (só observabilidade) antes de qualquer patch.
