---
name: implantar-virada-cartoes
description: Acompanha a virada da cobrança de uma academia que vem de outro sistema (Pacto, EVO, Next Fit) — cartões migrados, contratos em revisão, lotes, contratos sem cobrador, ciclo órfão, pago em dobro e o desligamento da cobrança na origem — e diz ao implantador o próximo passo seguro. Use quando a auditoria apontar problema em card_cutover, ou quando o implantador falar em "virada", "virar os cartões", "migrar os cartões", "lote", "desligar a Pacto/EVO", "ciclo órfão".
---

# Virada dos cartões

A virada é o momento em que **quem cobra o aluno deixa de ser o sistema anterior e passa
a ser o OctaGym**. É a parte mais arriscada da implantação: o erro aparece como **aluno
cobrado duas vezes** ou **aluno que ninguém cobra** — e só na primeira cobrança.

## Regra de ouro

**Você diagnostica e explica; quem ativa lote e desliga a origem é uma pessoa, na tela
do cockpit (Admin › Implantação › Execução › Virada da cobrança), com o nome dela.**
Nunca ofereça atalho para esses dois passos. Mesmo com o implantador pedindo, a
resposta é o caminho na tela e o que conferir antes.

## Ferramentas (conector `octagym-ops`)

- `audit_implementation_readiness(project_id, areas: ["card_cutover"])` — o resumo: estado
  da origem, fila por situação, lotes em andamento, cobertura (o que ficou sem cobrador),
  cancelamentos feitos na origem depois da virada e ciclos pagos em dobro.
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

O conector **para em montar**. Preparar cria a assinatura na adquirente; aprovar, ativar
e desligar a origem põem cobrança no ar. Esses passos não existem como tool, de
propósito.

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
4. **Lotes** de até 50 contratos, na ordem do vencimento: simular → preparar → aprovar →
   ativar. Prontos sem lote = trabalho parado.
5. **Desligar a cobrança na origem** — registrado no cockpit. Na Pacto o próprio registro
   tenta desligar pela API; se a Pacto recusar, alguém desliga por fora e registra assim.
6. **Depois de ativar, alguém olha.** A vigia confere se a cobrança nova nasceu e se a
   origem parou mesmo.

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
