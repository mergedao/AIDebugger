# MCP Reference

AIMWDebugger embeds a complete [Model Context Protocol](https://modelcontextprotocol.io)
server that bridges AI agents to real mobile WebViews and Android devices. Everything is local and
zero-dependency — it is built into the desktop app.

- **Default endpoint:** `http://127.0.0.1:47920/mcp`
- **Protocol:** MCP JSON-RPC 2.0 over Streamable HTTP, legacy HTTP + SSE, or stdio via the bundled bridge
- **Capabilities:** `tools` (34), `prompts` (3), `resources` (7)
- **Server name:** `AIMWDebugger Mobile DevTools MCP`

## Transports

| Transport | Endpoint | Use with |
| --- | --- | --- |
| **Streamable HTTP** (recommended) | `POST/GET/DELETE http://127.0.0.1:47920/mcp` | Claude Code, Cursor, Codex, Windsurf, modern clients |
| **HTTP + SSE** (legacy) | `GET /sse` → `POST /messages?sessionId=…` | Older MCP clients that only speak SSE |
| **stdio bridge** | `node /Applications/AIMWDebugger.app/Contents/Resources/mcp-stdio-bridge.mjs` | stdio-only clients (Claude Desktop, etc.) |
| **Health / status** | `GET http://127.0.0.1:47920/health` | Monitoring, scripts |

The port can be changed in **Settings & MCP** (bottom-left dock, or `⌘,`; valid range 1024–65535).
The server only binds to `127.0.0.1`.

## Connect a client

### Claude Code

```bash
claude mcp add --transport http aimwdebugger http://127.0.0.1:47920/mcp
```

### Cursor

`~/.cursor/mcp.json` (or project `.cursor/mcp.json`):

```json
{
  "mcpServers": {
    "aimwdebugger": {
      "url": "http://127.0.0.1:47920/mcp"
    }
  }
}
```

### Codex

`~/.codex/config.toml`:

```toml
[mcp_servers.aimwdebugger]
url = "http://127.0.0.1:47920/mcp"
```

### Generic Streamable HTTP client

```json
{
  "mcpServers": {
    "aimwdebugger": {
      "url": "http://127.0.0.1:47920/mcp"
    }
  }
}
```

### SSE-compatible client

```json
{
  "mcpServers": {
    "aimwdebugger": {
      "url": "http://127.0.0.1:47920/sse"
    }
  }
}
```

### stdio-only client (bridge)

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

The bridge accepts the endpoint as the first argument or via `AIDEBUGGER_MCP_URL`.

## Tools (34)

### Devices & targets

| Tool | What it does | Key arguments |
| --- | --- | --- |
| `list_devices` | List connected iOS / Android devices, debuggable apps, and WebView/browser targets (`targetId`, title, URL). | — |
| `select_target` | Attach to a target by `targetId`. Enables console, error, and network capture automatically. | `targetId`, `clearCaptures` |

### Perception

| Tool | What it does | Key arguments |
| --- | --- | --- |
| `get_page_info` | URL, title, viewport, DPR, scroll position, user agent, capture counters. | — |
| `screenshot` | Live screenshot returned as an image for vision models. | `format` (`jpeg`/`png`), `quality`, `fullPage` |
| `snapshot_elements` | Visible interactive elements with short refs (`e1`, `e2`, …), text, role, value, box, CSS selector. | `maxElements`, `includeHidden` |
| `get_dom` | Readable text, cleaned HTML, or outerHTML of the page or a selector. | `selector`, `mode` (`text`/`html`/`outerHTML`), `maxLength` |

### Interaction

| Tool | What it does | Key arguments |
| --- | --- | --- |
| `click` | Tap/click by element ref, CSS selector, or `(x, y)`. Dispatches real CDP input with a DOM fallback. | `ref` / `selector` / `x`,`y`, `doubleClick` |
| `type_text` | Focus an input/textarea/contenteditable and type text (works with React/Vue controlled inputs). | `text`, `ref` / `selector`, `clear`, `submit` |
| `press_key` | Keyboard key press such as `Enter`, `Escape`, `Backspace`, `Tab`, arrows. | `key`, `modifiers` |
| `scroll_or_swipe` | Scroll the page/container or simulate a touch swipe gesture. | `direction`, `distance`, `selector`, `fromX/Y`,`toX/Y` |
| `hover_or_long_press` | Hover an element or perform a mobile long-press. | `ref`/`selector`/`x`,`y`, `mode` (`hover`/`longPress`), `durationMs` |
| `navigate` | Go to a URL, reload, or go back/forward in history. | `url`, `action` (`goto`/`reload`/`back`/`forward`), `ignoreCache` |
| `wait_for` | Wait until a selector/text appears or disappears, or wait a fixed delay. | `selector`, `text`, `state` (`visible`/`hidden`), `delayMs`, `timeoutMs` |
| `evaluate_js` | Evaluate arbitrary JavaScript (async supported) in the page and return the JSON result. | `expression`, `awaitPromise` |

### Observability

| Tool | What it does | Key arguments |
| --- | --- | --- |
| `get_console_logs` | Captured `console.*` / `Log` messages with level filtering and search. | `level`, `search`, `limit`, `clear` |
| `get_errors` | Consolidated report: uncaught exceptions + stack, `console.error`, failed requests, HTTP 4xx/5xx. | `limit`, `clear` |
| `list_network_requests` | Captured HTTP/HTTPS/XHR/Fetch/WS requests with method, URL, status, duration, type, failure. | `urlPattern`, `method`, `resourceType`, `statusMin`, `onlyFailed`, `limit` |
| `get_network_detail` | Full request/response headers, POST payload, and decoded response body for one request. | `requestId`, `includeBody`, `maxBodyLength` |
| `clear_captures` | Clear console, error, and network buffers. | — |

### Storage & escape hatch

| Tool | What it does | Key arguments |
| --- | --- | --- |
| `get_storage` | Read cookies (including HttpOnly), `localStorage`, and `sessionStorage`. | `includeCookies`, `includeLocalStorage`, `includeSessionStorage` |
| `set_storage` | Set or delete a `localStorage` / `sessionStorage` / cookie entry. | `store`, `key`, `value`, `delete`, `domain`, `path` |
| `send_cdp` | Escape hatch: send any raw Chrome DevTools Protocol command to the active target. | `method`, `params` |

### Android / ADB deep diagnostics

| Tool | What it does | Key arguments |
| --- | --- | --- |
| `adb_devices` | List Android devices visible to ADB (serial, state, model). | — |
| `adb_logcat` | Recent logcat output; filter by tag and level, cap lines, or clear the buffer. | `tag`, `level`, `lines`, `clear` |
| `adb_packages` | Installed packages, optionally filtered by name fragment. | `filter` |
| `adb_processes` | Running processes with PID, user and CPU/memory. | — |
| `adb_meminfo` | Memory summary (`dumpsys meminfo`). | `package` |
| `adb_top` | Top CPU-consuming processes (`top -n 1`). | — |
| `adb_activity` | Current foreground activity and focused window. | — |
| `adb_network` | Connectivity, interfaces and routes. | — |
| `adb_battery` | Battery level and charging state. | — |
| `adb_screencap` | Full device display screenshot (raw `screencap`). | — |
| `adb_touch` | Inject tap / swipe / text / keyevent on the device. | `action`, `x`, `y`, `text`, `key` |
| `adb_wm` | Display size and density (`wm size` / `wm density`). | — |

## Prompts (3)

Prompts are ready-made workflows the agent can fetch with `prompts/get`.

| Prompt | Purpose | Arguments |
| --- | --- | --- |
| `debug_page` | End-to-end checklist: page info → screenshot → elements → errors → network → reproduce → diagnosis. | `focus` (optional symptom) |
| `investigate_network_failure` | Find failing requests, inspect payload/response body, correlate with console errors. | `urlPattern` (optional) |
| `reproduce_user_flow` | Step through a user flow on the real device and verify each step visually. | `steps` (required) |

## Resources (7)

| URI | Contents |
| --- | --- |
| `mobile://status` | Server status, active target, counters, tool-call stats |
| `mobile://devices` | Connected devices, apps, and targets |
| `mobile://page` | Active page info |
| `mobile://errors` | Captured console & network errors |
| `mobile://console` | Captured console logs |
| `mobile://network` | Captured network requests |
| `mobile://skill` | Complete agent skill: MCP initialization, all 34 tools, and mobile debugging playbooks |

## Example: a complete agent loop

```text
1. list_devices                          → find targetId of the H5 page
2. select_target { targetId }            → attach + enable capture
3. screenshot                            → see the current screen
4. snapshot_elements                     → get refs e1..eN
5. click { ref: "e7" }                   → tap the login button
6. type_text { ref: "e3", text: "…" }    → fill an input
7. wait_for { text: "首页" }              → wait for the next screen
8. get_errors                            → any JS exceptions / failed APIs?
9. list_network_requests { onlyFailed: true }
10. get_network_detail { requestId }     → inspect the response body
11. evaluate_js { expression: "localStorage.getItem('token')" }
```

## Protocol notes

- Supported protocol versions: `2024-11-05` and later revisions (the server echoes the
  client's requested version during `initialize`).
- Session handling: `Mcp-Session-Id` response header on `initialize`; send it on
  subsequent requests. `DELETE /mcp` ends a session.
- Data retention: console, error, snapshot, and network buffers are in-memory ring
  buffers (500 / 300 / — / 500 entries). They reset on target switch, app quit, or
  `clear_captures`.
- Timeouts: CDP commands default to 20 s; screenshots 25 s; navigation/wait follows the
  tool's own timeout arguments.