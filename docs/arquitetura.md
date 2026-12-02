# Arquitetura

Como uma requisição atravessa o Finax, do DNS ao byte servido — e como o backend está organizado
por dentro. Estado do sistema em novembro de 2026 (backend 2.30.1, frontend 1.34.1).

- [1. Visão de produção](#1-visão-de-produção)
- [2. Resolução de nomes e borda](#2-resolução-de-nomes-e-borda)
- [3. O caminho de uma página](#3-o-caminho-de-uma-página)
- [4. Cache, compressão e headers](#4-cache-compressão-e-headers)
- [5. A API: contextos delimitados](#5-a-api-contextos-delimitados)
- [6. Requisição, autenticação e sessão](#6-requisição-autenticação-e-sessão)
- [7. Persistência e transações](#7-persistência-e-transações)
- [8. Isolamento por usuário (RLS)](#8-isolamento-por-usuário-rls)
- [9. Faturas](#9-faturas)
- [10. Integrações e tarefas](#10-integrações-e-tarefas)
- [11. Observabilidade](#11-observabilidade)
- [12. Frontend](#12-frontend)
- [13. O que não existe](#13-o-que-não-existe)

---

## 1. Visão de produção

```mermaid
flowchart TB
    C["Navegador ou PWA instalado<br/>Angular 22 · zoneless · service worker"]

    subgraph borda["AWS — borda e hospedagem estática"]
        R53["Route 53<br/>zona appfinax.com.br"]
        FN["CloudFront Function<br/>viewer request · www → apex"]
        CF["CloudFront<br/>ACM · TLS 1.2+ · HTTP/2 e HTTP/3"]
        S3["S3 privado · sa-east-1<br/>versionado · OAC"]
        IMG["CloudFront de imagens<br/>só o prefixo imgs/"]
    end

    subgraph vm["Oracle Cloud VM · ARM · 2 OCPU · 12 GB · sa-east-1"]
        NGINX["nginx<br/>TLS Let's Encrypt · rate limit"]
        API["API Finax<br/>Spring Boot 4 · Jetty · pm2"]
        PG[("PostgreSQL 18<br/>RLS por usuário")]
    end

    subgraph terceiros["Terceiros contatados pelo navegador"]
        GSI["accounts.google.com<br/>Google Identity Services"]
        GF["fonts.googleapis.com"]
        SEN["Sentry<br/>erros, session replay e tracing"]
        PH["PostHog (UE)<br/>via /ingest, no mesmo domínio"]
    end

    C -. "1 · resolve os nomes" .-> R53
    C -- "2 · documento e bundles" --> FN --> CF
    CF -- "3 · só no cache miss · OAC · sigv4" --> S3
    C -- "4 · XHR · withCredentials" --> NGINX --> API --> PG
    C -- "5 · imagens do app" --> IMG
    C -- "6 · popup de login" --> GSI
    C --> GF
    C --> SEN
    C -- "7 · eventos, pelo CloudFront" --> PH
```

**A API não passa pelo CloudFront.** Ela tem nome próprio, certificado próprio e resolve direto para
a VM. A migração do frontend para S3 + CloudFront trocou apenas quem serve os arquivos estáticos.

Consequência prática: o nginx recebe a **conexão do cliente real**, então o IP de origem é confiável
sem depender de header enviado pelo cliente.

---

## 2. Resolução de nomes e borda

Toda a zona vive no Route 53. O registro do domínio continua no registro.br, que entrou apenas como
_registrer_.

| Nome                    | Tipo      | Destino                 | Papel                                      |
| ----------------------- | --------- | ----------------------- | ------------------------------------------ |
| `appfinax.com.br`       | `A` Alias | distribuição CloudFront | O app. TTL de 60 s, herdado do alias       |
| `www.appfinax.com.br`   | `CNAME`   | apex                    | Chega no CloudFront e leva 301 para o apex |
| `api.appfinax.com.br`   | `A`       | IP da VM                | A API, direto                              |
| MX / TXT / `_domainkey` | vários    | Zoho e Amazon SES       | Entrega, SPF, DKIM e DMARC em `p=reject`   |
| `_<hash>` ×2            | `CNAME`   | `*.acm-validations.aws` | Renovação automática do certificado ACM    |

O apex **precisa** ser `A` Alias e não `CNAME`: o DNS não permite `CNAME` na raiz de um domínio, e o
CloudFront não fornece IP fixo. Foi essa regra que obrigou a saída do DNS do registro.br, cujo editor
de zona não oferece alias.

> Os dois `_<hash>` de validação não são resíduo de instalação. O ACM os consulta a cada renovação —
> removê-los derruba o TLS um ano depois, em silêncio.

**O `www` nunca serve o app.** Uma CloudFront Function em _viewer request_, anexada a todos os
behaviors, devolve `301` para o apex preservando path e query. O redirect sai do edge: não chega ao
S3 e não conta como origin request. Mas o `www` **tem que continuar no certificado e nos alternate
domain names** — tirá-lo de qualquer um dos dois faz o CloudFront recusar a requisição _antes_ de a
função rodar, e o usuário recebe erro de TLS em vez de redirect.

---

## 3. O caminho de uma página

Nenhuma rota do app existe como arquivo no bucket. Só há `index.html` e os bundles: o roteamento
inteiro acontece no navegador, e o 403 do S3 é parte do mecanismo, não um erro.

```mermaid
sequenceDiagram
    participant B as Navegador
    participant E as CloudFront edge
    participant S as S3

    B->>E: GET /fluxo-de-caixa
    Note over E: viewer request function<br/>host não é www · segue adiante
    E->>S: GET /fluxo-de-caixa · assinado por OAC
    S-->>E: 403 AccessDenied · a chave não existe
    Note over E: custom error response<br/>403 vira 200 servindo /index.html
    E-->>B: 200 text/html · brotli · COOP
    B->>E: GET /main-HASH.js
    E-->>B: 200 · immutable · brotli
    B->>E: GET /ngsw.json · a cada 5 min
    E-->>B: 200 · max-age=0 must-revalidate
```

- **O bucket é privado e não tem `s3:ListBucket`.** Por isso chave inexistente devolve 403 e não 404 —
  as duas são convertidas em 200 com o shell.

---

## 4. Cache, compressão e headers

| Caminhos                                               | Política                  | Efeito                                       |
| ------------------------------------------------------ | ------------------------- | -------------------------------------------- |
| `/index.html`, `/ngsw.json`, workers do service worker | policy própria "voláteis" | TTL máximo de 5 s, brotli e gzip ligados     |
| Todo o resto                                           | `CachingOptimized`        | Respeita o `Cache-Control` gravado no objeto |

O `Cache-Control` não vem do CloudFront: é gravado no objeto durante o upload. Arquivos com hash no
nome sobem como `max-age=31536000, immutable`; os de nome fixo, como `max-age=0, must-revalidate`.

Duas armadilhas resolvidas:

- **Compressão depende da cache policy, não só do content-type.** A `Managed-CachingDisabled` traz
  `EnableAcceptEncodingBrotli/Gzip` em `false` — usá-la desligaria o brotli justamente no shell e no
  `ngsw.json`.
- Pelo mesmo motivo o `ErrorCachingMinTTL` é `1` e não `0`: com zero, a resposta do fallback é tratada
  como não-cacheável e sai sem compressão, o que atingiria o HTML de **todas** as rotas.

Uma response headers policy anexa `Cross-Origin-Opener-Policy: same-origin-allow-popups` em todos os
behaviors. Ela existe para o popup do Google: sem o COOP, a janela de login não consegue devolver a
credencial para a página que a abriu.

**Conteúdo de usuário não passa pela CDN.** A política do bucket de imagens só concede `s3:GetObject`
ao CloudFront no prefixo `imgs/*`; foto de perfil, anexos e backups respondem 403 na borda. A foto de
perfil vem de `GET /user/profile-image` e os anexos de `GET /release/get-attachment/{id}` —
autenticados por cookie, com resposta marcada `private` para nenhum cache compartilhado servir a foto
de um usuário para outro.

---

## 5. A API: contextos delimitados

O backend é uma aplicação Spring Boot dividida em cinco contextos delimitados, com arquitetura
hexagonal dentro de cada um.

| Contexto      | Responsabilidade                                                 |
| ------------- | ---------------------------------------------------------------- |
| `cashflow`    | Lançamentos, séries, categorias, transferências e fluxo de caixa |
| `account`     | Instituições, contas, cofrinhos, visibilidade e ajuste de saldo  |
| `credit_card` | Cartões, períodos de fatura, pagamentos e limite disponível      |
| `identity`    | Cadastro, autenticação, perfil, recuperação e cancelamento       |
| `reports`     | Consultas e agregações do dashboard e relatórios                 |

```text
<contexto>/
  domain/model/                regras e valores de negócio
  domain/port/                 contratos de acesso a dados e integrações
  domain/view/                 resultados de leitura
  application/                 casos de uso e transações
  infrastructure/web/          controllers, DTOs e conversão HTTP
  infrastructure/persistence/  adapters, entidades JPA, repositories e projections
  infrastructure/adapters/     integração com outros contextos
```

Regras estruturais, verificadas por **25 testes de ArchUnit**:

- O domínio não depende de Spring, JPA ou SDKs externos.
- A aplicação usa portas; adapters implementam o acesso concreto.
- `shared/` é kernel folha: não depende de nenhum dos cinco contextos.
- `config/`, `security/`, `MainApplication` e `Schedule` compõem o shell da aplicação.
- `reports` não possui agregados ou tabelas próprias — seus modelos representam leituras e cálculos.

Há um acoplamento de leitura registrado: consultas agregadas de `reports` alcançam a infraestrutura de
`cashflow`. As regras de ArchUnit **registram esse limite existente e não autorizam expandi-lo para
escritas** — uma exceção documentada vale mais que uma regra que ninguém consegue cumprir.

---

## 6. Requisição, autenticação e sessão

O servidor usa **Jetty e virtual threads**. O controller obtém o usuário autenticado, converte a
entrada e chama o caso de uso. Respostas HTTP nunca expõem entidades JPA.

```mermaid
flowchart LR
    NG["nginx"] --> CO["CorsFilter"]
    CO --> IPF["IpRateLimitFilter<br/>público, por IP"]
    IPF --> SF["SecurityFilter<br/>resolve o usuário"]
    SF --> RL["RequestLoggingFilter"]
    RL --> URF["UserRateLimitFilter<br/>autenticado, por userId"]
    URF --> CT["Controller"] --> UC["UseCase"]
```

- **Dois cookies**: `token` (JWT de acesso, 15 min, preso a uma sessão) e `refresh_token` (opaco,
  restrito ao caminho `/auth`), ambos HttpOnly, `SameSite=Strict` e `Secure` em produção.
- **Sessões**: `POST /auth/refresh` renova com rotação do refresh token, `POST /auth/logout` encerra, e
  `/auth/sessions` lista os dispositivos conectados e permite desconectar um ou todos os outros.
- **Endpoints públicos:** `/auth/**` e `/login/**`, exceto o envio do e-mail de cancelamento, que exige
  sessão. Os demais endpoints de negócio exigem autenticação.
- **Token inválido segue como requisição anônima**; endpoints protegidos respondem 401.
- **O propósito do JWT é validado**: acesso de 15 min; ativação e cancelamento de 1 h. Um token de
  ativação não serve como sessão.
- **Recuperação de senha não usa JWT**: token opaco de 32 bytes de `SecureRandom`, hash no banco,
  TTL de 20 min, consumo único.
- **Toda referência fornecida pelo cliente precisa de verificação de propriedade.** Autenticação, por
  si só, não garante isolamento entre usuários.

O `SecurityFilter` mantém cache local de usuários, invalidado nas alterações de perfil/sessão e por
rotina agendada. É correto porque o processo é único — o mesmo argumento que sustenta o rate limiter
em memória.

---

## 7. Persistência e transações

PostgreSQL 18, schema versionado por Flyway (**75 migrações SQL**, mais 6 em Java), `ddl-auto=none` e `open-in-view=false`.
As transações de negócio ficam nos casos de uso; leituras usam `readOnly` quando apropriado.

- **Dois pools Hikari**: o principal com 8 conexões usando a role de aplicação; o de sistema com 2,
  usando a credencial de owner (Flyway, backup, manutenção global).
- **Saldos são deltas.** O domínio calcula e os adapters aplicam com
  `UPDATE account SET balance = balance + :delta`. Os antigos triggers de saldo foram removidos —
  a regra financeira mora no domínio, não no banco.
- **Atualizações em massa não atualizam entidades já carregadas na sessão JPA.** Atenção ao cache de
  primeiro nível ao ler depois de escrever.
- **Lançamentos têm conta _ou_ cartão**, nunca os dois. Transferências registram origem e destino no
  mesmo lançamento e aplicam ambos os deltas na mesma transação.
- **Apenas lançamentos efetivados em conta alteram saldo.** No fluxo de cartão, quem debita a conta é
  o pagamento da fatura.

---

## 8. Isolamento por usuário (RLS)

As **14 tabelas de dados de usuário** têm `user_id NOT NULL` e policies de leitura e escrita baseadas
na variável de sessão `finax.user_id`. Sem usuário definido, a role de aplicação não vê linhas nem
insere dados nessas tabelas. As **17 FKs compostas `(id, user_id)`** impedem vínculos entre usuários
diferentes.

Como o tenant chega à conexão:

1. `SecurityFilter` estabelece o `TenantContext` da requisição autenticada.
2. `TenantRoutingDataSource` define o usuário em **cada conexão entregue pelo pool**, inclusive
   limpando o valor quando não há tenant. A proteção não depende apenas da limpeza na devolução.
3. Quando o usuário só é identificado depois de abrir a transação, `TenantSessionBinder` atualiza a
   conexão já em uso.
4. Tarefas assíncronas **não herdam** o tenant: trabalho em nome de um usuário precisa abrir seu
   próprio escopo `runAsTenant` antes de acessar dados.

As policies **não usam `FORCE ROW LEVEL SECURITY`** porque o owner precisa acessar todos os usuários.
Por isso usar owner nas requisições anula o isolamento no banco. `TenantContext.runAsSystem` seleciona
o pool de sistema para manutenção global e deve envolver a **abertura** da transação — não troca uma
conexão já emprestada.

**Consequência de contrato:** uma busca por id de outro usuário pode retornar ausência por causa da
RLS. `NotFoundException` responde **404**, inclusive para recursos realmente inexistentes; os clientes
tratam esse contrato.

RLS **não substitui** autorização nem checagem de propriedade. É a segunda linha.

---

## 9. Faturas

`invoice` é uma tabela, com identidade por cartão e data de fechamento. Lançamentos e pagamentos
apontam para ela por `invoice_id`. O período e o vencimento são persistidos; **valores e status são
calculados**.

- **`reference_month` é rótulo de exibição.** Pode se repetir e não ordena os ciclos.
- `InvoiceChain` e `InvoicePeriod` calculam continuidade e transições de fechamento.
- `InvoiceLedger` reúne a cadeia e os saldos. **O valor histórico de uma fatura e a dívida que ainda
  falta pagar são perguntas distintas.**
- Datas corrigidas manualmente têm _pinos_; alterações do cartão respeitam essas âncoras enquanto
  forem compatíveis com a continuidade dos períodos.
- A leitura informa `canPay` e `canEditDates`; **a escrita continua validando a operação** — o cliente
  não decide.
- Ciclos sem linha podem ser exibidos sem gravar uma fatura só por causa da consulta.

`InvoiceLedgerReader` faz três consultas agrupadas por cartão. Isso evita consulta por fatura, mas
ainda lê o histórico inteiro; é um ponto a **medir com históricos longos antes** de introduzir cache
ou outra estrutura de persistência.

---

## 10. Integrações e tarefas

| Serviço         | Uso                                                                        |
| --------------- | -------------------------------------------------------------------------- |
| AWS S3          | Fotos de perfil, anexos de lançamento, comprovantes de pagamento e backups |
| AWS SES         | E-mails transacionais (ativação, recuperação, cancelamento) e de ciclo de vida (boas-vindas, primeiros passos, volta) com descadastro em um clique |
| Hunter.io       | Verificação de entregabilidade do e-mail no cadastro                       |
| Google Identity | Validação do ID token no login social                                      |

Limite de upload: 4 MB, com redimensionamento por Thumbnailator.

**O Hunter.io falha aberto**: se a verificação der erro, timeout ou resposta inesperada, o endereço é
tratado como entregável e o cadastro segue. Isso dá de graça o comportamento certo para o teto de
custo — ao estourar o limite diário de verificações, **pula a verificação** em vez de recusar o
cadastro. Teto de custo nunca vira indisponibilidade de produto.

Eventos Spring e tarefas agendadas rodam no processo. Retentativas em memória não sobrevivem a
restart, por isso o que não pode se perder virou varredura: a exclusão de cadastros não verificados
(mais de 7 dias) é uma varredura horária, e não mais um temporizador por usuário (ADR 0024). Os
e-mails só saem **depois do commit**, e o evento de ativação é **síncrono**, dentro da transação que
ativa o usuário (ADR 0020).

O cancelamento de conta chama portas de _purge_ síncronas por contexto, dentro da transação, antes de
excluir o usuário. Os arquivos do usuário no S3 (foto, comprovantes) são apagados logo depois do
commit; uma falha no S3 não desfaz o cancelamento, e a inspeção periódica de órfãos é a rede.

`Schedule` reúne limpeza de cache, manutenção do banco, backup, expurgo da quota de e-mail, varredura
de cadastros não verificados, limpeza de sessões inativas, e-mails de ciclo de vida e inspeção de
objetos S3 órfãos. A inspeção **registra candidatos e não os remove automaticamente**.

---

## 11. Observabilidade

O sistema é um processo único numa VM de 2 cores compartilhados entre nginx, JVM e Postgres. A
pergunta que a observabilidade precisa responder, portanto, não é "qual serviço está lento" — é
**"quem está com a CPU agora"**. Daí um painel geral para o dia a dia e telas de investigação
separadas para JVM, PostgreSQL e VM.

```mermaid
flowchart LR
    subgraph vm["VM de produção"]
        ACT["API · Actuator + Micrometer<br/>127.0.0.1:8081"]
        OTL["API · OpenTelemetry<br/>OTLP em 127.0.0.1"]
        PGE["postgres_exporter"]
        NDE["node_exporter"]
        JFR["JDK Flight Recorder"]
        LOG["Logs JSON (ECS) → pm2"]
        AG["Grafana Alloy"]
    end
    ACT --> AG
    OTL --> AG
    LOG --> AG
    PGE --> AG
    NDE --> AG
    AG -- "métricas · traces · logs" --> GC["Grafana Cloud<br/>Prometheus · Tempo · Loki"]
    B["Navegador"] --> SEN["Sentry"]
    B -- "/ingest" --> PH["PostHog"]
```

### Métricas: Grafana Cloud + Alloy

Um agente **Grafana Alloy** roda na VM, faz o scrape local (a cada 60 s) e envia tudo para o
**Grafana Cloud**. Duas razões para a coleta ser hospedada fora:

- **Um dashboard no mesmo host que ele monitora cai junto com o host** — e é exatamente nesse momento
  que ele é necessário.
- Prometheus, TSDB e Grafana rodando localmente disputariam os mesmos 2 cores que o produto usa. A
  medição não pode ser parte do problema medido.

| Painel | Fonte | O que ele responde |
| --- | --- | --- |
| **Finax — Visão geral** | Métricas HTTP, de negócio, backup e e-mail | Tráfego, erros e latência por endpoint, uso (login, cadastro, escritas), backup e e-mails, e contagens agregadas de usuários e lançamentos |
| **JVM** | Actuator + Micrometer | Heap e uso por geração, pausas e frequência de GC, threads, e **conexões ocupadas do pool Hikari** — com teto de 8, esse é o gráfico que antecipa saturação |
| **PostgreSQL** | `postgres_exporter` | Conexões ativas, transações por segundo, cache hit ratio, locks e espera, crescimento de tabela |
| **VM** | `node_exporter` | CPU dos 2 cores compartilhados, memória e swap, disco e rede |

O Actuator expõe apenas `health` e `prometheus`, e fica ligado a **`127.0.0.1:8081`** — não a
`0.0.0.0`. Métrica de JVM não é dado público: `/prometheus` aberto na internet entrega heap, pool,
rotas e versão para quem perguntar.

As **métricas de negócio** (usuários ativados, cadastros, lançamentos, retenção) vêm de uma função SQL
`SECURITY DEFINER` que devolve só agregados, lida por uma role própria que o `postgres_exporter` usa.
A role enxerga totais de todos os usuários de propósito, mas nunca uma linha individual. Há também
contadores de backup e de e-mail por resultado.

O plano gratuito do Grafana Cloud limita o número de séries, e o histograma HTTP completo estourava
esse limite. A latência usa **buckets fixos** (13 séries por combinação de endpoint e status, contra
72), mantendo um bucket no limite do alerta de p95.

### Traces

O backend usa OpenTelemetry (`spring-boot-starter-opentelemetry`) e exporta por OTLP para o Alloy
local, que envia ao **Tempo**. A amostragem no backend é de 100%, porque o volume é baixo. O frontend
(Sentry com tracing) manda o `traceparent` nas chamadas à API, e o CORS libera os headers de trace, então
a tela lenta e a requisição que a causou aparecem no mesmo trace.

### JFR

O **JDK Flight Recorder grava continuamente** na VM, com as mesmas flags usadas no harness de carga —
o que torna as duas gravações comparáveis. É o nível de detalhe que dashboard nenhum alcança (pausas
de GC, alocação por classe, contenção de lock, hot methods), e o critério para abri-lo é específico:
**quando o painel mostra CPU alta sem throughput correspondente**.

### Log

Em produção os logs saem em **JSON (formato ECS)** com `traceId`, lidos pelo Alloy a partir dos
arquivos do pm2 e enviados ao **Loki**. O log de requisição grava o id do usuário, nunca o e-mail, e o
scrape do Actuator não é logado. As decisões do rate limiter saem com campos fixos — `rule`, `key`,
`path`, `outcome` — e isso é deliberado: **log estruturado e grepável vira métrica sem reescrita**
quando for promovido a contador.

Uma assimetria que vale registrar: o filtro de rate limit por usuário roda **dentro** da cadeia de
segurança, então o `RequestLoggingFilter` já registra os `429` dele de graça. O filtro por IP roda
fora dessa cadeia e por isso loga a própria decisão — senão os bloqueios públicos seriam invisíveis.

### Sentry, no frontend

Erros de cliente, *session replay* (10% das sessões e 100% das que tiveram erro) e tracing (20%).
O trabalho relevante aqui não foi instalar, foi tornar seguro:

- **Os tokens de link viajam na query string** (`?rt=` na recuperação de senha, `?t=` no cancelamento
  de conta). O `replayIntegration` mascara inputs, mas **não mascara URLs** — sem tratamento, um erro
  nessas páginas exportaria um token vivo dentro de `request.url`, dos breadcrumbs de navegação e
  fetch, e dos spans do replay. Um módulo dedicado redige o valor preservando a forma da URL, e é
  aplicado nos três tipos de payload por onde ela entra.
- **`networkDetailAllowUrls` é uma lista vazia**, e precisa continuar assim: os corpos dos endpoints
  de recuperação e cancelamento carregam o token.
- O resíduo mais sutil: o snapshot `Meta` do rrweb grava a URL do *page load* — a única cópia do token
  que sobrevive a um `replaceState`. Nas rotas que recebem token a gravação é parada com
  **`flush: false`**, porque um `stop()` normal enviaria justamente o segmento pendente que contém o
  `Meta`.
- **Falhas esperadas não viram ruído.** Erros de autenticação e `429` são marcados para não subir —
  uma onda de `429` durante um ataque viraria tempestade de alerta na pior hora possível.

### PostHog

Análise de produto com o PostHog (servidor na UE), só com **eventos explícitos**: sem autocapture, sem
gravação de sessão, usuário identificado apenas pelo id numérico, e um filtro corta query string e
hash antes do envio (os links de recuperação e cancelamento levam token). As chamadas passam por um
proxy no mesmo domínio, `/ingest`, configurado como behaviors do CloudFront, e com `ngsw-bypass` para
o service worker do Angular não converter uma falha de rede em um 504 falso.

### Alertas

Há **6 alertas** no Grafana: API fora do ar, taxa de erros 5xx, latência p95 alta, backup diário não
executado, pool de conexões esgotado e disco da VM quase cheio.

---

## 12. Frontend

SPA puro em Angular 22, **zoneless**, standalone, todas as rotas lazy-loaded. Sem SSR, sem prerender,
sem hidratação.

| Tema                    | Decisão                                                                                                      |
| ----------------------- | ------------------------------------------------------------------------------------------------------------ |
| Estado                  | Todo estado ligado ao template é Signal. `computed()` para derivação; atualização de array sempre com spread |
| HTTP                    | Serviços devolvem `Promise<T>` via `lastValueFrom()`; `Observable` não vaza para o consumidor                |
| Comunicação entre telas | Event bus RxJS em `core/events` (`releaseChangedEvent`, `accountChangedEvent`, …)                            |
| Autenticação            | Cookie com `withCredentials: true`. O cliente renova a sessão antes de disparar requisições com o token vencido; 401 → renova e reenvia, ou logout; 403/500 → snackbar |
| Tema                    | Signals mapeados para CSS custom properties via `effect()`: claro, escuro ou o do sistema, guardado no cliente. Nenhuma cor hardcoded |
| i18n                    | `@ngx-translate`, 1.194 chaves × pt-BR, en-US, es-CO, de-DE. Nenhuma string literal em tela                  |
| Formato                 | `1.234,56` via `ngx-currency-v2`; datas DD/MM/YYYY; precisão decimal financeira sempre 2                     |
| PWA                     | Service worker com `ngsw.json` revalidado a cada 5 min                                                       |

**Design system canônico.** Botão, dialog/bottom-sheet, estado vazio/carregando/erro, skeleton,
tokens de superfície, grid de formulário, cabeçalho de página, linha de lista, hero de detalhes e
chip de status têm um artefato único em `shared/`. Reconstruir qualquer um do zero é proibido por
convenção escrita — junto com a lista de armadilhas já pagas (ciclo de import NG0919, tokens do
Material 21 que ignoram o prefixo `--mdc-*`, projeção de conteúdo com `@if` de múltiplos nós raiz).

Uma regra de UX que virou regra de arquitetura: **o cabeçalho de uma tela carrega no máximo uma ação
primária.** Tudo o mais que se pode fazer com a entidade vive na sua folha de detalhes. Quando uma
feature nova não tem onde ir, a resposta é a folha de detalhes — nunca outro botão no cabeçalho.
Não existe menu _kebab_ neste app, de propósito.

O design system também é **vivo**: uma página interna (`/design-system`) mostra os componentes
canônicos em uso, e o CI mede métricas de estilo (`!important`, `::ng-deep`, cores literais,
overrides do Material) com uma catraca que não deixa o número subir. Um harness de captura visual com
a API mockada gera as telas de forma determinística.

---

## 13. O que não existe

Registrado porque são suposições comuns que levariam a decisões erradas:

- **Nenhum runtime Node em produção para o frontend.** `isPlatformServer` nunca é verdadeiro.
- **Nenhum Lambda@Edge.** A única computação na borda é a CloudFront Function do `www`.
- **Nenhum acesso público ao bucket.** Os quatro flags de Block Public Access estão ligados; o único
  principal autorizado é o CloudFront, restrito ao ARN desta distribuição.
- **Nenhum HTML por rota.** SEO e preview de link saem todos do mesmo `index.html`.
- **Sem Swagger/OpenAPI.** Controllers e testes HTTP registram o contrato atual.
- **Sem broker de mensagens nem cache distribuído.**
