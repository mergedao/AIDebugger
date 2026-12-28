# Changelog

All notable changes to AIDebugger are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.0] — 2026-12-28

First public release. 🎉

### Desktop app

- Native macOS workbench (Apple Silicon, macOS 12+) for debugging real iOS and
  Android WebViews, browser pages, and in-app H5 / Hybrid / mini-program pages.
- Real-time device discovery: USB iOS devices, Android devices via ADB, and desktop
  Safari / Chrome network targets.
- Full Chrome DevTools Protocol experience for mobile targets: Elements, Console,
  Network, Sources, Application, React DevTools, and more.
- Live device screenshots, interactive DOM snapshots, and human-like touch, mouse,
  and keyboard input.
- New AIDebugger visual identity: violet→cyan theme, custom app icon (PNG / ICNS /
  ICO / SVG), and refreshed settings, onboarding, and mobile setup guide.
- Bundle signed with the **Merge** code-signing identity (`CN=Merge, O=Merge`).

### Embedded MCP server

- **22 tools** covering device discovery, screenshots, DOM snapshots, clicking,
  typing, key presses, scrolling/swiping, hover/long-press, navigation, waiting,
  JavaScript evaluation, console logs, error reports, network inspection with
  response bodies, storage/cookies, and raw CDP.
- **3 built-in prompts**: `debug_page`, `investigate_network_failure`,
  `reproduce_user_flow` — guided workflows agents can pull directly.
- **6 resources + 1 template**: `mobile://status`, `mobile://devices`,
  `mobile://page`, `mobile://errors`, `mobile://console`, `mobile://network`,
  and `mobile://network/{requestId}`.
- **Transports**: Streamable HTTP (`POST/GET/DELETE /mcp`), legacy HTTP + SSE
  (`GET /sse` + `POST /messages`), health endpoint (`GET /health`), and a
  zero-dependency stdio bridge for stdio-only clients.
- Settings panel (**AI Agent · MCP 服务**) to start/stop the server, change the local
  port (default `47920`), copy agent configuration JSON, and clear capture buffers.
  Server is enabled by default on `127.0.0.1`.

### Documentation

- Trilingual README: English, 简体中文, 日本語.
- Guides: [Install](docs/INSTALL.md), [MCP reference](docs/MCP.md),
  [Architecture](docs/ARCHITECTURE.md), [FAQ & troubleshooting](docs/FAQ.md).

[1.0.0]: https://github.com/mergedao/AIDebugger/releases/tag/v1.0.0