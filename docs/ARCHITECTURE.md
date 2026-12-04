# Architecture / Arquitetura

## English

`ai-management-center.owl` is a single OWL face:

- All sensitive sources start disabled; Settings permissions separately gate OpenCode, Linux telemetry, public exchange rates and each provider API.
- A persistent home-screen master switch pauses gateable sources and clears derived histories without changing individual consent choices. Native `android.network` is the documented exception: it continues sampling while the face is visible.
- With OpenCode consent, a Python source queries only active sessions and limited ancestor/tool context from the loopback API; tool events are ordered by timestamps.
- The Network graph includes active sessions plus only required coordinator ancestors. Completed sessions are filtered; a capped, recent bridge snapshot is fallback.
- With OpenCode consent, fixed read-only SQLite queries collect only the last 30 days of aggregates.
- Linux CPU/process/memory/swap/filesystem commands run only with separate Linux telemetry consent; RAM is derived from `/proc/meminfo`. Android battery JSON is read through the launcher CLI only behind a separate explicit opt-in and the master switch. `android.network` provides device-wide byte counters; a separate consent gates rate calculation, volatile history and display, but OWL cannot stop native sampling while the face is visible. Other Android sources and installed-agent catalog access are absent.
- OWL state stores explicit local/provider permissions, selected tab/model/network focus and the currently expanded metric detail.
- `Canvas` renders the coordinator → orchestration → active agent/model → tool workflow, execution trace, task tree and token charts using theme colors.
- All interactive navigation stays inside the face; the launcher owns page placement.

The dashboard is observational. It does not send prompts, interrupt sessions or approve tool calls. Those operations remain in the existing AI command center panel.

## Português do Brasil

`ai-management-center.owl` é uma única face OWL:

- Todas as fontes sensíveis começam desligadas; Configurações controla separadamente OpenCode, telemetria Linux, cotações públicas e cada API de provedor.
- Um controle mestre persistente pausa fontes condicionáveis e apaga históricos derivados sem alterar consentimentos individuais. `android.network` nativo é a exceção documentada: continua sendo amostrado enquanto a face está visível.
- Com consentimento OpenCode, Python consulta somente sessões ativas e contexto limitado de ancestrais/ferramentas na API loopback; eventos são ordenados pelos horários.
- A Rede inclui sessões ativas e apenas ancestrais coordenadores necessários. Sessões encerradas são filtradas; snapshot recente e limitado da ponte é fallback.
- Com consentimento OpenCode, consultas SQLite fixas e somente leitura coletam agregados dos últimos 30 dias.
- Com consentimento separado, comandos Linux leem CPU/processos/memória/swap/sistema de arquivos; RAM vem de `/proc/meminfo`. O JSON da bateria Android é lido pela CLI do launcher somente atrás de consentimento próprio e do botão mestre. `android.network` fornece contadores de bytes de todo o dispositivo; consentimento separado condiciona cálculo das velocidades, histórico volátil e exibição, mas o OWL não consegue interromper a amostragem nativa enquanto a face está visível. Outras fontes Android e catálogo de agentes instalados não são coletados.
- O estado OWL guarda permissões locais explícitas, permissões por provedor, aba/modelo selecionados, foco da rede e detalhe de métrica aberto.
- `Canvas` desenha o fluxo coordenador → orquestração → agentes/modelos ativos → ferramentas, o rastro, a árvore de tarefas e gráficos de tokens com as cores do tema.
- Toda a navegação interativa permanece na face; o launcher controla a posição da página.

O dashboard é observacional. Ele não envia prompts, interrompe sessões nem aprova chamadas de ferramentas. Essas operações permanecem no painel AI command center existente.
