# Contributing to AIMWDebugger

Thanks for wanting to make AIMWDebugger better!

## Where the source code lives

AIMWDebugger is a **closed-source, binary-only** project. This repository hosts the
documentation, release binaries, issue tracker, and designs. Please do not open pull
requests with decompiled or reconstructed source code — they will be closed.

## How you can contribute

We welcome and appreciate:

- **Bug reports** — use the bug report issue template. Include macOS version, chip
  (Apple Silicon), AIMWDebugger version, device model / OS, and exact reproduction steps.
- **Feature requests** — use the feature request template. Describe the workflow you
  are trying to accomplish with your AI agent, not just the tool name you want.
- **MCP tool proposals** — if your agent keeps improvising a workflow that should be a
  first-class tool (or a prompt), tell us the scenario and the tool calls it makes.
- **Documentation fixes** — typos, unclear steps, missing client configurations.
  Small doc PRs are welcome; by contributing you agree they are licensed under the same
  terms as the repository documentation.
- **Showcases** — blog posts, videos, or agent recipes built with AIMWDebugger. Open a
  discussion or issue and we may feature them in the README.

## Before you open an issue

1. Check the [FAQ](docs/FAQ.md) and existing issues.
2. Make sure you are on the latest release.
3. Attach logs if relevant: `<app data>` is at
   `~/Library/Application Support/AIMWDebugger/`, and MCP status is at
   `http://127.0.0.1:47920/health`.

## Code of Conduct

Be kind and constructive. We follow the
[Contributor Covenant](https://www.contributor-covenant.org/version/2/1/code_of_conduct/).
Harassment or discriminatory behavior will not be tolerated.

## Security

Never report security issues publicly — see [SECURITY.md](SECURITY.md).