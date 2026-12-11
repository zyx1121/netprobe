<div align="center">

<h1>netprobe</h1>

<p><strong>Tests whether WebRTC connects from a GitHub-hosted runner to our LiveKit server.</strong></p>

[![License](https://img.shields.io/github/license/zyx1121/netprobe?style=flat-square)](LICENSE)

**English** | [繁體中文](README.zh-TW.md) | [简体中文](README.zh-CN.md)

</div>

Use this repo to test if a network can reach `livekit.winlab.tw`. It runs from a GitHub-hosted runner, so the result shows what an outside network sees.

## Features

- **Test HTTPS**: prints the runner public IP and the HTTP status of `meet.winlab.tw` and `livekit.winlab.tw`.
- **Join from Chromium**: joins the room with `livekit-client`, on default ICE and on relay-only (TURN).
- **Send data**: publishes one data channel message after each join.
- **Probe with Python**: `probe.py` joins with the LiveKit Python SDK 5 times on default ICE and 3 times relay-only, and prints how many succeed.

## Quick start

1. Add a LiveKit token as the repository secret `LK_TOKEN`.
2. Run the workflow:

```sh
gh workflow run probe.yml -R zyx1121/netprobe
gh run watch -R zyx1121/netprobe
```

The log shows the runner IP, two HTTP status lines, and one connect result for each of 5 browser attempts.

## Usage

- **Run in GitHub**: start the `probe` workflow (command above).
- **Run the browser probe locally**: `LK_URL=wss://livekit.winlab.tw TOKEN=<token> node browser.mjs`. It needs `npm i playwright@1.48.2`.
- **Run the Python probe locally**: `LK_URL=wss://livekit.winlab.tw TOKEN=<token> python3 probe.py`. It needs `pip install livekit`.

## Configuration

| Key | Sets | Default |
|-----|------|---------|
| `LK_URL` | LiveKit WebSocket URL | `wss://livekit.winlab.tw` in the workflow |
| `TOKEN` | LiveKit access token (the secret `LK_TOKEN` in CI) | required |

## How it works

```mermaid
flowchart LR
  A[probe workflow] --> B[browser.mjs] --> C[connect result in the log]
```

The workflow runs on `ubuntu-latest`. It starts Chromium, joins the room 5 times (default and relay-only), and prints whether each attempt connected. The token lives in the repository secret `LK_TOKEN`.

## For AI agents

Facts for coding agents and LLM tools. The rules for changing the code are in [AGENTS.md](AGENTS.md).

- **Summary**: A manual GitHub Actions probe that tests WebRTC reachability to a LiveKit server.
- **Type**: research
- **Interfaces**: none
- **Install**: `npm i playwright@1.48.2`
- **Run**: `gh workflow run probe.yml -R zyx1121/netprobe`
- **Verify**: `gh run view --log -R zyx1121/netprobe` shows one connect result for each attempt.
- **Config**: `LK_URL`, `TOKEN`
- **Secrets**: the LiveKit token lives in the repository secret `LK_TOKEN`. It is never in the code.
- **Limits**: The probe runs only on demand. The token expires, so renew `LK_TOKEN` when joins fail.

## Development

```sh
git clone https://github.com/zyx1121/netprobe && cd netprobe
npm i playwright@1.48.2
```

The repo has no tests. CI runs alint on each pull request.

## License

[MIT](LICENSE)
