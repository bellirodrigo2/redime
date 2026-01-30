# Serviço de Redirecionamento de Links (Alta Taxa / Baixa Latência)

## Objetivo
Implementar um serviço simples de redirecionamento com **alto throughput** e **baixa latência**, com:
- Endpoint do tipo: `/<project_id>/<client_id>?query=params`
- **Filtro rápido** (ex.: BR-only) antes do redirect
- **Lookup in-memory** para destino e política
- **Redirect imediato** (sem depender de storage externo no hot path)
- **Emissão assíncrona de eventos** para Kafka
- Processamento posterior (fraude/abuso/enriquecimento) em **Go consumindo Kafka**

---

## Visão geral da arquitetura

```
Usuário
  |
  | HTTPS request
  v
EDGE / CDN (Cloudflare / Fastly / Akamai / etc.)
  - Termina TLS (HTTPS)
  - Aplica WAF/rate-limit/bot mitigation
  - Determina sinais de rede (country/ASN/region/reputation)
  - Encaminha request ao backend
  v
Redirector (Golang)  [HOT PATH]
  - Parse URL (project_id, client_id, query)
  - Resolve IP real / country / ASN / region (via headers do Edge)
  - Lookup in-memory (project_id -> policy/destino/allowlist)
  - Aplica policy (rápida)
  - Aplica outros filtros rapidos O(1), sem dependencia de servicos externos
  - Retorna redirect 302/307 imediatamente
  - Publica evento em Kafka (assíncrono; não bloqueante)
  v
Kafka (tópicos)
  - redirect_events (raw)
  - fraud_signals (sinais)
  - enforcement_updates (bloqueios/limites)
  v
Stream Processing (Golang consumers)
  - Agregações por janela
  - Detecção de abuso/fraude
  - Enriquecimento / scoring
  - Geração de ações (blocklists / throttles)
  v
Destino final: Supabase (Postgres/Storage/Analytics)
```

---

## Componentes

### 1) Edge/CDN (na frente do backend)
**Função:** reduzir tráfego ruim e fornecer sinais baratos sem custo no hot path.

**Responsabilidades típicas:**
- **TLS termination:** o Edge recebe `https://` e encaminha ao backend internamente (HTTP/HTTPS privado).
- **WAF/Rate limit:** bloqueio de bots, bursts e ataques simples.
- **Normalização de IP real:** garante cabeçalho confiável para o IP do usuário.
- **Geolocalização e sinais:**
  - **País** (ex.: `BR`)
  - **ASN** (Autonomous System Number) / Operadora
  - **Região/Cidade** (quando disponível)
  - **Reputação do IP** (quando o provedor oferece)
  - (Opcional) Bot score / fingerprinting

**Exemplos de headers (variam por provedor):**
- IP real: `CF-Connecting-IP` / `X-Forwarded-For`
- País: `CF-IPCountry` ou equivalente
- ASN: alguns provedores expõem `ASN` ou via produto específico
- Região/Cidade: depende do provedor e plano

> Observação: o backend deve **confiar apenas** nos headers quando eles vêm do Edge conhecido (rede interna / LB / mTLS / allowlist de IPs do Edge).

---

### 2) Redirector (Backend em Golang) — HOT PATH
> **Premissa fundamental do HOT PATH**
>
> O redirector deve operar **exclusivamente em O(1)** (custo constante previsível), utilizando apenas **CPU e memória local**.
>
> - ❌ Nenhuma dependência externa no request path (Redis, banco de dados, APIs, RPCs, serviços de ML, etc.)
> - ❌ Nenhuma operação que possa bloquear ou introduzir latência variável
> - ✅ Apenas validações determinísticas, comparações simples e lookups in-memory
>
> Qualquer lógica que exija estado distribuído, janelas de tempo, correlação, estatística ou heurística
> **fica fora do redirect** e é tratada de forma assíncrona via Kafka.
>

**Objetivo:** responder o redirect o mais rápido possível.

**Endpoint:**
- `/<project_id>/<client_id>?query=params`

**Dados em cache (in-memory):**
- `project_id -> policy`
- `project_id -> destino (url_destino)`
- `project_id -> allowlist (opcional, dependendo da policy; ex.: lista de países em `COUNTRY_ALLOWLIST`)`

**Policies sugeridas:**
- `DEFAULT_BR`  
  - Regra: permite apenas se `country == BR` (sinal do Edge)
- `ALLOW_ALL`  
  - Regra: permite qualquer origem (sem filtro)
- `COUNTRY_ALLOWLIST`  
  - Regra: permite apenas se `country` estiver numa lista permitida (ex.: `["BR", "AR"]`), também baseada nos sinais do Edge.
  - Observação de design: implemente as policies como “módulos” (ex.: interface `PolicyEvaluator`) para trocar/ajustar regras com **mudanças mínimas** no hot path.
- `CIDR_ALLOWLIST` (opcional / futuro)  
  - Regra: permite apenas se o IP estiver dentro de uma allowlist (CIDRs/ranges).
  - Use apenas se realmente precisar de controle por IP; caso contrário, prefira `COUNTRY_ALLOWLIST` + sinais do Edge (ASN/região/reputação).


**Fluxo do request (pseudológico):**
1. Parse de `project_id`, `client_id`, `query`
2. Extrai sinais do Edge: `ip`, `country`, `asn`, `region`, `city`, `ip_reputation`
3. Lookup in-memory do `project_id`
4. Aplica policy:
   - `DEFAULT_BR`: `country == BR` → OK; senão bloqueia
   - `ALLOW_ALL`: OK
   - `COUNTRY_ALLOWLIST`: checa country em allowlist → OK; senão bloqueia
   ou (opcional / futuro)
   - `CIDR_ALLOWLIST`: checa IP em allowlist (CIDR/range) → OK; senão bloqueia
5. Lookup do destino
6. Responde `302`/`307` com `Location: destino`
7. Publica evento em Kafka **assíncrono** (não bloqueante)

**Notas de performance:**
- Evitar chamadas externas no hot path (DB/Redis/HTTP).
- Evitar bloquear no Kafka (producer async + buffer).
- Responder redirect rapidamente e somente depois da entrada no kafka (fire and forget)

---

## Lookup e cache (in-memory) + atualização sem interrupção

### Fonte de verdade
- Pode ser Postgres (incluindo Supabase Postgres), um KV store, ou outro armazenamento.
- O backend **não consulta** a fonte de verdade por request; ele carrega e mantém cache.

### Estratégia de atualização recomendada
- **Snapshot + atomic swap**
  - Um worker interno carrega atualizações (incrementais ou snapshot completo)
  - Constrói novas estruturas em memória
  - Troca ponteiros/refs de forma atômica (mínimo lock)
- Opções de gatilho:
  - Polling com versão/ETag (ex.: a cada 5–30s)
  - Pub/Sub (Kafka/NATS/Redis): “project X mudou” → fetch incremental

### Estruturas para allowlist (desacopladas)
A lógica de filtro deve ser **desacoplada** do restante do redirector para permitir evolução com mudanças pequenas (ex.: migrar de BR-only para lista de países, depois para regras por ASN, CIDR, etc.).

- Para `DEFAULT_BR` e `COUNTRY_ALLOWLIST`: use **lookup de país** (e/ou ASN/região/reputação) vindo do Edge — sem estruturas complexas.
- Se for necessário um allowlist por **país**: mantenha uma lista/set por projeto (ex.: `map[CountryCode]bool`) — simples e rápido.
- Se (e somente se) surgir necessidade de allowlist por **IP/CIDR**:
  - Para listas pequenas/médias: ranges ordenados + busca binária pode ser suficiente.
  - Para listas grandes: radix trie / Patricia (otimização) pode ser adicionada depois.

O caminho comum (`DEFAULT_BR`, `ALLOW_ALL`, `COUNTRY_ALLOWLIST`) **não depende** de CIDR/IP allowlist.

---

## Kafka: eventos e processamento adicional

### Tópicos (sugestão)
- `redirect_events` (raw):
  - Evento emitido pelo redirector para cada request (ou amostragem).
- `fraud_signals`:
  - Resultado do processamento (score, flags, motivos).
- `enforcement_updates`:
  - Atualizações de bloqueio/limite para serem aplicadas no hot path (cache do Go).

### Evento `redirect_events` (conteúdo recomendado)
- `ts` (timestamp)
- `project_id`, `client_id`
- `path`, `query` (idealmente com política de allowlist/denylist de parâmetros sensíveis)
- `ip`, `country`, `asn`, `region`, `city`, `ip_reputation`
- `user_agent`, `referer`
- `decision`: `redirected` / `blocked`
- `reason`: motivo do bloqueio (se aplicável)
- `destination_id` ou `destination_url` (dependendo do que você quer expor)

### Producer no redirector (regras de ouro)
- **Assíncrono**: nunca bloquear o redirect esperando ACK do Kafka.
- Buffer interno com backpressure:
  - se buffer cheio: `drop` (ou sampling) para proteger o redirect.
- Observabilidade:
  - métricas de `dropped_events`, `publish_latency`, `queue_depth`.

---

## Processamento de stream em Golang (consumers)
Como as regras começam simples e podem crescer, comece com consumers em Go e evolua conforme necessário.

**Exemplos de regras (pós-processamento):**
- Rate por IP em janela (10s/1m/10m)
- Explosão de client_ids por IP
- Mesmo client_id em muitos IPs (indicativo de sharing/abuso)
- Reputação baixa + alto volume
- Bloqueios temporários (TTL) por project/client/ip

**Saídas típicas:**
- Escrever métricas/analytics no Supabase
- Emitir `enforcement_updates` (ex.: bloquear IP/client por 30 min)
- Alertas internos

---

## Enforcement (bloqueios/limites no hot path)
Para manter o redirect rápido:
- O redirector aplica apenas checks **O(1)** ou bem baratos.
- Recebe atualizações via tópico `enforcement_updates` e mantém em cache:
  - `blocked_ips`, `blocked_client_ids`, `throttle_rules`, etc.
- Políticas temporárias com TTL (ex.: expira em 30 min).

---

## Observabilidade e Operação

### Métricas essenciais
- QPS total e por project
- Latência p50/p95/p99 do redirector
- Taxa de bloqueios por policy/motivo
- Erros e timeouts
- `kafka_publish_queue_depth` e `dropped_events`

### Logs
- Logs estruturados (JSON) no backend
- Traçar `request_id` / `trace_id` para correlação com eventos Kafka

### Segurança
- Confiar em headers de IP/geo **apenas** vindos do Edge.
- Validar `project_id`/`client_id` e limitar tamanho de query.
- Considerar assinatura/HMAC se houver risco de manipulação de parâmetros sensíveis.

---

## Escolhas tecnológicas (resumo)
- **Backend:** Golang (alto throughput, baixa latência, fácil de operar)
- **Edge/CDN:** recomendado para proteção e sinais (país/ASN/região/reputação)
- **Kafka:** ingestão de eventos + pipeline de fraude/abuso
- **Stream processing:** consumers em Go no início (evolui para Streams/Flink se necessário)
- **Destino final:** Supabase (storage/analytics/config)

---

## Checklist de decisões (para dimensionar)
- Pico de tráfego (QPS) e crescimento esperado
- Tolerância a perda de eventos Kafka (logging pode ser best-effort)
- Frequência de updates de config (project->policy/destino/allowlist)
- Necessidade de multi-região
- Quão “aproximado” pode ser o geo-filtro (edge header vs base local)


---

## Camada de Segurança e Antifraude Baseada em Kafka

Esta camada **não participa do hot path**. Ela existe para aplicar inteligência, correlação e decisões de segurança
sem comprometer latência, throughput ou disponibilidade do redirect.

### Objetivos
- Detectar fraude, abuso e automação que não podem ser identificados em O(1)
- Trabalhar com **estado histórico**, janelas de tempo e múltiplos sinais
- Produzir decisões **simples** que possam ser aplicadas pelo redirector via lookup in-memory

---

### 1) Integridade de cliques e replay
- Detecção de reuse de nonce e padrões de replay
- Identificação de geração automática de links
- Marcação de cliques como `valid`, `duplicate`, `suspicious`

---

### 2) Deduplicação e controle de burst
- Deduplicação por janelas (ex.: 30s / 2m / 10m)
ــ Chaves comuns:
  - IP + User-Agent
  - device_id (fingerprint)
  - nonce
- Identificação de:
  - refresh spam
  - auto-click
  - bursts coordenados

---

### 3) Fingerprinting e identidade probabilística
- Geração de `device_id` probabilístico a partir de múltiplos sinais:
  - User-Agent detalhado
  - idioma, timezone, plataforma
  - capacidade de JavaScript
- Correlação de:
  - mesmo dispositivo em múltiplos IPs/ASNs
  - dispositivos novos com comportamento agressivo
- Fingerprint atua como **sinal**, nunca como decisão isolada

---

### 4) Heurísticas de anomalia (score-based)
Exemplos de regras que alimentam um `fraud_score`:
- Cliques por minuto acima do esperado para a campanha ou influencer
- Distribuição suspeita de ASN / datacenter
- Sessões com tempo ~0s (bounce instantâneo)
- Padrões temporais repetitivos
- Baixa diversidade de dispositivos
- Geolocalização incoerente com a política do projeto (ex.: COUNTRY_ALLOWLIST)

Cada regra contribui para um score cumulativo, evitando bloqueios binários.

---

### 5) Qualidade pós-clique
- Correlação de cliques com eventos posteriores:
  - pageview qualificado
  - interação mínima
  - conversão
- Integração via postback / server-to-server (S2S) usando `click_id`
- Crédito e pagamento priorizam eventos difíceis de falsificar

---

### 6) Enforcement assíncrono
A camada Kafka produz eventos de decisão simples:
- Bloqueios temporários (TTL) por influencer, campanha ou device
- Flags de risco elevado

O redirector consome essas decisões como **snapshots in-memory** e aplica via lookup O(1),
sem dependência de sistemas externos.

---

### Princípio central
> **Kafka é a camada de memória, correlação e decisão lenta.  
> O redirect permanece simples, previsível e extremamente rápido.**