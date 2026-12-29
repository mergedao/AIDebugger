# Security Policy

## Supported versions

| Version | Supported |
| ------- | --------- |
| 1.x     | ✅        |

## Reporting a vulnerability

Please **do not** open a public issue for security problems.

Use GitHub's private vulnerability reporting on this repository
(**Security → Report a vulnerability**) and include:

- A description of the issue and its impact
- Steps to reproduce or a proof of concept
- Affected version and macOS version
- Any suggested fix or mitigation

You can expect an acknowledgement within 72 hours and a status update within 7 days.
We will credit reporters in the release notes unless you prefer to stay anonymous.

## Security model & hardening notes

AIMWDebugger is a local developer tool. Understanding its trust boundary helps you use
it safely:

- **The embedded MCP server binds to `127.0.0.1` only.** It is not reachable from your
  network by default. Do not expose the port through port-forwarding, reverse proxies,
  or tunnels.
- **The MCP endpoint has no authentication.** Any local process (including a browser
  page with local-network access, where the browser allows it) could call it. The
  server only controls devices/WebViews that are physically connected and already
  authorized for debugging on your Mac, but those devices may hold sensitive data.
  Stop the MCP service in **Settings → AI Agent · MCP 服务** when you are not using it.
- **`send_cdp` and `evaluate_js` execute arbitrary commands in the attached page.**
  Only connect agents you trust with the same access as a local developer.
- **Captured traffic and storage stay in memory** on your Mac (ring buffers) and are
  cleared when the app quits or when you press **清空缓冲 / Clear buffers**.
- **Updates and downloads:** only install builds downloaded from this repository's
  GitHub Releases page. Verify the SHA-256 checksum published with each release.

## Scope

In scope: vulnerabilities in the AIMWDebugger app, its embedded MCP server, the stdio
bridge, and the distributed DMG. Out of scope: issues in third-party MCP clients,
browsers, or devices; attacks that require an already-compromised local machine.