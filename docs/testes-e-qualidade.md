# Testes e qualidade

**2.226 testes automatizados**, executados por inteiro no CI e de novo no deploy. Não há
`-DskipTests` em nenhum caminho que chegue a produção.

- [1. A pirâmide, na prática](#1-a-pirâmide-na-prática)
- [2. Escolher a camada](#2-escolher-a-camada)
- [3. Testes de caracterização](#3-testes-de-caracterização)
- [4. ArchUnit: a arquitetura como teste](#4-archunit-a-arquitetura-como-teste)
- [5. Custo de suíte, medido](#5-custo-de-suíte-medido)
- [6. Isolamento e as armadilhas](#6-isolamento-e-as-armadilhas)
- [7. CI/CD](#7-cicd)
- [8. Onde a suíte ainda tem gordura](#8-onde-a-suíte-ainda-tem-gordura)

---

## 1. A pirâmide, na prática

| Camada | Testes | Infra |
| --- | ---: | --- |
| Unitários (domínio e casos de uso) | 758 | Nenhuma — JUnit puro |
| Persistência | 318 | PostgreSQL 18 real via Testcontainers |
| HTTP / caracterização | 1.105 | MockMvc + Testcontainers |
| Integração de infraestrutura (RLS, DataSource, roteamento de tenant, guarda de backup) | 20 | PostgreSQL real, fora dos pacotes acima |
| Arquitetura | 25 | ArchUnit |
| **Total** | **2.226** | |

Duas execuções, para dois propósitos:

```bash
./mvnw test                            # completa: exige Docker — cerca de 2 min de build
./mvnw test -DexcludedGroups=integration  # 783 testes, sem Spring nem PostgreSQL — cerca de 9 s de teste
```

A seleção rápida é feedback local. **Ela não substitui o gate**: CI e deploy rodam a suíte completa.

---

## 2. Escolher a camada

A tabela abaixo é a regra escrita do projeto, e existe para responder a pergunta que mais desperdiça
tempo em suíte grande: *"onde esse teste deveria morar?"*

| O que precisa ser comprovado | Teste indicado |
| --- | --- |
| Arredondamento, datas, parcelas, saldos, combinação de views | JUnit puro, sem Spring |
| Coordenação entre portas, sem comportamento de framework | Caso de uso instanciado com mocks/fakes |
| JPQL, joins, constraints, deltas e persistência | PostgreSQL real, base de persistência do contexto |
| Autenticação, propriedade na borda, validação e formato JSON | MockMvc, base de caracterização |
| Commit, rollback real, concorrência ou `REQUIRES_NEW` | Integração com transação controlada explicitamente |
| RLS, roteamento de DataSource, guarda de backup | Integração de infraestrutura, contra PostgreSQL real |
| Dependências entre pacotes | ArchUnit |

**Uma regra não exige a mesma matriz de cenários em todas as camadas.** Variações de fevereiro e ano
bissexto ficam no domínio; o teste HTTP comprova que o endpoint *usa* a regra e preserva o contrato.
Repetir a matriz inteira nas três camadas é o caminho mais rápido para uma suíte que ninguém aguenta
rodar.

O inverso também está escrito: casos de propriedade e regras de banco **não** são substituídos por
testar apenas o cálculo puro.

> Antes de adicionar um teste, identifique **o defeito que ele detecta** e procure um cenário
> existente com a mesma responsabilidade. Parametrização reduz código, mas executar N entradas
> continua custando N cenários.

---

## 3. Testes de caracterização

O backend foi migrado de camadas clássicas para hexagonal por contexto. Reescrever regra financeira
sem rede é como trocar o motor com o carro andando — então a primeira etapa da migração foi construir
a rede.

Os **testes de caracterização** fixam o comportamento observável *antes* da refatoração: mesma
entrada HTTP, mesma resposta JSON, mesmo efeito no banco. Eles não perguntam se a regra está certa;
perguntam se ela mudou. É o que permitiu mover lançamentos, séries, faturas e saldos entre camadas
sem quebrar o produto em produção.

A decisão de rodá-los contra **PostgreSQL real via Testcontainers**, e não H2 ou banco em memória,
está registrada como ADR. O motivo é direto: metade das regras do sistema vive em constraint, FK
composta, RLS e tipo `numeric` — nada disso se reproduz em banco genérico, e um teste que passa
contra H2 e falha em produção é pior que nenhum teste.

Nos testes HTTP, três convenções que evitam o teste tautológico:

- **Envie JSON literal** e verifique campos via JSONPath/JsonNode.
- **Não serialize DTOs de produção** para construir a expectativa do próprio contrato — senão o teste
  só prova que o serializador concorda consigo mesmo.
- **Prepare dados por fixtures, faça `flushAndClear()` antes da ação e observe efeitos por probe SQL.**

---

## 4. ArchUnit: a arquitetura como teste

25 testes verificam, a cada build, o que normalmente vive num diagrama desatualizado:

- O domínio não importa Spring, JPA ou SDK externo.
- `shared/` não depende de nenhum contexto (é kernel folha).
- Contextos se falam por portas, não por repositório alheio.
- Os listeners de ativação rodam na transação da ativação, e nenhum volta a ser `@Async` (ADR 0020).
- As exceções conhecidas são **declaradas** — o acoplamento de leitura entre `reports` e a
  infraestrutura de `cashflow` está registrado na regra, o que impede que ele cresça em silêncio e,
  principalmente, impede que ele se expanda para escritas.

ArchUnit verifica **dependências estáticas**. Não substitui teste de commit, concorrência ou
comportamento — e isso está escrito, para ninguém confundir "a arquitetura está verde" com "o sistema
está correto".

---

## 5. Custo de suíte, medido

Uma suíte grande morre de dois jeitos: ficando lenta, ou ficando intermitente. O trabalho abaixo
atacou o primeiro sem sacrificar o segundo.

O problema: cada classe de teste que acrescentava um `@MockitoBean`, um `@Import`, um perfil ou uma
propriedade criava uma **chave nova no cache de contexto do Spring** — ou seja, um contexto inteiro
subindo de novo. E cada base de teste subia seu próprio container.

O resultado da consolidação, medido em setembro de 2026 (a suíte cresceu desde então):

| | Antes | Depois |
| --- | ---: | ---: |
| Contextos Spring | 14 | **5** |
| Containers PostgreSQL | 7 | **1** |
| Inicializações de MockMvc | 642 | **3** |
| `./mvnw test` (local, mesma máquina) | 92 s | **73 s** |
| Seleção rápida (432 testes na época) | indisponível por tag | **22 s** |

**Nenhum cenário de negócio foi removido** para obter essa redução.

As cinco configurações de contexto que restaram são deliberadas, não acidentais: persistência comum;
persistência com relógio fixo (para lacunas entre faturas); HTTP comum; HTTP com limitador de falhas
de login ligado; HTTP com bloqueio de tráfego ligado.

Regras que mantêm o número em 5:

- Não acrescentar `@MockitoBean`, `@Import`, perfil ou propriedade por classe sem necessidade.
  **Aumentar o tamanho do cache não resolve configurações duplicadas.**
- Não usar `@DirtiesContext` apenas para limpar dados, nem encerrar o container ao fim de uma classe —
  os contextos seguintes ainda dependem dele.

S3, SES, Hunter.io e Google são mocks herdados da base compartilhada. São **fronteiras de I/O**;
repositórios, domínio e casos de uso continuam reais. Nenhuma requisição de rede sai durante a suíte.

---

## 6. Isolamento e as armadilhas

**A execução é sequencial**, e isso é decisão: há mocks, caches e DDL transacional compartilhados.
Testes de concorrência controlam suas próprias threads.

Por padrão, cada cenário sofre rollback. Mas rollback **não limpa memória** — o cache de usuários do
`SecurityFilter` e o `SecurityContextHolder` são limpos explicitamente antes de cada teste. Um teste
que passa sozinho e falha em suíte quase sempre é isso.

A armadilha que mais vale registrar:

> **A transação de teste esconde falhas de commit.** Testes HTTP transacionais não reproduzem
> automaticamente o commit real. `flush()` ajuda a verificar FK e constraint, mas **não substitui um
> commit quando o commit é o comportamento sob teste**. Falha de commit, concorrência e `REQUIRES_NEW`
> exigem transação controlada explicitamente.

E uma consequência de operações com `REQUIRES_NEW`: elas confirmam fora da transação do teste, então
precisam de ids únicos e limpeza explícita. Não presuma ids começando em 1 nem tabelas globais vazias.

---

## 7. CI/CD

```mermaid
flowchart LR
    PR["PR · título validado como<br/>Conventional Commit"] --> T["tests.yml<br/>suíte completa + JaCoCo"]
    T --> M["squash merge em main"]
    M --> RP["release-please<br/>versão + CHANGELOG"]
    RP --> R["Release PR mergeado"]
    R --> D["deploy-prod.yml<br/>mvn clean package"]
    D --> A["confere o artefato"]
    A --> SSH["deploy por SSH + restart pm2"]
    SSH --> S["smoke test"]
```

- **Trunk-based em `main`**, sem `develop`. Squash merge: o título do PR vira o commit e é a única
  entrada do changelog — por isso existe um workflow só para validá-lo.
- **Os testes rodam uma vez por mudança**: no push só em `main` e em cada PR.
- **O deploy roda a suíte de novo, de propósito.** É redundante com o workflow de testes, mas é a rede
  de segurança *deste* workflow: se um teste falhar, o deploy e o restart nunca acontecem.
- **O ambiente de produção vem de secrets do GitHub** (environment `production`) e é entregue à VM por
  stdin do shell remoto, sem aparecer em arquivo nem no `ps`. Se faltar um secret obrigatório, o
  deploy aborta antes de derrubar a aplicação.
- **Smoke test** após o restart, contra um endpoint público leve (30 tentativas a cada 2 s).
  Ele confirma resposta HTTP — **não** exercita acesso ao banco nem integrações, e isso está escrito
  para ninguém confundir "smoke verde" com "deploy saudável".
- **Deploy do frontend sem access key**: OIDC + `AssumeRoleWithWebIdentity`, com trust policy restrita
  ao repositório e ao environment.
- **O frontend também tem CI**: `npm run style:check` (catraca de métricas de estilo), testes com
  Vitest e o build de produção, com a execução anterior cancelada quando chega um commit novo. O
  frontend tem 172 casos de teste em 14 arquivos.
- **JaCoCo** gerado no CI; **SonarCloud** em Automatic Analysis.
- `Testcontainers` exige Docker — disponível por padrão no runner `ubuntu-latest`.

---

## 8. Onde a suíte ainda tem gordura

Registrado, porque uma suíte sem lista de dívidas é uma suíte que ninguém auditou:

- Um teste de caracterização de ciclos de fatura repete combinações de calendário que também aparecem
  no teste de domínio e na fixture de vencimentos. Ao mexer nesse fluxo, a matriz se concentra no
  domínio e o HTTP fica com integração, isolamento e contrato.
- A matriz HTTP de datas repete cálculos já exercitados no domínio — migrar apenas os casos que
  acrescentam verificação de integração.

E o critério para não cortar demais:

> **Golden tests e assertions pontuais só são redundantes quando detectam o mesmo defeito.** Um golden
> costuma fixar formato; um probe verifica efeito no banco. Antes de excluir um cenário, confira se
> ele também verifica persistência, composição ou vínculo de fatura — **nomes semelhantes não provam
> duplicação**.
