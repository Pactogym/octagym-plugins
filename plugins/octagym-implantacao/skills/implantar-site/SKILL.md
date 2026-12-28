---
name: implantar-site
description: Cria, refaz e publica o site de uma academia em implantação no OctaGym — páginas, tema, imagens, SEO e domínio — pelas mesmas ferramentas de site do sistema, com prévia e confirmação antes de publicar. Use quando o chamado ou o implantador pedir "fazer o site da academia", "refazer o site", "migrar o site antigo", "colocar o domínio", "trocar fotos/textos do site", ou quando a auditoria apontar site não publicado.
---

# Site da academia na implantação

O site está pronto quando **está publicado no domínio da academia, com os planos e o
contato certos, e a academia viu e aprovou**. Página bonita em rascunho não é pronto.

> Antes de gravar qualquer coisa, confira em nome de quem o conector está: skill `implantar`,
> §"Antes de tudo". Login de outra pessoa ou de equipe: pare.

## Antes de começar: entrar na Empresa

As ferramentas de site agem na Empresa da **sessão aberta no console**:
Admin › Implantações › (projeto) › **Entrar na academia** (abre em acesso total, com
o segundo fator). Sem essa sessão, ou com ela vencida (até 2 h ociosas), toda ferramenta
de site responde pedindo para entrar — peça ao implantador para abrir e tente de novo.
O conector **não** prolonga a sessão; ela é renovada usando o console.

Confirme sempre em qual Empresa a sessão está antes de gravar (o nome vem no erro ou em
`list_portal_sites`). Uma sessão por vez: entrar em outra Empresa fecha a anterior.

## Ferramentas (conector `octagym-ops`)

As mesmas do sistema, com os mesmos nomes. **Comece sempre por
`get_portal_site_playbook`**: é o guia do site (blocos vivos, regras de publicação,
receitas de página, direção de arte e a revisão antes da prévia), o mesmo que o
conector da academia usa. As principais:

| Para | Ferramenta |
|---|---|
| Guia do site | `get_portal_site_playbook` |
| Ver o que existe | `list_portal_sites`, `list_portal_pages`, `get_portal_page`, `get_portal_settings`, `get_portal_theme` |
| Saber quais blocos existem | `get_portal_components` |
| Criar o site | `create_portal_site` (ou `get_portal_network_models` + `manage_portal_network_model` se a academia é de rede com modelo) |
| Montar páginas | `create_portal_page`, `update_portal_page`, `patch_portal_page`, `update_portal_page_settings` |
| Visual | `update_portal_theme`, `update_portal_branding`, `upload_portal_image`, `upload_portal_video` |
| Conferir | `check_portal_site` |
| Publicar | `publish_portal_page`, `publish_portal_site`, `activate_portal_site` |
| Voltar atrás | `list_portal_page_versions`, `rollback_portal_page`, `unpublish_portal_page` |
| Domínio | `add_portal_domain`, `verify_portal_domain`, `get_portal_domain` |

Toda escrita começa em `dry_run`. Mostre o que vai mudar e só repita com
`dry_run=false` depois do "sim".

## Regras que vieram dos chamados

1. **A referência é fonte, não molde.** Do site antigo (ou do que a academia mandar)
   saem fatos (endereço, horário, modalidades, contato) e marca (logo, cores, fotos).
   O layout é novo, desenhado pelas boas práticas abaixo — tem de ficar **melhor** que
   a referência, nunca uma cópia. A academia troca de plataforma para ganhar isso.
2. **Não invente texto.** Depoimento, número ("+500 alunos"), prêmio, diferencial,
   preço: só o que a academia deu ou o que está no site antigo. Faltou? Pergunte. Se as
   fontes se contradizem, pergunte qual vale.
3. **Foto que a academia mandou pode ser usada**, inclusive com alunos — não pergunte de
   novo. Foto de banco de imagem só se a academia pedir.
4. **Planos e preços vêm do sistema**, nunca digitados no texto: use o bloco de planos.
   Plano sem preço ou não publicado é decisão da academia — aponte, não resolva.
5. **Hero com imagem ao lado** usa as chaves `imageUrl` e `imageAlt` (e
   `mobilePosition`). O catálogo cita `url`/`alt`, mas o bloco não lê essas, e o
   validador não acusa: a imagem simplesmente não aparece. Confira no navegador.
6. **Prévia → aprovação → publicar.** Monte em rascunho, rode `check_portal_site`,
   mande o link de prévia ao implantador/academia e só publique com o "sim".
7. **Domínio por último**, depois do site publicado no endereço da plataforma. O DNS é
   da academia: passe os registros que `add_portal_domain` devolver e verifique com
   `verify_portal_domain` quando ela disser que configurou.

## Direção de design

O site segue as boas práticas de UI e UX do guia (`get_portal_site_playbook`, seção
"Direção de arte"). Em resumo, o que mais pesa:

- **Ideia central**: uma frase com o que diferencia a academia, tirada de um fato real.
  Ela vira o título do Hero e uma seção-assinatura. Sem ela, o site vira template.
- **Tema antes dos blocos**: cores da marca e no máximo duas fontes no tema; a cor da
  marca só em botão e destaque (60-30-10); contraste AA.
- **Hierarquia**: em 3 segundos o visitante sabe o que é, por que ali e o que fazer.
  Um CTA principal por seção, levando a planos ou WhatsApp.
- **Celular primeiro**: quem chega pelo Instagram está no celular.
- **Sem cara de template**: nada de cards vagos ("Qualidade", "Excelência"), ícone em
  tudo, emoji em título ou frase inflada. Fato concreto no lugar.

**Sempre com os blocos do OctaGym (Puck).** Dado vivo (planos, aulas, equipe,
formulário, WhatsApp) só pelo bloco próprio. Uma seção visual fora do padrão pode usar
o bloco de HTML customizado, com estilo inline — nunca para planos, aulas ou formulário,
e nunca código de fora do OctaGym.

Se o Claude do implantador tiver uma skill de design instalada (por exemplo
`frontend-design`), use-a para propor a direção visual e criticar a prévia — sempre
dentro dos blocos e das regras deste guia.

**Antes de mostrar a prévia**, faça a revisão do guia ("Revisão antes de mostrar a
prévia") no celular e no computador, e corrija antes de mandar à academia.

## Ordem sugerida

1. Ler o que já existe (`list_portal_sites`, `list_portal_pages`). Site da rede?
   Use o modelo da franqueadora antes de criar do zero.
2. Juntar fontes: site antigo, Instagram, fotos enviadas, planos no sistema.
3. Ler o guia (`get_portal_site_playbook`), escrever a ideia central e mostrar a direção
   em 3 linhas ao implantador antes de montar.
4. Tema (cores e fontes da marca) → home → páginas de planos, modalidades, contato.
5. `check_portal_site` e a revisão do guia; corrigir o que apontarem.
6. Prévia para aprovação → publicar → domínio.
7. Registrar no plano da implantação o que travou (`record_implementation_issue`), se
   algo custou tempo.

## O que você não decide

Preço, plano à venda, texto institucional que a academia não deu, e trocar o domínio
de um site que já está no ar. Pergunte.
