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
pacman -S --needed jq sqlite python
cp ai-management-center.owl ~/.config/omalauncher/widgets/
owl-check ~/.config/omalauncher/widgets/ai-management-center.owl
```

The face appears on the empty page left of the first home page.

## Data and privacy

The face reads only local data:

- `android.agents`
- `android.system`
- `android.device`
- OpenCode local API (`/api/session/active`, sessions and active-session messages)
- `~/.cache/ai-agent-center/state.json` as bridge fallback
- `~/.local/share/opencode/opencode.db`

It reads the OpenCode local service password from `~/.local/state/opencode/service.json` to authenticate to an HTTP loopback URL only. It does not export API keys or send this credential to remote hosts; redirects and environment proxies are disabled. Provider quotas and external limits are not shown because the local integrations do not expose authenticated billing data.

See [DATA-SOURCES.md](docs/DATA-SOURCES.md), [ARCHITECTURE.md](docs/ARCHITECTURE.md) and [INSTALLATION.md](docs/INSTALLATION.md).

## License

MIT. See [LICENSE](LICENSE).
