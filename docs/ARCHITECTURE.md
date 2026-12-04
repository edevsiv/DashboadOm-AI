# Architecture / Arquitetura

## English

`ai-management-center.owl` is a single OWL face:

- A direct Python source queries the local OpenCode API every 2 seconds for active sessions, parent context and tool interactions; tool events are ordered by tool timestamps.
- The Network graph includes active sessions plus only the required coordinator ancestors. Completed sessions are filtered out; recent bridge snapshots are a fallback, while stale snapshots are ignored.
- A local `cmd(...)` query reads OpenCode SQLite every 10 seconds for historical aggregates.
- Linux CPU, process, RAM/swap, filesystem and thermal-zone probes, plus Android system/network/battery sources, refresh at 2-second intervals.
- OWL state stores the selected tab/model/network focus and the currently expanded metric detail.
- `Canvas` renders the coordinator → orchestration → active agent/model → tool workflow, execution trace, task tree and token charts using theme colors.
- All interactive navigation stays inside the face; the launcher owns page placement.

The dashboard is observational. It does not send prompts, interrupt sessions or approve tool calls. Those operations remain in the existing AI command center panel.

## Português do Brasil

`ai-management-center.owl` é uma única face OWL:

- Uma fonte Python consulta a API local do OpenCode a cada 2 segundos para sessões ativas, contexto dos pais e interações de ferramentas; os eventos são ordenados pelos horários das ferramentas.
- O gráfico Rede inclui sessões ativas e somente os ancestrais coordenadores necessários. Sessões encerradas são filtradas; snapshots recentes da ponte servem de fallback e snapshots antigos são ignorados.
- Uma consulta local `cmd(...)` lê o SQLite do OpenCode a cada 10 segundos para os agregados históricos.
- Leituras de CPU, processos, RAM/swap, sistema de arquivos e sensores térmicos do Linux, além das fontes Android de sistema/rede/bateria, atualizam a cada 2 segundos.
- O estado OWL guarda aba/modelo selecionados, foco da rede e o detalhe de métrica aberto.
- `Canvas` desenha o fluxo coordenador → orquestração → agentes/modelos ativos → ferramentas, o rastro, a árvore de tarefas e gráficos de tokens com as cores do tema.
- Toda a navegação interativa permanece na face; o launcher controla a posição da página.

O dashboard é observacional. Ele não envia prompts, interrompe sessões nem aprova chamadas de ferramentas. Essas operações permanecem no painel AI command center existente.
