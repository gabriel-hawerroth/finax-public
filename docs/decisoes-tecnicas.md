# Decisões técnicas

O backend mantém **25 ADRs** (Architecture Decision Records), incluindo uma revogada por outra. Este
documento resume as que valem para quem está avaliando o projeto de fora — agrupadas por tema, não por
número.

- [1. Migração para hexagonal, sem parar o produto](#1-migração-para-hexagonal-sem-parar-o-produto)
- [2. O endurecimento dos tokens de e-mail](#2-o-endurecimento-dos-tokens-de-e-mail)
- [3. A ADR que foi revogada](#3-a-adr-que-foi-revogada)
- [4. Compra parcelada: três decisões em sequência](#4-compra-parcelada-três-decisões-em-sequência)
- [5. Dependências entre contextos](#5-dependências-entre-contextos)
- [6. Critérios de simplicidade](#6-critérios-de-simplicidade)
- [7. Decisões de produto e de entrega de eventos](#7-decisões-de-produto-e-de-entrega-de-eventos)
- [8. Índice completo](#8-índice-completo)

---

## 1. Migração para hexagonal, sem parar o produto

O backend nasceu em 2023 como `controller → service → repository`. A migração para DDD + hexagonal
aconteceu com o produto já rodando em produção, em oito fases, e as duas decisões que a tornaram viável foram estas:

### Testcontainers para os testes de caracterização (ADR 0001)

Antes de mover qualquer regra, era preciso fixar o comportamento observável. E o projeto não tinha
nenhuma opção de banco de teste.

A decisão foi **PostgreSQL real via Testcontainers**, não banco em memória. O motivo é específico:
parte do que estava sendo caracterizado era o efeito de um **trigger de 180 linhas de PL/pgSQL** que
mantinha o saldo das contas — algo que só existe no banco de verdade. Um teste que passa contra H2 e
falha em produção é pior que nenhum teste.

### A transição do trigger de saldo (ADR 0009)

Este foi o passo de maior risco da migração inteira: mover ~180 linhas de PL/pgSQL que mantinham
`account.balance` para o domínio Java.

Duas armadilhas não óbvias, ambas registradas antes de começar:

1. **Dupla aplicação de saldo.** Se o código Java escrevesse saldo enquanto o trigger ainda existisse,
   todo lançamento efetivado debitaria **duas vezes**. "Rodar os dois lado a lado", que era a sugestão
   ingênua, corromperia os saldos de produção em silêncio.
2. **O trigger é compartilhado entre contextos.** Ele dispara para *qualquer* escrita na tabela, não
   só as que passam pelo serviço. Removê-lo sem garantir que todos os caminhos de escrita passam pela
   lógica Java deixaria caminhos órfãos que simplesmente param de atualizar saldo.

A decisão foi **shadow mode + corte atômico**, precedida de um inventário de todos os caminhos de
escrita na tabela. O trigger foi removido de uma vez, não gradualmente — porque "gradualmente" era
exatamente o que produziria o saldo duplicado.

---

## 2. O endurecimento dos tokens de e-mail

Três ADRs em sequência, e juntas elas são a melhor ilustração de como o projeto trata segurança:
encontrar o problema, escrever por que ele é um problema, e corrigir de forma que o teste antigo
prove a mudança.

### ADR 0015 — Claim de propósito no JWT

`TokenService` gerava **um único tipo de JWT**: mesmo emissor, mesmo segredo, `exp` de 1 dia, **sem
nenhum claim dizendo para que servia**. O mesmo método emitia o cookie de sessão do login e o token
que ia dentro dos links de e-mail.

A consequência é direta:

> **O token que chega num link de e-mail era um cookie de sessão válido.** Quem enxergasse um link de
> ativação — um encaminhamento, um print, um log de proxy, o histórico de um scanner corporativo —
> só precisava colar aquele valor no cookie `token` do navegador para ficar autenticado como a vítima
> por 24 h. E valia nos dois sentidos: um cookie de sessão vazado servia como token de cancelamento,
> que **deleta a conta inteira de forma irreversível**.

O detalhe que mais diz sobre o projeto: esse comportamento estava **pinado por um teste**, chamado
`cancel_account_session_cookie_works_as_token`. Alguém tinha documentado a falha como comportamento
conhecido antes de ter tempo de corrigi-la.

Decisão: claim de propósito + TTL por propósito. Hoje o token de acesso dura 15 min (há um refresh token com rotação, que a ADR não cobre) e ativação e cancelamento duram 1 h.

### ADR 0014 — Cancelamento deixou de ser um GET

O passo 2 do cancelamento era `GET /login/cancel-user/{userId}/{token}`, e o e-mail colocava essa URL
como `<a href>`. Ou seja, existia na caixa de entrada de cada usuário **uma URL que apagava a conta
inteira com uma requisição GET sem corpo, sem header especial e sem interação humana**.

O risco não é teórico. Outlook Safe Links, o proxy de links do Gmail, antivírus corporativo e
extensões de preview fazem **prefetch** de URLs em mensagens, por rotina, antes de qualquer clique.
E como o prefetch parte da infraestrutura do provedor, ele não deixa rastro do lado do usuário: da
perspectiva do backend, é um cancelamento perfeitamente válido, com o token certo.

Decisão: o link do e-mail leva a uma **página do frontend**, que confirma e faz um `POST`.

### ADR 0013 — Token opaco de uso único para recuperação de senha

O desenho anterior enviava o mesmo JWT de sessão por e-mail e usava uma **flag booleana no usuário**
(`can_change_password`) como autorização para trocar a senha — com o `userId` vindo da query string.

Decisão: token **opaco** de 32 bytes de `SecureRandom`, guardado apenas como hash, TTL de 20 min e
consumo único via `UPDATE` condicional. Não é adivinhável por força bruta, não vale como sessão, não
sobrevive ao primeiro uso, e a corrida entre dois cliques é fechada pelo banco — não por uma checagem
em memória.

---

## 3. A ADR que foi revogada

A **ADR 0006** decidiu que **`Invoice` seria objeto de valor calculado**, sem tabela: a fatura é
sempre derivada do conjunto de lançamentos cujo `date` cai no intervalo do ciclo.

A **ADR 0016** a **substituiu**, materializando a fatura como entidade persistida.

O que torna esse par interessante é a honestidade do texto da 0016:

> A 0006 não está sendo revogada por estar errada. Ela não é uma afirmação de modelagem — é uma
> decisão de **escopo de fase** ("sem exigir mudança de schema nesta fase") que já trazia a própria
> cláusula de reabertura: *exigia ADR própria antes de materializar*.

O que forçou a materialização: a fatura passou a precisar de coisas que só uma identidade estável
oferece — comprovante de pagamento anexado, pinos de datas corrigidas manualmente, vínculo explícito
de um lançamento a um ciclo específico.

O desenho final é misto, e é a parte que melhor resistiu: **identidade e período são persistidos;
valores e status continuam calculados.** Persistir o valor da fatura reintroduziria o problema de
sincronização que a 0006 evitava.

---

## 4. Compra parcelada: três decisões em sequência

Materializar a fatura abriu perguntas que antes não tinham dono. Três ADRs as fecharam, e juntas
formam a modelagem que diferencia o produto.

### ADR 0017 — A data da compra pertence à série, não à parcela

Uma compra parcelada vira N linhas. A linha `n` recebia `date = compra.date + n meses` — **uma data
que ninguém digitou e em que nada aconteceu**. Ela existe por uma razão só: posicionar a parcela no
mês e resolver a fatura.

A decisão separa os dois conceitos: a **data da compra** é fato da série; a data da parcela é
posicionamento. Parece filosófico até você tentar responder "quando eu comprei isso?" numa tela de
parcela 7/12.

### ADR 0018 — A unidade de edição é a compra

A origem foi um defeito, não um desejo de modelagem: o método que propagava edições copiava para as
parcelas irmãs **todos** os campos do lançamento editado, porque o formulário manda o objeto inteiro.

A decisão define campo a campo o alcance:

| Campo | Alcance |
| --- | --- |
| Descrição, categoria, subcategoria, observação, data da compra | Série inteira |
| Valor e efetivação | Só a parcela editada — **valores não são redistribuídos** |
| Cartão | Série inteira; refaz os vínculos com faturas |
| Conta | Só a linha editada, respeitando a exclusividade conta/cartão |

E a consequência que mais surpreende: **remover uma parcela deixa buraco.** Não renumera as
sobreviventes nem reduz o total original — porque "3/12" é um fato do mundo real, não um índice de
array.

### ADR 0019 — O servidor decide o que a fatura permite

A tela de fatura do frontend reimplementava aritmética do backend: quatro decisões (pode pagar? pode
editar datas? qual o valor devido? qual o status?) tomadas no cliente, a partir de dados brutos.

A decisão: a leitura passa a informar `canPay` e `canEditDates` calculados no servidor, e **a escrita
continua validando de novo**. As duas metades importam — informar sem validar é segurança por
obscuridade; validar sem informar é uma UI que oferece botões que não funcionam.

---

## 5. Dependências entre contextos

Quatro ADRs resolvem o mesmo tipo de problema: contexto A precisa de algo que pertence a B, sem que A
possa conhecer B.

| ADR | Situação | Decisão |
| --- | --- | --- |
| **0008** | `identity` chamava `cashflow` diretamente para provisionar categorias padrão no cadastro | **Evento de domínio.** `identity` publica; `cashflow` escuta. A dependência inverte. A parte que tornava os listeners assíncronos foi superada pela 0020 (§7) |
| **0011** | `account` cria um lançamento de ajuste em `cashflow` ao ajustar saldo | **Porta de saída** (`BalanceAdjustmentPublisher`). A alternativa era mover o endpoint inteiro para `cashflow`, o que eliminaria o ciclo em vez de contê-lo — foi pesada e descartada por churn |
| **0010** | `identity` deletava direto das tabelas dos outros contextos, com SQL nativo | **Portas de purge síncronas por contexto.** Um evento assíncrono foi considerado e rejeitado: tornaria o cancelamento parcialmente reversível em caso de falha de listener — inaceitável para operação irreversível |
| **0005** | Três contextos usavam S3, mais uma rotina de backup | **Porta compartilhada de armazenamento.** Sem a convenção, cada contexto inventaria seu próprio wrapper, com configuração de credencial duplicada três vezes |

O padrão por trás das quatro: **a dependência não some, ela fica contida atrás de uma porta** — e o
adapter é o único ponto que conhece o outro contexto.

---

## 6. Critérios de simplicidade

Existe um documento inteiro cujo único propósito é impedir que o desenho hexagonal vire cerimônia.
Ele é citado em code review com mais frequência que qualquer ADR.

- **Comece pela regra e pelo caminho existente que já a executa.** Acrescente método ou campo ao tipo
  adequado **antes** de criar uma nova abstração.
- **Uma porta representa acesso ao banco, integração ou fronteira entre contextos.** Não crie
  interface para cada classe concreta de aplicação.
- **Consultas simples podem delegar diretamente à porta.** Não crie objeto de domínio só para
  embrulhar uma lista ou repassar parâmetros.
- **Extraia helper quando ele nomeia uma decisão ou elimina duplicação real.** Uma linha óbvia usada
  uma vez pode ficar no método que a usa.
- **Mantenha as conversões necessárias** entre HTTP, domínio e JPA, sem acrescentar representações
  idênticas entre cada etapa interna.
- **Teste na camada capaz de detectar o erro.** Não reproduza a matriz inteira em domínio,
  persistência e HTTP.

E sobre comentários:

> O padrão é **não comentar o que os nomes e o código já mostram**. Preserve explicações curtas de
> restrições difíceis de perceber: flush tardio, crédito negativo, propriedade, âncoras de períodos,
> ordem exigida por FK. A motivação histórica fica na ADR ou no Git; a regra atual fica no mapa do
> contexto. **Se for preciso um parágrafo para explicar um método simples, revise primeiro o nome e o
> fluxo.**

Uma revisão de setembro de 2026 aplicou esses critérios e registrou os resultados — junto com a
ressalva de que linhas de código são **indicadores de volume, não metas de corte nem medida de
qualidade**. Entre as mudanças: soma de subcontas feita uma vez por conta principal em vez de
percorrer todas as subcontas para cada uma; remoção de um retorno que ninguém consumia; encurtamento
de comentários de fatura e parcelamento preservando as restrições.

O documento também mantém uma lista de **candidatos** a simplificação, com a ressalva escrita de que
candidato não é autorização:

> Esses pontos não autorizam alterar a regra financeira junto com uma refatoração.

---

## 7. Decisões de produto e de entrega de eventos

Seis ADRs recentes, da ativação de conta ao modelo de contas.

### ADR 0020 — A ativação provisiona tudo na mesma transação

A 0008 aceitou um listener assíncrono para criar as categorias padrão. No cadastro por Google o usuário
entra já ativo, o frontend busca as categorias uma vez por sessão, e o listener ainda não tinha
terminado: o app abria com "você não tem categorias". Pior, o listener rodava numa transação separada
que podia começar antes do commit do usuário e falhava em silêncio.

Decisão: o listener é **síncrono**. Ativação, categorias padrão e configurações são gravadas juntas
ou nenhuma. Uma regra de ArchUnit impede a volta do `@Async`. O custo é um primeiro login mais lento
por algumas dezenas de inserts, uma vez.

### ADR 0021 — Instituição separada da hierarquia de contas

Separa "onde o dinheiro está" (instituição) de "o que é parte de quê" (cofrinho dentro de conta). A
instituição vira uma tabela com catálogo, e a agrupadora deixa de existir; a conta pode ter cofrinhos,
até três níveis, garantido pelo servidor. A alternativa descartada era manter a agrupadora como
"instituição", o que seria uma conta falsa com saldo zero e exigiria um terceiro nível na própria
tabela de contas.

### ADR 0022 — Atalhos de dinheiro são lançamentos comuns

Guardar, resgatar, aplicar, registrar rendimento e pagar imposto no resgate criam exatamente os
lançamentos que o usuário criaria à mão. Não há tipo novo, categoria de sistema nem id fixo. A
consequência aceita é que, depois de gravado, não se distingue "aplicar" de uma transferência qualquer.

### ADR 0023 — Lançamento fora do fluxo de caixa

Um campo próprio diz se o lançamento entra nos totais do mês, separado do ajuste de saldo (corrigir
um erro não é um movimento real) e do vínculo de reembolso.

### ADR 0024 — Varredura para a exclusão e e-mail depois do commit

Eventos de domínio só em memória perdiam trabalho num restart. A exclusão de cadastros não ativados
deixou de ser um temporizador por usuário e virou uma varredura horária; os e-mails passaram a sair só
depois do commit, para um rollback não mandar um token que nunca foi gravado. Um outbox durável foi
implementado e removido antes do merge, porque a varredura resolvia o caso sem a complexidade. O prazo
mais longo abriu um caminho para sequestrar o e-mail de outra pessoa cadastrando-o antes, e a mesma
mudança o fechou.

### ADR 0025 — Importação de extratos como contexto próprio

Aceita como decisão de fronteira. Não há código.

---

## 8. Índice completo

| # | Decisão | Status |
| ---: | --- | --- |
| 0001 | Testcontainers para testes de caracterização | Aceita |
| 0002 | Termos órfãos do glossário de `cashflow` | Aceita |
| 0003 | Nomenclatura de domínio: `Series` e `ReleaseType` | Aceita |
| 0004 | Porta de `cashflow` para `account`/`credit-card` legados | Aceita — concluída |
| 0005 | Porta compartilhada de armazenamento de arquivos | Aceita |
| 0006 | `Invoice` como objeto de valor calculado | **Supersedida pela 0016** |
| 0007 | Portas de `credit-card` para contextos externos | Aceita — concluída |
| 0008 | Inversão `identity → cashflow` via evento de domínio | Aceita — listeners assíncronos superados pela 0020 |
| 0009 | Transição do trigger de saldo para o domínio | Aceita |
| 0010 | Cancelamento de conta via portas de purge síncronas | Aceita |
| 0011 | Porta de ajuste de saldo de `account` para `cashflow` | Aceita |
| 0012 | Fechamento feature-first e nomenclatura de portas | Aceita |
| 0013 | Token opaco de uso único para recuperação de senha | Aceita |
| 0014 | Cancelamento de conta por POST, confirmado no frontend | Aceita |
| 0015 | Claim de propósito e TTL por propósito no JWT | Aceita |
| 0016 | `Invoice` como entidade persistida | Aceita — supersede a 0006 |
| 0017 | A data da compra pertence à série | Aceita |
| 0018 | A unidade de edição da compra parcelada é a compra | Aceita |
| 0019 | O servidor decide o que a fatura permite | Aceita |
| 0020 | A ativação provisiona tudo na mesma transação | Aceita |
| 0021 | Instituição separada da hierarquia de contas | Aceita |
| 0022 | Atalhos de dinheiro são lançamentos comuns | Aceita |
| 0023 | Lançamento fora do fluxo de caixa | Aceita |
| 0024 | Entrega de eventos: varredura para a exclusão e envio de e-mail depois do commit | Aceita |
| 0025 | A importação de extratos é um contexto próprio | Aceita |

> As ADRs completas vivem no repositório privado do backend. O que está aqui é o resumo público.
