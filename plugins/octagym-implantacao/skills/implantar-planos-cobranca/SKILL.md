---
name: implantar-planos-cobranca
description: Confere se os planos e a cobrança de uma academia em implantação estão prontos para vender — adquirente cobrando, contrato vinculado a cada plano, fidelidade com multa de cancelamento, reajuste anual, multa e juros por atraso, preço e publicação no site. Use quando a auditoria apontar problema em plans_billing, ou quando o implantador perguntar "os planos estão certos?", "esse plano tem multa?", "a cobrança está configurada?".
---

# Planos e cobrança na implantação

O plano está pronto quando **a matrícula sai com o contrato certo, com a multa e a
fidelidade escritas, e a primeira mensalidade cobra no cartão**. Plano "cadastrado"
não é pronto.

## Ferramenta

`audit_implementation_readiness(project_id, areas: ["plans_billing"])`. Ela confere os
planos de **assinatura** ativos para aluno (sem plano interno, evento e diária).

## O que cada achado quer dizer, e a pergunta à academia

| Achado | Efeito | O que fazer |
|---|---|---|
| Nenhuma adquirente / "X ainda não cobra" (`blocker`) | Cartão recorrente não cobra; a matrícula fica esperando pagamento. | O `detail` diz por quê (cadastro em análise, credencial recusada, não conectada). Configurações › Pagamentos. Se a academia cobra por outra adquirente que ainda não aparece, confirme qual. |
| Plano sem contrato (`blocker` se publicado) | A matrícula sai sem contrato para assinar: sem multa, sem fidelidade, sem prova. | Vincular o modelo de contrato no plano. **Não basta outro plano ter contrato** — é plano a plano. |
| Fidelidade sem multa | Quem sai antes da fidelidade não paga nada. | Perguntar: "a fidelidade de 12 meses é sem multa mesmo?". Às vezes é de propósito (plano promocional). |
| Plano anual sem reajuste | O preço nunca sobe sozinho. O reajuste nasce desligado por decisão de produto. | Perguntar qual índice (IPCA, IGP-M, nenhum). Não ligue por conta própria. |
| Preço zero | Pode ser cortesia de propósito (parceria, sócio) ou erro. | Confirmar. Cortesia de verdade vende-se como cortesia, não como plano de R$ 0 à venda. |
| Nenhum plano publicado | O aluno só compra no balcão; site e app não vendem nada. | Confirmar se a academia quer venda online já na abertura. |
| Multa e juros por atraso desligados | Mensalidade atrasada não acrescenta nada. | Confirmar a política: percentual de multa, juros ao mês e dias de carência. |

## O que você não decide

Preço, percentual de multa, índice de reajuste e se um plano é cortesia são **da
academia**. Você aponta, explica o efeito e registra a resposta. Mudança de preço em
plano que já tem alunos é ainda mais séria: a vigência é da oferta, e não se duplica
plano para mudar prazo. Leve para a tela com quem decide.

## Antes de dizer "pronto"

Peça ao implantador para fazer **uma matrícula de teste completa** com um plano
recorrente publicado: o contrato aparece para assinar, a primeira cobrança passa (ou
fica no balcão, se for a regra), a catraca libera o aluno. Só isso prova o caminho
inteiro.
