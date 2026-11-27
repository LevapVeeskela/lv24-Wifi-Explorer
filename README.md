# LV24 WiFi Explorer

**A fast, honest Wi‑Fi scanner — for people and for AI agents.** Live CoreWLAN scans on
macOS, NetworkManager on Linux, `netsh` on Windows, deterministic demo fixtures everywhere.
One domain model powers the Electron desktop app, the Flutter client, the CLI and a stdio
MCP server.

**Docs:** [Architecture](docs/ARCHITECTURE.md) · [Docs index](docs/README.md) · [Agent entry](AGENTS.md) · [llms.txt](llms.txt)

<p align="center">
  <img src="docs/assets/screenshot-main.png" alt="LV24 WiFi Explorer workbench: live networks, signal bars, channel occupancy and signal history" width="960">
</p>

<p align="center"><sub>Screenshots use the deterministic demo provider — no real networks are exposed.</sub></p>

> **License transition — MIT → Apache-2.0.** The current source is **Apache-2.0**
> (`LICENSE`, `NOTICE`, commit `3cf065d`). Artifacts published earlier stay **MIT**:
> the `v1.1.0` desktop release (tagged `4ca04bd`) and npm/PyPI `1.0.1` were built and
> published while the project was MIT. New builds are Apache-2.0.

> **Кратко по-русски.** Честный сканер Wi‑Fi: живой эфир на macOS (CoreWLAN),
> Linux и Windows, без выдуманных данных. Десктопное приложение, CLI и MCP-сервер
> для ИИ-агентов видят одни и те же сети, каналы и проблемы. Интерфейс на
> русском, английском и китайском. Установка: [Releases](https://github.com/LevapVeeskela/lv24-Wifi-Explorer/releases)
> (Windows/Linux) или [DMG для macOS](https://github.com/LevapVeeskela/lv24-Wifi-Explorer/releases/tag/v1.0.0),
> `npm i -g @lv24/wifi-cli`, `npx -y @lv24/wifi-mcp`.

## Version and channels

Status as of **2026-11-27**. "Not probed" means the state comes from the repository, not from
a live registry query; treat it as reported, not independently verified.

| Surface | Version / state | Evidence |
|---|---|---|
| Source, Electron desktop | **1.1.0** | `package.json`, tag `v1.1.0` |
| Flutter client | **1.1.0+6** | `flutter/pubspec.yaml` |
| npm (`@lv24/wifi-*`) | **1.0.1** | `packages/*/package.json`; registry not probed |
| PyPI launcher | **1.0.1** | `python/pyproject.toml`; registry not probed |
| Windows NSIS + portable ZIP | **1.1.0** | `docs/DISTRIBUTION.md` (2026-11-11) |
| Linux AppImage | **1.1.0** | `docs/DISTRIBUTION.md`; not hardware-verified |
| macOS DMG | **1.0.0** (arm64) | `docs/DISTRIBUTION.md`; signed, not notarized |
| Scoop | **live at 1.1.0** | `docs/DISTRIBUTION.md`; bucket not probed |
| winget | **PR #475989 pending** | `docs/DISTRIBUTION.md`; PR not probed |
| Microsoft Store | **on hold** | `docs/DISTRIBUTION-MICROSOFT-STORE.md` |
| GHCR image | manual publish workflow | `.github/workflows/ghcr-publish.yml`; tag not probed |

## What it is / what it is not

- **Is:** a local Wi‑Fi workbench — live BSS/SSID/BSSID/channel data, signal history, channel
  occupancy, issue heuristics, BSS compare, IE decoding, a 1–10 device/router compatibility score.
- **Is:** one engine behind four surfaces — desktop, Flutter, `lv24-wifi` CLI, `@lv24/wifi-mcp`.
- **Is not:** a cloud service, an account system, a telemetry client or a monitor-mode/spectrum tool.
- **Is not:** a source of invented data. Missing fields are reported as unknown, never guessed.

## At a glance

| Stack | Entry points | Ports | Data | Distribution |
|---|---|---|---|---|
| Electron 33 · React 19 · MUI 9 · TypeScript · Swift ScanCore · Flutter | `packages/desktop` (main), `packages/web` (renderer), `packages/cli`, `packages/mcp`, `flutter/` | No public port; optional loopback UDS/TCP for ScanCore; Vite dev on `5173` | In-memory scan snapshots; local settings, profiles, exports; no server-side store | GitHub Releases (manual), npm/PyPI (OIDC), GHCR + GitHub Packages (manual) |

## Quick start

```bash
# CLI (Node.js 20+)
npm i -g @lv24/wifi-cli
lv24-wifi providers                 # what this machine can scan
lv24-wifi scan --format table       # live scan
lv24-wifi scan --provider demo --format json

# MCP server for agents (stdio, six tools)
npx -y @lv24/wifi-mcp

# Python launcher (delegates to npm; Node.js still required)
pip install lv24-wifi-explorer

# From source
git clone https://github.com/LevapVeeskela/lv24-Wifi-Explorer.git
cd lv24-Wifi-Explorer
yarn install
yarn build:scancore     # macOS live helper (universal arm64 + x86_64)
yarn dev                # Vite + Electron
```

Desktop: download the latest Windows/Linux asset from
[Releases](https://github.com/LevapVeeskela/lv24-Wifi-Explorer/releases), or the
`LV24-WiFi-Explorer-1.0.0-arm64-public.dmg` from the
[v1.0.0 release](https://github.com/LevapVeeskela/lv24-Wifi-Explorer/releases/tag/v1.0.0)
(the macOS artifact is not rebuilt for every desktop patch; right-click → Open, signed but
not notarized). On macOS grant **Location** once to `ScanCore`, otherwise the app shows the
demo badge instead of inventing SSIDs.

MCP client (OpenCode, Claude Desktop, Cursor use the same `mcpServers` shape):

```json
{
  "mcp": {
    "lv24-wifi": {
      "type": "local",
      "command": ["npx", "-y", "@lv24/wifi-mcp"],
      "enabled": true
    }
  }
}
```

Tools: `wifi_providers`, `wifi_scan`, `wifi_network`, `wifi_summary`, `wifi_channels`,
`wifi_issues`. Setup and data-honesty notes: [docs/MCP.md](docs/MCP.md).

## Architecture

- **Renderer → preload IPC → Electron main → `ScanCore.app`.** Swift reads CoreWLAN; the main
  process owns provider lifecycle, pacing and fallbacks; the renderer resolves OUI and builds the
  view model.
- **Honest fallbacks A–F.** Full scan, cached snapshot, connected-only, location-denied
  (redacted), demo fixtures, manual import. Every degrade is labelled in the UI.
- **One model everywhere.** `@lv24/wifi-core` (domain), `@lv24/wifi-backend` (providers),
  `cli`, `mcp`, web/desktop and Dart `scan_*` packages share the same contracts.
- **No telemetry.** Scan data stays in process memory; exports are explicit.

![Process and IPC](docs/architecture/01-process-and-ipc.png)

Full detail, IPC channels and diagrams: [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) ·
[diagram index](docs/architecture/README.md).

## Repository map

| Path | Purpose |
|---|---|
| `packages/core` | Domain types, IE decode, merge, filters, issues, utilization |
| `packages/backend` | macOS/Linux/Windows/demo providers, normalized snapshots |
| `packages/cli` | `lv24-wifi` CLI |
| `packages/mcp` | `@lv24/wifi-mcp` stdio server |
| `packages/web`, `packages/desktop` | React renderer and Electron host |
| `native/ScanCore` | Swift helper, entitlements, JSON Lines transport |
| `flutter/`, `packages/scan_*` | Flutter client and shared Dart packages |
| `python/` | PyPI launcher |
| `docker/`, `packaging/`, `scripts/`, `resources/`, `data/oui/` | Images, manifests, gates, icons, IEEE OUI snapshot |
| `docs/` | Specs, release, distribution, audits; start at [docs/README.md](docs/README.md) |

## Documentation

| Doc | Contents |
|---|---|
| [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) | Process model, IPC, fallbacks, distribution |
| [docs/README.md](docs/README.md) | Index of all 19 files in `docs/` |
| [docs/MCP.md](docs/MCP.md) | MCP tools, clients, macOS helper, caveats |
| [docs/DISTRIBUTION.md](docs/DISTRIBUTION.md) | Channel matrix, winget, Scoop, AppImageHub |
| [docs/DISTRIBUTION-MICROSOFT-STORE.md](docs/DISTRIBUTION-MICROSOFT-STORE.md) | Store path, MSIX vs MSI/EXE, signing |
| [docs/RELEASE.md](docs/RELEASE.md) | Signing, notarization, public vs private builds |
| [docs/PACKAGES.md](docs/PACKAGES.md) | npm layout, Trusted Publishing, GHCR |
| [docs/SPEC.md](docs/SPEC.md) | Product spec, field availability, heuristics |
| [docs/PERMISSIONS.md](docs/PERMISSIONS.md) | macOS Location/TCC and demo mode |
| [docs/PARITY-GAP.md](docs/PARITY-GAP.md) | What v1 deliberately does not do |
| [CHANGELOG.md](CHANGELOG.md) | Release history |

## For AI agents

Read order: [`AGENTS.md`](AGENTS.md) → [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) →
[`docs/README.md`](docs/README.md) → code entry points.

Hard invariants: no telemetry or cloud upload of scan data; never fabricate SSID/BSSID or
capability; provider fallbacks must stay labelled; the MCP server is read-only and imports only
`wifi-backend` + `wifi-core`.

## Known limitations

- **macOS build is not notarized.** Signed with an Apple Development certificate; Gatekeeper
  needs a manual open. Notarization needs a Developer ID Application certificate.
- **MUI watermark without a key.** Public builds omit the commercial MUI X key and show a
  watermark; the app still works.
- **Windows/Linux packages are unsigned.** The Windows NSIS build is hardware-verified; the
  Linux AppImage is CI-built and not hardware-verified by the maintainers.
- **Update checks are manual on Windows/Linux** (Settings); macOS stays manual until signed.
- Monitor mode, spectrum FFT, client lists and remote sensors are out of scope —
  [docs/PARITY-GAP.md](docs/PARITY-GAP.md).

## Contributing

Issues and PRs are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md); run
`yarn typecheck && yarn lint && yarn check:boundaries && yarn test` before opening a PR.
Commit style: `[Wifi](<area>) Short description`. Clean room: no competitor bundles, private
APIs or trademarked assets.

## License

**Apache-2.0** for the current source, app, Flutter client, CLI, MCP server and `@lv24/wifi-*`
packages — see [LICENSE](LICENSE) and [NOTICE](NOTICE). Artifacts published before the
relicense (npm/PyPI `1.0.1`, `v1.1.0` desktop binaries) remain **MIT**. The desktop/web UI
optionally uses commercial **MUI X Pro** at build time; it is not part of the source license.

If this project helped you, please star
[LevapVeeskela/lv24-Wifi-Explorer](https://github.com/LevapVeeskela/lv24-Wifi-Explorer).
