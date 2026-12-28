# Plugin de implantação OctaGym

Skills para quem implanta academias **sem acesso ao código**. Tudo passa pelo conector
operacional `octagym-ops` (`/api/mcp/ops/v1`), que já autentica a equipe interna e
recorta a auditoria às Empresas dos projetos de implantação de cada pessoa.

**Cada pessoa conecta com o próprio login**, pelo Claude Code do seu computador (`/mcp`). O que é
gravado sai no nome desse login. Não ligue o `octagym-ops` nos conectores de uma conta do Claude
dividida: ali a conexão é da conta, e todos agem como quem autorizou.

| Skill | Para quê |
|---|---|
| `implantar` | Orquestrador: acha a implantação, lê o plano, roda a auditoria e entrega o que falta. |
| `implantar-catraca` | Conector, equipamento, homologação, cadastros e teste de passagem. |
| `implantar-planos-cobranca` | Adquirente, contrato por plano, multa, fidelidade, reajuste, atraso. |
| `implantar-virada-cartoes` | Virada da cobrança vinda de Pacto/EVO/Next Fit, sem cobrar em dobro. |
| `implantar-site` | Site da academia: páginas, tema, imagens, publicação e domínio (com a sessão do console). |

A tool que sustenta as três áreas é `audit_implementation_readiness`
(`apps/app/src/lib/mcp-ops/implementation-audit-service.ts`). Conferência objetiva nova
entra **lá** (código e teste), nunca só no texto da skill.

Instalação: veja o README da raiz deste repositório.
