# Changelog

## 2.4.4

- Fix the System Network card/detail using Android device-wide `rx`/`tx` counters, uptime-based rates and a bounded volatile history; phones that expose no counters show an explicit unavailable state instead of waiting forever.
- Add a separate Settings authorization with field-by-field disclosure before acceptance; reset baselines and clear derived rates/history on revoke or master-off.
- Disclose the OWL runtime limitation: native `android.network` sampling cannot be paused by widget state and continues while the face is visible; consent gates use/derivation/history/display only.
- Parallel audit found additional unavailable or misleading metrics (CPU model/GPU, installed-agent count, and some history/cost/storage reporting); documented for follow-up rather than bundled into this network fix.

## 2.4.3

- Restore RAM telemetry from Linux `/proc/meminfo`, and bind overview system cards to live Linux memory/storage/core data so system charts can populate.
- Add an independent, default-off Android battery consent. Explain collected fields and exclusions before acceptance; gate the read-only `omalauncher battery` command behind both the consent and master switch.
- Clarify unavailable Android network/GPU readings rather than showing empty charts as if collection were authorized; document Android permission setup and OWL source-gating limitations.
- Version increases from 2.4.2; no downgrade.

## 2.4.2

- Clear in-memory Linux metric histories immediately when system consent is revoked or the master switch is turned off.
- Use non-persistent history state so system telemetry samples do not survive widget restarts.

## 2.4.0

- Immediately replace local command-source results with empty/redacted values after permissions are revoked or the master switch is turned off.
- Update copy to distinguish unavailable telemetry from collected data; clarify that the Android device and installed-agent sources are not accessed.
- Regenerate all screenshots and demo frames from isolated OWL variants with every permission off, and include the paused dashboard view.
- Prepare a store listing description and preview; scrub old screenshot blobs from reachable Git history.

## 2.3.0

- Add a persistent home-screen on/off control for the whole dashboard.
- Turning the dashboard off pauses all local and external data sources while preserving individual consent settings; the off view keeps an on button available.

## 2.2.0

- Default all local and external data permissions to off and add separate Settings opt-ins for OpenCode, Linux telemetry, currency lookup and each provider API.
- Remove Android private-data sources and installed-agent catalog access because those built-in sources cannot be gated by widget consent controls.
- Pause provider requests when consent is off; mask cached values after revocation and keep provider keys encrypted until removed.
- Restrict SQLite reads to the last 30 days in read-only mode; fetch only active OpenCode sessions and bounded coordinator context.
- Cap OpenCode API response sizes, use loopback IP literals only, and stop displaying configured agent commands/session IDs.
- Replace repository screenshots/demo with consent-off previews; document the audit and residual limitations.

## 2.1.0

- Replaced the agent-office network with a coordinator → task orchestration → active agents/subagents → tools workflow.
- Show each active agent's model; add timestamp-ordered tool activity and a hierarchical active task tree.
- Filter completed sessions from the graph and ignore stale bridge snapshots.
- Refresh screenshots, add a dashboard demo GIF, and document the workflow and current dependencies in English and Brazilian Portuguese.
- Keep optional provider usage/cost APIs and their permission/secret-storage limitations documented.

## 2.0.1

- Fixed live network status by querying the local OpenCode API every 2 seconds.
- Added active-session tool interactions to the agent office.
- Added OpenCode `build` → installed `opencode` agent mapping.
- Kept the bridge snapshot as a fallback when the helper process is available.
- Added Canvas views for the orchestrator tree, public execution trace, and conversation branches.
- Added selectable public trace details without exposing private chain-of-thought.

## 2.0.0

- Renamed the interface to **DASHBOARD IA**.
- Added live bridge-state updates.
- Added responsive overview cards with contextual details.
- Added detailed model inspection and token composition charts.
- Reworked the network view as a live agent office.
- Added model-filtered spending charts.
- Removed unsupported quota and external-limit claims.
- Added English and Brazilian Portuguese documentation.
