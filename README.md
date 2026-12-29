<div align="center">

<img src="assets/icon-1024.png" width="128" height="128" alt="AIMWDebugger icon" />

# AIMWDebugger

**AI Mobile Web Debugger.** Give your AI agent eyes and hands on real mobile WebViews.

An AI-native debugging workbench for iOS, Android, and H5 pages — with a complete
Model Context Protocol server built in.

[![Platform](https://img.shields.io/badge/platform-macOS%2012%2B%20%C2%B7%20Apple%20Silicon-0b0c1f?logo=apple&logoColor=white)](#-requirements)
[![Website](https://img.shields.io/badge/website-AIMWDebugger-22d3ee)](https://mergedao.github.io/AIMWDebugger/)
[![Release](https://img.shields.io/github/v/release/mergedao/AIMWDebugger?color=12b8d4&label=release)](https://github.com/mergedao/AIMWDebugger/releases)
[![Downloads](https://img.shields.io/github/downloads/mergedao/AIMWDebugger/total?color=0ea5b7&label=downloads)](https://github.com/mergedao/AIMWDebugger/releases)
[![MCP](https://img.shields.io/badge/MCP-34%20tools%20%C2%B7%203%20prompts%20%C2%B7%207%20resources-12b8d4)](#-mcp-at-a-glance)
[![Signed by](https://img.shields.io/badge/signed%20by-Merge-0ea5b7)](#-verify-the-signature)
[![Sponsor](https://img.shields.io/badge/Sponsor-%E2%9D%A4%EF%B8%8F-ec4899)](#sponsor)
[![License](https://img.shields.io/badge/license-proprietary-64748b)](LICENSE)

**English** · [简体中文](README.zh-CN.md) · [日本語](README.ja.md)

<img src="assets/banner.png" alt="AIMWDebugger — AI Mobile Web Debugger for real mobile WebViews" width="100%" />

</div>

---

## ✨ Why AIMWDebugger?

Mobile H5 bugs live in the last place your AI coding agent can reach: the **actual
WebView on the actual phone**. AIMWDebugger fixes that.

- 🧠 **Built for agents.** A complete MCP server is embedded in the desktop app —
  34 tools (WebView/CDP + ADB deep-diagnostics), 3 guided prompts, and 7 resources.
  No plugins, no cloud, no glue scripts.
- 👁 **Real perception.** Live screenshots, indexed interactive-element snapshots
  (`e1`, `e2`, …), DOM text/HTML, console logs, JS stack traces, and network
  requests **with decoded response bodies**.
- 👆 **Real interaction.** Touch taps, typing that works with React/Vue controlled
  inputs, key presses, swipes, long-press, navigation, and smart waits — dispatched
  through Chrome DevTools Protocol to the real device.
- 🧰 **A serious human workbench too.** A full DevTools-powered UI — on the latest
  Chrome DevTools frontend — for Elements, Console, Network, Sources, Application,
  React DevTools, and more.
- 📱 **iOS + Android + H5.** Native discovery over usbmuxd and ADB, plus desktop
  Safari WebDriver and Chrome remote targets.
- 🎨 **Designed to feel native.** Cyan theme (light / dark / follow system),
  instant 简体中文 ↔ English switching, a compact centered home, and a bottom-left
  dock for theme & language, setup guide, diagnostics, and settings.
- 🔒 **Local by default.** Binds to `127.0.0.1`, no telemetry, no account, works offline.

---

## 📸 Screenshots

<p align="center">
  <img src="assets/screenshots/home-dark.png" width="49%" alt="AIMWDebugger home (dark): compact centered MCP dashboard with device status" />
  <img src="assets/screenshots/home-light.png" width="49%" alt="AIMWDebugger home in the light theme" />
</p>
<p align="center">
  <img src="assets/screenshots/appearance-dark.png" width="24%" alt="Theme and language panel" />
  <img src="assets/screenshots/guide-dark.png" width="24%" alt="Device setup guide" />
  <img src="assets/screenshots/diagnostics-dark.png" width="24%" alt="Device diagnostics" />
  <img src="assets/screenshots/settings-dark.png" width="24%" alt="Settings: MCP server, Safari adapters, advanced config" />
</p>

<p align="center"><sub>Home in dark / light · Theme &amp; language · Setup guide · Diagnostics · Settings &amp; MCP — the four panels live in the bottom-left dock</sub></p>

---

## 🎬 Demo

<p align="center">
  <a href="assets/demo/demo.mp4" title="Watch the full 37-second demo (MP4)">
    <img src="assets/demo/demo.gif" width="92%" alt="AIMWDebugger demo — connect a real Android device, inspect its H5 page in live Chrome DevTools, and let an MCP agent tap through the page" />
  </a>
</p>

<p align="center"><sub>Recorded on a real Android device · 37s · <a href="assets/demo/demo.mp4">Watch the full MP4</a> · <a href="assets/demo/poster.png">Poster</a></sub></p>

---

## 🚀 Quick start

1. **Download** `AIMWDebugger-1.0.0-arm64.dmg` from
   [**Releases**](https://github.com/mergedao/AIMWDebugger/releases/latest).
2. **Install** — open the DMG and drag **AIMWDebugger** into **Applications**.
3. **First launch** — right-click → **Open** (the build is signed by *Merge* but not
   notarized), or run:

   ```bash
   xattr -cr /Applications/AIMWDebugger.app
   open /Applications/AIMWDebugger.app
   ```

4. **Connect a phone** — enable USB debugging (Android) or Web Inspector (iOS), open
   your H5 page, and pick it in the sidebar.
5. **Connect your agent** — the MCP server is already running at
   `http://127.0.0.1:47920/mcp`. Check it:

   ```bash
   curl -s http://127.0.0.1:47920/health
   ```

> Full walkthrough: [docs/INSTALL.md](docs/INSTALL.md)

---

## 🤖 Connect your AI agent

**Claude Code**

```bash
claude mcp add --transport http aimwdebugger http://127.0.0.1:47920/mcp
```

**Cursor** — `~/.cursor/mcp.json` (or `.cursor/mcp.json` in a project):

```json
{
  "mcpServers": {
    "aimwdebugger": {
      "url": "http://127.0.0.1:47920/mcp"
    }
  }
}
```

**Codex** — `~/.codex/config.toml`:

```toml
[mcp_servers.aimwdebugger]
url = "http://127.0.0.1:47920/mcp"
```

**SSE-only client** — point it to `http://127.0.0.1:47920/sse`.

**stdio-only client** — use the bundled zero-dependency bridge:

```json
{
  "mcpServers": {
    "aimwdebugger": {
      "command": "node",
      "args": [
        "/Applications/AIMWDebugger.app/Contents/Resources/mcp-stdio-bridge.mjs",
        "http://127.0.0.1:47920/mcp"
      ]
    }
  }
}
```

In the app, open the gear at the bottom of the sidebar (or press `⌘,`) for the
**Settings & MCP** panel: live server status, port (default `47920`), one-click
**copy agent JSON**, desktop Safari adapters, and advanced config.

Then just ask your agent:

> *"Open the H5 page on my phone, tap the login button, and tell me why the request
> to /api/login fails."*

The agent will call `list_devices` → `select_target` → `screenshot` →
`snapshot_elements` → `click` → `get_errors` → `list_network_requests` →
`get_network_detail` and report the root cause.

More client configs: [docs/MCP.md → Connect a client](docs/MCP.md#connect-a-client).

---

## 🧰 MCP at a glance

| | Count | Highlights |
| --- | --- | --- |
| **Tools** | 34 | devices, screenshots, element snapshots, tap/type/swipe, JS eval, console, errors, network + bodies, storage, raw CDP, plus 12 Android ADB deep-diagnostics tools |
| **Prompts** | 3 | `debug_page`, `investigate_network_failure`, `reproduce_user_flow` |
| **Resources** | 7 | `mobile://status`, `devices`, `page`, `errors`, `console`, `network`, `skill` |
| **Transports** | 3 | Streamable HTTP · HTTP + SSE · stdio bridge |

<details>
<summary><b>All 34 tools</b> (click to expand)</summary>

| Category | Tool | What it does |
| --- | --- | --- |
| Devices | `list_devices` | List connected devices, debuggable apps, and WebView targets |
| Devices | `select_target` | Attach to a target and enable console / error / network capture |
| Perception | `get_page_info` | URL, title, viewport, DPR, scroll, user agent, capture counters |
| Perception | `screenshot` | Live screenshot as an image (JPEG/PNG, optional full page) |
| Perception | `snapshot_elements` | Indexed interactive elements with refs, text, role, box, selector |
| Perception | `get_dom` | Text, cleaned HTML, or outerHTML of the page or a selector |
| Interaction | `click` | Tap/click by ref, selector, or coordinates (double-click supported) |
| Interaction | `type_text` | Type into inputs / textareas / contenteditable, optional submit |
| Interaction | `press_key` | Enter, Escape, Backspace, Tab, arrows, with modifiers |
| Interaction | `scroll_or_swipe` | Scroll page/container or simulate touch swipe (from → to) |
| Interaction | `hover_or_long_press` | Hover or mobile long-press with custom duration |
| Interaction | `navigate` | goto / reload / back / forward |
| Interaction | `wait_for` | Wait for selector or text (visible/hidden) or a delay |
| Interaction | `evaluate_js` | Run arbitrary JS (async supported) and get JSON result |
| Observability | `get_console_logs` | Console messages filtered by level and search |
| Observability | `get_errors` | JS exceptions + console errors + failed requests + 4xx/5xx |
| Observability | `list_network_requests` | Requests with method, URL, status, timing, type, failure |
| Observability | `get_network_detail` | Headers, POST payload, decoded response body |
| Observability | `clear_captures` | Clear console / error / network buffers |
| Storage | `get_storage` | Cookies (incl. HttpOnly), localStorage, sessionStorage |
| Storage | `set_storage` | Set / delete localStorage, sessionStorage, or cookie |
| Power | `send_cdp` | Raw Chrome DevTools Protocol command escape hatch |
| Android / ADB | `adb_devices` | Android devices visible to ADB (serial, state, model) |
| Android / ADB | `adb_logcat` | Recent logcat output with tag/level filters — crashes, ANR, WebView console |
| Android / ADB | `adb_packages` | Installed packages (optionally filtered) |
| Android / ADB | `adb_processes` | Running processes with PID, user, CPU and memory |
| Android / ADB | `adb_meminfo` | Device memory summary (`dumpsys meminfo`) |
| Android / ADB | `adb_top` | Top CPU-consuming processes (`top -n 1`) |
| Android / ADB | `adb_activity` | Foreground activity and focused window |
| Android / ADB | `adb_network` | Network connectivity, interfaces and routes |
| Android / ADB | `adb_battery` | Battery level and charging state |
| Android / ADB | `adb_screencap` | Full device screen capture (whole display, not just the WebView) |
| Android / ADB | `adb_touch` | Inject tap / swipe / text / keyevent on the device |
| Android / ADB | `adb_wm` | Display size and density (`wm size` / `wm density`) |

</details>

Full parameter reference, prompts, resources, and examples → **[docs/MCP.md](docs/MCP.md)**

---

## 🔍 How it works

```text
AI Agent (MCP client)
      │  Streamable HTTP · SSE · stdio bridge
      ▼
AIMWDebugger desktop app
  ├─ Embedded MCP server  (127.0.0.1:47920, zero dependencies)
  └─ Device adaptor ── USB / local network ──► iOS · Android · Safari · Chrome
```

- **One session, two users** — the human DevTools UI and your AI agent share the same
  attached target; MCP CDP traffic uses a private ID range and never confuses the UI.
- **Event mirroring** — console, exceptions, and network traffic are silently captured
  into in-memory ring buffers while the DevTools UI still receives everything.
- **Resilient tools** — native CDP input with DOM fallbacks; element snapshots return
  compact refs so agents spend fewer tokens.

Read more → **[docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)**

---

## 📋 Requirements

| | |
| --- | --- |
| **Mac** | Apple Silicon (arm64) |
| **macOS** | 12.0 Monterey or later |
| **Android** | USB debugging on; `adb` in PATH (Android SDK Platform-Tools) |
| **iOS** | USB + Trust; *Settings → Safari → Advanced → Web Inspector* on |
| **Agent** | Any MCP client — Claude Code, Cursor, Codex, Windsurf, Cline, Zed, … |

---

## 🔐 Verify the signature

Every release is signed with the **Merge** identity (`CN=Merge, O=Merge`):

```bash
codesign -dv /Applications/AIMWDebugger.app 2>&1 | grep -E 'Identifier|Authority'
# Identifier=dev.merge.aimwdebugger
# Authority=Merge

codesign --verify --deep --strict /Applications/AIMWDebugger.app && echo "signature OK"
shasum -a 256 ~/Downloads/AIMWDebugger-1.0.0-arm64.dmg   # compare with SHA256SUMS.txt
```

AIMWDebugger is **proprietary, closed-source** software; this repository hosts docs
and release binaries only. See [LICENSE](LICENSE) and [SECURITY.md](SECURITY.md).

---

## 🩺 Troubleshooting

| Symptom | Fix |
| --- | --- |
| "App is damaged / cannot be opened" | Right-click → Open, or `xattr -cr /Applications/AIMWDebugger.app` |
| No debuggable apps on Android | Check `adb devices`, accept the RSA prompt, bring the WebView to foreground |
| iPhone not listed | Trust the Mac, enable Web Inspector, restart the app |
| Port 47920 in use | Change the port in **Settings & MCP** (bottom-left dock, or `⌘,`) |
| Client sees no tools | Confirm `http://127.0.0.1:47920/mcp` (or `/sse`), restart the client |

More → **[docs/FAQ.md](docs/FAQ.md)**

---

## 📚 Documentation

- [Install & first launch](docs/INSTALL.md)
- [MCP reference: tools, prompts, resources, client configs](docs/MCP.md)
- [Architecture](docs/ARCHITECTURE.md)
- [FAQ & troubleshooting](docs/FAQ.md)
- [Changelog](CHANGELOG.md)
- [Security policy](SECURITY.md)
- [Contributing](CONTRIBUTING.md)
- [Code of conduct](CODE_OF_CONDUCT.md)

---

<a id="sponsor"></a>
## ❤️ Sponsor

AIMWDebugger is free, local-first, and built in my spare time. If it saves you time, scan any QR code below to support ongoing development — thank you! ❤️

<table align="center">
  <tr>
    <td align="center" width="25%">
      <img src="assets/donate/wechat.png" width="150" alt="WeChat Pay QR code" /><br/>
      <sub><b>WeChat Pay</b></sub>
    </td>
    <td align="center" width="25%">
      <img src="assets/donate/alipay.png" width="150" alt="Alipay QR code" /><br/>
      <sub><b>Alipay</b></sub>
    </td>
    <td align="center" width="25%">
      <img src="assets/donate/bmc.png" width="150" alt="Buy Me a Coffee QR code" /><br/>
      <sub><b>Buy Me a Coffee</b></sub>
    </td>
    <td align="center" width="25%">
      <img src="assets/donate/crypto.png" width="150" alt="Crypto address QR code" /><br/>
      <sub><b>Crypto</b></sub>
    </td>
  </tr>
</table>

- ☕ **Buy Me a Coffee:** [Buy me a coffee →](https://buymeacoffee.com/merge)
- 💎 **Crypto (EVM):** `0x77e9a18347f493abbc730f026ac4ea4dc4e7a04b`

---

## 📄 License

Copyright © 2026 **Merge**. All rights reserved.

AIMWDebugger is proprietary software distributed as binary releases. No source code is
provided. See [LICENSE](LICENSE) for the full terms.

<div align="center">
  <sub>Built with 💜 by <b>Merge</b> — make your agents see the real mobile web.</sub>
</div>