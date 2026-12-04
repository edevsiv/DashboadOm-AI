# Validation / Validação

The committed screenshots were generated from isolated OWL variants with every data-use consent off; no user consent or runtime state was changed. Note that `android.network` raw counters are sampled by OWL while the face is visible even with consent off; the widget masks them and does not derive/display rates or store history until acceptance.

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
- A disposable test fixture with Linux system and Android battery consent enabled showed RAM, swap, storage, battery and process values; the fixture and its preview were removed afterward
- A disposable network-consent fixture compiled and rendered the card/detail's authorized waiting state; the source samples live counters and the first rate appears after the initial interval. The fixture and its preview were removed afterward
- Dashboard paused state with the re-enable button

The face compiles with `owl-check` while all permissions are off; this also checks that local data commands remain inactive in the default state. Source conditions and consent/revocation masking were reviewed statically. Published captures use all permissions off. A disposable, non-persistent fixture was separately used to verify the system-data rendering path; it was not committed.

The master switch was toggled off and on with `owl-send`; `owl-check` compiled in both states. The off state preserves individual permissions, gates command/HTTP sources, clears derived metric histories and displays the re-enable button. OWL's native `android.network` source remains sampled while the face is visible; this exception is disclosed in Settings.

Settings and token-history overlays use OWL `screen {}` and `screen()`. Their controls are itemized above, but are not generated as images: `owl-check` does not invoke the interactive overlay action. Provider APIs and network integrations were not dynamically exercised. The local battery CLI was checked through a temporary opt-in fixture; its result stayed local and was not included in published assets.

As capturas do commit foram geradas de variantes OWL isoladas com todos os consentimentos de uso desligados; nenhum consentimento nem estado ativo do usuário foi alterado. Observe que os contadores brutos `android.network` são amostrados pelo OWL enquanto a face está visível mesmo sem aceite; o widget os mascara e não calcula/exibe velocidades nem mantém histórico até a autorização.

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
- Uma variante descartável com consentimentos Linux e bateria Android ligados mostrou dados de RAM, swap, armazenamento, bateria e processos; a variante e sua prévia foram removidas ao final
- Uma variante descartável com consentimento de rede compilou e renderizou o estado autorizado de espera no card/detalhe; a fonte amostra contadores ao vivo e a primeira velocidade aparece após o intervalo inicial. A variante e sua prévia foram removidas ao final
- Estado do dashboard desligado com botão para ligar novamente

A face compila com `owl-check` com todas as permissões desligadas; isso também verifica que comandos de dados locais permanecem inativos no estado padrão. Condições das fontes e mascaramento após revogação foram revisados estaticamente. As capturas publicadas usam todas as permissões desligadas. Uma variante descartável e não persistente validou separadamente a renderização dos dados do sistema; ela não foi commitada.

O controle mestre foi alternado para desligado e ligado com `owl-send`; `owl-check` compilou nos dois estados. Desligado, preserva permissões individuais, bloqueia fontes de comando/HTTP, apaga históricos derivados e exibe o botão para ligar novamente. A fonte nativa `android.network` continua amostrada enquanto a face está visível; a exceção é informada em Configurações.

Configurações e histórico de tokens usam `screen {}` e `screen()`. Seus controles estão listados acima, mas não são gerados como imagens: `owl-check` não aciona a abertura interativa da sobreposição. APIs de provedores e integrações de rede não foram exercitadas dinamicamente. A CLI local da bateria foi verificada por uma variante temporária com aceite explícito de teste; o resultado permaneceu local e não entrou nos assets publicados.
