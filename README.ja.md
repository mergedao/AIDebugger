<div align="center">

<img src="assets/icon-1024.png" width="128" height="128" alt="AIMWDebugger アイコン" />

# AIMWDebugger

**AI Mobile Web Debugger。** AI エージェントに、実機モバイル WebView を見て、触る「目」と「手」を。

iOS / Android / H5 ページのための AI ネイティブなデバッグワークベンチ。完全な Model Context Protocol サーバーを内蔵しています。

[![Platform](https://img.shields.io/badge/platform-macOS%2012%2B%20%C2%B7%20Apple%20Silicon-0b0c1f?logo=apple&logoColor=white)](#-動作環境)
[![Website](https://img.shields.io/badge/website-AIMWDebugger-22d3ee)](https://mergedao.github.io/AIMWDebugger/)
[![Release](https://img.shields.io/github/v/release/mergedao/AIMWDebugger?color=12b8d4&label=release)](https://github.com/mergedao/AIMWDebugger/releases)
[![Downloads](https://img.shields.io/github/downloads/mergedao/AIMWDebugger/total?color=0ea5b7&label=downloads)](https://github.com/mergedao/AIMWDebugger/releases)
[![MCP](https://img.shields.io/badge/MCP-34%20tools%20%C2%B7%203%20prompts%20%C2%B7%207%20resources-12b8d4)](#-mcp-概要)
[![Signed by](https://img.shields.io/badge/signed%20by-Merge-0ea5b7)](#-署名の検証)
[![Sponsor](https://img.shields.io/badge/Sponsor-%E2%9D%A4%EF%B8%8F-ec4899)](#sponsor)
[![License](https://img.shields.io/badge/license-proprietary-64748b)](LICENSE)

[English](README.md) · [简体中文](README.zh-CN.md) · **日本語**

<img src="assets/banner.png" alt="AIMWDebugger — AI Mobile Web Debugger for real mobile WebViews" width="100%" />

</div>

---

## ✨ なぜ AIMWDebugger なのか？

モバイル H5 のバグは、AI コーディングエージェントが最も届きにくい場所に潜んでいます——**実機の上の本物の WebView** です。AIMWDebugger はそこを解決します。

- 🧠 **エージェントのために設計。** デスクトップアプリに完全な MCP サーバーを内蔵：**34 ツール（WebView/CDP + Android ADB ディープ診断）・3 プロンプト・7 リソース**。プラグインもクラウドも接着スクリプトも不要。
- 👁 **本物の知覚。** ライブスクリーンショット、インデックス付きの操作可能要素スナップショット（`e1`, `e2`, …）、DOM テキスト / HTML、コンソールログ、JS 例外スタック、そして**デコード済みレスポンスボディ付き**のネットワークキャプチャ。
- 👆 **本物の操作。** タッチタップ、React / Vue の制御コンポーネント対応の入力、キー操作、スワイプ、長押し、ナビゲーション、スマート待機——すべて Chrome DevTools Protocol 経由で実機に配送。
- 🧰 **人間のための本格ワークベンチ。** 最新の chrome-devtools-frontend を同梱した DevTools ベースの UI。Elements・Console・Network・Sources・Application・React DevTools を備えています。
- 📱 **iOS + Android + H5。** usbmuxd / ADB によるネイティブ検出に加え、デスクトップ Safari WebDriver と Chrome リモートターゲットに対応。
- 🎨 **ネイティブな質感のデザイン。** Cyan テーマ（ライト / ダーク / システム追従）、アプリ内で 简体中文 ↔ English を即時切替、コンパクトで中央揃えのホーム、そして左下ドックにテーマと言語・セットアップガイド・デバイス診断・設定の 4 つの入口を常設。
- 🔒 **ローカルファースト。** `127.0.0.1` のみにバインド、テレメトリなし、アカウント不要、オフライン動作。

---

## 📸 スクリーンショット

<p align="center">
  <img src="assets/screenshots/home-dark.png" width="49%" alt="AIMWDebugger ホーム（ダーク）：コンパクトで中央揃えの MCP ダッシュボードとデバイス状態" />
  <img src="assets/screenshots/home-light.png" width="49%" alt="ライトテーマの AIMWDebugger ホーム" />
</p>
<p align="center">
  <img src="assets/screenshots/appearance-dark.png" width="24%" alt="テーマと言語パネル" />
  <img src="assets/screenshots/guide-dark.png" width="24%" alt="デバイスセットアップガイド" />
  <img src="assets/screenshots/diagnostics-dark.png" width="24%" alt="デバイス診断" />
  <img src="assets/screenshots/settings-dark.png" width="24%" alt="設定：MCP サーバー、Safari アダプター、詳細設定" />
</p>

<p align="center"><sub>ホーム（ダーク / ライト）· テーマと言語 · セットアップガイド · デバイス診断 · 設定 &amp; MCP —— 4 つのパネルは左下のドックに</sub></p>

---

## 🎬 デモ

<p align="center">
  <a href="assets/demo/demo.mp4" title="37 秒のデモを再生（MP4）">
    <img src="assets/demo/demo.gif" width="92%" alt="AIMWDebugger デモ：実機 Android を接続し、内蔵 Chrome DevTools で H5 ページを調査、MCP エージェントがページをタップして操作" />
  </a>
</p>

<p align="center"><sub>実機 Android での収録 · 37 秒 · <a href="assets/demo/demo.mp4">MP4 を再生</a> · <a href="assets/demo/poster.png">ポスター</a></sub></p>

---

## 🚀 クイックスタート

1. [**Releases**](https://github.com/mergedao/AIMWDebugger/releases/latest) から `AIMWDebugger-1.0.0-arm64.dmg` を**ダウンロード**。
2. **インストール**：DMG を開き、**AIMWDebugger** を **Applications** へドラッグ。
3. **初回起動**：右クリック → **開く**（*Merge* 署名済みですが Apple の公証は受けていません）、または次を実行：

   ```bash
   xattr -cr /Applications/AIMWDebugger.app
   open /Applications/AIMWDebugger.app
   ```

4. **スマートフォンを接続**：Android は USB デバッグ、iOS は Web インスペクタを有効にし、H5 ページを開いてサイドバーで選択します。
5. **エージェントを接続**：MCP サーバーは `http://127.0.0.1:47920/mcp` で既に稼働中です。確認：

   ```bash
   curl -s http://127.0.0.1:47920/health
   ```

> 詳しい手順：[docs/INSTALL.md](docs/INSTALL.md)

---

## 🤖 AI エージェントを接続する

**Claude Code**

```bash
claude mcp add --transport http aimwdebugger http://127.0.0.1:47920/mcp
```

**Cursor** — `~/.cursor/mcp.json`（またはプロジェクトの `.cursor/mcp.json`）：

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

**SSE のみ対応のクライアント** — `http://127.0.0.1:47920/sse` を指定します。

**stdio のみ対応のクライアント** — 同梱の依存ゼロブリッジを使用：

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

アプリ内のサイドバー左下の歯車（または `⌘,`）から **設定 & MCP** パネルを開き、稼働状態の確認、ポート変更（既定 `47920`）、**エージェント設定 JSON のワンクリックコピー**、デスクトップ Safari アダプターと詳細設定が行えます。

あとはエージェントにこう伝えるだけ：

> *「スマホで H5 ページを開いて、ログインボタンをタップし、/api/login が失敗する原因を教えて。」*

エージェントは `list_devices` → `select_target` → `screenshot` → `snapshot_elements` → `click` → `get_errors` → `list_network_requests` → `get_network_detail` を実行し、根本原因を報告します。

その他のクライアント設定：[docs/MCP.md → クライアント接続](docs/MCP.md#connect-a-client)

---

## 🧰 MCP 概要

| | 数 | ハイライト |
| --- | --- | --- |
| **ツール** | 34 | デバイス検出、スクリーンショット、要素スナップショット、タップ / 入力 / スワイプ、JS 実行、コンソール、エラー、ネットワーク＋ボディ、ストレージ、生 CDP、さらに 12 個の Android ADB ディープ診断ツール |
| **プロンプト** | 3 | `debug_page`、`investigate_network_failure`、`reproduce_user_flow` |
| **リソース** | 7 | `mobile://status`、`devices`、`page`、`errors`、`console`、`network`、`skill` |
| **トランスポート** | 3 | Streamable HTTP · HTTP + SSE · stdio ブリッジ |

<details>
<summary><b>全 34 ツール</b>（クリックで展開）</summary>

| カテゴリ | ツール | 説明 |
| --- | --- | --- |
| デバイス | `list_devices` | 接続デバイス、デバッグ可能なアプリ、WebView ターゲットを列挙 |
| デバイス | `select_target` | ターゲットに接続し、コンソール / エラー / ネットワークキャプチャを有効化 |
| 知覚 | `get_page_info` | URL、タイトル、ビューポート、DPR、スクロール位置、UA、キャプチャ件数 |
| 知覚 | `screenshot` | ライブスクリーンショット（JPEG / PNG、ページ全体も可） |
| 知覚 | `snapshot_elements` | インデックス付き操作可能要素（ref、テキスト、ロール、位置、セレクタ） |
| 知覚 | `get_dom` | ページまたは指定ノードのテキスト、整形 HTML、outerHTML |
| 操作 | `click` | ref / セレクタ / 座標でタップ・クリック（ダブルクリック対応） |
| 操作 | `type_text` | input / textarea / contenteditable へ入力（送信も可） |
| 操作 | `press_key` | Enter、Escape、Backspace、Tab、矢印キー、修飾キー対応 |
| 操作 | `scroll_or_swipe` | ページ / コンテナのスクロール、またはタッチスワイプ |
| 操作 | `hover_or_long_press` | ホバー、またはモバイル長押し（時間指定可） |
| 操作 | `navigate` | 遷移 / リロード / 戻る / 進む |
| 操作 | `wait_for` | セレクタ・テキストの表示 / 非表示を待機、または固定待機 |
| 操作 | `evaluate_js` | 任意の JS（async 可）を実行し JSON で取得 |
| 可観測性 | `get_console_logs` | レベルと検索で絞り込んだコンソールログ |
| 可観測性 | `get_errors` | JS 例外＋コンソールエラー＋失敗リクエスト＋4xx/5xx を集約 |
| 可観測性 | `list_network_requests` | メソッド、URL、ステータス、所要時間、種別、失敗理由 |
| 可観測性 | `get_network_detail` | ヘッダー、POST ペイロード、デコード済みレスポンスボディ |
| 可観測性 | `clear_captures` | コンソール / エラー / ネットワークのバッファをクリア |
| ストレージ | `get_storage` | Cookie（HttpOnly 含む）、localStorage、sessionStorage |
| ストレージ | `set_storage` | localStorage、sessionStorage、Cookie の設定 / 削除 |
| 拡張 | `send_cdp` | 任意の Chrome DevTools Protocol コマンドを直接送信 |
| Android / ADB | `adb_devices` | ADB から見える Android デバイス一覧（serial、状態、モデル） |
| Android / ADB | `adb_logcat` | logcat ログを取得（タグ・レベルで絞り込み、クリアも可） |
| Android / ADB | `adb_packages` | インストール済みパッケージ一覧（名前で絞り込み可） |
| Android / ADB | `adb_processes` | 実行中のプロセス一覧（PID、ユーザー、CPU・メモリ） |
| Android / ADB | `adb_meminfo` | デバイスのメモリ概要（`dumpsys meminfo`） |
| Android / ADB | `adb_top` | CPU 使用率が高いプロセス（`top -n 1`） |
| Android / ADB | `adb_activity` | フォアグラウンド Activity とフォーカス中のウィンドウ |
| Android / ADB | `adb_network` | ネットワーク接続・インターフェース・ルートの概要 |
| Android / ADB | `adb_battery` | バッテリー残量と充電状態 |
| Android / ADB | `adb_screencap` | 端末画面全体のスクリーンショット（WebView ではなくディスプレイ全体） |
| Android / ADB | `adb_touch` | タップ / スワイプ / テキスト入力 / keyevent を注入 |
| Android / ADB | `adb_wm` | 画面サイズと密度（`wm size` / `wm density`） |

</details>

パラメータ詳細、プロンプト、リソース、使用例 → **[docs/MCP.md](docs/MCP.md)**

---

## 🔍 仕組み

```text
AI エージェント（MCP クライアント）
      │  Streamable HTTP · SSE · stdio ブリッジ
      ▼
AIMWDebugger デスクトップアプリ
  ├─ 内蔵 MCP サーバー（127.0.0.1:47920、依存ゼロ）
  └─ デバイスアダプター ── USB / ローカルネットワーク ──► iOS · Android · Safari · Chrome
```

- **1 セッション・2 ユーザー**：人間向け DevTools UI と AI エージェントが同じターゲットを共有。MCP の CDP 通信は専用 ID 範囲を使うため UI を妨げません。
- **イベントミラーリング**：コンソール、例外、ネットワーク通信を UI に届けながら、メモリ上のリングバッファへ静かに蓄積します。
- **堅牢なツール**：CDP 入力が失敗した場合は DOM イベントへフォールバック。要素スナップショットはコンパクトな ref を返し、エージェントのトークンを節約します。

詳しくは **[docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)**

---

## 📋 動作環境

| | |
| --- | --- |
| **Mac** | Apple Silicon（arm64） |
| **macOS** | 12.0 Monterey 以降 |
| **Android** | USB デバッグ有効、`adb` が PATH に存在（Android SDK Platform-Tools） |
| **iOS** | USB 接続＋信頼、*設定 → Safari → 詳細 → Web インスペクタ* を有効 |
| **エージェント** | MCP 対応クライアントなら何でも：Claude Code、Cursor、Codex、Windsurf、Cline、Zed … |

---

## 🔐 署名の検証

すべてのリリースは **Merge** の ID（`CN=Merge, O=Merge`）で署名されています：

```bash
codesign -dv /Applications/AIMWDebugger.app 2>&1 | grep -E 'Identifier|Authority'
# Identifier=dev.merge.aimwdebugger
# Authority=Merge

codesign --verify --deep --strict /Applications/AIMWDebugger.app && echo "signature OK"
shasum -a 256 ~/Downloads/AIMWDebugger-1.0.0-arm64.dmg   # SHA256SUMS.txt と比較
```

AIMWDebugger は**プロプライエタリ（クローズドソース）**ソフトウェアです。本リポジトリはドキュメントとリリースバイナリのみを公開しています。[LICENSE](LICENSE) / [SECURITY.md](SECURITY.md) を参照してください。

---

## 🩺 トラブルシューティング

| 症状 | 対処 |
| --- | --- |
| 「アプリが壊れているため開けません」 | 右クリック → 開く、または `xattr -cr /Applications/AIMWDebugger.app` |
| Android にデバッグ可能なアプリがない | `adb devices` を確認、RSA 許可を承認、WebView を前面へ |
| iPhone が表示されない | このコンピュータを信頼、Web インスペクタを有効化、アプリを再起動 |
| ポート 47920 が使用中 | **設定 & MCP**（左下ドック、または `⌘,`）でポートを変更 |
| クライアントにツールが表示されない | `http://127.0.0.1:47920/mcp`（または `/sse`）を確認し、クライアントを再起動 |

その他 → **[docs/FAQ.md](docs/FAQ.md)**

---

## 📚 ドキュメント

- [インストールと初回起動](docs/INSTALL.md)
- [MCP リファレンス：ツール、プロンプト、リソース、クライアント設定](docs/MCP.md)
- [アーキテクチャ](docs/ARCHITECTURE.md)
- [FAQ とトラブルシューティング](docs/FAQ.md)
- [変更履歴](CHANGELOG.md)
- [セキュリティポリシー](SECURITY.md)
- [コントリビューション](CONTRIBUTING.md)
- [行動規範](CODE_OF_CONDUCT.md)

---

<a id="sponsor"></a>
## ❤️ スポンサー

AIMWDebugger は無料・ローカルファーストで、個人の時間で開発しています。役に立ったと感じていただけたら、下の QR コードから開発を支援していただけると嬉しいです。ありがとうございます！❤️

<table align="center">
  <tr>
    <td align="center" width="25%">
      <img src="assets/donate/wechat.png" width="150" alt="WeChat Pay の QR コード" /><br/>
      <sub><b>WeChat Pay</b></sub>
    </td>
    <td align="center" width="25%">
      <img src="assets/donate/alipay.png" width="150" alt="Alipay の QR コード" /><br/>
      <sub><b>Alipay</b></sub>
    </td>
    <td align="center" width="25%">
      <img src="assets/donate/bmc.png" width="150" alt="Buy Me a Coffee の QR コード" /><br/>
      <sub><b>Buy Me a Coffee</b></sub>
    </td>
    <td align="center" width="25%">
      <img src="assets/donate/crypto.png" width="150" alt="暗号資産アドレスの QR コード" /><br/>
      <sub><b>暗号資産</b></sub>
    </td>
  </tr>
</table>

- ☕ **Buy Me a Coffee:** [コーヒーを奢る →](https://buymeacoffee.com/merge)
- 💎 **暗号資産（EVM）:** `0x77e9a18347f493abbc730f026ac4ea4dc4e7a04b`

---

## 📄 ライセンス

Copyright © 2026 **Merge**. All rights reserved.

AIMWDebugger はバイナリのみで配布されるプロプライエタリソフトウェアであり、ソースコードは提供されません。詳細は [LICENSE](LICENSE) をご覧ください。

<div align="center">
  <sub><b>Merge</b> が 💜 を込めて制作 —— エージェントにリアルなモバイル Web を見せよう。</sub>
</div>