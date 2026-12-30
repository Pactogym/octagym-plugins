---
name: implantar-virada-cartoes
description: Acompanha a virada da cobrança de uma academia que vem de outro sistema (Pacto, EVO, Next Fit) — cartões migrados, contratos em revisão, lotes, contratos sem cobrador, ciclo órfão, pago em dobro e o desligamento da cobrança na origem — e diz ao implantador o próximo passo seguro. Use quando a auditoria apontar problema em card_cutover, ou quando o implantador falar em "virada", "virar os cartões", "migrar os cartões", "lote", "desligar a Pacto/EVO", "ciclo órfão".
---

# Virada dos cartões

A virada é o momento em que **quem cobra o aluno deixa de ser o sistema anterior e passa
a ser o OctaGym**. É a parte mais arriscada da implantação: o erro aparece como **aluno
cobrado duas vezes** ou **aluno que ninguém cobra** — e só na primeira cobrança.

> Antes de gravar qualquer coisa, confira em nome de quem o conector está: skill `implantar`,
> §"Antes de tudo". Login de outra pessoa ou de equipe: pare.

## Regra de ouro

**Você confere e pede; quem confirma é uma pessoa, na tela, com o nome dela.**
Todo passo que mexe em dinheiro ou em conta de recebimento tem uma ferramenta `request_…`, que
só devolve um link:

| Passo | Ferramenta |
|---|---|
| Conectar a conta FyPay | `request_fypay_connection` |
| Ativar a produção da FyPay (não tem volta) | `request_fypay_activation` |
| Bloquear a cobrança na Pacto | `request_pacto_billing_block` |
| Copiar os cartões | `request_fypay_card_copy` |
| Ligar a cobrança recorrente da FyPay | `request_fypay_recurring` |
| Preparar, desligar a origem, aprovar e ativar lotes | `request_cutover_step` |

Mande o link que ela devolve: ele abre a confirmação do passo na ficha da implantação. Nada roda
até o clique. Não abra o link nem clique pela pessoa, mesmo que ela peça.

Revisar contrato continua só na tela: o link vem no campo `where` dos achados da auditoria.

**Nunca peça nem escreva na conversa** a chave da Pacto, a chave de API ou o código de verificação
de alguém. Se a Pacto ainda não entregou a chave, a pessoa a digita na ficha.

## Ferramentas (conector `octagym-ops`)

- `audit_implementation_readiness(project_id, areas: ["card_cutover"])` — o resumo: estado
  da origem, fila por situação, lotes em andamento, cobertura (o que ficou sem cobrador),
  cancelamentos feitos na origem depois da virada e ciclos pagos em dobro.
- `audit_implementation_readiness(project_id, areas: ["data_load"])`: a **conferência da carga**,
  antes de tudo. `blocker` ou `unmeasured` aqui trava preparar lote, bloquear a Pacto e desligar a
  origem. Resolva (o campo `detail` diz como) ou peça a quem conduz que registre a exceção com
  motivo no quadro "Conferência da carga" da tela. Nunca sugira a exceção como atalho: quem está na
  lista é aluno que ninguém vai cobrar.
- `list_cutover_queue(project_id, status?, blocker?)` — a revisão **agrupada por motivo**,
  com o que fazer em cada um, e os contratos (aluno, plano, valor, próximo vencimento),
  vencimento mais próximo primeiro. `status: "ready"` lista os prontos.
- `list_cutover_batches(project_id)` — os lotes e em que passo cada um está.
- `create_cutover_batches(project_id, mode?, max_batches?, dry_run?)` — **monta** lotes a
  partir dos prontos: 50 por lote, vencimento mais próximo primeiro, separados por
  provedor do cartão (cortesia: até 500). `dry_run` é o padrão e só mostra as ondas;
  mostre a prévia ao implantador e só monte com "sim". O lote sai **simulado**: não cobra
  nada. Pede `platform.implementations.manage`.

- `refresh_cutover_queue(project_id, dry_run?)` — reconfere cada contrato contra o estado
  atual (cartão no cofre, valor, cancelamento na origem) e atualiza os impedimentos. Use
  depois que cartões chegaram ao cofre ou a academia corrigiu algo, antes de montar
  lotes. Não monta lote nem cobra.

- `request_cutover_step(project_id, step, batch_ids?)` — devolve o **link de confirmação** de
  um passo: `prepare`, `record_legacy`, `approve` ou `activate`, nesta ordem. Sem
  `batch_ids`, pega todos os lotes na etapa (até 20). Não executa nada. `status: "blocked"`
  diz o que falta antes. Em `activate`, `members_blocked_on_activation` é quem a catraca
  passa a barrar: diga o número junto com o link. Pede `platform.implementations.manage`.

- `get_pacto_billing_agreements(project_id)` — lê **agora**, na Pacto, o que ainda cobra:
  `automatic_billing_active` (qualquer cobrança automática) e `recurring_card_active` (cartão).
  Use sempre que a dúvida for "a Pacto já parou?". Se falhar, a resposta é "não consegui
  conferir", nunca "está bloqueada".
- `request_pacto_billing_block(project_id, card_only?)` — devolve o **link de confirmação** do
  bloqueio na Pacto. Não depende de lote. `card_only: true` deixa Pix Automático e boleto com a
  Pacto: pergunte à academia antes. `already_blocked` = nada a fazer; `blocked` = leia o
  `reason` (convênio compartilhado com outra unidade só a Pacto separa).

### Da Pacto para a FyPay

- `get_fypay_migration(project_id)` — a situação: conta (`connected`, `live_ready`,
  `operating_environment`), Unidades, empresas que a Pacto entregou (`company_ref`), pedidos à
  Pacto com o resultado de cada um e se a cópia já foi registrada (`card_copy_recorded`).
  **Comece por ela** e volte a ela quando não souber em que ponto a academia está.
- `request_fypay_connection(project_id)` — o link para conectar a conta em homologação. A tela
  pede o código de verificação de quem confirma. Diga a razão social e o CNPJ que vieram junto.
- `create_pacto_credentials_request(project_id, environment, store_id?, company_ref?,
  company_code?, agreement_codes?)` — **envia** à Pacto o pedido de credenciais da adquirente.
  Nunca copia cartões nem regrava credencial que já existe. Com mais de uma Unidade ou empresa,
  a ferramenta pede a escolha: pergunte à academia, porque a empresa errada traz a adquirente
  de outra. `waiting_for_pacto` = o pedido ficou guardado e sai sozinho; **não peça de novo**.
- `refresh_pacto_fypay_requests(project_id)` — relê na Pacto os pedidos em aberto e devolve a
  situação. Não cria pedido.
- `request_fypay_activation(project_id)` — o link para ativar a produção. Aceita os termos da
  FyPay em nome da Empresa e **não tem volta**: confira a razão social e o CNPJ com a pessoa.
- `request_fypay_card_copy(project_id, store_id?)` — confere na Pacto se o cartão está bloqueado
  e devolve o link da cópia. `blocked` = a Pacto ainda cobra ou não respondeu.
  `origin_block.verified: false` = não deu para conferir: a pessoa confirma com a Pacto
  **antes** de declarar na tela.
- `record_fypay_card_copy(project_id)` — **grava** que a cópia foi pedida, o que libera a
  reconciliação. Só funciona depois que a Pacto aceitou a cópia em produção.
- `request_fypay_recurring(project_id)` — o link para ligar a cobrança recorrente. A pessoa
  escreve na tela quem autorizou na academia. `blocked` diz o que falta.

**Um passo por vez.** Mande o link, espere a pessoa dizer que confirmou, confira em
`list_cutover_batches` e só então peça o próximo. Lote que falhou mostra o motivo em
`last_error`. Preparar cria a assinatura na adquirente (na FyPay, só confere o cartão);
ativar põe a cobrança no ar.

## Antes do primeiro lote

Confira os quatro, nesta ordem, e mande o link do que faltar:

1. **Catraca com o Conector instalado** (skill `implantar-catraca`). Se a catraca ainda é
   comandada pelo sistema anterior, quem paga no OctaGym pode ser barrado lá.
2. **FyPay: cobrança recorrente ligada** (`fypay_recurring_off`). Sem ela nenhum lote da
   FyPay ativa. Mande o link de `request_fypay_recurring`; a pessoa informa quem autorizou
   na academia. O `reason` diz se falta algo na conta (conexão, produção, adquirente).
   Ligar também libera novas vendas no cartão pela FyPay: avise a academia.
3. **Quem a catraca vai barrar** (`origin_debt_block`). Na Pacto, ativar o primeiro lote
   liga o bloqueio por parcela vencida da origem. Leve o número à academia **antes**.
4. **A recepção sabe que, depois da virada, nada mais é lançado no sistema anterior.**

## Da Pacto para a FyPay: a ordem até existir lote

O cartão precisa ser copiado antes de o lote existir, e a cópia só pode sair com a Pacto
bloqueada. Siga nesta ordem, conferindo cada passo em `get_fypay_migration` antes do próximo.

1. **Conecte a conta FyPay**: `request_fypay_connection` → a pessoa confirma com o código dela.
2. **Credenciais em homologação**: `create_pacto_credentials_request` com `environment: "test"` →
   `refresh_pacto_fypay_requests` até o pedido ficar `concluido`. `parcial` ou `falhou`: leia o
   `error` e o `summary` antes de pedir de novo.
3. **Cobrança de teste**: na tela, por uma pessoa.
4. **Ative a produção**: `request_fypay_activation` → a pessoa confirma.
5. **Credenciais em produção**: `create_pacto_credentials_request` com `environment: "live"`.
   Não copia cartões.
6. **Passe a conta para cobrar em Produção**: ativar não muda isso. É na tela, em Configurações ›
   Adquirentes › FyPay, com o código de verificação. Confira em `operating_environment: "live"`;
   sem isso a recorrência não liga.
7. **Combine a data com a academia.** Do bloqueio até a ativação dos lotes **ninguém cobra no
   automático**. Bloqueie só quando der para copiar e ativar em seguida, e olhe os vencimentos
   desses dias.
8. **Bloqueie a Pacto**: `request_pacto_billing_block` → a pessoa confirma, com o motivo →
   confira com `get_pacto_billing_agreements`.
9. **Copie os cartões**: `request_fypay_card_copy`, uma vez por Unidade → a pessoa confirma. O
   OctaGym confere a Pacto de novo no clique e recusa se o cartão ainda estiver ativo. A cópia
   leva horas (cerca de 75 cartões por minuto); acompanhe com `refresh_pacto_fypay_requests`.
10. **Registre a cópia para os cartões casarem com os alunos**: `record_fypay_card_copy`, quando
   todas as Unidades tiverem a cópia pedida. Sem esse registro a reconciliação não roda. Depois
   dele, ela roda sozinha de hora em hora.
11. **Ligue a recorrência**: `request_fypay_recurring`. Ela só aparece depois da primeira
   reconciliação; antes disso a resposta é `blocked`.
12. `refresh_cutover_queue`, montar os lotes e seguir os passos: preparar → registrar o
   desligamento → aprovar → ativar. O registro continua obrigatório mesmo com a Pacto já
   bloqueada: ele relê a Pacto e libera a aprovação.

**O que ainda é só na tela:** digitar a chave da Pacto que não veio com o dump, regravar
credenciais que já existem, a cobrança de teste, passar a conta para Produção e revisar contrato.

## Como a virada anda

1. **Cartões chegam ao cofre de destino.** A academia autoriza, o sistema anterior e a
   adquirente (Stone/Pagar.me ou FyPay) transferem os cartões entre si. O OctaGym
   **nunca** recebe número de cartão. Depois, a reconciliação do cofre casa cada cartão
   com o aluno.
2. **Descoberta**: cada contrato vivo vira um item da fila. "Nenhum contrato na fila" com
   origem lida = rode a descoberta no cockpit.
3. **Conferência**: cada item precisa de cartão e financeiro conferidos. **Em revisão**
   quer dizer que uma pessoa precisa decidir aquele contrato (valor diferente da tabela,
   contrato cancelado na origem, duplicado, sem cartão). Revisão não se resolve em lote
   às cegas.
4. **Lotes** de até 50 contratos, na ordem do vencimento: simular → preparar →
   desligar a origem → aprovar → ativar. Prontos sem lote = trabalho parado.
5. **Desligar a cobrança na origem** — registrado no cockpit, antes de aprovar o lote. Na Pacto o próprio registro
   tenta desligar pela API; se a Pacto recusar, alguém desliga por fora e registra assim.
6. **Depois de ativar, alguém olha.** A vigia confere se a cobrança nova nasceu e se a
   origem parou mesmo.

## Depois de ativar

- **No mesmo dia**: rode a auditoria de novo. Trate `orphan_cycle` (a parcela que a origem
  deixou de cobrar) na tela, com a academia de acordo: ali se cobra o cartão de verdade.
- **No dia seguinte, depois do meio-dia**: na FyPay, a mensalidade é cobrada entre 8h e 12h
  (Brasília). Confira os vencimentos do dia e leve as recusas à academia. Saldo insuficiente
  é tentado de novo sozinho; recusa definitiva pede cartão novo.
- **Quem não tem cartão**: a recepção recebe no balcão e pede o cartão. Contrato que termina
  antes do próximo vencimento precisa de **renovação**; sem ela não há o que cobrar.
- **Cortesias e bolsas**: confirme a lista com a academia antes de assumir.
- **Arquivar a Pacto** só quando a recepção e o financeiro pararam de lançar lá. Fica nas
  Integrações da academia, e uma pessoa faz. É o que libera a baixa das parcelas antigas no
  OctaGym; o que for lançado na Pacto depois disso não chega mais.

## Os motivos de revisão mais comuns

| Motivo | O que fazer |
|---|---|
| `missing_card` (sem cartão) | O cartão não chegou ao cofre de destino. Confira a reconciliação do cofre no cockpit; quem não tem cartão migrável recebe o link que só salva o cartão. Normalmente é o maior grupo. |
| `unverified_amount` (valor em conferência) | O valor é de tabela ou diverge da última parcela da origem. **Preço é da academia**: confirme com ela e registre no diálogo de revisão do cockpit. |
| `origin_cancelled` | A origem cancelou antes da virada. O normal é excluir da virada: virar criaria cobrança para quem saiu. |
| `unverified_billing_date` / `missing_billing_date` | Rode "Resolver dias" no cockpit. |

**Olhe o vencimento.** Contrato pronto com vencimento amanhã que não entra em lote vira
ciclo órfão: a origem não cobra mais e o OctaGym ainda não cobra. A prévia do
`create_cutover_batches` mostra a primeira data de cada onda; comece pela mais próxima.

## Leitura dos achados

| Achado | Gravidade | O que significa |
|---|---|---|
| Cobrança recorrente da FyPay desligada | `blocker` | Nenhum lote da FyPay ativa. Mande o link de `request_fypay_recurring`; uma pessoa liga. |
| Alunos que serão barrados ao ativar | `attention` | Devem parcela vencida na origem. Avise a academia antes do primeiro lote. |
| Contratos vivos sem ninguém cobrando | `blocker` | Dinheiro que não entra. O `detail` traz o MRR. |
| Parcelas ainda armadas na origem, com a origem dada como desligada | `blocker` | **Risco de cobrança em dobro.** Pare e confira com o sistema anterior antes de qualquer lote novo. |
| Pagos em dobro aguardando conferência | `blocker` | Alguém pagou no balcão e a adquirente também capturou. Conferência e estorno são na tela, com pessoa. |
| Contratos com falha na virada | `blocker` | Lote que não completou; ver o lote no cockpit. |
| Em revisão | `attention` | Decisão por contrato. Agrupe por motivo no cockpit e leve à academia quando o motivo for dela (preço, cancelamento). |
| Prontos para virar | `attention` | Montar ou andar lote. |
| Ciclo órfão | `attention` | A origem deixou de cobrar e o OctaGym ainda não cobrou aquele ciclo. Tem fila e cobrador próprios no cockpit. |
| Cancelamentos feitos na origem depois da virada | `attention` | Alguém cancelou lá depois que viramos: o contrato aqui precisa de decisão. |
| Origem sem leitura | aviso | Cancelamento feito na origem **não chega aqui** enquanto a leitura estiver parada. |

## Antes de cada passo de dinheiro, pergunte

- A origem ainda está debitando? (Se sim, **não ative**: o aluno paga duas vezes.)
- Os contratos do lote têm cartão no cofre de destino e valor conferido?
- A academia sabe que a próxima cobrança sai pelo OctaGym, e em que data?

Sem resposta clara para as três, o próximo passo é perguntar, não clicar.
