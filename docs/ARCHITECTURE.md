# Architecture / Arquitetura

## English

`ai-management-center.owl` is a single OWL face:

- A direct Python source queries the local OpenCode API every 2 seconds for active sessions and tool interactions.
- `file(...)` watches the bridge snapshot as a fallback for near-real-time UI updates.
- A local `cmd(...)` query reads OpenCode SQLite every 10 seconds for historical aggregates.
- OWL state stores the selected tab, model, network focus and overview card detail.
- `Canvas` renders the agent-office and token charts using theme colors.
- All interactive navigation stays inside the face; the launcher owns page placement.

The dashboard is observational. It does not send prompts, interrupt sessions or approve tool calls. Those operations remain in the existing AI command center panel.

## Português do Brasil

`ai-management-center.owl` é uma única face OWL:

- Uma fonte Python consulta a API local do OpenCode a cada 2 segundos para sessões ativas e interações de ferramentas.
- `file(...)` observa o snapshot da ponte como fallback de atualização quase em tempo real.
- Uma consulta local `cmd(...)` lê o SQLite do OpenCode a cada 10 segundos para os agregados históricos.
- O estado OWL guarda aba selecionada, modelo, foco da rede e detalhe dos cards.
- `Canvas` desenha o escritório de agentes e os gráficos de tokens usando as cores do tema.
- Toda a navegação interativa permanece na face; o launcher controla a posição da página.

O dashboard é observacional. Ele não envia prompts, interrompe sessões nem aprova chamadas de ferramentas. Essas operações permanecem no painel AI command center existente.
