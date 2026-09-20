# Arquitetura

Como uma requisição atravessa o Finax, do DNS ao byte servido — e como o backend está organizado
por dentro. Estado do sistema em setembro de 2026.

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
        SEN["Sentry<br/>erros + session replay (10%)"]
    end

    C -. "1 · resolve os nomes" .-> R53
    C -- "2 · documento e bundles" --> FN --> CF
    CF -- "3 · só no cache miss · OAC · sigv4" --> S3
    C -- "4 · XHR · withCredentials" --> NGINX --> API --> PG
    C -- "5 · imagens do app" --> IMG
    C -- "6 · popup de login" --> GSI
    C --> GF
    C --> SEN
```

**A API não passa pelo CloudFront.** Ela tem nome próprio, certificado próprio e resolve direto para
a VM. A migração do frontend para S3 + CloudFront trocou apenas quem serve os arquivos estáticos.

Consequência prática boa: o nginx recebe a **conexão do cliente real**, então o IP de origem é
confiável sem depender de header enviado pelo cliente. Consequência ruim: nada absorve tráfego
volumétrico antes da VM.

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
- **A conversão de erro cega o `4xxErrorRate`.** Um origin quebrado — bucket vazio, OAC ou bucket
  policy removidos — serviria o shell para tudo com o painel verde. Sobram o `5xxErrorRate` e o smoke
  test do deploy como detecção real.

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
| `account`     | Contas, hierarquia, visibilidade e ajuste de saldo               |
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

Regras estruturais, verificadas por **24 testes de ArchUnit**:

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

- **JWT de sessão em cookie `token`**: HttpOnly, `SameSite=Strict`, `Secure` em produção.
- **Endpoints públicos:** `/auth/**` e `/login/**`, exceto o envio do e-mail de cancelamento, que exige
  sessão. Os demais endpoints de negócio exigem autenticação.
- **Token inválido segue como requisição anônima**; endpoints protegidos respondem 401.
- **O propósito do JWT é validado**: sessão de 24 h; ativação e cancelamento de 1 h. Um token de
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

PostgreSQL 18, schema versionado por Flyway (**51 migrações**), `ddl-auto=none` e `open-in-view=false`.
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

As **12 tabelas de dados de usuário** têm `user_id NOT NULL` e policies de leitura e escrita baseadas
na variável de sessão `finax.user_id`. Sem usuário definido, a role de aplicação não vê linhas nem
insere dados nessas tabelas. As **16 FKs compostas `(id, user_id)`** impedem vínculos entre usuários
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
| AWS SES         | E-mails transacionais (ativação, recuperação, cancelamento)                |
| Hunter.io       | Verificação de entregabilidade do e-mail no cadastro                       |
| Google Identity | Validação do ID token no login social                                      |

Limite de upload: 4 MB, com redimensionamento por Thumbnailator.

**O Hunter.io falha aberto**: se a verificação der erro, timeout ou resposta inesperada, o endereço é
tratado como entregável e o cadastro segue. Isso dá de graça o comportamento certo para o teto de
custo — ao estourar o limite diário de verificações, **pula a verificação** em vez de recusar o
cadastro. Teto de custo nunca vira indisponibilidade de produto.

Eventos Spring e tarefas agendadas rodam no processo. Tarefas futuras em memória não sobrevivem a
restart. O cancelamento de conta chama portas de _purge_ síncronas por contexto, dentro da transação,
antes de excluir o usuário.

`Schedule` reúne limpeza de cache, manutenção do banco, backup, expurgo da quota de e-mail e inspeção
de objetos S3 órfãos. A inspeção **registra candidatos e não os remove automaticamente**.

---

## 11. Observabilidade

O sistema é um processo único numa VM de 2 cores compartilhados entre nginx, JVM e Postgres. A
pergunta que a observabilidade precisa responder, portanto, não é "qual serviço está lento" — é
**"quem está com a CPU agora"**. Daí a divisão em três dashboards, e não um painel único.

```mermaid
flowchart LR
    subgraph vm["VM de produção"]
        ACT["API · Actuator + Micrometer<br/>127.0.0.1:8081"]
        PGE["postgres_exporter"]
        NDE["node_exporter"]
        JFR["JDK Flight Recorder"]
        LOG["RequestLoggingFilter → pm2"]
        AG["Grafana Alloy"]
    end
    ACT --> AG
    PGE --> AG
    NDE --> AG
    AG -- "remote write" --> GC["Grafana Cloud"]
    B["Navegador"] --> SEN["Sentry"]
```

### Métricas: Grafana Cloud + Alloy

Um agente **Grafana Alloy** roda na VM, faz o scrape local dos três alvos e envia por *remote write*
para o **Grafana Cloud**. Duas razões para a coleta ser hospedada fora:

- **Um dashboard no mesmo host que ele monitora cai junto com o host** — e é exatamente nesse momento
  que ele é necessário.
- Prometheus, TSDB e Grafana rodando localmente disputariam os mesmos 2 cores que o produto usa. A
  medição não pode ser parte do problema medido.

| Dashboard | Fonte | O que ele responde |
| --- | --- | --- |
| **JVM** | Actuator + Micrometer | Heap e uso por geração, pausas e frequência de GC, threads, e **conexões ocupadas do pool Hikari** — com teto de 8, esse é o gráfico que antecipa saturação |
| **PostgreSQL** | `postgres_exporter` | Conexões ativas, transações por segundo, cache hit ratio, locks e espera, crescimento de tabela |
| **VM** | `node_exporter` | CPU dos 2 cores compartilhados, memória e swap, disco e rede |

O Actuator expõe apenas `health` e `prometheus`, e fica ligado a **`127.0.0.1:8081`** — não a
`0.0.0.0`. Métrica de JVM não é dado público: `/prometheus` aberto na internet entrega heap, pool,
rotas e versão para quem perguntar.

### JFR

O **JDK Flight Recorder grava continuamente** na VM, com as mesmas flags usadas no harness de carga —
o que torna as duas gravações comparáveis. É o nível de detalhe que dashboard nenhum alcança (pausas
de GC, alocação por classe, contenção de lock, hot methods), e o critério para abri-lo é específico:
**quando o painel mostra CPU alta sem throughput correspondente**.

### Log

O `RequestLoggingFilter` emite uma linha por requisição (`método path — user — status — ms`), lida
por `pm2 logs`. As decisões do rate limiter saem com campos fixos — `rule`, `key`, `path`, `outcome` —
e isso é deliberado: **log estruturado e grepável vira métrica sem reescrita** quando for promovido a
contador no Micrometer (`finax_rate_limit_decisions_total{rule, outcome}` é o formato natural).

Uma assimetria que vale registrar: o filtro de rate limit por usuário roda **dentro** da cadeia de
segurança, então o `RequestLoggingFilter` já registra os `429` dele de graça. O filtro por IP roda
fora dessa cadeia e por isso loga a própria decisão — senão os bloqueios públicos seriam invisíveis.

### Sentry, no frontend

Erros de cliente e *session replay*, com amostragem de 10% das sessões e 100% das que tiveram erro.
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

### O que ainda não existe

**Não há alerta.** Os três dashboards servem para investigar, não para avisar — respondem bem quando
alguém já está olhando. Os dois primeiros alertas que valem a pena já estão identificados, e nenhum é
métrica de infraestrutura: **disjuntor global de cadastro disparado** e **taxa global de falhas de
login acima do normal**. Os dois significam "alguém está atacando agora".

Também vale repetir o limite registrado na §3: a conversão de 403 em 200 no CloudFront cega o
`4xxErrorRate` da distribuição. Para o frontend, a detecção real de origin quebrado são o
`5xxErrorRate` e o smoke test do deploy.

---

## 12. Frontend

SPA puro em Angular 22, **zoneless**, standalone, todas as rotas lazy-loaded. Sem SSR, sem prerender,
sem hidratação.

| Tema                    | Decisão                                                                                                      |
| ----------------------- | ------------------------------------------------------------------------------------------------------------ |
| Estado                  | Todo estado ligado ao template é Signal. `computed()` para derivação; atualização de array sempre com spread |
| HTTP                    | Serviços devolvem `Promise<T>` via `lastValueFrom()`; `Observable` não vaza para o consumidor                |
| Comunicação entre telas | Event bus RxJS em `core/events` (`releaseChangedEvent`, `accountChangedEvent`, …)                            |
| Autenticação            | Cookie com `withCredentials: true`. 401 → logout; 403/500 → snackbar                                         |
| Tema                    | ~35 signals mapeados para CSS custom properties via `effect()`, claro e escuro. Nenhuma cor hardcoded        |
| i18n                    | `@ngx-translate`, 586 chaves × pt-BR, en-US, es-CO, de-DE. Nenhuma string literal em tela                    |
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

---

## 13. O que não existe

Registrado porque são suposições comuns que levariam a decisões erradas:

- **Nenhum runtime Node em produção para o frontend.** `isPlatformServer` nunca é verdadeiro.
- **Nenhum Lambda@Edge.** A única computação na borda é a CloudFront Function do `www`.
- **Nenhum acesso público ao bucket.** Os quatro flags de Block Public Access estão ligados; o único
  principal autorizado é o CloudFront, restrito ao ARN desta distribuição.
- **Nenhum HTML por rota.** SEO e preview de link saem todos do mesmo `index.html`.
- **Sem Swagger/OpenAPI.** Controllers e testes HTTP registram o contrato atual.
- **Sem refresh token, broker de mensagens ou cache distribuído.**
- **Perfis de acesso existem**, mas não formam uma política geral de autorização por papel no backend.
