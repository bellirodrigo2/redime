# Plataforma de Redirecionamento e Monetização por Influencers

## 1. Visão Geral

Esta plataforma é um **marketplace de redirecionamento de links**, conectando **clientes** (marcas, lojistas, fornecedores e negócios digitais) a **influencers**, permitindo o aumento de tráfego qualificado por meio de links rastreados e uma **política clara de remuneração por performance**.

O modelo se inspira em práticas populares no Brasil (como links de produtos compartilhados por influencers em marketplaces), mas **não se limita a grandes e-commerces**. A plataforma atende também:

- fornecedores que vendem dentro de marketplaces (Shopee, Mercado Livre, etc.)
- negócios digitais
- serviços
- sites próprios que desejam aumentar tráfego qualificado

O foco central é **simplicidade no uso, transparência na remuneração e forte controle de fraude**, com uma experiência de usuário (UX) de alto nível para clientes e influencers.

---

## 2. Proposta de Valor

### Para Clientes
- Acesso a uma rede de influencers para gerar tráfego qualificado
- Controle total sobre:
  - aprovação ou não de influencers
  - orçamento por projeto e/ou por influencer
  - política de remuneração
- Métricas claras de qualidade e retorno
- Proteção contra fraude, bots e tráfego inválido

### Para Influencers
- Participação em múltiplos projetos simultaneamente
- Links únicos e rastreados por projeto
- Visibilidade de receita estimada e consolidada
- Regras claras de remuneração e governança
- Potencial de monetização além de grandes plataformas

---

## 3. Atores da Plataforma

### Cliente
- Cria e gerencia projetos
- Define links, políticas de remuneração e orçamento
- Define se há aprovação manual de influencers
- Visualiza métricas de tráfego e qualidade
- Pode bloquear influencers por projeto

### Influencer
- Participa de múltiplos projetos
- Recebe links únicos por projeto
- Visualiza métricas e receita
- Pode receber warnings por comportamento suspeito
- Pode ser bloqueado por projeto ou globalmente

### Plataforma (Governança)
- Define regras de uso e governança
- Mantém sistema de score e reputação
- Pode bloquear ou banir clientes e influencers
- Garante auditoria e transparência

---

## 4. Fluxo Básico do Produto (MVP)

### Cliente
1. Cria conta
2. Cria projeto
3. Define links, política de remuneração e orçamento
4. Aprova influencers (opcional)
5. Acompanha métricas

### Influencer
1. Cria conta
2. Entra em projetos
3. Recebe link rastreado
4. Divulga
5. Acompanha receita

---

## 5. Modelo de Remuneração (Visão de Negócio)

### MVP
- Remuneração por **clique válido**
- Política definida pelo cliente
- Receita do influencer pode sofrer ajustes por fraude ou qualidade

### Futuro
- Remuneração por engajamento (likes, views, comentários)
- Tracking por hashtags
- Integrações com APIs sociais

---

## 6. Qualidade, Fraude e Governança

- Cliques inválidos não são remunerados
- Influencers podem perder remuneração por fraude
- Clientes não pagam por tráfego inválido
- Métricas de qualidade visíveis
- Scores de reputação por influencer e cliente
- Regras claras de bloqueio e banimento

---

## 7. Modelo de Receita da Plataforma

Modelos possíveis (em validação):
- Take rate sobre pagamentos
- Fee fixo por projeto
- Planos mensais
- Serviços premium

---

## 8. MVP vs Futuro

### MVP
- Redirect e tracking de cliques
- Remuneração por clique
- Dashboards básicos
- Antifraude essencial
- Brasil (BRL)

### Futuro
- Engajamento social
- KYC opcional
- Multi-moeda
- Expansão internacional

---

## 9. UX como Pilar Central

A experiência do usuário é crítica:
- Onboarding simples
- Dashboards claros
- Feedback rápido
- Linguagem acessível

---

## 10. Compliance e Risco

- Plataforma opera como marketplace
- Intermediação de pagamentos
- KYC fora do MVP
- Governança explícita

---

## 11. Arquitetura e Implementação (Alto Nível)

- Redirect Engine → `redirect_espec.md`
- Agregação e auditoria → `agregacao.md`
- Remuneração e payouts → `remuneracao.md`
- Contas e dashboards → `account_dashboard.md`
- CI/CD e integrações → `ci_cd.md`
