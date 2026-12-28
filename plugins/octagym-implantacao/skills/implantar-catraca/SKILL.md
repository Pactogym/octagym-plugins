---
name: implantar-catraca
description: Põe a catraca de uma academia em implantação para funcionar no OctaGym e prova que funciona — Conector no computador da recepção, cadastro do equipamento, homologação (Topdata), cadastros enviados, teste de entrada E saída com aluno real, e leitura das negações. Use quando a auditoria de implantação apontar catraca sem sinal, não testada, sem cadastros ou com muita negação, ou quando o implantador disser "a catraca não abre", "não reconhece", "gira livre", "instalaram a catraca hoje".
---

# Catraca na implantação

A catraca está pronta quando **o aluno com direito passa, o sem direito é barrado, e as
duas coisas aparecem no OctaGym** — entrada e saída. "Conectou" não é pronto.

> Antes de gravar qualquer coisa, confira em nome de quem o conector está: skill `implantar`,
> §"Antes de tudo". Login de outra pessoa ou de equipe: pare.

## Ferramentas (conector `octagym-ops`)

- `audit_implementation_readiness(project_id, areas: ["access"])` — por catraca: sinal,
  último teste, cadastros enviados, liberação livre, passagens e % de negação em 24 h
  com os motivos.
- `get_connector_status(team_id, store_id?)` — o computador do Conector: online, versão,
  perfil de rede, firewall.
- `get_connector_device(team_id, device_id)` — o equipamento como o Conector o lê.
- `get_connector_task_runs` / `get_connector_operation` — o que o Conector executou.
- **Escrita (só com "sim" do implantador, e exige `platform.support.manage`):**
  `run_connector_network_probe` (testa do computador a porta de cada equipamento, não
  muda nada), `run_connector_repair` (`repair_firewall`, `set_network_private`,
  `restart`) e `run_connector_device_repair` (`configure_topdata_inner`,
  `controlid_disable_ntp`, `integrafacil_require_recognition`, `hikvision_reboot`).
  São reparos de uma lista fechada; nada fora dela.

## Ordem do diagnóstico

Vá do computador para o equipamento e só depois para o aluno:

1. **Computador do Conector** (`get_connector_status`). Offline → está ligado? Dorme?
   (o computador do Conector **não pode dormir**). Rede marcada como **Pública** no
   Windows bloqueia o equipamento → `set_network_private`. Firewall → `repair_firewall`.
2. **Rede até o equipamento** → `run_connector_network_probe`. Porta fechada é IP
   errado, cabo ou equipamento desligado. **IP do cadastro diferente do IP que bate no
   Conector** (ex.: leitor .53 cadastrado como .51) — o passo "Conectar" do cadastro
   mostra o IP recusado e oferece trocar.
3. **Equipamento** (`get_connector_device`): teste, homologação, erro de configuração
   (`webhook_config_error`, `access_schedule_error`).
4. **Cadastros no equipamento**: "Cadastros ainda não enviados" quer dizer que rosto e
   cartão não reconhecem ninguém. Catraca adicionada depois nasce com a lista vazia e o
   aluno nem aparece como negado.
5. **Teste com aluno real**: um aluno ativo entra **e** sai; um aluno sem direito tenta
   e é barrado. Confira as duas passagens no log de acesso.

## Armadilhas por fabricante (aprendidas em implantação)

- **Topdata (Inner):**
  - Trocar o **lado da entrada** ou o acionamento e regravar com
    `configure_topdata_inner` **só vale depois de desligar e ligar a energia da
    catraca**. A gravação responde ok e a releitura bate, mas o giro físico só muda no
    boot (caso real: as duas giravam livre para entrar e travavam para sair).
  - O passo "testes" da homologação **não detecta entrada livre**. Faça o teste do braço
    nos dois sentidos depois de cada mudança.
  - "Credencial incompatível" em massa nas negações = o leitor manda um tipo de
    credencial que o cadastro não usa (cartão × biometria × QR). Confira o modo de
    identificação da Inner antes de culpar o aluno.
  - A homologação tem um lugar só: o painel de homologação Topdata no cadastro do
    dispositivo.
- **Hikvision:** "reconhece mas não abre" → a resposta está no evento do equipamento,
  não no log da aplicação; host de notificação com IP velho faz o evento nunca chegar.
- **Control iD:** o `monitor.path` é prefixo; NTP brigando com o relógio →
  `controlid_disable_ntp`.
- **Liberação livre** ligada = qualquer pessoa passa. Nunca abra a academia com ela
  ligada sem a academia saber.

## Quando parar e escalar

Equipamento que não responde depois de energia, cabo e IP conferidos; firmware que
recusa a configuração repetidamente; negação alta sem motivo claro. Registre o
problema na implantação (Admin › Implantação › Problemas) com o que já foi tentado e
abra chamado para o time técnico. Não "libere a catraca" para resolver: isso esconde o
defeito e deixa entrar quem não pagou.
