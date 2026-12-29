# Architecture

AIMWDebugger is a native macOS desktop workbench that turns real device WebViews into
something an AI agent can see, touch, and debug. This page explains how the pieces fit
together. (The project is binary-only; this is a conceptual overview, not source.)

```text
┌──────────────────────────────────────────────────────────────────────────────┐
│                              AI Agent (MCP client)                           │
│                   Claude Code · Cursor · Codex · any MCP client             │
└───────────────┬──────────────────────────────┬───────────────────────────────┘
                │ Streamable HTTP (/mcp)       │ HTTP + SSE (/sse)  or  stdio bridge
                ▼                              ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│                         AIMWDebugger (macOS, Electron)                         │
│                                                                              │
│  ┌────────────────────────┐   ┌────────────────────────────────────────────┐
│  │  Embedded MCP Server   │◄──┤  Desktop UI (DevTools-powered workbench)   │
│  │  127.0.0.1:47920       │   │  Elements · Console · Network · Sources    │
│  │  22 tools / 3 prompts  │   │  Home · bottom-left dock: theme / guide /  │
│  │  6 resources           │   │  diagnostics / Settings & MCP (UI layer)   │
│  │                        │   └────────────────────────────────────────────┘
│  └───────────┬────────────┘                                                  │
│              │ CDP commands / events (multiplexed with the UI session)       │
│              ▼                                                               │
│  ┌────────────────────────┐                                                  │
│  │    Device Adaptor      │  iOS usbmuxd / WebKit · Android ADB / CDP        │
│  └───────────┬────────────┘  Desktop Safari WebDriver · Chrome targets       │
└──────────────┼───────────────────────────────────────────────────────────────┘
               │ USB / local network
     ┌─────────┴──────────┬──────────────────────┐
     ▼                    ▼                      ▼
 iOS device          Android device        Browser / WebView target
(Safari / WKWebView) (Chrome / System WebView)
```

## Layers

### 1. Device adaptor

Discovers connected iOS and Android devices, their debuggable apps, and every
WebView / browser page. It speaks each platform's native transport and normalizes
them into a Chrome DevTools Protocol (CDP) session, so every tool above works the
same way on iOS, Android, and desktop targets.

- **iOS:** device pairing over usbmuxd, WebKit inspector bridge into CDP.
- **Android:** ADB device/package discovery and WebView socket discovery into CDP.
- **Desktop:** Safari WebDriver automation sessions and remote Chrome debugging
  targets (e.g. `localhost:9222`).

### 2. Desktop workbench

A full DevTools-based UI for humans: browse targets, inspect the DOM, watch console
and network traffic, and step through the same session your agent sees. The **Settings &
MCP** panel (bottom-left dock) controls the embedded server: on/off, port, ready-to-copy
agent JSON, a copyable Skill document, live counters, and buffer clearing.

### 3. Embedded MCP server

A zero-dependency Node.js server packaged inside the app and started with it. It
attaches to the same device adaptor as the UI, issues CDP commands with a private
ID range (so responses never leak into the DevTools UI), and silently mirrors CDP
events into in-memory ring buffers for console, errors, and network capture.

- **Transports:** Streamable HTTP (`POST/GET/DELETE /mcp`), legacy HTTP + SSE
  (`GET /sse`, `POST /messages`), and a stdio bridge script for stdio-only clients.
- **Capabilities:** 22 tools, 3 prompts, 6 resources + 1 resource template.
- **Safety:** binds to `127.0.0.1` only, no telemetry, no cloud dependency.
- **Resilience:** tools fall back gracefully (for example, native input dispatch falls
  back to synthetic DOM events; CDP body reads fall back to `Network.getRequestPostData`).

### 4. Stdio bridge

`mcp-stdio-bridge.mjs` (bundled at `AIMWDebugger.app/Contents/Resources/`) is a ~60-line
dependency-free proxy that forwards newline-delimited JSON-RPC from stdin to the local
Streamable HTTP endpoint and writes responses back to stdout. Use it for clients that
cannot speak HTTP.

## Design principles

- **The real device is the source of truth.** No simulators or mocks — AIMWDebugger
  drives the actual WebView on the actual phone, including touch gestures.
- **One session, two users.** The human DevTools UI and the AI agent share the same
  attached target without fighting over CDP IDs.
- **Agent-first tool design.** Compact element refs, bounded outputs, structured error
  reports, and guided prompts keep context small and actions reliable.
- **Local by default.** Everything (device bridge, MCP server, capture buffers) stays
  on your Mac and in memory.