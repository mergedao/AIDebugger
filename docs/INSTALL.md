# Installing AIMWDebugger

AIMWDebugger ships as a signed macOS disk image (`AIMWDebugger-<version>-arm64.dmg`).

## Requirements

| Item | Requirement |
| --- | --- |
| Mac | Apple Silicon (arm64) |
| macOS | 12.0 Monterey or later |
| Android devices | USB debugging enabled, `adb` available (Android SDK Platform-Tools) |
| iOS devices | USB connection; Web Inspector enabled in **Settings → Safari → Advanced** |
| AI agents | Any MCP-capable client (Claude Code, Cursor, Codex, Windsurf, Cline, Zed, …) |

> An internet connection is only needed to download the DMG. AIMWDebugger works fully
> offline; the MCP server listens on `127.0.0.1`.

## 1. Download

Get the latest DMG from the [Releases](https://github.com/mergedao/AIMWDebugger/releases)
page, and optionally verify its checksum:

```bash
shasum -a 256 ~/Downloads/AIMWDebugger-1.0.0-arm64.dmg
```

Compare the output with the `SHA256SUMS.txt` published with the release.

## 2. Install

Open the DMG and drag **AIMWDebugger** into **Applications**.

## 3. First launch (Gatekeeper)

AIMWDebugger is signed with the **Merge** identity (`CN=Merge, O=Merge`) but is not
notarized with Apple, so macOS Gatekeeper will warn on first launch. Choose **one**:

- **Finder:** right-click (or Control-click) **AIMWDebugger.app** → **Open** → **Open**.
- **Terminal:**

  ```bash
  xattr -cr /Applications/AIMWDebugger.app
  open /Applications/AIMWDebugger.app
  ```

Verify the signature yourself at any time:

```bash
codesign -dv /Applications/AIMWDebugger.app 2>&1 | grep -E 'Identifier|Authority'
# Identifier=dev.merge.aimwdebugger
# Authority=Merge
codesign --verify --deep --strict /Applications/AIMWDebugger.app && echo "OK"
```

## 4. Connect a device

- **Android:** enable *Developer options → USB debugging*, plug in via USB, and accept
  the RSA fingerprint prompt. Make sure `adb devices` lists the device.
- **iOS:** plug in via USB, unlock, tap *Trust*. Enable
  *Settings → Safari → Advanced → Web Inspector*.
- **Desktop browsers:** enable Safari WebDriver / Chrome remote debugging in
  **Settings & MCP** (bottom-left dock, or `⌘,`) → **Desktop Safari**, and add
  network targets such as `localhost:9222` if needed.

Open your app's WebView / H5 page on the phone. AIMWDebugger's sidebar will list the
device and its debuggable apps and pages. Click a page to start inspecting.

## 5. Turn on the MCP server (on by default)

Open **Settings & MCP** from the bottom-left dock (or press `⌘,`). You should see:

- Status **Running**
- Local port `47920` (change it if needed and press **Apply**)
- Ready-to-copy agent JSON for **Streamable HTTP**, **SSE**, Claude Code or Codex
- **Copy Skill** — a ready-to-paste Skill description of all MCP tools for your agent

Confirm from the terminal:

```bash
curl -s http://127.0.0.1:47920/health
```

## 6. Connect your AI agent

See [MCP reference → Connect a client](MCP.md#connect-a-client) for copy-paste
configuration for Claude Code, Cursor, Codex, Claude Desktop, and generic clients.

## Uninstall

1. Stop AIMWDebugger and quit it.
2. Delete `/Applications/AIMWDebugger.app`.
3. Optionally delete its local data: `rm -rf ~/Library/Application\ Support/AIMWDebugger`.

## Troubleshooting

See [FAQ & troubleshooting](FAQ.md).