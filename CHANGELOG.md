# Changelog

All notable changes to AIMWDebugger are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.0] — 2026-12-28

First public release. 🎉

### Desktop app

- Named **AIMWDebugger — AI Mobile Web Debugger** (bundle id `dev.merge.aimwdebugger`).
- Native macOS workbench (Apple Silicon, macOS 12+) for debugging real iOS and
  Android WebViews, browser pages, and in-app H5 / Hybrid / mini-program pages.
- Real-time device discovery: USB iOS devices, Android devices via ADB, and desktop
  Safari / Chrome network targets.
- Full Chrome DevTools Protocol experience for mobile targets: Elements, Console,
  Network, Sources, Application, React DevTools, and more.
- Bundled the latest `chrome-devtools-frontend` build (v1.0.1780921) with native
  embedding support, bringing the modern DevTools architecture and fixing
  Performance / Recorder compatibility with the Electron 41 (Chromium 146) backend.
  All dynamically imported CodeMirror language chunks ship with the app, so the
  **Application** panel loads its resource tree, Local/Session Storage, cookies
  and other storage data correctly.
- Live device screenshots, interactive DOM snapshots, and human-like touch, mouse,
  and keyboard input.
- New AIMWDebugger visual identity: custom app icon (PNG / ICNS / ICO / SVG) and the
  **Cyan** theme (light / dark / follow system) on the same warm-neutral surface
  palette as the internal build, with a cyan accent.
- Redesigned interface: a compact, centered home with the MCP dashboard and device
  status; **主题与语言 / Theme & language**, **配置引导 / Setup guide**,
  **设备诊断 / Diagnostics** and **设置与 MCP / Settings & MCP** moved to a
  bottom-left dock and shown inline instead of large pop-ups.
- Instant in-app language switch: **简体中文 ↔ English** for menus, panels and hints,
  remembered across launches.
- Fixed the bug where opening Settings / Setup / Diagnostics once could lock the
  window into that view: panel visibility is no longer persisted in `config.json`,
  legacy flags are normalised on launch, every panel has a back button, and an open
  panel stays put while the device list refreshes (it only dismisses when you pick
  a page in the sidebar).
- Bundle signed with the **Merge** code-signing identity (`CN=Merge, O=Merge`).

### Embedded MCP server

- **34 tools** covering device discovery, screenshots, DOM snapshots, clicking,
  typing, key presses, scrolling/swiping, hover/long-press, navigation, waiting,
  JavaScript evaluation, console logs, error reports, network inspection with
  response bodies, storage/cookies, and raw CDP — plus **12 Android ADB
deep-diagnostics tools** (`adb_devices`, `adb_logcat`, `adb_packages`,
  `adb_processes`, `adb_meminfo`, `adb_top`, `adb_activity`, `adb_network`,
  `adb_battery`, `adb_screencap`, `adb_touch`, `adb_wm`).
- **3 built-in prompts**: `debug_page`, `investigate_network_failure`,
  `reproduce_user_flow` — guided workflows agents can pull directly.
- **7 resources**: `mobile://status`, `mobile://devices`, `mobile://page`,
  `mobile://errors`, `mobile://console`, `mobile://network`, and `mobile://skill`
  (a complete agent playbook for initialization and debugging).
- **Transports**: Streamable HTTP (`POST/GET/DELETE /mcp`), legacy HTTP + SSE
  (`GET /sse` + `POST /messages`), health endpoint (`GET /health`), and a
  zero-dependency stdio bridge for stdio-only clients.
- **Settings & MCP** panel to start/stop the server, change the local port (default
  `47920`), copy agent configuration JSON or a ready-made Skill document, toggle
  desktop Safari adapters, edit advanced config, and clear capture buffers.
  Server is enabled by default on `127.0.0.1`.

### Documentation

- Trilingual README: English, 简体中文, 日本語.
- Guides: [Install](docs/INSTALL.md), [MCP reference](docs/MCP.md),
  [Architecture](docs/ARCHITECTURE.md), [FAQ & troubleshooting](docs/FAQ.md).
- 37-second product demo recorded on a real Android device: `assets/demo/demo.mp4`,
  inline preview GIF, poster, and a Demo section in all three READMEs.
- Sponsor entry (`#sponsor` + GitHub Funding custom link) with WeChat Pay / Alipay
  support card in all three READMEs.
- Documentation counts and MCP tables corrected to 34 tools / 3 prompts / 7 resources;
  badge palette aligned with the Cyan theme.

[1.0.0]: https://github.com/mergedao/AIMWDebugger/releases/tag/v1.0.0