<div align="center">

<img src="https://d3dpbaewouik5z.cloudfront.net/imgs/logo.png" alt="Finax" width="88"/>

# Finax

**Plataforma de finanças pessoais em construção — em produção, construída e operada por uma pessoa só.**

[![App online](https://img.shields.io/badge/app-appfinax.com.br-0a7?style=flat-square)](https://appfinax.com.br)
![Java 27](https://img.shields.io/badge/Java-27-f89820?style=flat-square)
![Spring Boot 4](https://img.shields.io/badge/Spring%20Boot-4.1-6db33f?style=flat-square)
![Angular 22](https://img.shields.io/badge/Angular-22-dd0031?style=flat-square)
![PostgreSQL 18](https://img.shields.io/badge/PostgreSQL-18-336791?style=flat-square)

</div>

---

Este repositório **não tem código**. Os repositórios do Finax (`finax-backend` e `finax-frontend`) são
privados; aqui fica a documentação pública de arquitetura, decisões técnicas, domínio de negócio e
resultados de teste de carga — o que normalmente só apareceria numa conversa técnica de 1 hora.

Se você é **tech recruiter**: as seções [O produto](#o-produto), [Números](#números-do-projeto) e
[Stack](#stack) respondem quase tudo.
Se você é **tech lead / engenheiro**: pule para [Isolamento multi-tenant no banco](#isolamento-multi-tenant-no-banco-rls),
[Modelagem de cartão e fatura](#o-problema-difícil-cartão-de-crédito-e-fatura),
[Teste de carga](#teste-de-carga-o-que-a-vm-aguenta) e [Observabilidade](#observabilidade).

---

## Índice

- [O produto](#o-produto)
- [Números do projeto](#números-do-projeto)
- [Stack](#stack)
- [Arquitetura em produção](#arquitetura-em-produção)
- [Backend: DDD + hexagonal, cinco contextos](#backend-ddd--hexagonal-cinco-contextos)
- [Isolamento multi-tenant no banco (RLS)](#isolamento-multi-tenant-no-banco-rls)
- [O problema difícil: cartão de crédito e fatura](#o-problema-difícil-cartão-de-crédito-e-fatura)
- [Frontend: Angular 22 zoneless](#frontend-angular-22-zoneless)
- [Segurança e rate limiting](#segurança-e-rate-limiting)
- [Testes](#testes)
- [Teste de carga: o que a VM aguenta](#teste-de-carga-o-que-a-vm-aguenta)
- [CI/CD e operação](#cicd-e-operação)
- [Observabilidade](#observabilidade)
- [Limitações conhecidas](#limitações-conhecidas)
- [Documentação aprofundada](#documentação-aprofundada)

---

## O produto

O Finax é um app web (PWA) de finanças pessoais. A ambição é ser uma **plataforma**: o lugar onde a
vida financeira inteira do usuário é centralizada — não mais um app de anotar gastos.

Isso é um caminho longo, e ele está sendo percorrido em etapas grandes, cada uma com peso de produto
próprio: motor de categorização inteligente, Open Finance, IA embarcada que ajuda de verdade em vez
de parecer um chatbot colado na lateral, previsão de futuro completa, gerenciamento de dívidas e
visão compartilhada de família.

O critério que organiza essas etapas é o mesmo em todas:

> **Cada entrega precisa resolver o problema de verdade.** É melhor demorar numa etapa e entregar algo
> que muda a vida de quem usa do que acumular features que funcionam e não resolvem nada.

A base já construída é o que torna isso possível — e ela começou pelo ponto onde o mercado brasileiro
mais erra: **o cartão de crédito**. Fatura com fechamento e vencimento de verdade, compra parcelada
comprometendo os próximos meses, pagamento parcial carregando saldo para a fatura seguinte. É o
alicerce das etapas seguintes: previsão de futuro e gestão de dívida só valem alguma coisa se a
fatura embaixo estiver certa — senão elas apenas propagam o erro com mais confiança.

### O que o app faz hoje

| Área | O que faz |
| --- | --- |
| **Fluxo de caixa** | Receitas, despesas e transferências; o lançamento é registrado antes de acontecer e marcado como pago quando acontece; visão mensal já com os pagamentos de fatura embutidos |
| **Contas** | Contas, subcontas e agrupadoras; escolha do que entra no saldo geral e do que aparece no fluxo; ajuste de saldo quando a realidade diverge |
| **Cartões e faturas** | Ciclos de fatura, limite disponível, pagamento total ou parcial, comprovante anexado, correção manual das datas de fechamento |
| **Recorrência e parcelamento** | Despesas fixas que se repetem — ao editar, o usuário escolhe entre só aquele mês, dali em diante, ou todos — e compras parceladas, onde a unidade é a compra inteira |
| **Categorias** | Categorias e subcategorias próprias, marcação de gasto essencial, reorganização em lote |
| **Relatórios** | Dashboard, gastos por categoria, subcategoria e conta, evolução de saldo, com recortes de 30 dias, 12 meses, mês, ano ou período livre |
| **Conta de usuário** | Cadastro com verificação de e-mail, login por senha ou Google, recuperação de senha, cancelamento com expurgo dos dados, 4 idiomas, tema claro e escuro |

<div align="center">
<img src="https://d3dpbaewouik5z.cloudfront.net/imgs/demonstracao/tela-inicial.png" alt="Dashboard" width="49%"/>
<img src="https://d3dpbaewouik5z.cloudfront.net/imgs/demonstracao/fluxo-caixa.png" alt="Fluxo de caixa" width="49%"/>
</div>

> A visão de plataforma, as etapas do caminho, o contexto de mercado e a concorrência (Mobills,
> Organizze, Monarch, YNAB, Copilot) estão em **[docs/produto.md](docs/produto.md)**.

---

## Números do projeto

| | Backend | Frontend |
| --- | --- | --- |
| Início | setembro/2023 | setembro/2023 |
| Commits | 674 | 1.018 |
| Linhas de produção | ~21.300 (Java) | ~23.800 (TS) + 8.800 (HTML) + 11.900 (SCSS) |
| Linhas de teste | ~29.400 | — |
| Testes automatizados | **1.286** (642 HTTP · 182 persistência · 408 unitários · 24 arquitetura) | — |
| Migrações Flyway | 51 | — |
| Endpoints REST | 80 em 14 controllers | — |
| Chaves de i18n | — | 586 × 4 idiomas |

Mais linhas de teste do que de produção não é meta nem métrica de qualidade — é consequência de o
domínio ser financeiro e de a suíte completa ser o gate de deploy.

---

## Stack

<table>
<tr><th align="left">Backend</th><th align="left">Frontend</th><th align="left">Infra</th></tr>
<tr valign="top"><td>

Java 27<br/>
Spring Boot 4.1 (Jetty + virtual threads)<br/>
Spring Security + JWT em cookie<br/>
Spring Data JPA / Hibernate<br/>
PostgreSQL 18 + Row Level Security<br/>
Flyway<br/>
Bucket4j + Caffeine (rate limit)<br/>
Micrometer / Prometheus / Actuator<br/>
AWS SDK (S3, SES)

</td><td>

Angular 22 (**zoneless**, standalone, Signals)<br/>
TypeScript 6<br/>
Angular Material + PrimeNG<br/>
SCSS + design system próprio<br/>
Service Worker / PWA<br/>
ngx-translate (pt-BR, en-US, es-CO, de-DE)<br/>
Chart.js<br/>
Sentry (session replay · 10%)

</td><td>

Oracle Cloud VM ARM (2 OCPU · 12 GB)<br/>
nginx + Let's Encrypt<br/>
pm2<br/>
AWS S3 + CloudFront + Route 53 + ACM<br/>
AWS SES (transacional) · Hunter.io<br/>
Grafana Cloud + Alloy (JVM, PG, VM)<br/>
Sentry (erros do cliente)<br/>
GitHub Actions (OIDC, sem access key)<br/>
release-please · SonarCloud<br/>
k6 + Docker (teste de carga)

</td></tr>
</table>

---

## Arquitetura em produção

```mermaid
flowchart TB
    C["Navegador / PWA instalado<br/>Angular 22 · zoneless · service worker"]

    subgraph borda["AWS — borda e hospedagem estática"]
        R53["Route 53<br/>zona appfinax.com.br"]
        FN["CloudFront Function<br/>www → apex, no viewer request"]
        CF["CloudFront<br/>ACM · TLS 1.2+ · HTTP/2 e HTTP/3"]
        S3["S3 privado · sa-east-1<br/>bucket versionado, OAC"]
        IMG["CloudFront de imagens<br/>só o prefixo imgs/"]
    end

    subgraph vm["Oracle Cloud VM · 2 OCPU · 12 GB"]
        NGINX["nginx<br/>TLS + rate limit por IP"]
        API["API Finax<br/>Spring Boot sob pm2"]
        PG[("PostgreSQL 18<br/>RLS por usuário")]
    end

    C -. resolve .-> R53
    C -- "documento e bundles" --> FN --> CF -- "cache miss · sigv4" --> S3
    C -- "XHR · withCredentials" --> NGINX --> API --> PG
    C -- "imagens do app" --> IMG
```

Três decisões que quase sempre surpreendem na primeira leitura:

- **A API não passa pelo CloudFront.** `api.appfinax.com.br` é um registro `A` direto para o IP da
  VM. O frontend está atrás da CDN; a API está exposta. A consequência boa é que o nginx recebe a
  conexão do cliente real, então o IP de origem é confiável sem depender de header. A consequência
  ruim está escrita em [Limitações conhecidas](#limitações-conhecidas).
- **Não há runtime Node em produção para o frontend.** O SSR foi removido: o build emite um único
  `index.html` e todo o roteamento acontece no navegador. Rota inexistente no bucket devolve 403,
  e o CloudFront converte esse 403 em 200 servindo o shell — o 403 é parte do mecanismo, não um erro.
- **Autenticação é por cookie, não por header `Authorization`.** Frontend e API são subdomínios do
  mesmo domínio, então o cookie `token` (HttpOnly, `SameSite=Strict`, `Secure`) vale para os dois.

→ Detalhes completos de DNS, cache policies, compressão, headers e deploy em
**[docs/arquitetura.md](docs/arquitetura.md)**.

---

## Backend: DDD + hexagonal, cinco contextos

O backend nasceu como camadas clássicas (`controller → service → repository`) e foi migrado para
arquitetura hexagonal organizada por contexto delimitado. A migração terminou; a estrutura de hoje:

```mermaid
flowchart LR
    subgraph ctx["Contextos delimitados"]
        CF["cashflow<br/>lançamentos, séries,<br/>categorias, transferências"]
        AC["account<br/>contas, hierarquia,<br/>ajuste de saldo"]
        CC["credit_card<br/>cartões, ciclos de fatura,<br/>pagamentos, limite"]
        ID["identity<br/>cadastro, autenticação,<br/>perfil, cancelamento"]
        RP["reports<br/>agregações de leitura"]
    end
    SH["shared/ — kernel folha, sem dependência de contexto"]
    APP["config/ · security/ · Schedule — o shell da aplicação"]
    ctx --> SH
    APP --> ctx
```

Dentro de cada contexto:

```
<contexto>/
  domain/model/                regras e valores de negócio — sem Spring, sem JPA, sem SDK
  domain/port/                 contratos de acesso a dados e integrações
  domain/view/                 resultados de leitura
  application/                 casos de uso e fronteira transacional
  infrastructure/web/          controllers, DTOs, conversão HTTP
  infrastructure/persistence/  adapters, entidades JPA, repositories, projections
  infrastructure/adapters/     integração com outros contextos
```

O que sustenta isso na prática:

- **24 testes de ArchUnit** verificam as dependências entre pacotes a cada build. A regra "domínio
  não importa Spring/JPA" não é convenção de code review, é teste vermelho.
- **Comunicação entre contextos é por porta**, nunca por repositório alheio. `identity` publica um
  evento para `cashflow` provisionar categorias padrão; `account` pede ajuste de saldo a `cashflow`
  por uma porta de saída; o cancelamento de conta chama portas de *purge* síncronas por contexto,
  dentro da transação, antes de excluir o usuário.
- **`reports` não tem tabela nem agregado próprio** — só leituras e cálculos. Documentar isso evitou
  a tentação de criar um "motor genérico de relatórios" que ninguém precisava.
- Existe um documento inteiro (**[simplicidade](docs/decisoes-tecnicas.md#6-critérios-de-simplicidade)**)
  cujo único propósito é impedir que o desenho hexagonal vire cerimônia: não criar interface para
  cada classe concreta, não criar objeto de domínio só para embrulhar uma lista.

→ **19 ADRs** registram as decisões e suas substituições (incluindo uma ADR que revogou outra).
Resumo em **[docs/decisoes-tecnicas.md](docs/decisoes-tecnicas.md)**.

---

## Isolamento multi-tenant no banco (RLS)

Este é o ponto de que mais me orgulho tecnicamente, e o mais fácil de errar em um app financeiro.

A checagem de propriedade na aplicação (`this.release.userId == authUser.id`) é necessária, mas é
uma linha de código que alguém esquece um dia. Então o isolamento também existe **uma camada abaixo**,
no PostgreSQL:

- **12 tabelas de dados de usuário** têm `user_id NOT NULL` e policies de Row Level Security de
  leitura e escrita baseadas na variável de sessão `finax.user_id`.
- Sem usuário definido na conexão, a role de aplicação (`finax_app`) **não enxerga uma linha e não
  consegue inserir** nessas tabelas. O modo de falha é "não vê nada", não "vê tudo".
- **16 chaves estrangeiras compostas `(id, user_id)`** tornam fisicamente impossível vincular o
  lançamento de um usuário à conta de outro — mesmo que a aplicação tente.

```mermaid
sequenceDiagram
    participant R as Requisição
    participant SF as SecurityFilter
    participant DS as TenantRoutingDataSource
    participant PG as PostgreSQL

    R->>SF: cookie token
    SF->>SF: resolve usuário (cache local)
    SF->>DS: TenantContext = userId
    DS->>PG: SET finax.user_id em cada conexão entregue pelo pool
    Note over PG: policies filtram todas as 12 tabelas
    PG-->>R: só as linhas do dono
```

Os detalhes que custaram caro para acertar:

- **O pool devolve conexões sujas.** `TenantRoutingDataSource` define o usuário em *toda* conexão
  entregue, inclusive limpando o valor quando não há tenant. Confiar na limpeza no momento da
  devolução é uma proteção que falha em silêncio.
- **Quando o usuário só é conhecido depois de abrir a transação**, `TenantSessionBinder` atualiza a
  conexão já em uso.
- **Tarefas assíncronas não herdam o tenant.** Trabalho em nome de um usuário precisa abrir o próprio
  escopo (`runAsTenant`) antes de tocar em dados.
- **As policies não usam `FORCE ROW LEVEL SECURITY`**, porque o owner precisa acessar todos os
  usuários (Flyway, backup, manutenção). A consequência: usar a credencial de owner numa requisição
  anula o isolamento. Por isso existem dois pools, `finax_app` (8 conexões) e o de sistema (2), e
  `TenantContext.runAsSystem` é o único caminho para o segundo.
- **RLS muda o contrato da API.** Buscar por id de outro usuário retorna *ausência*, não *proibido* —
  então `NotFoundException` responde **404** inclusive para recurso que existe mas é de outra pessoa.
  Isso é intencional (não vaza existência), e os clientes precisam tratar.

**RLS não substitui autorização.** Ela é a segunda linha. A verificação de propriedade na borda
continua obrigatória para toda referência vinda do cliente.

---

## O problema difícil: cartão de crédito e fatura

Se há um lugar onde o domínio é genuinamente não-trivial, é aqui — e é exatamente onde a maioria dos
apps brasileiros erra. É também o alicerce do resto: previsão de futuro, gestão de dívida e qualquer
IA que opine sobre o dinheiro do usuário só valem alguma coisa se a fatura estiver certa embaixo.

**Fatura é entidade persistida** (`invoice`), identificada por cartão + data de fechamento. O período
e o vencimento são gravados; **valores e status são calculados**. A modelagem chegou nisso depois de
uma reversão registrada: a [ADR 0006](docs/decisoes-tecnicas.md#3-a-adr-que-foi-revogada) decidiu que fatura seria valor
calculado sem linha no banco; a [ADR 0016](docs/decisoes-tecnicas.md#3-a-adr-que-foi-revogada) a substituiu quando ficou claro
que anexos de comprovante e correções manuais de data precisavam de identidade estável.

O cálculo, para uma fatura N ordenada por fechamento:

```
amount(N)         = lançamentos efetivados até N − pagamentos das faturas anteriores
carriedForward(N) = amount(N) − pagamentos de N
outstanding(N)    = max(0, carriedForward(N) − pagamentos de faturas posteriores)
```

O que essas três linhas resolvem, e que raramente é resolvido:

- **"Quanto essa fatura foi" e "quanto ainda falta pagar" são perguntas diferentes.** Um pagamento
  feito hoje muda a dívida pendente, não o valor histórico da fatura de março.
- **Saldo levado para a próxima fatura pode ser negativo** — é crédito, e o modelo aceita isso.
- **`reference_month` é rótulo, não identidade.** Duas faturas podem ter o mesmo mês de referência
  (acontece quando o dia de fechamento muda); quem ordena os ciclos é a data de fechamento.
- **Mudar o dia de fechamento replaneja os ciclos futuros**, mas faturas fechadas ou já pagas não são
  tratadas como futuro livre. Datas corrigidas à mão viram *pinos*, respeitados enquanto forem
  compatíveis com a continuidade dos períodos.
- **Compra parcelada tem a série como unidade de edição.** Descrição, categoria e data da compra
  pertencem à série inteira; valor e efetivação são da parcela. Remover uma parcela **deixa buraco**:
  não renumera as sobreviventes nem reduz o total original — porque "3/12" é um fato do mundo real,
  não um índice de array.
- **Alterar um lançamento efetivado que afeta fatura já quitada** passa por um guard e pode exigir
  confirmação explícita (`422 PAID_INVOICE`). O servidor decide o que a fatura permite; a leitura
  informa `canPay` e `canEditDates`, e a escrita valida de novo.

---

## Frontend: Angular 22 zoneless

Um SPA puro, sem SSR e sem hidratação, com **mudança de detecção zoneless** — sem `zone.js`, apoiado
em `OnPush` (padrão no Angular 22) + Signals.

Convenções que valem como decisão de arquitetura, não como estilo:

- **Todo estado ligado ao template é Signal.** Campo de classe comum no template é violação, não
  descuido. A única exceção hoje são os `FormGroup` do Reactive Forms — e é justamente por isso que a
  migração para Signal Forms está mapeada.
- **Serviços HTTP devolvem `Promise<T>`** via `lastValueFrom()`. `Observable` nunca vaza para o
  consumidor.
- **Design system canônico, não componentes ad hoc.** Botão, dialog, estado vazio/carregando/erro,
  linha de lista, hero de detalhes e chip de status têm artefato único em `shared/`. Reconstruir
  qualquer um deles do zero é proibido por convenção documentada — inclusive com a lista de armadilhas
  já pagas (ciclo de import NG0919, tokens do Material 21, projeção de conteúdo com `@if`).
- **Skeleton só no primeiro carregamento**, com `@defer` + gatilho real; refetch sobre conteúdo já na
  tela mantém o dado anterior sob overlay. O anti-flash é um fade de 150 ms embutido no skeleton, e
  não `@placeholder (minimum ...)` — que traria o flash cinza de volta em toda requisição rápida.
- **Cor nunca é hardcoded.** ~35 signals de tema viram CSS custom properties via `effect()`, para
  claro e escuro.
- **Tudo traduzido** — 586 chaves em 4 idiomas, sem string literal em tela.
- O frontend **não protege nada** em termos de segurança (quem ataca usa `curl`), mas cumpre a parte
  que só ele pode: `429` fora do retry automático, botão desabilitado em voo, timer de reenvio de
  e-mail, `429` marcado como não-erro no Sentry.

Migrações já mapeadas (com custo e trade-off escritos antes de começar): DI por construtor →
`inject()` (48 arquivos), Reactive Forms → Signal Forms (28 arquivos), Promises → Resource API
(99 chamadas). Nenhuma delas exige upgrade de versão.

---

## Segurança e rate limiting

Autenticação e sessão:

- JWT de sessão em cookie `HttpOnly` / `SameSite=Strict` / `Secure`, com **claim de propósito** e TTL
  por propósito: sessão de 24 h, ativação e cancelamento de 1 h. Um token de ativação não serve como
  sessão.
- **Recuperação de senha não usa JWT**: token opaco de 32 bytes de `SecureRandom`, guardado como hash
  no banco, TTL de 20 min e **consumo único** garantido por `UPDATE` condicional — é a condição no
  `WHERE` que fecha a corrida entre dois cliques, não uma checagem em memória.
- O produto se esforça para **não virar oráculo de contas**: `202` para e-mail desconhecido na
  recuperação, `410` idêntico para os três motivos de token inválido, e a quota de e-mail é consumida
  *antes* do lookup por e-mail — senão "bateu o limite" viraria um detector de conta existente.

O rate limiting tem **quatro camadas, cada uma resolvendo o que a de cima não consegue**:

| Camada | Chave | Sobrevive a restart | O que só ela resolve |
| --- | --- | --- | --- |
| nginx (`limit_req`, `limit_conn`) | IP | sim | Rejeitar **antes** da JVM: não gasta thread nem conexão do pool |
| Filtro por IP (`/auth/**`, `/login/**`) | IP | não | Distinguir endpoint e custo; devolver `429` no contrato de erro da API |
| Filtro por usuário | `userId` | não | A chave certa para tráfego autenticado — IP em endpoint logado é chave errada (CGNAT) |
| Quota de e-mail no Postgres | hash SHA-256 do destinatário | **sim** | O único limite que um deploy no meio do abuso não reabre |

E o desenho é **explícito sobre o que não protege**. O tier de custo externo existe porque quatro
endpoints públicos disparam Hunter.io ou AWS SES — e o dano real não é o custo do e-mail (US$ 0,10/mil),
é a taxa de *bounce/complaint* da conta SES, que quando estoura derruba **todo** e-mail transacional
do produto, inclusive a ativação de conta. Por isso a chave é dupla (IP **e** destinatário) e existe um
disjuntor global, ajustável por variável de ambiente para não depender de ciclo de release num dia de
pico.

Um trecho da honestidade que está escrita na documentação interna e é reproduzida aqui:

> Limite por IP derrota **um** atacante, não um distribuído. Ferramenta real de credential stuffing
> roda sobre pool de proxy residencial: cada IP faz duas ou três tentativas e sai. Contra isso o
> limite por IP não faz nada — e não é falha de calibração, é a chave errada para a ameaça.

O que sobra nesse cenário é o contador de falhas **por conta**, que enxerga o ataque inteiro porque a
chave é a vítima. Ele **não bloqueia** de propósito — bloquear por conta seria um DoS acionável contra
qualquer usuário por qualquer pessoa de fora. A consequência é degradação: 2 s de atraso fixo. O
degrau que faria o ataque parar de escalar é CAPTCHA condicional, **decidido, desenhado e não
implementado** — e está registrado como buraco conhecido, não como pendência esquecida.

→ Mecanismo completo, calibração, armadilhas e procedimento de emergência em
**[docs/seguranca.md](docs/seguranca.md)**.

---

## Testes

**1.286 testes**, executados por inteiro no CI e no deploy. Não há atalho de `-DskipTests`.

| O que precisa ser comprovado | Camada |
| --- | --- |
| Arredondamento, datas, parcelas, saldos, combinação de views | JUnit puro, sem Spring — **408 testes** |
| Coordenação entre portas, sem comportamento de framework | Caso de uso com mocks/fakes |
| JPQL, joins, constraints, deltas, persistência | PostgreSQL real via Testcontainers — **182 testes** |
| Autenticação, propriedade na borda, validação, formato JSON | MockMvc, base de caracterização — **642 testes** |
| Commit, rollback real, concorrência, `REQUIRES_NEW` | Integração com transação controlada |
| Dependências entre pacotes | ArchUnit — **24 testes** |

O que torna isso sustentável é um trabalho deliberado de **custo de suíte**, com números medidos:

- Compartilhando a infraestrutura de teste, a suíte caiu de **14 contextos Spring para 5**, de
  **7 containers PostgreSQL para 1** e de **642 inicializações de MockMvc para 3**.
- Tempo local: `./mvnw test` passou de **92 s para 73 s**; a seleção rápida (sem Spring e sem
  PostgreSQL, 432 testes) roda em **22 s**.
- **Nenhum cenário de negócio foi removido** para obter essa redução.

A documentação de testes é prescritiva sobre a armadilha mais comum: testes HTTP transacionais
**não reproduzem o commit real**. Falha de commit, concorrência e `REQUIRES_NEW` exigem transação
controlada explicitamente — `flush()` ajuda com FK e constraint, mas não substitui um commit quando
o commit é o comportamento sob teste.

→ **[docs/testes-e-qualidade.md](docs/testes-e-qualidade.md)**

---

## Teste de carga: o que a VM aguenta

Existe um repositório separado (`load-tests`) que sobe API + PostgreSQL 18 + nginx em containers
**configurados para se comportarem como a VM de produção** e joga k6 em cima. O ponto não é gerar um
número bonito — é reproduzir a restrição real.

Como a VM é reproduzida:

- Os três containers dividem **o mesmo par de cores** (`cpuset: 0,1`), não uma cota por container.
  Cota daria a cada processo uma fatia garantida — o oposto do que a VM é. Eles precisam **disputar**
  CPU como disputam lá.
- As mesmas flags de JVM de produção (`-Xms2g -Xmx2g`, G1, `AlwaysPreTouch`, `UseCompactObjectHeaders`),
  mais `-XX:ActiveProcessorCount=2` — senão a JVM contaria os 16 cores do host e dimensionaria GC e
  ForkJoin errado.
- Mesmo pool Hikari de 8 conexões, mesmas virtual threads, mesmo `open-in-view=false`.
- **Nenhuma chamada sai da máquina**: S3, SES, Hunter.io e Google apontam para `127.0.0.1` dentro do
  container, então a conexão é recusada na hora em vez de pendurar uma thread até o timeout.
- A ativação de conta por e-mail é resolvida com o k6 **assinando o próprio token** (HS256, mesmo
  segredo, claim `purpose=ACTIVATE_ACCOUNT`) — para o fluxo de ativação rodar inteiro, do jeito real,
  em vez de marcar `active = true` no banco e pular a provisão assíncrona de categorias padrão.

A carga é uma jornada de usuário de verdade: cadastro → ativação → login → 2 contas, 1 cartão,
categorias e 150 lançamentos em 3 meses (~155 requisições por usuário novo) → uso do app com 85%
leitura / 15% escrita.

### Resultados

| Perfil | Carga | Requisições | Throughput | p95 geral | Erros | Pico CPU (de 200%) |
| --- | --- | --- | --- | --- | --- | --- |
| **baseline** | 40 VUs + 10 cadastros/min, 8 min | 52.788 | 87 req/s | **8,2 ms** | 0% | API 57% · PG 10% |
| **stress** | 25 → 200 VUs, todos se cadastrando | 242.800 | 258 req/s | **13,7 ms** | 0% | API 134% · PG 60% |
| **capacity** | 100 → 200 → 400 → **800 VUs** logando, 13 min | 605.224 | **775 req/s** | **270 ms** | **0%** | API 133% · PG 66% |

No `capacity`, 800 usuários simultâneos: p50 **8,4 ms**, p95 **270 ms**, p99 **987 ms**, dashboard
(6 chamadas em lote) p95 **856 ms**, **zero requisições falhas** em 605 mil. 2,5 GB trafegados.

### O achado que justificou o esforço

O teste de carga foi rodado três vezes na mesma noite, com correções entre elas. A tabela abaixo é a
mesma carga (800 VUs), e a diferença é só código:

| Execução | Chamadas ao `release_attachment` | p95 geral | p95 dashboard |
| --- | --- | --- | --- |
| 1ª | **4.565.151** | 1.832 ms | 4.181 ms |
| 2ª (após 1º fix de N+1) | 3.357.773 | 971 ms | 2.311 ms |
| 3ª (após remover a associação da entidade) | **69.392** | **270 ms** | **856 ms** |

Um N+1 ao carregar anexos das *releases* do fluxo de caixa: 4,5 milhões de queries de 0,01 ms cada,
individualmente invisíveis em qualquer log, somando 55 s de banco e **6,8× de latência p95**. Com um
único usuário em produção, isso jamais apareceria.

→ Metodologia, thresholds, perfis e como ler os artefatos (JFR, `pg_stat_statements`, CSV de
CPU/memória) em **[docs/performance.md](docs/performance.md)**.

---

## CI/CD e operação

```mermaid
flowchart LR
    PR["PR com título<br/>Conventional Commit"] --> T["tests.yml<br/>suíte completa + JaCoCo"]
    T --> M["squash merge em main"]
    M --> RP["release-please<br/>versão + CHANGELOG"]
    RP --> R["Release PR mergeado"]
    R --> D["deploy-prod.yml<br/>mvn clean package (sem skipTests)"]
    D --> SSH["scp + restart pm2 na VM"]
    SSH --> S["smoke test"]
```

- **Trunk-based em `main`**, sem `develop`. Squash merge; o título do PR é validado por workflow e
  vira o commit — é a única entrada do changelog.
- **O deploy roda a suíte de novo**, de propósito. É redundante com o workflow de testes que dispara
  no mesmo push, mas é a rede de segurança *deste* workflow: se um teste falhar, o `scp` nunca roda.
- **Deploy do frontend sem access key**: GitHub Actions assume uma role via OIDC
  (`AssumeRoleWithWebIdentity`), e a trust policy só aceita token vindo daquele repositório, naquele
  environment.
- **A ordem das três passadas de upload para o S3 é obrigatória** e nenhuma usa `--delete`. Arquivos
  com hash sobem antes do `index.html`/`ngsw.json` que os referenciam; apagar um bundle antigo ainda
  referenciado devolveria 403, o fallback o converteria em HTML, e o service worker receberia HTML
  onde esperava JavaScript. A poda vive numa lifecycle rule do bucket.
- **Versionamento**: release-please + Conventional Commits, backend e frontend versionados
  independentemente. SonarCloud em Automatic Analysis.
- **Tarefas de manutenção** (limpeza de cache, backup, expurgo de quota, inspeção de objetos S3
  órfãos) rodam agendadas no próprio processo. A inspeção de órfãos **registra candidatos e não
  remove nada automaticamente**.

---

## Observabilidade

Com um processo único numa VM, a pergunta que a observabilidade precisa responder não é "qual serviço
está lento" — é **"o que está consumindo os 2 cores agora: a JVM, o Postgres ou o sistema?"**. Por isso
são três dashboards separados, e não um painel único.

```mermaid
flowchart LR
    subgraph vm["VM de produção"]
        ACT["API · Actuator + Micrometer<br/>127.0.0.1:8081 · /prometheus e /health"]
        PGE["postgres_exporter"]
        NDE["node_exporter"]
        JFR["JDK Flight Recorder<br/>gravando continuamente"]
        LOG["RequestLoggingFilter<br/>log estruturado via pm2"]
        AG["Grafana Alloy"]
    end
    ACT --> AG
    PGE --> AG
    NDE --> AG
    AG -- "remote write" --> GC["Grafana Cloud<br/>3 dashboards"]
    B["Navegador"] --> SEN["Sentry<br/>erros + session replay"]
```

### Os três dashboards

| Dashboard | Fonte | O que ele responde |
| --- | --- | --- |
| **JVM** | Actuator + Micrometer | Heap e uso por geração, pausas e frequência de GC, threads, **conexões ocupadas do pool Hikari** — o teto real de concorrência do sistema é 8, então esse é o gráfico mais importante da casa |
| **PostgreSQL** | `postgres_exporter` | Conexões ativas, transações por segundo, cache hit ratio, locks e espera, crescimento de tabela |
| **VM** | `node_exporter` | CPU (os 2 cores compartilhados por nginx + JVM + Postgres), memória e swap, disco e rede |

O Grafana é **Grafana Cloud**, com um agente **Grafana Alloy** na VM fazendo o scrape local dos três
alvos e um *remote write* para fora. A escolha resolve o problema óbvio de um dashboard hospedado no
mesmo host que ele monitora: **quando a VM cai, o painel também cairia** — e é exatamente aí que você
precisa dele. Também mantém o Prometheus fora dos 2 cores que o produto disputa.

O endpoint do Actuator fica ligado a **`127.0.0.1:8081`**, não a `0.0.0.0`: métrica de JVM não é dado
público, e `/prometheus` exposto na internet entrega heap, pool, rotas e versão para quem perguntar.

### JFR e log

- **JDK Flight Recorder grava continuamente** na VM, com as mesmas flags que o harness de carga usa.
  É o nível de detalhe que dashboard nenhum alcança — alocação por classe, contenção de lock, hot
  methods — e existe justamente para o caso em que o painel mostra **CPU alta sem throughput**.
- O **`RequestLoggingFilter`** emite uma linha estruturada por requisição (`método path — user —
  status — ms`), lida por `pm2 logs`. As decisões do rate limiter entram com campos fixos
  (`rule`, `key`, `path`, `outcome`) de propósito: **viram métrica sem reescrita** quando forem
  promovidas a contador no Micrometer.

### Sentry, no frontend

Erros de cliente e *session replay* com amostragem de 10% (100% nas sessões que tiveram erro). A parte
que vale contar não é a instalação — é o que foi preciso fazer para ela ser segura:

- **Os tokens de link viajam na query string** (`?rt=` na recuperação de senha, `?t=` no cancelamento
  de conta). O replay mascara inputs, mas **não mascara URLs** — sem tratamento, um erro nessas
  páginas exportaria um token vivo para o Sentry dentro de `request.url`, dos breadcrumbs de navegação
  e dos spans do replay. Há um módulo dedicado que redige esses valores em cada um desses pontos.
- **`networkDetailAllowUrls` é uma lista vazia**, e continua vazia: os corpos dos endpoints de
  recuperação e cancelamento carregam o token.
- O caso mais sutil: o snapshot `Meta` do rrweb grava a URL do *page load* — a única cópia do token
  que sobrevive a um `replaceState`. Nas rotas que recebem token, a gravação é **parada com
  `flush: false`**, porque um `stop()` normal enviaria justamente o segmento pendente que contém o
  `Meta`.
- **Falhas esperadas não viram ruído.** `401`, `429` e afins são marcados para não subir ao Sentry —
  uma onda de `429` durante um ataque viraria tempestade de alerta na pior hora possível.

### O que ainda não existe

**Não há alerta.** Os três dashboards são investigação, não notificação: eles respondem bem quando
alguém já está olhando. Os dois primeiros alertas que valem a pena já estão identificados, e nenhum
deles é métrica de infraestrutura — **disjuntor global de cadastro disparado** e **taxa global de
falhas de login acima do normal**. Os dois significam a mesma coisa: alguém está atacando agora.

---

## Limitações conhecidas

Esta seção existe porque um sistema documentado só pelas partes boas não é documentação — é folheto.
Tudo abaixo está registrado nos repositórios privados como decisão consciente, com critério de
reabertura escrito.

| Limitação | Situação |
| --- | --- |
| **Ataque volumétrico distribuído derruba a API** | Nada está na frente da VM. O rate limiting protege custo externo, reputação de e-mail, brute force e o pool de 8 conexões — **não** disponibilidade sob flood. Critério para reabrir: mais de uma instância, ou um ataque real que o mecanismo não contenha. Caminho barato já escolhido (proxy da Cloudflare, não CloudFront + WAF). |
| **CAPTCHA não existe** | Decidido, desenhado, adiado. É o degrau que falta contra credential stuffing distribuído. |
| **Processo único, sem cluster nem réplica** | O teto de concorrência real é o pool de 8 conexões. Tarefas agendadas em memória não sobrevivem a restart. |
| **Sem Swagger/OpenAPI** | Controllers e testes HTTP registram o contrato. É dívida assumida. |
| **Sem refresh token, broker ou cache distribuído** | Não há necessidade no desenho atual, e cada um traria complexidade real. |
| **`InvoiceLedgerReader` lê o histórico inteiro do cartão** | Evita consulta por fatura (3 queries agrupadas), mas o custo cresce com histórico longo. **Medir antes de introduzir cache** é a decisão registrada. |
| **Perfis de acesso (`FREE`/`BASIC`/`PREMIUM`) existem, mas não formam política de autorização por papel** | Hoje o tier é produto, não segurança. |
| **Sem notificação de bounce/complaint do SES via SNS** | O disjuntor de volume é aproximação grosseira disso, e está assumido como tal. |
| **A conversão de 403 → 200 no CloudFront cega o `4xxErrorRate`** | Um origin quebrado serviria o shell para tudo com o painel verde. Sobram o `5xxErrorRate` e o smoke test do deploy. |

---

## Documentação aprofundada

| Documento | Para quem |
| --- | --- |
| **[Arquitetura](docs/arquitetura.md)** | Como uma requisição atravessa o sistema, do DNS ao byte servido; contextos, portas, persistência, transações, integrações |
| **[Segurança](docs/seguranca.md)** | Autenticação, RLS, as quatro camadas de rate limit, armadilhas e o que explicitamente não está coberto |
| **[Testes e qualidade](docs/testes-e-qualidade.md)** | Estratégia por camada, infraestrutura compartilhada, custo de suíte medido, ArchUnit, CI |
| **[Performance](docs/performance.md)** | Harness de carga, metodologia, resultados completos e a caça ao N+1 |
| **[Decisões técnicas](docs/decisoes-tecnicas.md)** | As 19 ADRs resumidas, incluindo as revogadas, e os critérios de simplicidade |
| **[Produto](docs/produto.md)** | O domínio, o mercado brasileiro de PFM e por que o escopo é esse |

---

## Autor

**Gabriel Hawerroth** — [GitHub](https://github.com/gabriel-hawerroth) ·
[LinkedIn](https://www.linkedin.com/in/gabriel-hawerroth/) · [appfinax.com.br](https://appfinax.com.br)

Produto, arquitetura, backend, frontend, infraestrutura e operação. Desde setembro de 2023.

O código do Finax é privado e de propriedade exclusiva do autor. Esta documentação é pública.
