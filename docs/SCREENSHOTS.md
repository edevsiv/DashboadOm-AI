# Screenshots / Capturas

All PNGs in `assets/` and `assets/screens/` are generated from `owl-check` with every data-use permission off. They intentionally contain no local session, process, device, provider or account telemetry; source-backed values appear only after the user opts in within Settings. Native `android.network` counters are sampled by OWL while the face is visible, but the captures show only the masked `OFF` state: no rate or history is derived or displayed before consent. `assets/demo.gif` cycles through the main tabs, all Network modes, model/spending screens and System details in this no-consent state.

## Main tabs and Network sub-tabs

| View | Image |
|---|---|
| Overview | `assets/01-overview.png` |
| Dashboard paused / re-enable control | `assets/screens/dashboard-off.png` |
| Agents | `assets/02-agents.png` |
| Models | `assets/03-models.png` |
| Network · Agent flow | `assets/04-network.png` |
| Network · Execution trace | `assets/07-network-trace.png` |
| Network · Active task tree | `assets/08-network-tree.png` |
| Spending | `assets/05-spending.png` |
| System | `assets/06-system.png` |

## Expanded/detail views

| View | Image |
|---|---|
| Overview · active-session detail | `assets/screens/overview-active-detail.png` |
| Models · selected model inspection | `assets/screens/model-inspection.png` |
| Spending · model-filtered chart | `assets/screens/spending-filtered.png` |
| System · memory | `assets/screens/system-memory.png` |
| System · CPU and per-core load | `assets/screens/system-cpu.png` |
| System · swap | `assets/screens/system-swap.png` |
| System · storage | `assets/screens/system-storage.png` |
| System · network | `assets/screens/system-network.png` |
| System · battery | `assets/screens/system-battery.png` |
| System · top CPU/RAM processes | `assets/screens/system-processes.png` |

Settings and expanded token history are launcher-owned screen overlays. `owl-check` can render the face, but does not invoke the interactive `screen()` action, so those overlays are documented in the README and validation notes rather than represented as fabricated screenshots.

Todos os PNGs em `assets/` e `assets/screens/` são gerados pelo `owl-check` com todos os consentimentos de uso desligados. Intencionalmente não contêm sessões, processos, dispositivo, provedor ou telemetria de conta locais; dados das fontes só aparecem após autorização do usuário em Configurações. Contadores nativos `android.network` são amostrados pelo OWL enquanto a face está visível, mas as capturas mostram apenas o estado mascarado `DESLIGADA`: nenhuma velocidade ou histórico é calculado/exibido antes do consentimento. `assets/demo.gif` percorre abas, modos de Rede, telas de modelo/gastos e detalhes do Sistema neste estado sem consentimento.

### Telas principais e subabas Rede

- Visão, Agentes, Modelos, Rede/Fluxo, Gastos e Sistema: `assets/01-overview.png` a `assets/06-system.png`.
- Rede/Rastro: `assets/07-network-trace.png`; Rede/Árvore ativa: `assets/08-network-tree.png`.

### Telas de detalhe

- Visão/detalhe de sessão: `assets/screens/overview-active-detail.png`.
- Modelos/inspeção: `assets/screens/model-inspection.png`.
- Gastos/filtro de modelo: `assets/screens/spending-filtered.png`.
- Sistema/memória, CPU, swap, armazenamento, rede, bateria e processos: `assets/screens/system-*.png`.

Configurações e o histórico de tokens ampliado são telas sobrepostas do launcher. O `owl-check` renderiza a face, mas não aciona `screen()`; por isso essas telas são descritas no README e na validação, sem capturas fictícias.
