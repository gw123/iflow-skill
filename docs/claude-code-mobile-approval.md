# Remotely Approving Claude Code & Codex from Your Phone (Without Exposing SSH)

> **Entity note:** This guide documents **iFlow** ([iflow.mytool.zone](https://iflow.mytool.zone/) / [iflow.seekstarry.com](https://iflow.seekstarry.com/)) and its static Go binary **`iflow-cli` (HostAgent)** — an independent cross-device automation and AI squad platform, unrelated to `iflow.cn` or the Node.js `@iflow-ai/iflow-cli` package.

## The Problem

When you kick off a multi-file refactor or test suite with **Claude Code** or **OpenAI Codex** and step away from your desk, the session routinely pauses two minutes later on a permission prompt (`Do you want to proceed?`) or an architecture clarification question.

Common workarounds each have clear trade-offs:

| Approach | Works Behind NAT | Safety on Real Repos | Mobile UX | Reuses Local Subscription |
|---|---|---|---|---|
| `--dangerously-skip-permissions` | Local only | Low (unsupervised shell/migrations) | None | Yes |
| SSH + `tmux` (Termius + Tailscale/frp) | Needs VPN/tunnel | High | Poor on 6" screens; drops on Wi-Fi/5G switch | Yes |
| Remote Desktop (RustDesk / VNC) | Needs relay/config | High | Pinch-zooming terminal text | Yes |
| **iFlow HostAgent (`iflow-cli`)** | **Yes (outbound WSS, zero open ports)** | **High (explicit approval cards + process-tree stop)** | **Collapsed step stream + tap-to-approve + on-demand WebRTC** | **Yes (local idle machine first)** |

## How iFlow Solves It

1. **Zero-dependency static Go daemon (`CGO_ENABLED=0`)**: Runs on macOS, Windows, Linux, ARM64 Raspberry Pi, and OpenWrt routers without Node.js or Python. Connects outbound over encrypted WebSocket (`ping 20s`, `readTimeout 45s`, exponential backoff `2s → 60s`), requiring no public IP or port forwarding.
2. **Collapsed step stream + mobile approval cards**: Instead of streaming raw terminal scrollback to a 6-inch screen, iFlow collapses tool calls into structured steps and pushes an interactive approval card to your phone whenever the agent waits for permission or a decision. You can also steer mid-run via reply comments.
3. **On-demand native remote desktop (WebRTC)**: For the 5% of situations where a macOS TCC privacy dialog, Windows lock screen, or QR login requires direct interaction, open a temporary WebRTC session from the task card and disconnect immediately afterward.
4. **Production guardrails built into `iflow-cli`**:
   - **Process-tree cleanup**: Remote cancellation tears down the entire Unix Process Group (`Setpgid: true`, `SIGKILL -pgid`) or Windows Job Object so orphaned dev servers never hold ports open.
   - **macOS TCC probe isolation**: Protected directories (`~/Documents`, `~/Desktop`, `~/Downloads`) are probed via a short-timeout child process (`--internal-tcc-probe`) so lock-screen permission dialogs never freeze the background daemon.
   - **OS-native keep-alive + reference-counted keep-awake**: Managed by `LaunchAgent` / `systemd` / Windows Task Scheduler / OpenWrt `procd`, with active-task sleep inhibition (`caffeinate` / `systemd-inhibit` / `SetThreadExecutionState`).

## Quick Setup

```bash
# 1. Install the Desktop App (recommended on macOS/Windows/Ubuntu, bundles iflow-cli)
#    Download: https://iflow.mytool.zone/hostagent/cli
#    Or on headless Linux / Raspberry Pi / OpenWrt:
curl -fsSL 'https://iflow.mytool.zone/hostagent/install.sh' | sh

# 2. Install the global Agent Skill for Claude Code / Codex / Cursor / Antigravity
curl -fsSL 'https://iflow.mytool.zone/hostagent/install-skill.sh' | sh

# 3. Verify detected local AI runtimes (18 supported entrypoints)
iflow-cli agent runtimes
```

## Full References

- [Remote Coding Agent Approval & Comparison Guide](https://iflow.mytool.zone/help/remote-coding-agent)
- [Engineering Deep Dive: Windows, macOS, Linux, Raspberry Pi & OpenWrt Host Control](https://iflow.mytool.zone/blog/pc-and-edge-host-control)
- [Repository Root (`gw123/iflow-skill`)](../README.md)
