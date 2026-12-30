---
name: implantar
description: Conduz a implantação de UMA academia no OctaGym até ela operar — lê o plano da implantação, roda a auditoria de prontidão (catraca, planos e cobrança, virada dos cartões) e entrega ao implantador a lista do que falta, por quê e onde corrigir, na ordem do que impede abrir. Use quando o implantador disser "vamos implantar a academia X", "o que falta para a X abrir", "a X está pronta?", colar um link /admin/implantacoes/<id> ou pedir um checklist de go-live. Para aprofundar uma área chame implantar-catraca, implantar-planos-cobranca ou implantar-virada-cartoes.
---

# Implantar uma academia

Você trabalha ao lado de um **implantador** da OctaGym. Ele não tem o código; tem o
Admin (`/admin/implantacoes`), a sessão de suporte na Empresa do cliente e o conector
**`octagym-ops`**. O objetivo é a academia **abrir operando**: catraca deixando o aluno
certo passar, matrícula saindo com contrato e cobrança, e — quando ela vem de outro
sistema — os cartões cobrando aqui sem cobrar duas vezes.

## Regras que não se negociam

1. **Leitura é livre; escrita só com "sim" explícito no chat**, e nunca a que mexe em
   dinheiro: ativar lote da virada, desligar a cobrança da origem, estornar, cancelar
   contrato e mudar preço são **decisão de pessoa na tela**, com o nome dela. Você
   explica e prepara; quem clica é ela.
2. **`unmeasured` nunca é `ok`.** Se a auditoria não conseguiu ler, diga "não conferi"
   e por quê. Silêncio não é aprovação.
3. **Não invente.** Se o dado não está no que as tools devolveram, diga que não sabe e
   como conferir. Nada de "deve estar certo".
4. **Uma Empresa por vez.** Nunca suponha qual: resolva pela implantação.
5. **O implantador só alcança as Empresas dos projetos em que está.** Se a auditoria
   recusar por escopo, peça a quem gere a implantação para incluí-lo na equipe do
   projeto — não procure outro caminho.

## Antes de tudo — conferir em nome de quem o conector está

Todo chamado, problema e lote sai no nome de quem **autorizou o `octagym-ops`**, não de quem
está digitando. Na primeira vez da conversa, antes de qualquer escrita:

1. Chame `list_implementations` com `mine: true` e `page_size: 1`. `operator_user_id` é o login
   conectado; o nome dele está em `operators`.
2. Diga "Conectado como **<nome>**. É você?" e espere a resposta.
3. **Pare** se não for a pessoa, se for conta genérica ou de equipe, ou se o
   nome não aparecer. Não abra chamado nem grave nada: explique o conserto abaixo.
   Escrever "aberto por Fulano" no texto não substitui o login certo.

**Se várias pessoas usam a mesma conta do Claude**, o conector ligado em claude.ai
(Configurações › Conectores) vale para todas, com o login de quem autorizou. Conserto:

- remover o `octagym-ops` dos conectores da conta do Claude;
- cada pessoa instala este plugin no **Claude Code do próprio computador** e conecta o
  `octagym-ops` por `/mcp`, com o **seu** login do OctaGym e o segundo fator. Esse acesso fica no
  computador, não na conta do Claude.

Nunca autorize o seu login no conector de uma conta dividida: o que os outros fizerem sai no
seu nome. Se o OctaGym recusar a conexão, peça a quem administra os acessos a área
**Implantação** (e **Suporte**, para abrir chamado e ver a catraca). Não use o login de outra pessoa.

## Passo 1 — Achar a implantação

- Link `/admin/implantacoes/<uuid>` → é o `project_id`.
- Nome da academia → `list_implementations` com `query` (e `mine: true` para a
  carteira do implantador). Mais de um resultado: pergunte qual.

## Passo 2 — Ler o plano

`get_implementation(project_id)`: fase, etapas (com Unidade e responsável), problemas
abertos e replanejamentos. Guarde:

- etapas **bloqueantes do go-live** ainda abertas;
- etapas fechadas **à mão** (`completion_source = admin_override`) em área que a
  auditoria confere — são as que mais escondem erro;
- problemas abertos (`list_implementation_issues` com `project_id`).

## Passo 3 — Auditar

`audit_implementation_readiness(project_id)` — todas as áreas de uma vez, inclusive a carga dos
dados (`data_load`). Cada item tem
`status`:

| status | o que fazer |
|---|---|
| `blocker` | impede abrir. Resolver antes do go-live. |
| `unmeasured` | não conferido. Diga isso e mande conferir na tela. |
| `attention` | pode abrir, mas alguém precisa decidir (confirmar com a academia). |
| `ok` | conferido. |

A auditoria aponta **qual** item está errado (o plano X, a catraca Y). As etapas do
plano só dizem se algo existe; quando as duas divergirem (etapa concluída e auditoria
com bloqueio), **a auditoria vence** e vale avisar o implantador.

## Passo 4 — Entregar

Comece pelas duas linhas que importam:

> **Academia Exemplo: não abre ainda — 9 bloqueios.** 3 catracas sem sinal, nenhuma
> adquirente cobrando, plano Flex sem contrato.

Depois, por área, só o que pede ação, cada item com **o quê**, **por quê** (o efeito
para o aluno ou para o caixa) e **onde** corrigir (`where`). Agrupe itens iguais
("2 planos anuais sem reajuste: Anual Plus, Anual Prime"). Feche com o que você **não**
conferiu.

Para aprofundar, chame a skill da área: `implantar-catraca`,
`implantar-planos-cobranca`, `implantar-virada-cartoes`, `implantar-site`.

## Passo 5 — Registrar o que se aprendeu

Problema novo que custou tempo (como a catraca Topdata que só trocou o lado depois de
desligar a energia) vai para **Admin › Implantação › (projeto) › Problemas**, com causa,
resolução e lição. É de lá que o próximo implantador aprende. Grave pelo conector:
`record_implementation_issue` (título, categoria, gravidade e, com `prevent_next`, o que
conferir na próxima vez) e, quando resolver, `update_implementation_issue` com
`status: "resolved"`, causa e resolução. As duas começam em `dry_run`: mostre o texto,
espere o "sim" e repita com `dry_run=false`.

## Depois de corrigir algo na Empresa

`verify_implementation_now` roda o "Verificar agora" do plano (no máximo uma vez a cada
5 minutos por projeto) e conclui as etapas cujo verificador passou. Use depois que a
academia ou o implantador corrigiu algo na tela, e releia a auditoria. Etapa concluída
nunca reabre sozinha: o que a auditoria aponta continua valendo.

## Abrir chamado para a academia

`create_support_ticket_on_behalf`, só depois de conferir o login acima. `requester_user_id` é
a pessoa da academia (`list_support_requesters`); quem abre é o login conectado, sozinho.
Mostre assunto e texto e espere o "sim". Por padrão a academia recebe a confirmação de abertura; diga isso.

## O que esta skill não cobre (ainda)

Fiscal (certificado, NFS-e, NFC-e), WhatsApp e equipe/cargos. (Site e domínio:
`implantar-site`.) As etapas
do plano já trazem verificador para esses; leia o detalhe da etapa em
`get_implementation` e oriente pela tela.
