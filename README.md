# Dashboard IA

![Overview](assets/01-overview.png)

An interactive Omalauncher face for monitoring local AI agents, sessions, models, tools and token consumption.

## Features

- Live operational state from the OpenCode local API, with `~/.cache/ai-agent-center/state.json` as fallback.
- Real session, model, token, cache and cost data from OpenCode SQLite.
- Responsive overview cards with contextual details.
- Model selection with token breakdown, cache metrics, provider, agents and dates.
- Agent-office visualization with live agent status and observed tool connections.
- Spending charts that update when a model is selected.
- A live system tab with 2-second CPU/RAM/swap/storage/network sampling, aligned themed sparklines, battery/thermal readings where Android exposes them, and clickable per-metric details with top CPU/RAM processes.
- A settings screen for live polling, idle energy saving, language and display currency.
- Expandable daily-token charts for 7, 10, 15 or 30 days.
- Theme-native colors and full-screen face layout at `page: -1`.
- No fabricated quota, limit or pricing values.

## Screens

### Overview

![Overview](assets/01-overview.png)

### Agents

![Agents](assets/02-agents.png)

### Models

![Models](assets/03-models.png)

### Agent network

![Agent network](assets/04-network.png)

### Spending

![Spending](assets/05-spending.png)

## Installation

```bash
pacman -S --needed jq sqlite python procps-ng btop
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
- `~/.cache/ai-agent-center/state.json` as bridge fallback
- `~/.local/share/opencode/opencode.db`
- Frankfurter public API for USD-to-BRL/EUR reference rates

It reads the OpenCode local service password from `~/.local/state/opencode/service.json` to authenticate to an HTTP loopback URL only. It does not export API keys or send this credential to remote hosts; redirects and environment proxies are disabled. Provider quotas and external limits are not shown because the local integrations do not expose authenticated billing data.

OpenCode's local database records the cost used by the spending tab. In installations where that field is zero, the dashboard does not infer money from tokens. Codex app subscription usage is separate: its local session logs contain token counts, not the USD amount shown by the app, and OpenAI Admin API billing is not the same as Codex subscription usage. USD-to-BRL/EUR conversion uses the public Frankfurter API's daily reference rate.

See [DATA-SOURCES.md](docs/DATA-SOURCES.md), [ARCHITECTURE.md](docs/ARCHITECTURE.md) and [INSTALLATION.md](docs/INSTALLATION.md).

## License

MIT. See [LICENSE](LICENSE).
