# Architecture / Arquitetura

## English

`ai-management-center.owl` is a single OWL face:

- A direct Python source queries the local OpenCode API every 2 seconds for active sessions and tool interactions.
- `file(...)` watches the bridge snapshot as a fallback for near-real-time UI updates.
- A local `cmd(...)` query reads OpenCode SQLite every 10 seconds for historical aggregates.
- Linux CPU, process, RAM/swap, filesystem and thermal-zone probes, plus Android system/network/battery sources, refresh at 2-second intervals.
- OWL state stores the selected tab/model/network focus and the currently expanded metric detail.
- `Canvas` renders the agent-office and token charts using theme colors.
- All interactive navigation stays inside the face; the launcher owns page placement.

The dashboard is observational. It does not send prompts, interrupt sessions or approve tool calls. Those operations remain in the existing AI command center panel.

## Português do Brasil

`ai-management-center.owl` é uma única face OWL:

- Uma fonte Python consulta a API local do OpenCode a cada 2 segundos para sessões ativas e interações de ferramentas.
- `file(...)` observa o snapshot da ponte como fallback de atualização quase em tempo real.
- Uma consulta local `cmd(...)` lê o SQLite do OpenCode a cada 10 segundos para os agregados históricos.
- Leituras de CPU, processos, RAM/swap, sistema de arquivos e sensores térmicos do Linux, além das fontes Android de sistema/rede/bateria, atualizam a cada 2 segundos.
- O estado OWL guarda aba/modelo selecionados, foco da rede e o detalhe de métrica aberto.
- `Canvas` desenha o escritório de agentes e os gráficos de tokens usando as cores do tema.
- Toda a navegação interativa permanece na face; o launcher controla a posição da página.

O dashboard é observacional. Ele não envia prompts, interrompe sessões nem aprova chamadas de ferramentas. Essas operações permanecem no painel AI command center existente.
