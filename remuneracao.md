# Modelo de Remuneração e Pagamentos

## 1. Objetivo

Este documento descreve o **modelo de remuneração** da plataforma, com foco em regras de negócio, flexibilidade comercial e governança.  
Os detalhes técnicos de cálculo, agregação e auditoria são tratados em `agregacao.md`.

O objetivo principal é:
- permitir que **clientes definam como pagam**
- permitir que **influencers escolham se aceitam**
- garantir **transparência, auditabilidade e proteção contra fraude**

---

## 2. Princípios de Negócio

- Remuneração baseada em **cliques válidos (redirect)**
- Cliques inválidos ou fraudulentos **não são remunerados**
- Toda política de remuneração:
  - é definida pelo cliente
  - deve ser aceita explicitamente pelo influencer
- Alterações de política exigem **re-aceite do influencer**
- Pagamentos passam por **janela de validação (hold)**

---

## 3. Unidade de Remuneração (MVP)

### Clique Válido
Um clique é considerado válido quando:
- passa pelas regras de filtragem e antifraude
- respeita políticas de geo, limite e qualidade

A definição técnica de validade é detalhada em `redirect_espec.md`.

---

## 4. Modelos de Remuneração Disponíveis

Os clientes escolhem um dos modelos abaixo por projeto.

### Modelo A — CPC Fixo

```md
Valor fixo pago por cada clique válido.
Exemplo:
- R$0,10 por clique
```

**Prós**
- Simples
- Fácil de entender
- Ideal para MVP

**Contras**
- Pouca flexibilidade
- Não incentiva escala

---

### Modelo B — CPC Variável por Volume

```md
O valor por clique varia conforme o volume mensal do influencer.

Exemplo:
- Até 100 cliques → R$0,20
- 101 a 1.000 cliques → R$0,15
- Acima de 1.000 cliques → R$0,10
```

**Prós**
- Incentiva performance
- Controla custo médio

**Contras**
- Mais complexo de comunicar
- Exige dashboards claros

---

### Modelo C — Pagamento por Volume Fechado

```md
Pagamento fixo por pacote de cliques válidos.

Exemplo:
- R$100 por até 1.000 cliques
```

**Prós**
- Orçamento previsível
- Simples para o cliente

**Contras**
- Pode desincentivar após atingir o limite
- Requer regra clara de excedente

---

### Modelo D — CPC com Limite por Influencer

```md
CPC fixo com teto mensal por influencer.

Exemplo:
- R$0,15 por clique
- Limite de R$500/mês por influencer
```

**Prós**
- Controle fino de gasto
- Evita concentração

**Contras**
- Mais regras
- Pode gerar atrito

---

## 5. Orçamento e Limites

O cliente pode definir:
- orçamento mensal por projeto
- limites por influencer
- categorias de influencers (ex.: iniciante, premium)

Quando o orçamento é atingido:
- o cliente define se o redirect:
  - continua sem remuneração
  - ou é interrompido
- o influencer decide se aceita continuar

---

## 6. Janela de Validação (Hold)

A remuneração não é imediata.

### Catálogo de Hold
A plataforma mantém um **catálogo de categorias de hold**, armazenado em banco de dados, por exemplo:
- 1 dia
- 7 dias
- 14 dias

O cliente escolhe uma categoria disponível por projeto.

### Objetivos do Hold
- permitir análise antifraude
- evitar pagamentos indevidos
- garantir estabilidade financeira

---

## 7. Alterações de Política

- Clientes podem propor alterações:
  - valores
  - modelo de remuneração
  - limites
  - categoria de hold
- Alterações:
  - **não afetam cliques passados**
  - exigem **re-aceite explícito do influencer**
- Influencer pode:
  - aceitar
  - ou sair do projeto

---

## 8. Fraude, Ajustes e Penalidades

- Cliques fraudulentos não geram remuneração
- Reincidência afeta o score do influencer
- Ajustes são aplicados antes do pagamento
- A plataforma pode:
  - bloquear influencers
  - bloquear clientes
  - aplicar banimentos conforme regras de governança

---

## 9. Pagamentos (Payout)

### MVP
- Pagamentos preferencialmente manuais ou em batches
- Valor mínimo para saque pode ser definido pela plataforma

### Futuro
- Pagamentos automáticos
- Integração com múltiplos meios (ex.: Pix, PayPal)
- Multi-moeda

---

## 10. Receita da Plataforma (Em Aberto)

O modelo de monetização da plataforma será definido após validação do MVP.

Possibilidades:
- Take rate (%) sobre pagamentos
- Fee fixo por projeto
- Planos mensais
- Serviços premium (fraude avançada, relatórios, destaque)

---

## 11. Integração com Outros Documentos

- Agregação e auditoria → `agregacao.md`
- Redirect e antifraude → `redirect_espec.md`
- Contas e dashboards → `account_dashboard.md`
- CI/CD → `ci_cd.md`
