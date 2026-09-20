# Produto e domínio

Por que o Finax existe, para onde ele está indo e qual é o contexto do mercado brasileiro de finanças
pessoais (PFM). Esta parte importa tanto quanto a arquitetura: quase toda decisão técnica descrita nos
outros documentos foi tomada para sustentar uma escolha de produto específica.

- [1. A tese: plataforma, não app de anotar gastos](#1-a-tese-plataforma-não-app-de-anotar-gastos)
- [2. As etapas do caminho](#2-as-etapas-do-caminho)
- [3. O alicerce: por que começou pelo cartão](#3-o-alicerce-por-que-começou-pelo-cartão)
- [4. O domínio, em regras](#4-o-domínio-em-regras)
- [5. O mercado brasileiro](#5-o-mercado-brasileiro)
- [6. Por que apps de PFM morrem](#6-por-que-apps-de-pfm-morrem)
- [7. O que ainda não existe, e o critério](#7-o-que-ainda-não-existe-e-o-critério)

---

## 1. A tese: plataforma, não app de anotar gastos

O Finax não quer ser mais um app de registrar despesa. Quer ser a **plataforma onde a vida financeira
inteira do usuário está centralizada** — o lugar de onde ele tira a resposta, em vez de mais um lugar
onde ele tem que colocar informação.

Essa é a diferença que organiza o produto. Um app de PFM tradicional pede trabalho e devolve um
relatório do passado. Uma plataforma recebe os dados sozinha, entende o que eles significam, e
responde a pergunta que o usuário realmente tem: *posso gastar isso? o que vem pela frente? como eu
saio daqui?*

Chegar lá exige várias entregas grandes, e nenhuma delas é pequena o suficiente para caber numa
sprint. O que está descrito na §2 é o caminho, não uma lista de desejos.

O critério que decide o ritmo é um só, e ele é a decisão de produto mais importante do projeto:

> **Cada etapa precisa resolver o problema de verdade.** Vale mais demorar numa entrega e fazer algo
> que muda a vida de quem usa do que empilhar features que funcionam, marcam presença na landing page
> e não resolvem nada.

Essa escolha tem um custo assumido: o produto avança mais devagar em número de funcionalidades do que
a concorrência. Em troca, cada peça que existe é confiável — e num app de dinheiro, confiança é a
única moeda que importa. A §6 mostra que a categoria inteira morre pelo motivo oposto.

---

## 2. As etapas do caminho

Cada uma destas é uma frente de trabalho própria, com problema difícil no meio. Nenhuma é "integrar
uma API e pronto".

| Etapa | O problema real que ela precisa resolver |
| --- | --- |
| **Motor de categorização inteligente** | A categorização automática ruim é a reclamação nº 2 da categoria (§6). No Brasil ela é mais difícil do que lá fora: **Pix é meio de pagamento, não categoria**, então o descritor da transação frequentemente não diz nada. Um motor que erra vira trabalho manual — ou seja, vira o problema que ele deveria eliminar |
| **Open Finance** | A infraestrutura existe e é a maior do mundo, mas plugar não basta: só ~27% dos brasileiros se sentem motivados a compartilhar dados. A entrega precisa dar valor tangível **imediato** na primeira tela depois da conexão, senão o usuário conecta uma vez e não volta. Some-se a isso a reconciliação de transferências entre contas próprias, que infla gasto e receita se for feita de forma ingênua |
| **IA embarcada de qualidade** | O erro padrão é colar um chatbot na lateral da tela. A ambição aqui é o oposto: **IA que aparece no momento da decisão**, dentro do fluxo, com acesso ao contexto financeiro real do usuário — e que fica quieta quando não tem nada útil a dizer |
| **Previsão de futuro completa** | Hoje o produto já projeta o comprometido (parcelas, recorrências, faturas). Completo significa incorporar renda variável, sazonalidade e risco de estouro — e responder "posso gastar isso?" com um número em que dá para confiar |
| **Gerenciamento de dívidas** | Um nicho grande e mal atendido: os apps de PFM assumem usuário com saldo positivo. Num país com endividamento familiar recorde e rotativo de cartão em ~428% ao ano, "como eu saio daqui" é uma pergunta mais urgente que "quanto gastei com delivery" |
| **Visão de família** | Casal e família são hoje resolvidos mostrando o celular um para o outro. Fazer direito exige modelo de compartilhamento com permissão granular — o que é diferente de simplesmente somar dois usuários na mesma conta |

A ordem não é rígida, e a dependência entre elas é real: categorização confiável é pré-requisito de
IA útil, e Open Finance é o que tira o atrito manual que mata a retenção.

---

## 3. O alicerce: por que começou pelo cartão

A primeira frente concluída foi a modelagem de cartão de crédito e fatura — e a escolha não foi
arbitrária.

**No Brasil, previsão de futuro é aritmética de cartão.** O "parcelamento sem juros" e a compra em 12×
são praticamente inexistentes nos EUA e na Europa: os apps globais de referência (YNAB, Monarch,
Copilot) raciocinam em *statement balance*, não em "12× de R$ 200 comprometendo os próximos meses". E
os apps brasileiros que modelam parcelamento frequentemente erram fechamento, vencimento e pagamento
parcial.

O cartão é a dívida citada por **85% das famílias endividadas** (Peic/CNC), num país cujo endividamento
familiar bateu **80,2% em fevereiro de 2026** — o maior nível da série iniciada em 2010.

Ou seja: **as etapas da §2 dependem disso estar certo.** Uma IA que opina sobre o dinheiro do usuário,
uma projeção de saldo e um plano de saída de dívida não valem nada se a fatura embaixo estiver errada
— eles só propagam o erro com mais confiança. É por isso que a base veio primeiro, e é por isso que
ela recebeu o tratamento descrito na §4.

---

## 4. O domínio, em regras

O que o sistema faz, dito como as regras que ele garante.

### Lançamentos

- Um lançamento é receita, despesa ou transferência. Valores são sempre positivos; **o tipo determina
  o efeito financeiro**.
- **Registrar e efetivar são coisas distintas.** Anotar uma despesa que ainda vai acontecer não
  mexe em saldo; marcá-la como paga é que mexe.
- **Um lançamento pertence a uma conta OU a um cartão**, nunca aos dois.
- **Transferência é um registro só**, com conta de origem e destino, aplicando ambos os deltas na
  mesma transação — não dois lançamentos espelhados que podem divergir.
- **Apenas lançamentos efetivados em conta alteram saldo.** No fluxo de cartão, quem debita a conta é
  o pagamento da fatura — senão a despesa contaria duas vezes.
- Ajuste de saldo corrige a diferença entre o saldo real e o registrado, e **não entra nos relatórios
  como renda ou gasto de verdade** — senão todo acerto de conta viraria uma receita fantasma.

### Contas

- Hierarquia de conta principal, subcontas e agrupadora.
- **"Entra no saldo geral" e "aparece no fluxo de caixa" são escolhas independentes:** uma conta pode
  compor o patrimônio sem poluir a tela do dia a dia.
- Editar essas escolhas numa agrupadora **propaga** às subcontas; inativar uma conta inclui as suas.
- Excluir conta com vínculos é rejeitado — não há exclusão que apaga histórico em silêncio.

### Séries: recorrência e parcelamento

Dois modos, com semânticas deliberadamente diferentes:

| | Recorrência | Parcelamento |
| --- | --- | --- |
| O que é | O mesmo valor repetindo por periodicidade | Uma compra dividida em N parcelas |
| Escopo de edição | O usuário escolhe: só este mês, dali em diante, ou toda a série | **Fixo** — a unidade é a compra, não a parcela |
| Valor | Por ocorrência | Divisão com o resto de arredondamento na **primeira** parcela |
| Remover uma linha | Remove a ocorrência | **Deixa buraco**: não renumera as outras nem reduz o total |

Tipo e modo de repetição não mudam depois da criação.

### Cartões e faturas

Para uma fatura N, ordenada por data de fechamento:

```
amount(N)         = lançamentos efetivados até N − pagamentos das faturas anteriores
carriedForward(N) = amount(N) − pagamentos de N
outstanding(N)    = max(0, carriedForward(N) − pagamentos de faturas posteriores)
```

O que essas três linhas resolvem:

- **"Quanto essa fatura foi" e "quanto ainda falta pagar" são perguntas diferentes.** Um pagamento
  feito hoje muda a dívida pendente, não o valor histórico da fatura de março.
- **O saldo levado para a próxima fatura pode ser negativo** — é crédito, e o modelo aceita.
- **Pagar parte não quita.** Quitação exige dívida coberta e existência de pagamento.
- **O mês de referência é rótulo, não identidade.** Duas faturas podem ter o mesmo mês de referência
  (acontece quando o dia de fechamento muda). Quem ordena os ciclos é o fechamento.
- **Mudar o dia de fechamento replaneja os ciclos futuros**, mas faturas fechadas ou já pagas não são
  tratadas como futuro livre. Um período resultante fora de 15–45 dias gera **aviso na simulação**,
  não recusa automática — o usuário decide, informado.
- Correções manuais de data viram **pinos**, respeitados enquanto preservarem a continuidade dos
  ciclos.
- Alterar lançamento efetivado que afeta fatura **já quitada** passa por um guard e pode exigir
  confirmação explícita. O servidor decide o que a fatura permite.

### Relatórios

Dashboard e relatórios por categoria, subcategoria e conta, com intervalos de 30 dias, 12 meses,
mensal, anual e custom. O contexto de relatórios **não tem tabela própria** — só leituras e
agregações.

---

## 5. O mercado brasileiro

Três eixos em que o Brasil é estruturalmente diferente do resto do mundo, e que explicam por que
copiar um app americano não funciona:

1. **Cartão parcelado e fatura mensal.** Já explicado na tese. É o eixo principal.
2. **Pix.** Mais de 178 milhões de usuários ao fim de 2025 (Banco Central). Cria dois problemas que
   apps globais não têm: Pix é *meio de pagamento*, não categoria — a categorização automática falha;
   e a reconciliação de transferências entre contas próprias **infla falsamente** gastos e receitas.
3. **Open Finance.** O maior do mundo: mais de 100 milhões de contas conectadas e 154 milhões de
   consentimentos ativos em fevereiro de 2026. Infraestrutura pronta, mas com custo de agregador
   relevante para um desenvolvedor solo (relatos de mercado citam de R$ 540 a R$ 6 mil por mês
   conforme o fornecedor).

### O cemitério de apps

| App | Desfecho |
| --- | --- |
| **Guiabolso** (+6 mi usuários, pioneiro) | Comprado pelo PicPay em 2021, **encerrado em novembro de 2022** |
| **Mobills** (~12 mi usuários) | Comprado pela Toro/Santander em 2021 |
| **Olivia** (IA financeira) | Comprada pelo Nubank em 2021, nunca plenamente integrada |
| **Kinvo** (~700 mil usuários) | Comprado pelo BTG por R$ 72 milhões |
| **Mint** (EUA, ~25 mi cadastrados) | **Encerrado em março de 2024**, após 17 anos |

O padrão é claro: **PFM independente B2C raramente sustenta monetização própria.** Os "vencedores"
foram adquiridos por bancos e corretoras que queriam os dados e a tecnologia. Além disso, Nubank,
Inter, C6, PicPay, Itaú e BTG oferecem PFM nativo **gratuito** e, via Open Finance, agregam contas de
concorrentes.

A conclusão para o escopo: o diferencial precisa ser algo que o banco **estruturalmente não faz bem**.
Um banco não tem incentivo para mostrar de forma neutra quanto você deve em outro banco, nem para
otimizar seu orçamento contra o crédito rotativo dele.

---

## 6. Por que apps de PFM morrem

Os números de abandono são o dado mais importante da categoria:

- ~**67%** de quem tenta um app de orçamento o considera "não útil" ou "trabalhoso demais" (CFPB).
- Retenção média Dia-30 de apps de finanças: ~**38%**.
- Apps com **entrada manual perdem usuários a 3× a taxa** de apps com sync automático.

As reclamações recorrentes, em ordem de frequência:

1. **Sincronização bancária que quebra** — transações duplicadas, saldos errados, "meses sem
   sincronizar".
2. **Categorização automática ruim**, que força limpeza manual.
3. **Atrito de entrada manual** — o app vira "trabalho" e é abandonado.
4. **Só mostra o passado** — "ótimo pra mostrar o que aconteceu, menos útil quando você tenta
   descobrir o que fazer a seguir".
5. **Cartão de crédito mal modelado** — faturas com transações de meses errados, status de pagamento
   incorreto.

O item 5 é a razão de ser do domínio descrito na §4. O item 4 é a razão de o fluxo de caixa ser
orientado a **futuro** (lançamentos pendentes, parcelas comprometidas, projeção de saldo), e não só a
histórico.

---

## 7. O que ainda não existe, e o critério

As etapas da §2 são compromisso, não promessa vaga — mas nenhuma delas está no ar hoje. O estado
honesto:

| Frente | Estado |
| --- | --- |
| **Open Finance** | Não integrado. A infraestrutura brasileira está pronta; o bloqueio é custo de agregador e, principalmente, o desenho da primeira tela depois da conexão — sem valor imediato, o usuário conecta uma vez e não volta |
| **Categorização inteligente** | Não existe. Hoje a categoria é escolhida pelo usuário, com categorias padrão provisionadas no cadastro |
| **IA embarcada** | Não existe. Depende de categorização confiável e de volume de dados para ser útil em vez de decorativa |
| **Previsão completa** | Parcial. O comprometido futuro já é projetado (parcelas, recorrências, faturas); falta renda variável, sazonalidade e alerta de risco de estouro |
| **Gestão de dívidas** | Não existe como funcionalidade própria |
| **Visão de família** | Não existe. Exige modelo de compartilhamento com permissão granular |
| **Planos de acesso** | Os perfis existem no modelo de dados, mas hoje são conceito de produto, não política de autorização por papel no backend |

E o critério que mantém essa lista curta em vez de transformá-la num backlog infinito:

> O escopo é estreito de propósito. A alternativa — competir em número de features com apps que têm
> dezenas de engenheiros — é exatamente o que produziu o cemitério da §5.

Cada frente entra quando puder entrar inteira. Meia integração de Open Finance que sincroniza errado
é pior que nenhuma: é a reclamação nº 1 da categoria (§6), e é o que derrubou a reputação do maior
app independente do Brasil.

---

> As fontes citadas (Banco Central, Peic/CNC, Open Finance Brasil, CFPB, Sensor Tower, Reclame Aqui,
> imprensa especializada) foram levantadas em pesquisa de mercado entre 2024 e 2026. Os números são
> reproduzidos aqui como contexto de decisão, não como afirmação independente.
