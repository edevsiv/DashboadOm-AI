# Validation / Validação

The published screenshots were generated from live OWL previews:

```bash
owl-check ai-management-center.owl
```

Validated states:

- Overview and overview-card details
- Agents
- Models and selected-model detail
- Agent network focus modes
- Coordinator, active agent/model cards, execution trace and active task tree
- Spending overview
- Spending filtered by model
- Settings overlay: polling interval, energy saver, currency, provider-key forms, language, chart range/filter reset and restore defaults
- Expanded token-history overlay: model selector, 7/10/15/30-day range and daily chart
- System detail expansions: memory, CPU/per-core and top processes, swap, storage, network, battery and process list

The face compiles with `owl-check`; live local probes can occasionally exceed the preview runtime limit (for example, disk breakdown). Screenshots are live representative previews, not fixture data. An empty agent graph is valid when no active subagents are reported; no placeholder agents are fabricated.

Settings and token-history overlays are implemented with the OWL `screen {}` block and opened by `screen()`. Their controls are itemized above, but they are not generated as images: `owl-check` renders the face and does not invoke the interactive overlay action.

As capturas publicadas foram geradas a partir das prévias OWL com dados live. Foram validados:

- Visão geral e detalhes dos cards
- Agentes
- Modelos e detalhe do modelo selecionado
- Modos de foco da rede de agentes
- Coordenador, cards de agente/modelo ativo, rastro de execução e árvore de tarefas ativas
- Visão geral de gastos
- Gastos filtrados por modelo
- Sobreposição Configurações: intervalo, economia de energia, moeda, formulários de chaves, idioma, período/filtro do gráfico, limpar filtros e restaurar padrões
- Sobreposição Histórico de tokens: seletor de modelo, períodos de 7/10/15/30 dias e gráfico diário
- Detalhes de Sistema: memória, CPU/núcleos e processos, swap, armazenamento, rede, bateria e lista de processos

A face compila com `owl-check`; sondagens locais ao vivo podem ocasionalmente exceder o limite de execução da prévia (por exemplo, o detalhamento do disco). As capturas são prévias representativas com dados reais, não dados simulados. Uma rede sem subagentes é válida quando nenhum está ativo; agentes fictícios não são adicionados.

Configurações e histórico de tokens são sobreposições implementadas em `screen {}` e abertas por `screen()`. Seus controles estão listados acima, mas elas não são geradas como imagens: `owl-check` renderiza a face e não aciona a abertura interativa da sobreposição.
