<div align="center">

<img src="assets/icon-1024.png" width="128" height="128" alt="AIMWDebugger 图标" />

# AIMWDebugger

**AI Mobile Web Debugger（AI 移动端 Web 调试器）。让 AI Agent 拥有看见并操作真实移动端 WebView 的眼睛和双手。**

面向 iOS / Android / H5 的 AI 原生调试工作台，内置完整的 Model Context Protocol 服务。

[![Platform](https://img.shields.io/badge/platform-macOS%2012%2B%20%C2%B7%20Apple%20Silicon-0b0c1f?logo=apple&logoColor=white)](#-环境要求)
[![Website](https://img.shields.io/badge/website-AIMWDebugger-22d3ee)](https://mergedao.github.io/AIMWDebugger/)
[![Release](https://img.shields.io/github/v/release/mergedao/AIMWDebugger?color=12b8d4&label=release)](https://github.com/mergedao/AIMWDebugger/releases)
[![Downloads](https://img.shields.io/github/downloads/mergedao/AIMWDebugger/total?color=0ea5b7&label=downloads)](https://github.com/mergedao/AIMWDebugger/releases)
[![MCP](https://img.shields.io/badge/MCP-34%20tools%20%C2%B7%203%20prompts%20%C2%B7%207%20resources-12b8d4)](#-mcp-速览)
[![Signed by](https://img.shields.io/badge/signed%20by-Merge-0ea5b7)](#-校验签名)
[![Sponsor](https://img.shields.io/badge/Sponsor-%E2%9D%A4%EF%B8%8F-ec4899)](#sponsor)
[![License](https://img.shields.io/badge/license-proprietary-64748b)](LICENSE)

[English](README.md) · **简体中文** · [日本語](README.ja.md)

<img src="assets/banner.png" alt="AIMWDebugger — AI Mobile Web Debugger，为真实移动端 WebView 而生" width="100%" />

</div>

---

## ✨ 为什么选择 AIMWDebugger？

移动端 H5 的 Bug，往往藏在 AI 编程助手最难触达的地方——**真机上的那个 WebView**。AIMWDebugger 正是为此而生。

- 🧠 **为 Agent 而生。** 桌面端内置完整 MCP 服务：**34 个工具（WebView/CDP + Android ADB 深度诊断）、3 个引导式 Prompt、7 个 Resource**。无需插件、无需云端、无需胶水脚本。
- 👁 **真实感知。** 实时截图、带索引的可交互元素快照（`e1`、`e2`……）、DOM 文本/HTML、控制台日志、JS 异常堆栈，以及**带响应体的网络抓包**。
- 👆 **真实交互。** 触摸点击、兼容 React/Vue 受控输入框的文本输入、按键、滑动、长按、导航与智能等待——全部通过 Chrome DevTools Protocol 下发到真机。
- 🧰 **同时也是严肃的人类工作台。** 基于最新 chrome-devtools-frontend 的完整 DevTools 图形界面：Elements、Console、Network、Sources、Application、React DevTools 一应俱全。
- 📱 **iOS + Android + H5。** 通过 usbmuxd / ADB 原生发现设备，并支持桌面 Safari WebDriver 与 Chrome 远程调试目标。
- 🎨 **原生质感的设计。** Cyan 主题（浅色 / 深色 / 跟随系统），应用内 简体中文 ↔ English 即时切换，紧凑居中的首页，以及左下角停靠栏里常驻的主题与语言、配置引导、设备诊断、设置四个入口。
- 🔒 **本地优先。** 仅监听 `127.0.0.1`，无遥测、无账号、离线可用。

---

## 📸 界面截图

<p align="center">
  <img src="assets/screenshots/home-zh-dark.png" width="49%" alt="AIMWDebugger 首页（深色）：紧凑居中的 MCP 面板与设备状态" />
  <img src="assets/screenshots/home-light.png" width="49%" alt="AIMWDebugger 首页（浅色主题）" />
</p>
<p align="center">
  <img src="assets/screenshots/appearance-dark.png" width="24%" alt="主题与语言面板" />
  <img src="assets/screenshots/guide-dark.png" width="24%" alt="手机配置引导" />
  <img src="assets/screenshots/diagnostics-dark.png" width="24%" alt="设备诊断" />
  <img src="assets/screenshots/settings-dark.png" width="24%" alt="设置：MCP 服务、Safari 适配器与高级配置" />
</p>

<p align="center"><sub>首页（深色 / 浅色）· 主题与语言 · 配置引导 · 设备诊断 · 设置与 MCP —— 四个面板都在左下角停靠栏</sub></p>

---

## 🎬 演示视频

<p align="center">
  <a href="assets/demo/demo.mp4" title="观看完整 37 秒演示（MP4）">
    <img src="assets/demo/demo.gif" width="92%" alt="AIMWDebugger 演示：连接真实 Android 设备，在内置 Chrome DevTools 中调试 H5 页面，并通过 MCP 让 Agent 点击操作页面" />
  </a>
</p>

<p align="center"><sub>真实 Android 设备录屏 · 37 秒 · <a href="assets/demo/demo.mp4">观看完整 MP4</a> · <a href="assets/demo/poster.png">封面图</a></sub></p>

---

## 🚀 快速开始

1. **下载**：前往 [**Releases**](https://github.com/mergedao/AIMWDebugger/releases/latest) 获取 `AIMWDebugger-1.0.0-arm64.dmg`。
2. **安装**：打开 DMG，将 **AIMWDebugger** 拖入 **应用程序**。
3. **首次启动**：右键 → **打开**（应用由 *Merge* 签名但未经 Apple 公证），或在终端执行：

   ```bash
   xattr -cr /Applications/AIMWDebugger.app
   open /Applications/AIMWDebugger.app
   ```

4. **连接手机**：Android 开启「USB 调试」，iOS 开启「Web 检查器」，打开你的 H5 页面，在左侧栏选中它。
5. **连接 Agent**：MCP 服务默认已启动，地址为 `http://127.0.0.1:47920/mcp`。验证：

   ```bash
   curl -s http://127.0.0.1:47920/health
   ```

> 完整步骤见 [docs/INSTALL.md](docs/INSTALL.md)

---

## 🤖 接入你的 AI Agent

**Claude Code**

```bash
claude mcp add --transport http aimwdebugger http://127.0.0.1:47920/mcp
```

**Cursor** — `~/.cursor/mcp.json`（或项目内 `.cursor/mcp.json`）：

```json
{
  "mcpServers": {
    "aimwdebugger": {
      "url": "http://127.0.0.1:47920/mcp"
    }
  }
}
```

**Codex** — `~/.codex/config.toml`：

```toml
[mcp_servers.aimwdebugger]
url = "http://127.0.0.1:47920/mcp"
```

**只支持 SSE 的客户端** — 指向 `http://127.0.0.1:47920/sse`。

**只支持 stdio 的客户端** — 使用内置零依赖桥接脚本：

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

在应用内点击侧边栏底部的齿轮（或按 `⌘,`）打开 **设置与 MCP** 面板：查看运行状态、修改端口（默认 `47920`）、一键**复制 Agent 接入配置**，以及桌面 Safari 适配器与高级配置。

然后直接对 Agent 说：

> *「打开我手机上的 H5 页面，点击登录按钮，看看 /api/login 这个请求为什么失败。」*

Agent 会自动执行 `list_devices` → `select_target` → `screenshot` → `snapshot_elements` → `click` → `get_errors` → `list_network_requests` → `get_network_detail`，并给出根因分析。

更多客户端配置：[docs/MCP.md → 接入客户端](docs/MCP.md#connect-a-client)

---

## 🧰 MCP 速览

| | 数量 | 亮点 |
| --- | --- | --- |
| **工具 Tools** | 34 | 设备发现、截图、元素快照、点击/输入/滑动、JS 执行、Console、报错、网络及响应体、存储、原始 CDP，外加 12 个 Android ADB 深度诊断工具 |
| **提示 Prompts** | 3 | `debug_page`、`investigate_network_failure`、`reproduce_user_flow` |
| **资源 Resources** | 7 | `mobile://status`、`devices`、`page`、`errors`、`console`、`network`、`skill` |
| **传输协议** | 3 | Streamable HTTP · HTTP + SSE · stdio 桥接 |

<details>
<summary><b>全部 34 个工具</b>（点击展开）</summary>

| 分类 | 工具 | 作用 |
| --- | --- | --- |
| 设备 | `list_devices` | 列出已连接设备、可调试应用与 WebView 目标 |
| 设备 | `select_target` | 连接指定目标，并自动开启 Console / 报错 / 网络抓包 |
| 感知 | `get_page_info` | URL、标题、视口、DPR、滚动位置、UA、抓包计数 |
| 感知 | `screenshot` | 实时截图（JPEG / PNG，可整页） |
| 感知 | `snapshot_elements` | 带索引的可交互元素（ref、文本、角色、位置、选择器） |
| 感知 | `get_dom` | 页面或指定节点的文本、清洗后 HTML、outerHTML |
| 交互 | `click` | 按 ref / 选择器 / 坐标点击，支持双击 |
| 交互 | `type_text` | 向输入框 / textarea / contenteditable 输入，可提交 |
| 交互 | `press_key` | Enter、Escape、Backspace、Tab、方向键等，支持修饰键 |
| 交互 | `scroll_or_swipe` | 滚动页面/容器，或模拟触摸滑动 |
| 交互 | `hover_or_long_press` | 悬停或移动端长按（可调时长） |
| 交互 | `navigate` | 跳转 / 刷新 / 后退 / 前进 |
| 交互 | `wait_for` | 等待选择器或文本出现/消失，或固定延时 |
| 交互 | `evaluate_js` | 执行任意 JS（支持 async）并返回 JSON 结果 |
| 观测 | `get_console_logs` | 按级别与关键词筛选 Console 日志 |
| 观测 | `get_errors` | JS 异常 + Console 报错 + 失败请求 + 4xx/5xx 汇总 |
| 观测 | `list_network_requests` | 请求列表：方法、URL、状态码、耗时、类型、失败原因 |
| 观测 | `get_network_detail` | 请求/响应头、POST 载荷、解码后的响应体 |
| 观测 | `clear_captures` | 清空 Console / 报错 / 网络缓冲 |
| 存储 | `get_storage` | Cookie（含 HttpOnly）、localStorage、sessionStorage |
| 存储 | `set_storage` | 设置 / 删除 localStorage、sessionStorage、Cookie |
| 进阶 | `send_cdp` | 直接发送任意 Chrome DevTools Protocol 命令 |
| Android / ADB | `adb_devices` | ADB 可见的 Android 设备列表（serial、状态、型号） |
| Android / ADB | `adb_logcat` | 拉取 logcat 日志，可按 tag / 级别筛选——崩溃、ANR、WebView 日志 |
| Android / ADB | `adb_packages` | 列出已安装应用包名（可按名称筛选） |
| Android / ADB | `adb_processes` | 运行中的进程列表（PID、用户、CPU 与内存） |
| Android / ADB | `adb_meminfo` | 设备内存概览（`dumpsys meminfo`） |
| Android / ADB | `adb_top` | CPU 占用最高的进程（`top -n 1`） |
| Android / ADB | `adb_activity` | 前台 Activity 与当前聚焦窗口 |
| Android / ADB | `adb_network` | 网络连接、网卡与路由概览 |
| Android / ADB | `adb_battery` | 电量与充电状态 |
| Android / ADB | `adb_screencap` | 整机屏幕截图（整个屏幕，而非仅 WebView 页面） |
| Android / ADB | `adb_touch` | 在设备上注入 tap / swipe / 文本 / keyevent |
| Android / ADB | `adb_wm` | 屏幕尺寸与像素密度（`wm size` / `wm density`） |

</details>

完整参数、Prompt、Resource 与示例 → **[docs/MCP.md](docs/MCP.md)**

---

## 🔍 工作原理

```text
AI Agent（MCP 客户端）
      │  Streamable HTTP · SSE · stdio 桥接
      ▼
AIMWDebugger 桌面应用
  ├─ 内置 MCP 服务（127.0.0.1:47920，零依赖）
  └─ 设备适配层 ── USB / 局域网 ──► iOS · Android · Safari · Chrome
```

- **一个会话，两个使用者**：人类使用的 DevTools 界面与 AI Agent 共享同一个已连接目标；MCP 的 CDP 请求使用独立 ID 区间，不会干扰界面。
- **事件镜像**：Console、异常、网络流量在 UI 照常接收的同时，被静默写入内存环形缓冲，供 Agent 随时读取。
- **稳健的工具实现**：CDP 原生输入失败时自动回退到 DOM 事件；元素快照返回紧凑 ref，节省 Agent 的上下文 token。

更多细节 → **[docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)**

---

## 📋 环境要求

| | |
| --- | --- |
| **Mac** | Apple Silicon（arm64） |
| **macOS** | 12.0 Monterey 及以上 |
| **Android** | 开启 USB 调试；`adb` 在 PATH 中（Android SDK Platform-Tools） |
| **iOS** | USB 连接并信任；开启「设置 → Safari → 高级 → Web 检查器」 |
| **Agent** | 任意 MCP 客户端：Claude Code、Cursor、Codex、Windsurf、Cline、Zed…… |

---

## 🔐 校验签名

所有发布包均由 **Merge** 身份签名（`CN=Merge, O=Merge`）：

```bash
codesign -dv /Applications/AIMWDebugger.app 2>&1 | grep -E 'Identifier|Authority'
# Identifier=dev.merge.aimwdebugger
# Authority=Merge

codesign --verify --deep --strict /Applications/AIMWDebugger.app && echo "signature OK"
shasum -a 256 ~/Downloads/AIMWDebugger-1.0.0-arm64.dmg   # 与 SHA256SUMS.txt 对比
```

AIMWDebugger 是**闭源商业软件**，本仓库仅托管文档与发布二进制。详见 [LICENSE](LICENSE) 与 [SECURITY.md](SECURITY.md)。

---

## 🩺 常见问题

| 现象 | 解决方法 |
| --- | --- |
| 提示「应用已损坏 / 无法打开」 | 右键 → 打开，或执行 `xattr -cr /Applications/AIMWDebugger.app` |
| Android 没有可调试应用 | 检查 `adb devices`、确认已同意 RSA 授权、将 WebView 切到前台 |
| iPhone 未出现 | 信任此电脑、开启 Web 检查器、重启目标应用 |
| 端口 47920 被占用 | 在 **设置与 MCP**（左下角停靠栏，或 `⌘,`）中修改端口 |
| 客户端看不到工具 | 确认地址为 `http://127.0.0.1:47920/mcp`（或 `/sse`），重启客户端 |

更多 → **[docs/FAQ.md](docs/FAQ.md)**

---

## 📚 文档导航

- [安装与首次启动](docs/INSTALL.md)
- [MCP 参考：工具、Prompt、Resource、客户端配置](docs/MCP.md)
- [架构说明](docs/ARCHITECTURE.md)
- [FAQ 与故障排查](docs/FAQ.md)
- [更新日志](CHANGELOG.md)
- [安全策略](SECURITY.md)
- [参与贡献](CONTRIBUTING.md)
- [行为准则](CODE_OF_CONDUCT.md)

---

<a id="sponsor"></a>
## ❤️ 捐赠支持

AIMWDebugger 免费、本地优先，利用业余时间维护。如果它帮你省下了时间，欢迎扫描下方任意二维码支持项目持续更新，感谢你的支持！❤️

<table align="center">
  <tr>
    <td align="center" width="25%">
      <img src="assets/donate/wechat.png" width="150" alt="微信支付收款码" /><br/>
      <sub><b>微信支付</b></sub>
    </td>
    <td align="center" width="25%">
      <img src="assets/donate/alipay.png" width="150" alt="支付宝收款码" /><br/>
      <sub><b>支付宝</b></sub>
    </td>
    <td align="center" width="25%">
      <img src="assets/donate/bmc.png" width="150" alt="Buy Me a Coffee 二维码" /><br/>
      <sub><b>Buy Me a Coffee</b></sub>
    </td>
    <td align="center" width="25%">
      <img src="assets/donate/crypto.png" width="150" alt="加密货币地址二维码" /><br/>
      <sub><b>加密货币</b></sub>
    </td>
  </tr>
</table>

- ☕ **Buy Me a Coffee：** [请我喝杯咖啡 →](https://buymeacoffee.com/merge)
- 💎 **加密货币（EVM）：** `0x77e9a18347f493abbc730f026ac4ea4dc4e7a04b`

---

## 📄 许可证

Copyright © 2026 **Merge**. All rights reserved.

AIMWDebugger 为闭源软件，仅以二进制形式发布，不提供源代码。完整条款见 [LICENSE](LICENSE)。

<div align="center">
  <sub>由 <b>Merge</b> 用 💜 打造 —— 让你的 Agent 看见真实的移动 Web。</sub>
</div>