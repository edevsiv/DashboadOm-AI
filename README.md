# Dashboard IA

![Overview](assets/01-overview.png)

An interactive Omalauncher face for monitoring local AI agents, sessions, models, tools and token consumption.

## Features

- OpenCode API, local bridge and SQLite access are disabled by default and require explicit opt-in in Settings; only active sessions and required ancestors are fetched live.
- Session, model, token, cache and recorded-cost aggregates are limited to the last 30 days and are read-only.
- Responsive overview cards with contextual details.
- A home-screen on/off button pauses gateable sources and clears derived histories without changing saved consent choices. OWL cannot pause native Android network-counter sampling; it continues while this face is visible, as Settings discloses.
- Disabling a local data permission immediately replaces command-source results with empty values and clears non-persistent metric histories.
- Model selection with token breakdown, cache metrics, provider, agents and dates.
- Live agent workflow showing the coordinator, task orchestration, active agents/subagents, each agent's model, and recent tool activity.
- Execution trace ordered by tool timestamps and a task tree; completed sessions are omitted except for coordinator context, and stale bridge snapshots are ignored.
- Spending charts that update when a model is selected.
- Optional Linux CPU, memory (from `/proc/meminfo`), swap, storage and process telemetry is disabled by default and requires separate consent. Android battery collection has its own opt-in and reads battery status through `omalauncher battery`. Android network rates have a separate opt-in for deriving/displaying device-wide counters; the native source is nevertheless sampled while the face is visible, even before acceptance. Other Android device APIs and the installed-agent catalog are not collected. GPU readings depend on a readable device-specific sysfs node.
- Optional OpenAI Admin, Anthropic Analytics and OpenRouter API connections each require a separate Settings authorization and a key. Keys use the launcher's encrypted secret store; disabling authorization pauses requests.
- Public USD exchange-rate requests are also off until separately authorized; the request sends no dashboard values.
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

**Store description:** Privacy-first OpenCode dashboard with opt-in session, usage, and system telemetry.

Gateable local and remote sources are not accessed until their Settings authorization is enabled. Android `networkTraffic` is an exception: OWL samples read-only traffic counters while the face is visible regardless of consent, but the dashboard derives rates, stores its volatile history and displays results only after network-metrics authorization:

- OpenCode loopback API and `~/.cache/ai-agent-center/state.json` for active sessions/tool metadata only; it rejects non-IP loopback hosts, redirects and proxies.
- `~/.local/share/opencode/opencode.db` in read-only mode, with queries constrained to the last 30 days.
- Local Linux `/proc`, `ps`, `df`, `du` and readable GPU counters for system/process telemetry.
- Android battery fields (level, charging/status, temperature, voltage, health, plugged type, chemistry and cycle count) only when separate battery consent is enabled; the gated `omalauncher battery` CLI also requires Omalauncher to have Android access. Values are neither persisted nor sent remotely.
- Android network fields `rx`, `tx`, `mobileRx`, `mobileTx` and `uptime`; the face derives bytes/second only after opt-in. Counters are device-wide since boot, have no content/URL/SSID/per-app data, and are kept only as a short non-persistent in-memory rate history. No Android permission is required and no values are sent remotely. Because OWL cannot pause the native source, raw samples are read while the face is visible even before opt-in and while the master switch is off; see the disclosure in Settings and [DATA-SOURCES.md](docs/DATA-SOURCES.md).
- Frankfurter's fixed USD-to-BRL/EUR endpoint only after rate lookup consent.
- Provider usage/cost APIs only after separate per-provider consent and key entry.

Consent is off by default, persists on this device, and can be revoked in Settings. Revocation clears derived local values and non-persistent metric histories. Android battery collection runs only when its explicit consent and the home-screen master switch are on; if access is denied, allow battery access for Omalauncher in Android app settings. Network consent gates derived rates/history/display, but not the native source's read-only sampling while the face is visible; revocation cannot clear its latest in-memory source value. OWL's HTTP source also retains its last response when paused, so provider/rate values can remain in launcher memory until another authorized response or a widget/launcher restart. Provider keys remain encrypted until explicitly removed; removing a key prevents future requests. The widget does not access prompts or tool inputs, does not display agent command strings, and does not upload data to the widget author. See [DATA-SOURCES.md](docs/DATA-SOURCES.md) for scopes and limitations.

OpenCode's local database records the cost used by the spending tab. In installations where that field is zero, the dashboard does not infer money from tokens. Codex app subscription usage is separate: its local session logs contain token counts, not the USD amount shown by the app, and OpenAI Admin API billing is not the same as Codex subscription usage. USD-to-BRL/EUR conversion uses Frankfurter only when authorized in Settings.

See [DATA-SOURCES.md](docs/DATA-SOURCES.md), [ARCHITECTURE.md](docs/ARCHITECTURE.md) and [INSTALLATION.md](docs/INSTALLATION.md).

## License

MIT. See [LICENSE](LICENSE).
