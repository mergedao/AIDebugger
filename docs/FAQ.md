# FAQ & Troubleshooting

## Installation

### macOS says AIMWDebugger is damaged or cannot be opened

AIMWDebugger is signed with the **Merge** identity but not notarized by Apple, so
Gatekeeper blocks the first launch. Either right-click the app → **Open** → **Open**,
or run:

```bash
xattr -cr /Applications/AIMWDebugger.app
```

Confirm the signature:

```bash
codesign -dv /Applications/AIMWDebugger.app 2>&1 | grep -E 'Identifier|Authority'
# Identifier=dev.merge.aimwdebugger
# Authority=Merge
```

### Does it run on Intel Macs?

The current release is Apple Silicon (arm64) only. Intel builds are not provided.

### Which macOS versions are supported?

macOS 12.0 Monterey and later (Apple Silicon).

## Devices

### My Android device shows up, but no debuggable apps

1. Make sure **USB debugging** is enabled and the RSA prompt was accepted.
2. Run `adb devices` in a terminal — it should list your device as `device`.
3. Open the target app on the phone and bring its WebView to the foreground. Many
   apps only expose a WebView once a page is actually loaded.
4. Some apps disable WebView debugging in release builds. Contact the app team or use
   an internal debuggable build.

### My iPhone does not appear

1. Unlock the phone and tap **Trust** on the "Trust This Computer" prompt.
2. Enable **Settings → Safari → Advanced → Web Inspector**.
3. For in-app WebViews, enable Web Inspector for the app (Settings → Safari → Advanced),
   then restart the app.
4. Re-plug the cable and reopen AIMWDebugger.

### The page opens but screenshot is blank

Some DRM-protected or hardware-accelerated surfaces do not render into screenshots.
Try `screenshot` again after scrolling slightly, or use `get_dom` / `snapshot_elements`
for non-visual inspection.

## MCP server

### Is the MCP server running?

```bash
curl -s http://127.0.0.1:47920/health
```

You should see `"ok": true`, `"running": true`, and counters. You can also check
the **Settings & MCP** panel in the bottom-left dock.

### The port 47920 is already in use

Change the port in **Settings & MCP** (e.g. `47921`) and click **Apply**, then
update your agent's URL to match. Or quit the other process
using the port: `lsof -nP -iTCP:47920 -sTCP:LISTEN`.

### My MCP client connects but sees no tools

- Make sure it uses the **Streamable HTTP** URL `http://127.0.0.1:47920/mcp`.
- Some older clients only support SSE — use `http://127.0.0.1:47920/sse` instead.
- stdio-only clients should launch the bridge:
  `node /Applications/AIMWDebugger.app/Contents/Resources/mcp-stdio-bridge.mjs`.
- Restart the client after editing its MCP config.

### A tool reports "No debuggable mobile device/WebView target found"

The server auto-attaches to the first target, but a target must exist. Open a WebView
page on the phone, call `list_devices` to confirm a `targetId`, then `select_target`.

### "CDP timeout" errors

The target WebView stopped responding (page frozen, app backgrounded, or device
locked). Bring the page to foreground, unlock the device, then retry or call
`select_target` again.

## Privacy & security

### Does AIMWDebugger send any data to the cloud?

No. Device discovery, DevTools, the MCP server, and capture buffers all run locally.
The MCP server binds to `127.0.0.1` and has no telemetry.

### Is the MCP endpoint password protected?

No — it is a localhost-only developer endpoint. Do not expose port 47920 to your
network. Stop the service in Settings when not in use. See [SECURITY.md](../SECURITY.md).

### Where are logs and settings stored?

`~/Library/Application Support/AIMWDebugger/` (`config.json` holds settings such as the
MCP port and theme).

## Still stuck?

Open an issue with your macOS version, AIMWDebugger version, device model/OS, the agent
you use, and the exact tool call + error message.