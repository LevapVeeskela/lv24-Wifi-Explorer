# Documentation index — LV24 WiFi Explorer

`docs/` has **19 top-level Markdown files**: 18 documents plus this index. Diagram sources live
in [architecture/](architecture/), screenshots in `assets/`. Start with the architecture front
door; everything else is reference or history.

## Start here

| Doc | Audience | Why read it |
|---|---|---|
| [ARCHITECTURE.md](ARCHITECTURE.md) | engineers, agents | Process model, IPC, fallbacks, distribution, invariants |
| [SPEC.md](SPEC.md) | product, engineers | Field availability, issue heuristics, `.lv24scan` |
| [PERMISSIONS.md](PERMISSIONS.md) | support, engineers | macOS Location/TCC, signing, demo mode |
| [PARITY-GAP.md](PARITY-GAP.md) | product, users | What v1 deliberately does not do |

## Clients and agents

| Doc | Audience | Contents |
|---|---|---|
| [MCP.md](MCP.md) | agent users, integrators | Six tools, client configs, macOS helper env, caveats |
| [FLUTTER.md](FLUTTER.md) | mobile engineers | Dual-client architecture, shared Dart packages |
| [FLUTTER-MOBILE-SCAN.md](FLUTTER-MOBILE-SCAN.md) | mobile engineers | iOS/Android scan limits and the v1 plan |

## Release, packaging, distribution

| Doc | Audience | Contents |
|---|---|---|
| [RELEASE.md](RELEASE.md) | maintainers | Version bump, signing, notarization, public vs private builds |
| [DISTRIBUTION.md](DISTRIBUTION.md) | maintainers | Channel matrix, winget, Scoop, Chocolatey, AppImageHub, Homebrew |
| [DISTRIBUTION-MICROSOFT-STORE.md](DISTRIBUTION-MICROSOFT-STORE.md) | maintainers | Store path, MSIX vs MSI/EXE, signing, licences |
| [store-listing-microsoft-store.md](store-listing-microsoft-store.md) | maintainers | Partner Center copy deck (Microsoft Store only) |
| [PACKAGES.md](PACKAGES.md) | maintainers | npm layout, Trusted Publishing, GHCR, GitHub Packages |
| [pypi.md](pypi.md) | maintainers | Python launcher, PyPI Trusted Publishing |
| [CODE-SIGNING.md](CODE-SIGNING.md) | maintainers, users | What is signed, who approves, how to verify |

## Policy and legal

| Doc | Audience | Contents |
|---|---|---|
| [PRIVACY.md](PRIVACY.md) | users, store reviewers | Local processing, no telemetry, retention |

## Historical (do not treat as current)

| File | Status |
|---|---|
| [AUDIT-2026-11-08.md](AUDIT-2026-11-08.md) | **Historical audit** (Russian). Records the state before the MIT → Apache-2.0 relicense on 2026-11-17. |
| [AUDIT-2026-11-10-WINDOWS.md](AUDIT-2026-11-10-WINDOWS.md) | **Historical audit** of Windows live scanning. |
| [IMPLEMENTATION_PLAN.md](IMPLEMENTATION_PLAN.md) | **Historical plan** (Russian) from the initial build. |
| [research/](research/) | **Historical inputs** (10 files): capability matrix, clean-room search, domain model, Electron donor notes, GitHub publish recipe, MUI playbook, product/UI specs, ScanCore architecture, stack template. Kept as evidence, not as current documentation. |

## Diagrams

| File | Purpose |
|---|---|
| [architecture/README.md](architecture/README.md) | Generated index: `.mmd` sources plus committed SVG/PNG |

## Outside `docs/`

| File | Purpose |
|---|---|
| [`../README.md`](../README.md) | Product front door, versions, quick starts |
| [`../AGENTS.md`](../AGENTS.md) | Agent entry and invariants |
| [`../llms.txt`](../llms.txt) | Plain-text index for LLM clients |
| [`../CHANGELOG.md`](../CHANGELOG.md) | Release history |
| [`../CONTRIBUTING.md`](../CONTRIBUTING.md) | Contribution flow |

## Conventions

- Diagrams: `.mmd` is the source; `.svg`/`.png` are generated with `lv24-diagram` and
  committed. Never hand-edit the generated files.
- One source of truth per fact: versions and channel state in the README table; commands in
  the README; design in `ARCHITECTURE.md`; agent rules in `AGENTS.md`.
- Anything unverified is marked as such instead of being presented as live state.
