# Agregação + Remuneração + Ledger (batch) com Postgres “cron”

## Objetivo
Construir um serviço de **agregação e cálculo de remuneração** (influencers/campanhas) com:
- **Auditoria forte** (ledger imutável)
- **Idempotência** (rodar de novo sem duplicar)
- **Backfill/reprocessamento** quando regras mudarem
- Operação simples: **preferência por “cron no Postgres”** quando disponível

> Premissa herdada do redirect: o **hot path** continua simples e rápido.  
> O pipeline de pagamento é **batch** e tolera latência (minutos/horas), mas precisa ser **correto e auditável**.

---

## Sugestões práticas (para as decisões-chave)

### 1) Periodicidade de remuneração
**Recomendação:** **mensal** (payout), com **prévia diária** (dash/relatório).
- Payout mensal reduz ruído, chargeback e retrabalho.
- Prévia diária dá visibilidade e “feedback loop” para fraude.

**Alternativa (se seu mercado exigir):** semanal, mas com hold e ledger do mesmo jeito.

### 2) Hold (janela de revisão)
**Recomendação:** **7–14 dias**.
- 7 dias: bom equilíbrio para cashflow.
- 14 dias: melhor contra fraude organizada / disputas / “tráfego podre”.

> Você pode aplicar hold apenas para influenciadores/campanhas “alto risco” (score).

### 3) Conversões atrasadas (S2S / postback)
**Recomendação:** aceitar **atraso de até 7 dias** para “conversão atribuível”.
- Em ads/afiliados, é comum conversão chegar horas/dias depois do clique.
- Defina uma regra clara: “conversões válidas até D+7 do clique” (exemplo).

### 4) Dashboards em tempo real vs pagamento
**Recomendação:** separar:
- **Dashboards:** near-real-time (via consumer Kafka) ou materialização leve
- **Pagamento:** batch determinístico + ledger (por período)

Isso evita “misturar real-time com dinheiro”.

### 5) Reprocessamento quando regras mudarem
**Recomendação:** versionar regras (`ruleset_version`) e permitir:
- recomputar agregados do período
- gerar **ajustes no ledger** (estorno/ajuste), sem “editar” o passado

---

## Arquitetura recomendada (alto controle + simples de operar)

### Camadas de dados
1) **Raw events** (append-only)
- cliques válidos, conversões, sinais de fraude
- origem típica: **Kafka → (consumers) → Postgres**  
  (Kafka é opcional para o *payout*, mas muito útil no pipeline de eventos/fraude.)

2) **Facts (normalizado)** (uma linha por entidade útil)
- `fact_clicks` (cliques deduplicados e enriquecidos)
- `fact_conversions` (conversões atribuídas a um click_id)
- `fact_quality` (opcional: métricas de qualidade)

3) **Aggregates** (consulta rápida / relatórios)
- `agg_influencer_daily`
- `agg_campaign_daily`
- `agg_payout_period` (ex.: mês)

4) **Ledger (imutável)** (dinheiro/auditoria)
- double-entry (recomendado) ou append-only com estorno

---

## Stack recomendada

### Backend de ingestão
- **Kafka** (event pipeline)
- **Consumers em Go**
  - consumer de raw → Postgres
  - consumer de fraude/score → Postgres (sinais + decisões)

### Banco
- **Postgres (Supabase)**
  - tabelas raw/facts/aggregates/ledger
  - constraints de idempotência
  - (se disponível) **pg_cron** para agendar jobs dentro do DB

### Scheduler
**Fase 1 (começo, simples):** `pg_cron` no Supabase rodando **funções SQL idempotentes** (agregação/ledger) diretamente no Postgres.  
**Fase 2 (quando crescer):** `pg_cron` continua sendo o agendador, mas em vez de executar computação pesada no DB ele **chama um serviço externo** (Aggregator em Go) via `pg_net` (HTTP), que faz o processamento e escreve de volta no Postgres (agregados + ledger) de forma idempotente.

> Ideia central: manter o **agendamento** dentro do Postgres (simples), mas mover a **computação** para fora quando o job ficar grande, para não competir com o workload do banco.

---

## Como fazer usando “cron do Postgres” (pg_cron)

> Observação: nem todo ambiente tem `pg_cron` habilitado.  
> Se estiver disponível, ele é ótimo porque reduz componentes externos.

### 1) Criar funções SQL idempotentes
Crie funções que:
- recebem o período (ex.: `2026-01-01` a `2026-02-01`)
- calculam agregados
- escrevem resultados de forma idempotente (UPSERT)
- geram ledger com `idempotency_key`

Exemplos de funções:
- `refresh_daily_aggregates(p_day date)`
- `compute_payout_period(p_start date, p_end date, p_ruleset text)`
- `post_ledger_for_period(p_start date, p_end date, p_ruleset text)`

### 2) Agendar execuções
- Diário: atualizar agregados de ontem/hoje
- Semanal: reconciliação + sanity checks
- Mensal: fechamento do período e geração de payout batch

---

## Modelagem de tabelas (mínimo viável)

### Facts
- `fact_clicks(click_id, ts, project_id, campaign_id, influencer_id, country, asn, device_id, fraud_score, quality_score, ...)`
- `fact_conversions(conversion_id, click_id, ts, value, currency, status, ...)`

### Aggregates
- `agg_influencer_daily(day, influencer_id, campaign_id, clicks, uniques, conversions, revenue, fraud_adjustment, ...)`
- `agg_payout_period(period_start, period_end, influencer_id, gross, adjustments, net, ruleset_version, status, ...)`

### Ledger (double-entry recomendado)
- `ledger_accounts(account_id, type, owner_id, currency, ...)`
- `ledger_entries(entry_id, ts, idempotency_key, ruleset_version, period_start, period_end, metadata_json, ...)`
- `ledger_postings(posting_id, entry_id, account_id, direction, amount, currency, ...)`

**Idempotência**
- `ledger_entries.idempotency_key` UNIQUE  
  Ex.: `payout:2026-01:influencer:<id>:rules:<v3>`

**Imutabilidade**
- Nunca UPDATE em posting “pago”; use **novo entry** para estorno/ajuste.

---

## Fluxo operacional (recomendado)

### A) Diário (dashboard / visibilidade)
1. Consumer grava fatos do dia
2. Job diário:
   - recalcula `agg_influencer_daily` de D-1 e D (tolerância a atraso)
3. Painel consulta aggregates

### B) Mensal (pagamento)
1. “Fechamento” do período (ex.: mês anterior)
2. `compute_payout_period(...)` calcula bruto e ajustes (fraude/qualidade)
3. `post_ledger_for_period(...)` gera lançamentos no ledger
4. Cria `payout_batch` com status `pending_review`
5. Após hold/review: marca batch `approved` e `paid` (com novo lançamento no ledger)

### C) Reprocessamento (mudou regra / fraude)
1. Nova `ruleset_version`
2. Recalcula aggregates do período
3. Gera **ajuste** no ledger (diferença), nunca “edita” o passado
4. Atualiza status/relatórios

---

## Controles e segurança do dinheiro (essenciais)
- Hold (7–14 dias)
- Auditoria: ledger imutável + metadata
- Regras versionadas (ruleset_version)
- Reconciliation checks (ex.: soma de postings = 0, consistência de currency, etc.)
- Trilhas: quem aprovou payout, quando, motivo de ajuste

---

## Quando faz sentido Prefect?
Use Prefect se você quiser:
- UI e histórico de execuções
- retries e steps complexos (ETL multi-fase)
- backfills frequentes por produto

Se o objetivo é “simples e robusto”, **pg_cron + funções idempotentes** costuma ser suficiente.

---

## Checklist de implementação (ordem sugerida)
1) Definir `ruleset_version` e contrato de facts (`fact_clicks`, `fact_conversions`)
2) Criar aggregates diários (UPSERT idempotente)
3) Criar ledger (idempotency_key + double-entry)
4) Implementar cálculo mensal e criação de payout batch
5) Agendar com pg_cron (ou cron externo)
6) Adicionar reconciliations e painel básico de auditoria


---

## Kafka entra nesse fluxo?
**Para o serviço de payout/ledger em si, Kafka é opcional.** O desenho recomendado é:

- **Kafka (se existir no stack)**: ótimo para ingestão de eventos e antifraude em tempo real, produzindo/atualizando tabelas `fact_*` no Postgres.
- **Agregador de payout (batch)**: lê `fact_*` do Postgres e escreve `agg_*` + `ledger_*` de forma idempotente.
- **Sem Kafka**: ainda funciona — você pode gravar `fact_*` direto no Postgres via suas APIs/consumers, mas perde algumas vantagens de buffer/replay/correlação.

Na **Fase 2** (pg_cron + pg_net chamando Go), Kafka **não precisa** entrar entre o Postgres e o Aggregator:
- o gatilho vem do `pg_cron` (DB) → `pg_net` (HTTP) → serviço Go → Postgres
- Kafka continua relevante “antes”, no pipeline de eventos/fraude, se você estiver usando.
