# Plugins OctaGym

Marketplace público de plugins do Claude Code para a equipe da Octalab. Este repositório
tem **só** os plugins — o código do OctaGym fica no monorepo, e quem implanta não precisa
de acesso a ele.

| Plugin | Para quem |
|---|---|
| `octagym-implantacao` | Implantadores: catraca, planos e cobrança, virada dos cartões e o plano da implantação. |

## Instalar (Claude Code, inclusive a aba Code do app desktop)

Não precisa de conta no GitHub. Para usar as ferramentas, o conector pede login com a
conta OctaGym da equipe (com segundo fator) e permissão de implantação.

```
/plugin marketplace add Pactogym/octagym-plugins
/plugin install octagym-implantacao@octagym
```

Na primeira vez, autorize o conector `octagym-ops` (o login é a sua conta OctaGym). Ele
só responde para quem tem `platform.implementations.read` e só alcança as Empresas dos
projetos de implantação em que você está.

Para atualizar: `/plugin marketplace update octagym`.

## Manutenção

A fonte é `plugins/` no monorepo `Pactogym/octagym`. Mudou lá e foi para a `main`:
copie a pasta para cá, suba a `version` do `plugin.json` e faça o push. Não edite aqui
direto — a próxima cópia apaga.
