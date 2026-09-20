# Segurança

Autenticação, isolamento de dados e controle de abuso no Finax. Este documento descreve o que está
**no ar**, e é explícito sobre o que não está coberto — um mecanismo de defesa documentado só pelas
partes que funcionam é pior que nenhum, porque produz confiança falsa.

- [1. Autenticação e sessão](#1-autenticação-e-sessão)
- [2. Não virar oráculo de contas](#2-não-virar-oráculo-de-contas)
- [3. Isolamento de dados: RLS](#3-isolamento-de-dados-rls)
- [4. Rate limiting: por que existe](#4-rate-limiting-por-que-existe)
- [5. As quatro camadas](#5-as-quatro-camadas)
- [6. Os limites, por tier](#6-os-limites-por-tier)
- [7. A quota de e-mail persistida](#7-a-quota-de-e-mail-persistida)
- [8. Armadilhas](#8-armadilhas)
- [9. Operação](#9-operação)
- [10. O que não está coberto](#10-o-que-não-está-coberto)

---

## 1. Autenticação e sessão

- **JWT de sessão em cookie `token`**: `HttpOnly`, `SameSite=Strict`, `Secure` em produção. Não há
  header `Authorization` e não há token em `localStorage`.
- **Claim de propósito com TTL por propósito.** Sessão dura 24 h; ativação de conta e cancelamento
  duram 1 h. Um token de ativação não é aceito como sessão, e vice-versa. Antes disso, um único tipo
  de token servia para tudo — o que significa que um link de e-mail interceptado valia como sessão.
- **Login social**: Google Identity Services, com o ID token validado no backend.
- **Política de senha** aplicada no cadastro e na troca.
- **Cancelamento de conta** exige sessão para disparar o e-mail e confirmação por token de propósito
  próprio. O expurgo chama portas síncronas por contexto, dentro da transação, antes de excluir o
  usuário — não há job assíncrono que possa falhar e deixar dados órfãos.

### Recuperação de senha não usa JWT

Token **opaco** de 32 bytes de `SecureRandom`, guardado no banco **apenas como hash**, TTL de 20
minutos e **consumo único**.

O consumo único é um `UPDATE` condicional:

```sql
UPDATE password_recovery_token
   SET used_at = now()
 WHERE id = :id AND used_at IS NULL
```

É a condição no `WHERE` que fecha a corrida entre dois cliques simultâneos — não uma checagem em
memória antes do update. O mesmo padrão reaparece na quota de e-mail (§7), pela mesma razão.

---

## 2. Não virar oráculo de contas

O produto se esforça para não vazar a existência de uma conta:

- `202` para e-mail desconhecido na solicitação de recuperação de senha — resposta idêntica à do
  e-mail conhecido.
- `410` idêntico para os **três** motivos de token inválido (inexistente, expirado, já usado).
- **A quota de e-mail é consumida *antes* do lookup por e-mail.** Se só a conta existente pagasse a
  quota, o `429` viraria um detector: martelar o mesmo endereço bastaria para descobrir se ele tem
  conta. Vale para três dos quatro fluxos; o quarto (cancelamento) não tem esse vetor porque o
  usuário vem da sessão, não de um e-mail adivinhado pelo chamador.
- **404 para recurso de outro usuário** (consequência da RLS, §3): "não existe" e "não é seu" são
  indistinguíveis de fora.

---

## 3. Isolamento de dados: RLS

Duas camadas independentes:

1. **Verificação de propriedade na aplicação**, obrigatória para toda referência vinda do cliente.
2. **Row Level Security no PostgreSQL**, para o dia em que alguém esquecer a camada 1.

- **12 tabelas** de dados de usuário com `user_id NOT NULL` e policies de leitura e escrita baseadas
  na variável de sessão `finax.user_id`.
- Sem usuário definido, a role de aplicação **não vê linha e não insere**. O modo de falha é "não vê
  nada", não "vê tudo".
- **16 FKs compostas `(id, user_id)`** tornam fisicamente impossível vincular o lançamento de um
  usuário à conta de outro.
- Dois pools: aplicação (8 conexões, role restrita) e sistema (2 conexões, owner). As policies **não**
  usam `FORCE ROW LEVEL SECURITY`, porque o owner precisa acessar todos os usuários para Flyway,
  backup e manutenção. **Usar owner numa requisição anula o isolamento** — por isso o caminho para o
  pool de sistema é explícito e envolve a abertura da transação.
- Tarefas assíncronas não herdam o tenant; precisam abrir o próprio escopo.

Detalhes de implementação em [arquitetura.md §8](arquitetura.md#8-isolamento-por-usuário-rls).

---

## 4. Rate limiting: por que existe

O produto está em produção com poucos usuários. **Não há problema de carga para resolver.** A
motivação é outra, e são duas:

1. **Segurança financeira e de reputação.** Quatro endpoints públicos disparam chamada a serviço
   externo que cobra ou que tem reputação atrelada — Hunter.io por verificação, AWS SES por envio.
   Um script encontra `POST /auth/register` numa tarde, e o prejuízo é conta e reputação.
2. **Não sair do ar.** O pool do Hikari é de **8 conexões** num **processo único, sem cluster nem
   réplica**. O teto de concorrência real é 8, não importa quantas virtual threads existam. Derrubar
   a API não exige volume de ataque; exige algumas dezenas de requisições concorrentes nas leituras
   mais pesadas.

O dano do abuso de e-mail **não é o custo** (US$ 0,10/mil no SES). É a taxa de *bounce* e *complaint*
da conta SES, que quando estoura derruba **todo** e-mail transacional do produto — inclusive a
ativação de conta de usuários legítimos.

---

## 5. As quatro camadas

```mermaid
flowchart TB
    C["Cliente"] --> NG["nginx<br/>limit_req · limit_conn · timeouts<br/>por IP, grosso"]
    NG --> CO["CorsFilter"]
    CO --> IPF["IpRateLimitFilter<br/>público, por IP<br/>Tiers 0 e 1"]
    IPF --> SF["SecurityFilter"]
    SF --> RL["RequestLoggingFilter"]
    RL --> URF["UserRateLimitFilter<br/>autenticado, por userId<br/>Tiers 2 e 3"]
    URF --> CT["Controller"] --> UC["UseCase"]
    UC --> QT["EmailQuotaPort<br/>quota por destinatário, no banco<br/>Tier 0"]
    UC --> EXT["Hunter.io · SES"]
```

Cada camada existe porque a de cima não consegue fazer o trabalho da de baixo:

| Camada | Chave | Sobrevive a restart | O que só ela resolve |
| --- | --- | --- | --- |
| nginx | IP | sim | Rejeitar **antes** da JVM: não gasta thread, filtro nem conexão do pool |
| Filtro por IP | IP | não | Distinguir endpoint e custo; devolver `429` no contrato de erro da API |
| Filtro por usuário | `userId` | não | A chave certa para tráfego autenticado — IP em endpoint logado é a chave errada |
| Quota persistida | hash do destinatário | **sim** | O único limite que um deploy no meio do abuso não reabre |

O limiter em memória é correto **porque o processo é único** — não é preciso Redis. O preço é que
restart zera os contadores: aceitável para limite de tráfego, inaceitável para quota de e-mail, que
por isso vai para o banco.

---

## 6. Os limites, por tier

Todos calibrados para um app de finanças pessoais de uso normal. A régua é *"um usuário legítimo
nunca encosta nisso, nem no pior dia"* — o objetivo é **teto de dano**, não modelagem fina de tráfego.

### Tier 0 — custo externo e reputação

Limitar só por IP aqui não resolve: um atacante com IPs rotativos bombardeia *um* endereço. Por isso
a chave é dupla.

| Endpoint | Por IP | Por destinatário | Disjuntor global |
| --- | --- | --- | --- |
| `POST /auth/register` | 5/h · 20/dia | 3/dia por e-mail | 200/h · 1000/dia |
| `POST /auth/resend-activation-email` | 5/h | 3/h · 10/dia | 100/h · 500/dia |
| `POST /login/password-recovery/request` | 5/h | 3/h · 10/dia | 100/h · 500/dia |
| `POST /auth/send-cancel-account-email` (exige sessão) | — | 3/h · 5/dia por usuário | — |

Teto de custo do Hunter.io: **100 verificações/dia, global**. Ao estourar, a verificação é *pulada* e
o cadastro segue — reaproveitando o caminho de falha aberta que já existia.

**O teto global é disjuntor, não limite de taxa.** A distinção decide o número. Limite de taxa é
rotina: quem esbarra tenta depois. Disjuntor é evento: se disparar, alguma coisa está errada. O
trabalho que só ele faz é o **ataque distribuído de lista** — muitos IPs, muitos destinatários *reais*
distintos, cada um dentro dos dois outros limites. É o que de fato mata a reputação SES, e nenhuma
das outras duas chaves enxerga.

Por isso a régua é "múltiplo absurdo do melhor dia possível": 1000 cadastros/dia é ~10× um lançamento
bem-sucedido no Product Hunt. Calibrar disjuntor na altura do pico orgânico é o pior dos dois mundos —
não protege mais e quebra justamente o melhor dia do produto.

**Os tetos globais moram em variável de ambiente da VM**, não no jar. Um disjuntor que só se ajusta
via ciclo de release é um disjuntor que vai ser desligado às pressas.

### Tier 1 — brute force e enumeração

| Endpoint | Limite |
| --- | --- |
| `POST /auth/login` | 10/min e 60/15min por IP · 10 **falhas**/15min por conta |
| `POST /auth/google` | 10/min por IP |
| `POST /login/password-recovery/validate` · `/confirm` · `/cancel-user` | 20/15min por IP |
| `GET /login/activate-account/{userId}/{token}` | 30/15min por IP |
| `GET /auth/timezone` | **isento** |

Três decisões dentro dessa tabela:

- **O limite por conta não bloqueia.** Estourar as 10 falhas de uma conta não impede o login dela —
  isso seria um vetor de DoS contra o usuário, acionável por qualquer um de fora. A consequência é
  degradação: atraso fixo de 2 s, aplicado **fora** da transação (dormir dentro dela seguraria uma
  das 8 conexões).
- **A ativação é generosa de propósito.** Scanner corporativo de link de e-mail (Outlook Safe Links,
  antivírus) faz prefetch; limite apertado transformaria o produto em quebrado para o usuário de
  empresa.
- **`GET /auth/timezone` é isento** porque é o alvo do smoke test do deploy (30 tentativas a cada 2 s
  a partir do runner). Limitar esse endpoint é limitar o próprio deploy.

### Tier 2 — custo local, por usuário

| Grupo | Limite | Por quê |
| --- | --- | --- |
| Upload (3 endpoints) | 20/min · 200/h | 4 MB por requisição passando por Thumbnailator — o mais caro em CPU |
| Download (3 endpoints) | 60/min | Caro em banda da VM: a API serve os bytes, a CDN não alcança conteúdo de usuário |
| Leitura pesada (`/home/**`, `/reports/**`) | 60/min | Onde uma consulta agregada segura uma das 8 conexões por mais tempo |

O dashboard dispara 6 requisições de uma vez, então 60/min equivale a 10 cargas de home por minuto —
muito acima de qualquer uso humano.

### Tier 3 — o resto autenticado

**300/min por usuário.** Não é defesa contra ataque (quem tem sessão válida é identificável); é rede
contra loop de cliente — um `effect()` mal escrito, um refetch em cascata pelo event bus.

---

## 7. A quota de e-mail persistida

Não é preocupação de rede; é **invariante de domínio**: *"um endereço recebe no máximo N e-mails de
propósito P por dia"*. Por isso vive no contexto `identity`, não no shell.

```sql
CREATE TABLE email_dispatch_quota (
    recipient_hash CHAR(64)    NOT NULL,
    purpose        VARCHAR(40) NOT NULL,
    quota_date     DATE        NOT NULL,
    sent_count     SMALLINT    NOT NULL DEFAULT 0,
    updated_at     TIMESTAMP   NOT NULL DEFAULT now(),
    PRIMARY KEY (recipient_hash, purpose, quota_date)
);
```

Decisões embutidas nessa tabela:

- **O destinatário entra como SHA-256 do e-mail normalizado**, nunca em claro. A tabela não pode ser
  uma lista de endereços de usuários.
- **Chave primária composta, sem `id` sequencial** — desvio consciente da convenção do resto do
  schema. A tabela não é agregado, é contador; ninguém vai referenciar uma linha dela por id, e um
  `BIGSERIAL` só acrescentaria um índice que nada lê.
- **A janela é o dia-calendário**, não uma janela deslizante. "3 por dia" é legível para quem for
  depurar um caso de suporte; "3 nas últimas 24 h" não é.
- **Só o limite diário mora aqui.** O de hora fica em memória — assim há uma linha por
  destinatário/propósito/**dia**, não por hora. O que se perde num restart é uma janela de hora, com
  o teto diário ainda de pé.

O consumo é uma instrução atômica, sem leitura antes:

```sql
INSERT INTO email_dispatch_quota (recipient_hash, purpose, quota_date, sent_count)
VALUES (:hash, :purpose, :date, 1)
ON CONFLICT (recipient_hash, purpose, quota_date)
DO UPDATE SET sent_count = email_dispatch_quota.sent_count + 1,
              updated_at = now()
       WHERE email_dispatch_quota.sent_count < :limit
RETURNING sent_count;
```

Sem linha retornada = teto batido.

Dois detalhes que não se adivinham:

- **Conta-se tentativa, não sucesso.** O consumo é na requisição, antes de publicar o evento de
  envio — não dentro do listener assíncrono. Se o envio falhar depois, o usuário gastou uma unidade.
  É o lado certo para errar: a alternativa (descontar só no sucesso) faz de uma falha de envio um
  caminho para furar o teto em laço.
- **Por isso o consumo é `REQUIRES_NEW`.** Com a propagação default, o upsert entraria na transação
  do chamador e um rollback dela devolveria a unidade gasta. Com transação própria, a garantia deixa
  de depender de quem chama.

Expurgo diário: `DELETE ... WHERE quota_date < current_date - 7`. Sete dias porque a única razão de
guardar além do dia corrente é atender um caso de suporte — guardar hash de destinatário por mais
tempo do que se usa é passivo, não ativo.

---

## 8. Armadilhas

Cada uma destas já custou, ou custaria se ninguém tivesse olhado.

**O primeiro elemento do `X-Forwarded-For` é escolhido pelo cliente.** É a armadilha que anula o
mecanismo inteiro se passar. O nginx monta o XFF com `$proxy_add_x_forwarded_for`, que **acrescenta**
o peer real ao que o cliente mandou: quem envia `X-Forwarded-For: 1.2.3.4` faz a aplicação receber
`1.2.3.4, <ip-real>`. Ler `split(",")[0]` devolve o valor do atacante — e trocar o header a cada
requisição dá um bucket novo por requisição, derrubando o Tier 1 inteiro. **A chave é o `X-Real-IP`**,
que o nginx *sobrescreve* com `$remote_addr`.

**O mapa de buckets é ilimitado por natureza.** Chaveado por IP, um atacante com IPs rotativos cria
entradas sem teto — um rate limiter que causa OOM é pior que nenhum. Por isso o mapa é Caffeine com
`maximumSize=50_000` e `expireAfterAccess=2h`, nunca um `ConcurrentHashMap` cru.

**Balde despejado renasce cheio** — então o cache errado apaga o limite em vez de aplicá-lo. Há três
escopos de balde com políticas diferentes, e a divisão é de correção, não de tuning: o escopo global
(único com janela de **dia**) não tem expiração, porque com `expireAfterAccess` de 2 h o "100/dia" do
Hunter.io viraria "100 por período de atividade contínua", e um ataque em pulsos gastaria ~12× o teto.

**`HEAD` é servido pelo handler do `@GetMapping`.** Mesma query, mesmo trabalho, só o corpo
descartado. Sem normalizar `HEAD` para `GET`, trocar o verbo escapa de toda regra de leitura:
`HEAD /home/**` cairia no Tier 3 (5× o teto pretendido) e um `HEAD /login/activate-account/{id}/{hash}`
ativaria conta sem consumir orçamento nenhum.

**Exceção lançada em filtro não passa pelo `@RestControllerAdvice`.** Os dois filtros serializam a
resposta na mão, com o mesmo record de erro, para o corpo do `429` ficar idêntico por construção.

**IP é chave ruim em endpoint autenticado.** CGNAT e rede corporativa fazem muita gente parecer uma
só. Onde há `userId`, a chave é `userId`.

**A suíte de testes quebraria sem o flag.** MockMvc martelando dezenas de endpoints com o mesmo "IP"
estoura qualquer limite e produz falha intermitente — o pior tipo de teste vermelho. O perfil de teste
desliga o mecanismo, e os testes do próprio limiter usam **`Clock` injetado** para avançar tempo de
forma determinística em vez de dormir.

**Privacidade.** IP vive só em memória, por no máximo 2 h, e nunca em tabela. O destinatário na quota
persistida entra como hash.

---

## 9. Operação

Dois flags, e a distinção entre eles é o procedimento de emergência:

| Flag | O que faz |
| --- | --- |
| `finax.rate-limit.enabled` | Liga o mecanismo inteiro |
| `finax.rate-limit.enforcing` | **Shadow mode** quando `false`: o limiter decide e loga, mas deixa passar |

> **Se um limite pegar tráfego legítimo, o lever é `enforcing=false`, não `enabled=false`.** Shadow
> mode mantém o limiter decidindo e logando — e o log é o que diz qual regra recalibrar.
> `enabled=false` desliga também o teto de custo do Hunter.io e o contador de falhas de login, que
> nunca rejeitam requisição nenhuma e portanto não têm por que cair numa emergência de
> disponibilidade.

**Regra nova entra em shadow mode, sempre.** O caminho tem três passos: (1) a regra entra com
`enforcing=false` e roda até o log mostrar tráfego real; (2) lê-se o log procurando
`outcome=would-block` em requisição que não era ataque; (3) só então `enforcing=true`. A intuição
sobre "quanto um usuário normal faz" erra por ordens de grandeza nos dois sentidos.

**Pré-requisito não negociável:** o cliente não pode retentar um `429`. O cache HTTP do frontend
exclui `429` do retry automático — ligar um limite antes disso transforma a primeira aplicação de
limite em tempestade de retry. Sem isso, o cliente responde a "peça menos" *pedindo mais*.

O contrato de erro:

```
HTTP/1.1 429
Retry-After: 43
Content-Type: application/json

{ "errorDescription": "Muitas tentativas. Tente novamente em instantes.", "code": "RATE_LIMITED" }
```

A mensagem é **derivada do mesmo número que vai no `Retry-After`** ("em instantes" / "em N minutos" /
"em N horas"). Fixá-la em "em instantes" só funcionava enquanto todo teto era de minutos; mandar o
usuário retentar "em instantes" contra 14 horas de espera é convidar exatamente o laço que o rate
limit existe para evitar.

---

## 10. O que não está coberto

**Ataque volumétrico distribuído derruba a API.** Enquanto nada estiver na frente da VM, nada no
mecanismo descrito aqui muda isso. O que está descrito protege custo externo, reputação de e-mail,
força bruta e o pool de 8 conexões — **não** disponibilidade sob flood. Quando o filtro decide, a
requisição já chegou: já ocupou conexão, já consumiu banda, já custou uma thread. O trabalho do
limiter ali é mais modesto: manter o pool e o Postgres fora do estrago, para que a volta seja imediata
quando o tráfego parar.

**Credential stuffing distribuído passa por baixo do Tier 1.** Ferramenta real roda sobre pool de
proxy residencial (milhares de IPs, custo de poucos dólares por GB): cada IP faz duas ou três
tentativas e sai. Não é falha de calibração — é a chave errada para a ameaça.

| Camada | Contra ataque distribuído a login |
| --- | --- |
| nginx / filtro por IP | **Nada.** Cada IP fica abaixo do limite |
| Falhas por conta | Detecta e atrasa; **não bloqueia, por desenho** |
| CAPTCHA por conta suspeita | Seria aqui que o ataque para de escalar — **decidido, não implementado** |
| Política de senha | Torna o stuffing pouco lucrativo |

**CAPTCHA: decidido, desenhado, adiado.** É a única peça planejada que não foi implementada, e o
adiamento é decisão consciente. O desenho aprovado é **condicional, nunca sempre ligado**: o widget
só aparece quando há sinal de ataque (contador de falhas já estourado, no login; disjuntor global
disparado, no cadastro). Em operação normal o fluxo não muda. Falha **aberta** quando o serviço de
verificação está fora; **fechada** quando o token é inválido — para não transformar um incidente de
terceiro em "ninguém se cadastra nem recupera senha".

O ganho menos óbvio do CAPTCHA é de **disponibilidade**, não de segurança: hoje, quando um disjuntor
global dispara, todo mundo leva `429` — no momento em que a defesa atua, ela é indistinguível do
ataque. Trocar a consequência de *"negado"* por *"prove que é humano"* devolve o produto aos usuários
durante o ataque, e nenhuma outra camada consegue isso, porque nenhuma distingue humano de script.

**Não há notificação de bounce/complaint do SES via SNS.** O que a AWS mede é a *taxa* (>5% bounce,
>0,1% complaint), não o volume — então o disjuntor de volume é aproximação grosseira disso, e está
assumido como tal.

**Reabertura do escopo de borda:** existir mais de uma instância da API, **ou** um ataque real que o
mecanismo não tenha contido. O caminho barato já está escolhido e não é CloudFront + WAF (que traria
de volta o IP em header e exigiria travar o firewall na prefix list): é apontar o DNS da API para o
proxy da Cloudflare no plano gratuito. Uma tarde de trabalho, não um projeto.

**Próximos passos identificados**, na ordem: 2FA ou checagem da senha contra vazamentos conhecidos
(HIBP por *k*-anonymity — grátis, sem chave, sem terceiro no navegador, sem atrito), tratamento de
bounce/complaint via SNS, e os dois primeiros alertas de verdade do produto — disjuntor global
disparado e taxa global de falhas de login acima do normal. Nenhum dos dois é métrica de
infraestrutura; os dois significam "alguém está atacando agora".
