# Grappy · Arquitetura

> SaaS de ERP + e-commerce multi-tenant e multi-filial, para assistências técnicas, autopeças, varejo, alimentação e pet shops. Em produção em [grappy.com.br](https://grappy.com.br).

**Estudo de caso completo, com telas:** [antonio-junior.vercel.app/projetos/grappy](https://antonio-junior.vercel.app/projetos/grappy)
**Portfólio:** [antonio-junior.vercel.app](https://antonio-junior.vercel.app)

O código-fonte é privado (produto da 2J Tech). Este repositório documenta a arquitetura que eu defini e o raciocínio por trás de cada decisão.

---

## O problema

Pequenos negócios de segmentos diferentes precisam das mesmas coisas (PDV, ordens de serviço, estoque, compras, nota fiscal e loja online), mas cada segmento acaba pagando um sistema diferente e caro, que não conversa com a loja virtual.

## O que foi construído

Uma plataforma única em que cada empresa (tenant) opera várias filiais e liga só os módulos do seu segmento. A cobrança da assinatura fica separada do domínio operacional.

---

## Visão geral

```mermaid
flowchart LR
    U["Lojistas<br/>(navegador e app Flutter)"] --> T["Traefik<br/>TLS automático"]
    C["Clientes da loja online"] --> T
    T --> WEB["Web<br/>TanStack Start (SSR)"]
    T --> API["API<br/>NestJS"]
    WEB --> API
    API --> PGB["PgBouncer<br/>pool de conexões"]
    PGB --> DB[("PostgreSQL<br/>RLS em toda tabela de negócio")]
    API --> RD[("Redis<br/>filas, rate limit, Socket.io")]
    RD --> WK["Worker<br/>BullMQ"]
    WK --> PGB
    WK --> NFE["Focus NFe<br/>NF-e / NFC-e"]
    API --> ASA["Asaas<br/>assinaturas"]
    MIG["Container de migrations"] -. "roda antes da API" .-> DB
    PROM["Prometheus + cAdvisor"] --> SA["Painel superadmin<br/>logs e métricas"]
    API --> SA
    MCP["MCP de logs"] --> SA
    OPS["ops-agent"] -. "reinicia e escala" .-> API
```

## Como o isolamento de tenant funciona

```mermaid
sequenceDiagram
    participant L as Lojista (tenant A)
    participant A as API NestJS
    participant P as PostgreSQL
    L->>A: GET /ordens-de-servico (cookie httpOnly)
    A->>A: valida sessão, papel, módulo e feature flag
    A->>P: SET app.tenant_id = A
    A->>P: SELECT * FROM ordens_servico
    Note over P: a política RLS filtra pelo tenant da sessão,<br/>mesmo que a query não tenha WHERE tenant_id
    P-->>A: só as OS do tenant A
    A-->>L: resposta
```

---

## Decisões de arquitetura e por que tomei cada uma

### 1. Isolamento de tenant no banco, não só na aplicação
**Decisão:** Row-Level Security no PostgreSQL em toda tabela de negócio.
**Por quê:** num SaaS, vazar dado de um cliente para outro é o pior erro possível. Se o isolamento dependesse só de cada query lembrar do `WHERE tenant_id`, bastaria um esquecimento. Com RLS, o próprio banco recusa a linha de outro tenant.
**Como:** cada requisição define `app.tenant_id` na sessão do banco, e as políticas comparam com `current_setting('app.tenant_id')`. O painel superadmin usa uma flag separada (`app.is_master`), com políticas próprias de leitura.
**Custo da escolha:** as políticas precisam ser testadas e o contexto do tenant tem que ser definido em toda conexão, por isso o PgBouncer e a forma de abrir transação foram pensados juntos.

### 2. API e worker separados
**Decisão:** a API NestJS responde às requisições; um worker BullMQ processa jobs assíncronos (nota fiscal, e-mails, integrações), com Redis como fila.
**Por quê:** emissão de nota e chamadas externas podem demorar ou falhar. Fora do ciclo da requisição, elas ganham retentativa e não travam o PDV do lojista.

### 3. Billing desacoplado
**Decisão:** a assinatura via Asaas vive num módulo próprio. Inadimplência restringe o acesso com período de carência, mas nunca apaga nem bloqueia os dados.
**Por quê:** o dinheiro do SaaS não pode contaminar o domínio operacional, e o cliente que atrasou um boleto não pode perder o histórico da loja.

### 4. Permissão em camadas
**Decisão:** papel do usuário, permissão por módulo e feature flag por segmento, aplicados por guards no NestJS e refletidos no painel.
**Por quê:** cada segmento liga módulos diferentes, e dentro da empresa cada funcionário vê só o que precisa.

### 5. Observabilidade própria no painel superadmin
**Decisão:** em vez de contratar um serviço externo de monitoramento, construí a análise de logs dentro do painel superadmin, junto com as métricas do Prometheus e do cAdvisor. Um servidor MCP deixa a IA ler esses logs, e um agente reinicia e escala containers.
**Por quê:** a sessão usa cookies httpOnly, então o navegador não enxerga tudo o que acontece. O painel mostra o lado do servidor, onde o problema realmente está, e mantém os dados dentro da nossa infraestrutura.

### 6. Migrations como serviço
**Decisão:** um container dedicado roda as migrations antes da API subir.
**Por quê:** nunca existe uma API nova rodando sobre um banco antigo durante o deploy.

---

## Stack

**Back-end:** NestJS, TypeScript, Prisma, BullMQ, Socket.io
**Front-end:** TanStack Start (SSR com Nitro), Flutter (app da loja)
**Dados:** PostgreSQL com RLS, PgBouncer, Redis
**Integrações:** Asaas (assinaturas), Focus NFe (NF-e e NFC-e)
**Infra:** Docker, Traefik, VPS Debian, Prometheus, cAdvisor, GitHub Actions
**Qualidade:** 866 arquivos de teste (Jest, Vitest e Playwright E2E) no CI

## Meu papel

Arquiteto e desenvolvedor full-stack. Defini a arquitetura e a stack, integrei o Asaas como gateway das assinaturas, montei a infraestrutura de serviços em containers e fiz o deploy em produção numa VPS Debian.

---

**Antonio Junior dos Santos** · Desenvolvedor Back-end e AI Engineer · Itajaí, SC
[Portfólio](https://antonio-junior.vercel.app) · [GitHub](https://github.com/Antonio-JDev) · [WhatsApp](https://wa.me/5547996362471)
