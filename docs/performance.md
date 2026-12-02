# Performance e teste de carga

Um repositório separado (`load-tests`) sobe **API + PostgreSQL 18 + nginx** em containers configurados
para se comportarem como a VM de produção, e joga k6 em cima com uma jornada de usuário real.

O objetivo nunca foi produzir um número grande. Foi responder três perguntas que, com um punhado de
usuários, ninguém consegue responder olhando log:

1. Quantos cadastros simultâneos a VM aguenta?
2. Quantos usuários simultâneos a VM aguenta?
3. Onde está o gargalo quando o p95 sobe — a JVM ou o Postgres?

E ele respondeu uma quarta que não estava na lista: **existe um N+1 no caminho mais quente do app.**

- [1. Como a VM é reproduzida](#1-como-a-vm-é-reproduzida)
- [2. Nenhuma chamada sai da máquina](#2-nenhuma-chamada-sai-da-máquina)
- [3. A carga](#3-a-carga)
- [4. Perfis](#4-perfis)
- [5. Resultados](#5-resultados)
- [6. A caça ao N+1](#6-a-caça-ao-n1)
- [7. Onde está o gargalo](#7-onde-está-o-gargalo)
- [8. O que os números não dizem](#8-o-que-os-números-não-dizem)

---

## 1. Como a VM é reproduzida

```
k6  ──HTTPS──▶  nginx  ──HTTP──▶  JVM (Spring Boot 4 · Jetty)  ──▶  PostgreSQL 18
(cores 2-15)    └───────── cores 0-1 compartilhados ──────────────────────┘
```

| Produção | No harness | Por quê |
| --- | --- | --- |
| 2 OCPU para nginx + JVM + Postgres, sem cgroup separando | `cpuset: 0,1` — **o mesmo par de cores para os três** | Cota por container (`cpus:`) daria a cada processo uma fatia garantida — o oposto do que a VM é. Eles precisam **disputar** CPU como disputam lá |
| 12 GB compartilhados | tetos de 4 g (API) + 5 g (PG) + 256 m (nginx) | Memória não se compartilha dinamicamente entre containers. A soma fica **abaixo** de 12 GB de propósito: o resto é a folga que a VM também precisa para SO e page cache |
| JVM: `-XX:+UseG1GC -XX:+UseCompactObjectHeaders -Xms2g -Xmx2g -XX:+AlwaysPreTouch`, JFR ligado, Java 27 (Liberica) | a mesma JVM e as mesmas flags, mais `-XX:ActiveProcessorCount=2` | Heap fixo com `AlwaysPreTouch` faz a JVM subir já com ~2,3 GB de RSS e nunca redimensionar o heap no meio da medição. `ActiveProcessorCount` é a única adição: sem ele, a JVM contaria os 16 cores do host e dimensionaria GC e ForkJoin errado |
| nginx com TLS Let's Encrypt | nginx com certificado auto-assinado | O custo de handshake TLS é real num box de 2 cores e some se o teste rodar em HTTP |
| nginx `worker_processes auto` (2 cores → 2 workers) | `worker_processes 2` fixo | nginx conta os cores do **host** (16), não os do cpuset |
| A API conecta como a role restrita `finax_app`, sob RLS; Flyway e o pool de sistema usam o owner | idem: o harness cria a role e passa as duas credenciais | O custo do RLS em cada query faz parte do que se mede |
| Hikari com 8 conexões, virtual threads, `open-in-view=false` | idem, vindo do `application.properties` de produção | O perfil de carga só sobrepõe o que seria **errado** manter igual |
| Tracing OpenTelemetry ligado, exportando para o Alloy local | tracing ligado, **exporter desligado** | Instrumentação e amostragem custam CPU lá também; só o envio sai, porque o Alloy não existe no harness |

**O que não é reproduzível:** produção roda ARM (Ampere) e o harness roda x86. Latência absoluta não é
comparável 1:1 — o que vale é a **tendência, o formato da curva e onde está o joelho**.

---

## 2. Nenhuma chamada sai da máquina

A API de produção fala com S3, SES, Hunter.io e Google. No harness, S3, Hunter.io e Google apontam para
`127.0.0.1` dentro do container da API, então a conexão é **recusada na hora** em vez de pendurar uma
thread até o timeout. O SES é a exceção: aponta para um **SES falso** (`mailsink`, um container local
fora dos cores do sistema sob teste), de onde o k6 tira o link de ativação.

É seguro porque o código já trata esse caminho: o verificador de e-mail captura a exceção e trata o
endereço como entregável, e o retry do Spring e o retry interno do SDK da AWS ficam reduzidos a uma
tentativa (senão seriam threads em backoff exponencial durante toda a carga). O exporter de traces e os
e-mails de ciclo de vida ficam desligados no perfil de carga, para ninguém receber e-mail de um teste.

Os cenários também **não chamam** nenhum endpoint de anexo, foto de perfil, login Google, recuperação
de senha, reenvio de ativação ou cancelamento — são exatamente os que existiriam para falar com
serviços externos.

Sobra o cadastro, que em produção chama Hunter.io e SES — e o cadastro é o começo da jornada que se
quer medir. Ele roda pelo endpoint real. **Consequência assumida:** `POST /auth/register` fica mais
rápido aqui do que em produção, onde há chamadas HTTP externas no meio. O bcrypt, que é o custo de
CPU dominante do cadastro, é idêntico.

### A ativação segue o link real

Login exige usuário ativo, e ativar significa clicar num link que chega por e-mail. Marcar
`active = true` no banco por fora pularia a provisão de categorias padrão e configurações — e deixaria
o teste lendo conta vazia, medindo nada.

Numa versão anterior do harness, **o k6 assinava o próprio token de ativação** (JWT HS256 com o mesmo
segredo da API). Isso acabou: o token de ativação passou a carregar um claim derivado do hash da
senha, que só a API conhece, então o k6 não consegue mais assiná-lo. Agora o `mailsink` recebe o
e-mail de ativação, o k6 consulta o link do destinatário e **o segue pelo endpoint real**. A ativação
roda inteira, do jeito de produção, e se o contrato do token mudar o fluxo continua valendo.

---

## 3. A carga

Dois cenários rodam juntos.

**`journey`** — cada VU é uma pessoa. Na primeira iteração ela se cadastra, ativa, faz login e monta
os cadastros padrões: 2 contas, 1 cartão, 1 categoria com subcategoria e **150 lançamentos** espalhados
nos últimos 3 meses. São **~155 requisições por usuário novo**, o que faz da rampa uma carga de escrita
por si só. O token de acesso vale 15 min, então, quando a sessão passa de 12, o VU a **renova com o
refresh token** (com rotação), como o frontend faz — isso importa nas execuções longas. Nas iterações
seguintes ela **usa** o app, com 15% de escrita e 85% de leitura:

| Leitura (85%) | Peso | Escrita (15%) | Peso |
| --- | ---: | --- | ---: |
| Dashboard — as 6 chamadas de `/home/*` em lote | 45% | Novo lançamento | 45% |
| Fluxo de caixa do mês | 25% | Marcar como pago | 20% |
| Listas (contas, categorias, cartões, configs) | 15% | Editar lançamento | 13% |
| Relatórios por categoria/conta + drill-down | 10% | Compra parcelada (3–12×) | 8% |
| Faturas do cartão | 5% | Ajuste de saldo / fatura / conta nova | 14% |

**`signup`** — usuários novos a taxa constante durante todo o teste, não só na rampa.

---

## 4. Perfis

| Perfil | O que faz | O que responde |
| --- | --- | --- |
| `smoke` | 2 VUs, 6 iterações | Valida o harness, não a capacidade |
| `baseline` | 40 VUs + 10 cadastros/min por 8 min | A carga de regime — o número que interessa no dia a dia |
| `stress` | 25 → 50 → 100 → 200 VUs, **todos se cadastrando** | A rajada de divulgação |
| `seed` | Cria 800 usuários completos | Pré-requisito do `capacity` |
| `capacity` | 100 → 200 → 400 → 800 VUs **logando** em usuários existentes | Concorrência pura |
| `soak` | 25 VUs por 1 hora | Vazamento e bloat só aparecem no tempo |

### Por que `seed` + `capacity` são dois passos

No `stress`, cada VU novo cria ~155 registros antes de começar a usar o app — a rampa vira uma
tempestade de escrita, e o número que sai responde *"quantos cadastros simultâneos aguento"*, não
*"quantos usuários simultâneos aguento"*. O par `seed` + `capacity` separa as duas perguntas: com os
usuários já criados, a primeira iteração de cada VU custa 4 requisições em vez de 155.

Detalhe que muda o resultado: **`SEED_USERS` precisa ser ≥ o maior degrau de VUs**. Abaixo disso, VUs
passam a compartilhar o mesmo usuário e as leituras ficam otimistas por cache.

### Thresholds que falham a execução

```
http_req_failed                 < 2%
checks                          > 98%
http_req_duration{kind:read}    p95 < 800ms   p99 < 2s
http_req_duration{kind:write}   p95 < 1.2s
http_req_duration{kind:auth}    p95 < 4s      (bcrypt é caro de propósito)
dashboard_duration              p95 < 1.5s
onboarding_success              > 95%
```

São chutes iniciais deliberados. Depois da primeira `baseline` com a máquina em paz, viram regressão.

---

## 5. Resultados

Execuções de 30/11/2026, com o harness atualizado (§1 e §2), contra a API 2.30. Cada execução deixa `k6.log`, `summary.json`, `stats.csv`
(CPU/memória a cada 2 s), `pg-top-queries.txt`, `pg-table-sizes.txt`, `api.log`, `nginx-access.log`,
`jvm.txt` e um `finax.jfr` — a mesma gravação de Flight Recorder que produção mantém.

### Visão geral

| Perfil | Carga | Duração | Requisições | Throughput | Erros |
| --- | --- | ---: | ---: | ---: | ---: |
| `baseline` | 40 VUs + 10 cadastros/min | 8 min | 71.721 | 125 req/s | **0 erros de servidor** |
| `stress` | 25 → 200 VUs, todos se cadastrando | 15 min | 245.485 | 282 req/s | **0 erros de servidor** |
| `capacity` | 100 → 200 → 400 → 800 VUs | 13 min | 485.580 | **621 req/s** | **0 erros de servidor** |

### Latência

| Métrica | `baseline` (40 VUs) | `stress` (200 VUs) | `capacity` (800 VUs) |
| --- | ---: | ---: | ---: |
| p50 geral | 5,3 ms | 5,5 ms | 17 ms |
| **p95 geral** | **12,5 ms** | **14,9 ms** | **1.464 ms** |
| p99 geral | 26,5 ms | 31,6 ms | 7.074 ms |
| p95 leitura | 10,8 ms | 13,4 ms | 1.478 ms |
| p95 escrita | 15,0 ms | 17,4 ms | 1.082 ms |
| p95 auth (bcrypt) | 99,6 ms | 92,3 ms | 6.097 ms |
| p95 dashboard (6 chamadas) | 14 ms | 19 ms | 4.153 ms |
| p95 onboarding completo | 1.890 ms | 2.247 ms | — |

### Recursos (pico, de 200% = 2 cores)

| Perfil | API | PostgreSQL | nginx | RSS da JVM |
| --- | ---: | ---: | ---: | ---: |
| `baseline` | 163% | 40% | 7% | 2,53 GB |
| `stress` | 106% | 83% | 15% | 2,67 GB |
| `capacity` | 146% | 73% | 20% | 2,61 GB |

"Erros de servidor" é literal: nenhum 5xx nas três execuções. As únicas respostas fora do esperado
foram 19 recusas `422 PAID_INVOICE` (0,005% do total) — a regra que pede confirmação antes de gravar
numa fatura já paga, disparada quando a jornada paga uma fatura e depois lança dentro dela.

Até 200 VUs o sistema fica folgado: p95 abaixo de 15 ms. No `capacity`, a soma dos picos passa de
200%: **os dois cores estão saturados** e a latência vira fila. O sistema não quebra, mas a 800 VUs
o p95 de leitura (1,5 s) e o dashboard (4,2 s) passam dos thresholds.

Comparado com agosto (775 req/s e p95 de 270 ms na mesma carga), cada requisição ficou mais cara e o
throughput caiu cerca de 20%. Com a CPU já no teto, essa diferença vira fila. O JFR mostra de onde vem:

- **Tracing** (OpenTelemetry) foi de 6,7% para 11,3% das amostras de CPU.
- **RLS** custa cerca de 3%: a role `finax_app` e o `set_config` por transação, que em agosto não
  existiam.
- **Leituras mais largas**: o catálogo de instituições é lido inteiro a cada listagem (68 mil leituras
  na execução) e a consulta de próximos lançamentos dobrou de custo (0,24 → 0,53 ms).

Nada disso aparece até 200 VUs. Os três itens são o ponto de partida para a próxima rodada de
otimização.

Volume gerado ao longo das execuções: 341 usuários completos e 59.269 lançamentos criados no `stress`;
20.993 lançamentos no `capacity`; 2,4 GB trafegados no `capacity`.

---

## 6. A caça ao N+1

Este é o histórico de **agosto de 2026**, medido com o harness e a API daquela época. O teste de carga
rodou três vezes na mesma noite, com correções entre elas. A carga é idêntica —
800 VUs, mesmo perfil, mesmo seed. A diferença é só código.

| Execução | Chamadas ao `release_attachment` | Tempo total dessa query | p95 geral | p95 dashboard | Throughput |
| --- | ---: | ---: | ---: | ---: | ---: |
| 1ª | **4.565.151** | 54,9 s | 1.832 ms | 4.181 ms | 587 req/s |
| 2ª — após evitar o N+1 na leitura do fluxo de caixa | 3.357.773 | 32,8 s | 971 ms | 2.311 ms | 636 req/s |
| 3ª — após remover a associação da entidade | **69.392** | 1,0 s | **270 ms** | **856 ms** | **775 req/s** |

**–98,5% de queries. –85% de p95. +32% de throughput.**

O que estava acontecendo: cada lançamento carregado no fluxo de caixa disparava uma consulta própria
para o anexo. Individualmente, **0,01 ms** — invisível em qualquer log de query lenta, invisível em
qualquer APM configurado por threshold. Só aparece quando alguém soma 4,5 milhões delas.

A primeira correção atacou a consulta do fluxo de caixa. A segunda foi estrutural e é a que resolveu
de fato: **remover a associação da entidade JPA**, para que o anexo deixe de ser algo que o ORM pode
carregar sozinho. Enquanto a associação existia, qualquer caminho novo de leitura reintroduziria o
problema.

A lição registrada: **com poucos usuários, esse defeito nunca apareceria.** Um app de finanças
pessoais tem um perfil de acesso em que a tela mais usada lê dezenas de linhas por requisição — o N+1
é invisível em desenvolvimento e catastrófico em escala. O harness de carga se pagou na primeira noite.

---

## 7. Onde está o gargalo

A pergunta útil não é "qual o p95", é **"quando o p95 subiu, quem estava com a CPU"**. Por isso cada
execução grava CPU e memória dos três containers a cada 2 s, no mesmo eixo de tempo do k6.

Três visões, em ordem de utilidade:

1. **`report.html`** — tiles de pico, thresholds, latência por fluxo e as curvas de CPU/memória dos
   três containers sobrepostas. Responde a pergunta acima.
2. **`k6-report.html`** — séries por segundo (p95 ao longo do tempo, VUs, taxa de erro), ao vivo
   durante a execução.
3. **`finax.jfr`** no JDK Mission Control — pausas de GC, alocação por classe, contenção de lock, hot
   methods. Só vale a pena quando o report acusa CPU alta **sem** throughput.

Mais `pg_stat_statements` ordenado por tempo total — que foi exatamente o que entregou o N+1 da §6,
porque lá a query aparecia em primeiro lugar por **número de chamadas**, não por tempo médio.

---

## 8. O que os números não dizem

Registrado para o número não ser lido como mais do que é:

- **Rate limiting está desligado por padrão** nas duas camadas. Não é descuido: toda a carga sai de um
  IP só, e os limites por IP de produção saturariam em segundos — o teste passaria a medir o
  limitador, não a API. Há um modo específico para exercitar a defesa, com um contador dedicado de
  `429`.
- **x86 no harness, ARM em produção.** Latência absoluta não transfere 1:1.
- **O cadastro é otimista** (§2): em produção há chamadas HTTP externas no meio.
- **Acima de ~1000 VUs o k6 pode virar o gargalo antes da API.** O sintoma é `http_req_sending` subir
  junto com a latência — quando isso acontece, o número medido é a máquina geradora, não o Finax.
- **O banco acumula entre execuções**, o que é ótimo para medir degradação com volume e péssimo para
  comparar duas execuções. Comparações limpas exigem reset explícito.
- **`capacity` não mede cadastro** (os usuários já existem) e **`stress` não mede concorrência pura**
  (todo mundo está escrevendo). São perguntas diferentes, de propósito.
- Nada aqui mede o **caminho real de produção**: CDN, TLS do Let's Encrypt, latência de rede do
  usuário final, S3 e o SES de verdade. Mede o servidor sob a restrição de CPU e pool que ele tem.
