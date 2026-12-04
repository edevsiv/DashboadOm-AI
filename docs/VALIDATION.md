# Validation / Validação

The committed screenshots were regenerated from isolated OWL variants with every data permission off; no user consent or runtime state was changed:

```bash
owl-check ai-management-center.owl
```

Face states rendered with `owl-check`:

- Overview and overview-card details
- Agents (the installed-agent catalog is intentionally unavailable in this build)
- Models and empty/permission-off state
- Agent network focus modes
- Coordinator/empty state, execution trace and active task tree
- Spending overview
- Spending filtered by model
- Settings controls are documented and source-guarded, but the overlay was not rendered in `owl-check`
- Token-history selector/ranges are source-reviewed; `owl-check` does not open the screen overlay
- System detail expansions: memory, CPU/per-core and top processes, swap, storage, network, battery and process list
- Dashboard paused state with the re-enable button

The face compiles with `owl-check` while all permissions are off; this also checks that local data commands remain inactive in the default state. Source conditions and consent/revocation masking were reviewed statically. No consent was enabled for this audit's preview captures.

The master switch was toggled off and on with `owl-send`; `owl-check` compiled in both states. The off state preserves individual permissions but gates all local and remote sources and displays the re-enable button.

Settings and token-history overlays use OWL `screen {}` and `screen()`. Their controls are itemized above, but are not generated as images: `owl-check` does not invoke the interactive overlay action. Provider/network integrations and opted-in local data reads were not dynamically exercised to avoid accessing or transmitting private user data.

As capturas do commit foram regeneradas de variantes OWL isoladas com todas as permissões desligadas; nenhum consentimento nem estado ativo do usuário foi alterado:

Estados da face renderizados com `owl-check`:

- Visão geral e detalhes dos cards
- Agentes (o catálogo de agentes instalados foi intencionalmente removido nesta versão)
- Modelos no estado vazio/sem permissão
- Modos de foco da rede de agentes
- Estado vazio do coordenador, rastro de execução e árvore de tarefas ativas
- Visão geral de gastos
- Gastos filtrados por modelo
- Controles de Configurações documentados e protegidos por condições de fonte, mas a sobreposição não foi renderizada pelo `owl-check`
- Seletor/períodos do histórico revisados no código; `owl-check` não abre a sobreposição
- Detalhes de Sistema: memória, CPU/núcleos e processos, swap, armazenamento, rede, bateria e lista de processos
- Estado do dashboard desligado com botão para ligar novamente

A face compila com `owl-check` com todas as permissões desligadas; isso também verifica que comandos de dados locais permanecem inativos no estado padrão. Condições das fontes e mascaramento após revogação foram revisados estaticamente. Nenhuma permissão foi ativada para gerar as capturas desta auditoria.

O controle mestre foi alternado para desligado e ligado com `owl-send`; `owl-check` compilou nos dois estados. Desligado, preserva permissões individuais, bloqueia todas as fontes locais/remotas e exibe o botão para ligar novamente.

Configurações e histórico de tokens usam `screen {}` e `screen()`. Seus controles estão listados acima, mas não são gerados como imagens: `owl-check` não aciona a abertura interativa da sobreposição. Integrações de provedor/rede e leituras locais após consentimento não foram exercitadas dinamicamente para evitar acessar ou transmitir dados privados do usuário.
