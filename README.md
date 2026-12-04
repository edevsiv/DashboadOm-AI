# Dashboard IA

![Overview](assets/01-overview.png)

An interactive Omalauncher face for monitoring local AI agents, sessions, models, tools and token consumption.

## Features

- Live operational state from the OpenCode local API, with `~/.cache/ai-agent-center/state.json` as fallback.
- Real session, model, token, cache and cost data from OpenCode SQLite.
- Responsive overview cards with contextual details.
- Model selection with token breakdown, cache metrics, provider, agents and dates.
- Live agent workflow showing the coordinator, task orchestration, active agents/subagents, each agent's model, and recent tool activity.
- Execution trace ordered by tool timestamps and a task tree; completed sessions are omitted except for coordinator context, and stale bridge snapshots are ignored.
- Spending charts that update when a model is selected.
- A live system tab with evenly sized CPU, RAM, swap, storage, battery and network cards; CPU includes per-core load bars and battery temperature is shown inside the battery card.
- Optional OpenAI Admin, Anthropic Analytics and OpenRouter API connections. Keys are stored in the launcher's encrypted secret store; model usage/cost requires provider permissions, and shared limits are labeled as shared.
- A settings screen for live polling, idle energy saving, language and display currency.
- Expandable daily-token charts for 7, 10, 15 or 30 days.
- Theme-native colors and full-screen face layout at `page: -1`.
- No fabricated quota, limit or pricing values. OpenAI/Anthropic do not expose a universal per-model remaining quota; OpenRouter reports key-level limits shared across models.

## Screens

### Overview

![Overview](assets/01-overview.png)

### Agents

![Agents](assets/02-agents.png)

### Models

![Models](assets/03-models.png)

### Agent network

![Agent network](assets/04-network.png)

The Network tab also includes an execution trace and active task tree:

| Execution trace | Active task tree |
|---|---|
| ![Network execution trace](assets/07-network-trace.png) | ![Active task tree](assets/08-network-tree.png) |

### System

![System](assets/06-system.png)

The expandable detail views are captured separately:

| Overview detail | Model inspection | Filtered spending |
|---|---|---|
| ![Overview detail](assets/screens/overview-active-detail.png) | ![Model inspection](assets/screens/model-inspection.png) | ![Filtered spending](assets/screens/spending-filtered.png) |

| Memory | CPU | Swap | Storage |
|---|---|---|---|
| ![Memory detail](assets/screens/system-memory.png) | ![CPU detail](assets/screens/system-cpu.png) | ![Swap detail](assets/screens/system-swap.png) | ![Storage detail](assets/screens/system-storage.png) |

| Network | Battery | Top processes |
|---|---|---|
| ![Network detail](assets/screens/system-network.png) | ![Battery detail](assets/screens/system-battery.png) | ![Process detail](assets/screens/system-processes.png) |

Settings and the expanded token-history chart are launcher screens opened from the gear and chart controls. Their controls and behavior are listed in [INSTALLATION.md](docs/INSTALLATION.md) and [VALIDATION.md](docs/VALIDATION.md); `owl-check` previews the face but does not activate launcher screen overlays.

### Demo

![Dashboard demo](assets/demo.gif)

### Spending

![Spending](assets/05-spending.png)

## Installation

```bash
pacman -S --needed bash coreutils gawk jq sqlite python procps-ng
cp ai-management-center.owl ~/.config/omalauncher/widgets/
owl-check ~/.config/omalauncher/widgets/ai-management-center.owl
```

The face appears on the empty page left of the first home page.

## Data and privacy

The face reads local data and fetches public daily currency reference rates:

- `android.agents`
- `android.system`
- `android.device`
- OpenCode local API (`/api/session/active`, sessions and active-session messages)
- `~/.cache/ai-agent-center/state.json` as a recent-only bridge fallback
- `~/.local/share/opencode/opencode.db`
- Frankfurter public API for USD-to-BRL/EUR reference rates

It reads the OpenCode local service password from `~/.local/state/opencode/service.json` to authenticate to an HTTP loopback URL only. It does not export this credential to remote hosts; redirects and environment proxies are disabled. Optional provider keys are stored using Omalauncher's encrypted secret store and are sent only to the corresponding HTTPS provider API. See [DATA-SOURCES.md](docs/DATA-SOURCES.md) for scopes and limitations.

OpenCode's local database records the cost used by the spending tab. In installations where that field is zero, the dashboard does not infer money from tokens. Codex app subscription usage is separate: its local session logs contain token counts, not the USD amount shown by the app, and OpenAI Admin API billing is not the same as Codex subscription usage. USD-to-BRL/EUR conversion uses the public Frankfurter API's daily reference rate.

See [DATA-SOURCES.md](docs/DATA-SOURCES.md), [ARCHITECTURE.md](docs/ARCHITECTURE.md) and [INSTALLATION.md](docs/INSTALLATION.md).

## License

MIT. See [LICENSE](LICENSE).
