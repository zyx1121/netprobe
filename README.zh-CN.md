<!-- 翻译自 README.md @ a9611db。只翻 "For AI agents" 以上的章节，英文版更新时一起改。 -->

<div align="center">

<h1>netprobe</h1>

<p><strong>检查 GitHub 托管的 runner 能否用 WebRTC 连上我们的 LiveKit 服务器。</strong></p>

[![License](https://img.shields.io/github/license/zyx1121/netprobe?style=flat-square)](LICENSE)

[English](README.md) | [繁體中文](README.zh-TW.md) | **简体中文**

</div>

用这个 repo 测试某个网络能否连到 `livekit.winlab.tw`。它在 GitHub 托管的 runner 上运行，所以结果就是外部网络看到的状况。

## 功能

- **检查 HTTPS**：打印 runner 的公开 IP，以及 `meet.winlab.tw` 和 `livekit.winlab.tw` 的 HTTP 状态。
- **用 Chromium 加入**：用 `livekit-client` 加入房间，分别走默认 ICE 和仅 relay（TURN）。
- **发送数据**：每次加入后发送一条 data channel 消息。
- **用 Python 探测**：`probe.py` 用 LiveKit Python SDK 加入 8 次（默认 ICE 5 次、仅 relay 3 次），打印成功次数。

## 快速开始

1. 把 LiveKit token 添加为 repository secret `LK_TOKEN`。
2. 运行 workflow：

```sh
gh workflow run probe.yml -R zyx1121/netprobe
gh run watch -R zyx1121/netprobe
```

日志会显示 runner IP、两行 HTTP 状态，以及 5 次浏览器尝试各自的连接结果。

## 使用方法

- **在 GitHub 运行**：启动 `probe` workflow（命令如上）。
- **本地运行浏览器探测**：`LK_URL=wss://livekit.winlab.tw TOKEN=<token> node browser.mjs`，需先 `npm i playwright@1.48.2`。
- **本地运行 Python 探测**：`LK_URL=wss://livekit.winlab.tw TOKEN=<token> python3 probe.py`，需先 `pip install livekit`。

## 配置

| 参数 | 作用 | 默认 |
|------|------|------|
| `LK_URL` | LiveKit WebSocket 地址 | workflow 中为 `wss://livekit.winlab.tw` |
| `TOKEN` | LiveKit 访问 token（CI 中為 secret `LK_TOKEN`） | 必填 |

## 工作原理

```mermaid
flowchart LR
  A[probe workflow] --> B[browser.mjs] --> C[日志中的连接结果]
```

Workflow 在 `ubuntu-latest` 上运行。它启动 Chromium，加入房间 5 次（默认与仅 relay），并打印每次是否连上。Token 存放在 repository secret `LK_TOKEN`。

## 其他

给 AI agent 的结构化信息与开发说明在[英文版](README.md#for-ai-agents)。

## 许可证

[MIT](LICENSE)
