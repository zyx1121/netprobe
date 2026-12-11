<!-- 翻譯自 README.md @ a9611db。只翻 "For AI agents" 以上的章節，英文版更新時一起改。 -->

<div align="center">

<h1>netprobe</h1>

<p><strong>檢查 GitHub 託管的 runner 能否用 WebRTC 連上我們的 LiveKit 伺服器。</strong></p>

[![License](https://img.shields.io/github/license/zyx1121/netprobe?style=flat-square)](LICENSE)

[English](README.md) | **繁體中文** | [简体中文](README.zh-CN.md)

</div>

用這個 repo 測試某個網路能否連到 `livekit.winlab.tw`。它在 GitHub 託管的 runner 上執行，所以結果就是外部網路看到的狀況。

## 功能

- **檢查 HTTPS**：印出 runner 的公開 IP，以及 `meet.winlab.tw` 和 `livekit.winlab.tw` 的 HTTP 狀態。
- **用 Chromium 加入**：用 `livekit-client` 加入房間，分別走預設 ICE 和僅 relay（TURN）。
- **送出資料**：每次加入後發送一則 data channel 訊息。
- **用 Python 探測**：`probe.py` 用 LiveKit Python SDK 加入 8 次（預設 ICE 5 次、僅 relay 3 次），印出成功次數。

## 快速開始

1. 把 LiveKit token 加成 repository secret `LK_TOKEN`。
2. 執行 workflow：

```sh
gh workflow run probe.yml -R zyx1121/netprobe
gh run watch -R zyx1121/netprobe
```

記錄會顯示 runner IP、兩行 HTTP 狀態，以及 5 次瀏覽器嘗試各自的連線結果。

## 使用方式

- **在 GitHub 執行**：啟動 `probe` workflow（指令如上）。
- **本機執行瀏覽器探測**：`LK_URL=wss://livekit.winlab.tw TOKEN=<token> node browser.mjs`，需先 `npm i playwright@1.48.2`。
- **本機執行 Python 探測**：`LK_URL=wss://livekit.winlab.tw TOKEN=<token> python3 probe.py`，需先 `pip install livekit`。

## 設定

| 參數 | 作用 | 預設 |
|------|------|------|
| `LK_URL` | LiveKit WebSocket 網址 | workflow 內為 `wss://livekit.winlab.tw` |
| `TOKEN` | LiveKit 存取 token（CI 中為 secret `LK_TOKEN`） | 必填 |

## 運作方式

```mermaid
flowchart LR
  A[probe workflow] --> B[browser.mjs] --> C[記錄中的連線結果]
```

Workflow 在 `ubuntu-latest` 上執行。它啟動 Chromium，加入房間 5 次（預設與僅 relay），並印出每次是否連上。Token 存放在 repository secret `LK_TOKEN`。

## 其他

給 AI agent 的結構化資訊與開發說明在[英文版](README.md#for-ai-agents)。

## 授權

[MIT](LICENSE)
