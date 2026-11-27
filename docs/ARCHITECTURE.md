# Architecture — LV24 WiFi Explorer

LV24 WiFi Explorer splits **UI + domain** (TypeScript) from **macOS Wi‑Fi APIs** (Swift helper).
Clean room: public CoreWLAN + CoreLocation only.

**Docs index:** [docs/README.md](README.md) · **Agent entry:** [AGENTS.md](../AGENTS.md) ·
**Diagrams:** [architecture/README.md](architecture/README.md)

## 1. Purpose and scope

What it does:

- Scans Wi‑Fi on macOS (CoreWLAN via the signed `ScanCore` helper), Linux (NetworkManager /
  `nmcli`), Windows (`netsh`), and deterministic fixtures everywhere.
- Normalises every source into one domain model shared by the Electron app, Flutter client,
  CLI and MCP server.
- Answers "why is my Wi‑Fi bad?" with signal history, channel occupancy, issue heuristics,
  BSS compare, IE decoding and a device/router compatibility score.

What it explicitly does not do: monitor mode, spectrum FFT, client lists, remote sensors, cloud
sync, telemetry, account systems. Missing fields stay missing (`—`, `unknown`, capability flags),
never guessed. The full gap list is [`PARITY-GAP.md`](PARITY-GAP.md).

## 2. System context and trust boundaries

![Process and IPC](architecture/01-process-and-ipc.png)

| Actor / system | Relationship |
|---|---|
| User | Runs the desktop app or CLI; grants macOS Location once |
| `ScanCore.app` | Local Swift helper; CoreWLAN + CoreLocation; loopback/UDS only |
| OS Wi‑Fi stack | CoreWLAN, NetworkManager/D-Bus, `netsh` |
| MCP client (agent) | Spawns `@lv24/wifi-mcp` over stdio; read-only scan tools |
| GitHub Releases / npm / PyPI | Distribution only; no runtime dependency |

Trust boundaries: the renderer is sandboxed behind the preload bridge; the helper never accepts
remote connections; scan data never leaves the machine by default.

## 3. Runtime components

| Component | Responsibility | Entry file | Store / port |
|---|---|---|---|
| Electron main | Window, IPC, provider lifecycle, demo fallback, packaging | `packages/desktop/src/main.ts` | — |
| Preload | Context-isolated `window.wifiExplorer` API | `packages/desktop/src/preload.ts` | — |
| Renderer | Grid, filters, charts, details, OUI, i18n | `packages/web/src/app` | localStorage |
| Domain | Types, mapping, IE decode, merge, filters, issues | `packages/core/src` | in memory |
| Backend | Providers + normalized `ScanSnapshotPayload` | `packages/backend/src` | in memory |
| ScanCore | CoreWLAN scan loop, LocationGate, pacing ≥ 3 s | `native/ScanCore` | stdio/UDS; optional loopback TCP |
| CLI | Headless scan/export on every OS | `packages/cli/src` | stdout / `--out` |
| MCP | Six read-only tools over stdio | `packages/mcp/src` | stdio |
| Flutter client | Second UI sharing Dart packages | `flutter/lib` | demo unless macOS |

Division of labour:

| Layer | Owns |
|---|---|
| `packages/core` | Domain types, mapping, IE decode, merge/filters/issues (no platform APIs) |
| `packages/backend` | Provider lifecycle and normalized snapshots for macOS/Linux/Windows/demo |
| `packages/desktop` | Electron window/IPC/security, provider + demo fallback, packaging |
| `packages/web` | Grid, filters, charts, details; OUI registry and i18n |
| `packages/cli` | Headless scan/export for CI and all OS |

Bundled artifact: `ScanCore.app` is copied by `electron-builder.yml` into app resources.
Build helper: `yarn build:scancore` → `native/ScanCore/.build/ScanCore.app` (universal
arm64 + x86_64 when SwiftPM supports it).

## 4. ScanCore transport

- **Default:** one JSON object per line on **stdout**; optional **UDS** at
  `$TMPDIR/lv24-wifi-scancore.sock`.
- **Optional TCP:** `127.0.0.1` only; the peer must send
  `{"type":"auth","token":"..."}` using the token from `hello.authToken`.
- **First line:** `hello` with `protocolVersion: 1`.
- **`--demo`:** one error with `demoFallback: true`, exit 0 → Electron loads fixtures.

Details: `native/ScanCore/README.md`.

## 5. IPC — renderer ↔ main

Preload `packages/desktop/src/preload.ts` exposes `window.wifiExplorer`.

### 5.1 Invoke (renderer → main)

| Channel | Payload | Returns |
|---|---|---|
| `scan:start` | — | `{ ok: true }` or `{ ok: false, error }` |
| `scan:stop` | — | `{ ok: true }` |
| `scan:setIntervalMs` | `{ ms: number }` | `{ ok, intervalMs }` (floor 3000 ms in main) |
| `permissions:query` | — | `{ location: string, demoMode: boolean }` |
| `permissions:openSettings` | — | `{ ok: true }` (macOS Location privacy URL) |
| `demo:enable` | — | `{ ok, demoMode: true }` |

### 5.2 Events (main → renderer)

| Channel | Payload |
|---|---|
| `scan:snapshot` | ScanCore payload + enrichments (below) |
| `permissions:status` | `{ location, demoMode }` |

### 5.3 `scan:snapshot` enrichments (main)

| Field | When |
|---|---|
| `source` | `'scancore'` \| `'fixtures'` |
| `demo` | `true` in fixture / demo mode |

The renderer resolves the vendor from `resources/oui/registry.json`
(`@/shared/lib/oui`) in `ingestScanPayload` → `ScanViewModel` → grid.

### 5.4 ScanCore ↔ main (JSON Lines)

Inbound to helper: `scan:start`, `scan:stop`, `scan:setIntervalMs`, `permissions:query`,
`permissions:openSettings`, `demo:enable`, `shutdown`.

Outbound: `hello`, `permissions:status`, `helper:status`, `scan:snapshot`, `error`.

`scan:snapshot.payload` matches the domain `ScanSnapshot` shape (`networks` as
`CoreWlanNetworkRecord[]`, not full `ObservedBss`).

## 6. Data flow (live path)

1. User starts a scan → main `startScanLoop`.
2. If `demoMode` or the helper is missing → fixture timer (`source: 'fixtures'`).
3. Else spawn ScanCore → on each `scan:snapshot`, main forwards the payload via
   `webContents.send('scan:snapshot', …)`; the renderer resolves OUI.
4. Renderer maps records → `ObservedBss[]`, applies filters, updates charts/history.

Merge/stale rules: `packages/core/src/scan/mergeSnapshots.ts` (session state in the view model).

## 7. Fallback tiers A–F

![Fallback tiers](architecture/02-fallback-tiers.png)

When a live scan cannot deliver full data, degrade in order — and label the UI honestly.

| Tier | Trigger | Behavior |
|---|---|---|
| **A — Full** | Location granted + `scanForNetworks` succeeds | All fields; `source: scanForNetworks` |
| **B — Cached** | Scan throttled / in flight | `cachedScanResults()` with `stale: true` |
| **C — Connected only** | Full scan failed; Wi‑Fi associated | Single row from `CWInterface` (SSID/BSSID/RSSI/channel) |
| **D — Location denied** | TCC denied / restricted | Redact SSID/BSSID/country; show RF if the API returns it |
| **E — Demo / fixture** | `--demo`, unsigned helper, missing binary, crash, `demoFallback: true` | Bundled fixtures; banner **Demo data** |
| **F — Manual import** | Apple Wireless Diagnostics export (future) | Parse locally; no private CLIs |

**Never:** spoof Location, bundle the deprecated `airport` binary, or add monitor mode in v1.

Electron wiring today: **E** via `demoMode` / argv (`--live` opts out); a helper exit falls back
to the fixture loop. **A–D** are inside ScanCore snapshots (`source` + `location` fields).

## 8. Data ownership

- **No server-side store.** Scans live in process memory; the view model keeps session history.
- **Local settings:** window layout, filters, annotations, coloring rules, saved workbench and
  column profiles (local storage / app data).
- **Explicit exports:** `.lv24scan` snapshots, CSV, print, pcap/pcapng import. The user chooses
  the path; nothing is uploaded.
- **OUI:** bundled IEEE MA-L snapshot in `data/oui/`; randomized MACs report `null`.

## 9. Deployment and distribution

![Distribution pipeline](architecture/03-distribution-pipeline.png)

There is no production server. "Deploy" means publishing artifacts:

| Artifact | Producer | Channel | State (2026-11-27) |
|---|---|---|---|
| Windows NSIS `.exe`, portable `.zip` | `release-desktop.yml` (manual) | GitHub Releases | 1.1.0 |
| Linux `.AppImage` | `release-desktop.yml` (manual) | GitHub Releases | 1.1.0; not hardware-verified |
| macOS `.dmg` | `yarn dist:mac:public` (manual) | GitHub Releases | 1.0.0 arm64; signed, not notarized |
| npm `@lv24/wifi-*` | `npm-publish.yml` (OIDC) | npm | 1.0.1 (registry state not probed here) |
| Python launcher | `pypi-publish.yml` (OIDC) | PyPI | 1.0.1 (registry state not probed here) |
| Headless image | `ghcr-publish.yml` (manual) | GHCR | tag not verified |
| Scoop manifest | external bucket | Scoop | live at 1.1.0 per `DISTRIBUTION.md` |
| winget | fork PR | winget-pkgs | PR #475989 pending |
| Microsoft Store | Partner Center | Store | on hold (signing/licence path) |

Release order: npm first (core → backend → cli → mcp), then PyPI; desktop builds are independent.
The macOS DMG is not rebuilt for every desktop patch.

## 10. Repository map

| Path | Role |
|---|---|
| `packages/desktop/` | Main, preload, CSP, provider lifecycle; renderer owns OUI |
| `native/ScanCore/` | Swift helper + entitlements |
| `packages/core/src/domain/` | Shared types (contract with ScanCore JSON) |
| `packages/core/src/scan/` | Map raw → `ObservedBss`, merge, tests |
| `packages/web/src/entities/` | Domain models + pure math (bss, scan, channel, signal, columns) |
| `packages/web/src/features/` | User capabilities (search, filters, profiles, export) |
| `packages/web/src/widgets/` | Composite UI blocks (grid, charts, sidebar, dialogs) |
| `packages/web/src/pages/` | Route-level composition (`ScanWorkbenchPage` + hooks) |
| `packages/web/src/shared/` | UI kit, i18n, IPC contracts, persistence, pure libs |
| `packages/web/src/vendor/` | OUI registry |
| `data/oui/` | Bundled IEEE snapshot |

### Feature-Sliced Design rules (enforced)

- Layer order is one-way: `shared → entities → features → widgets → pages → app`.
  A lower layer never imports a higher one.
- Every slice exposes a public API via its `index.ts`; other slices import only that barrel,
  never internal files.
- `entities/*` contains pure models and math (no React, no i18n catalogs); `features/*` owns
  user capabilities; `widgets/*` composes UI; `pages/*` wires state and side effects.
- `yarn check:boundaries` (`scripts/check-boundaries.mjs`) fails on layer-order or deep-import
  violations; it runs before release.

## 11. Security notes (IPC)

- Helper listens on loopback only; token auth on socket/TCP.
- No cloud upload of scan results by default.
- Crash/analytics: avoid raw BSSID logging (hash or strip).
- Public builds omit the commercial MUI key; `check:public-bundle` verifies no key leaks.

See [`PERMISSIONS.md`](PERMISSIONS.md) and [`PRIVACY.md`](PRIVACY.md).

## 12. MCP server (agents)

`@lv24/wifi-mcp` exposes the scan pipeline to MCP clients over stdio. It imports only
`@lv24/wifi-backend` (providers) and `@lv24/wifi-core` (domain, issues, utilization) — never the
web renderer. Tools: `wifi_providers`, `wifi_scan`, `wifi_network`, `wifi_summary`,
`wifi_channels`, `wifi_issues`. Results are cached for 30 s; concurrent calls are serialized.
See [`MCP.md`](MCP.md).

## 13. Flutter client (second UI)

A **Flutter** app under [`flutter/`](../flutter/) shares **`packages/scan_domain`**,
**`packages/scan_core_client`**, and **`native/ScanCore`** on macOS with this Electron stack.
Mobile and non-macOS desktop builds start in **demo fixtures** until platform adapters exist;
capability limits (especially **iOS** vs CoreWLAN) are documented in [`FLUTTER.md`](FLUTTER.md).

## 14. Invariants and failure modes

- **Honesty over completeness.** A missing value is unknown, never `0`, `""` or a guess.
- **Every degrade is visible.** Demo/cached/redacted states carry a source or banner.
- **The helper is optional.** Missing, crashed or unsigned helper → fixtures, scan keeps working.
- **Pacing floor.** Main enforces ≥ 3000 ms between scans; ScanCore also paces its loop.
- **Read-only MCP.** No tool writes files, changes settings or enters demo mode implicitly.
- **License boundary.** Current source Apache-2.0; pre-relicense artifacts stay MIT.

## 15. Extension points

- **New OS provider:** implement the provider contract in `packages/backend`, declare capability
  flags, add fixtures and a CLI/MCP snapshot test. Do not leak platform types into `core`.
- **New renderer surface:** import `core`/`backend` only; reuse `ScanSnapshot` and `ObservedBss`.
- **New MCP tool:** add it in `packages/mcp`, keep it read-only, bound output (`limit`, `fields`).
- **New field:** extend the domain type, map it in every provider, expose capability flags, update
  `SPEC.md` and `PARITY-GAP.md`.

## 16. Related docs and decisions

- [`SPEC.md`](SPEC.md) — field availability and heuristics.
- [`PERMISSIONS.md`](PERMISSIONS.md) — macOS Location/TCC.
- [`DISTRIBUTION.md`](DISTRIBUTION.md) — channel matrix and blockers.
- [`RELEASE.md`](RELEASE.md) — signing, notarization, public artifacts.
- [`PACKAGES.md`](PACKAGES.md) — npm layout and Trusted Publishing.
- [`FLUTTER.md`](FLUTTER.md) — second client and platform limits.
- [`PARITY-GAP.md`](PARITY-GAP.md) — deliberate non-goals.

Unknowns kept visible: the Microsoft Store path has no free trusted certificate; winget PR
#475989 is pending; the macOS DMG is arm64-only and not notarized; the GHCR image tag was not
verified in this pass.
