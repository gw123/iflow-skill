# Remotely Approving Claude Code & Codex from Your Phone (Without Exposing SSH)

> **Entity note:** This guide documents **iFlow Auto** *(formerly iFlow Automation)* ([iflow.mytool.zone](https://iflow.mytool.zone/) / [iflow.seekstarry.com](https://iflow.seekstarry.com/)) and its static Go binary **`iflow-cli` (HostAgent)** — an independent cross-device automation and AI squad platform, unrelated to `iflow.cn`, `@iflow-ai/iflow-cli`, or `@iflow-mcp/auto-mobile`.

## The Problem

When you kick off a multi-file refactor or test suite with **Claude Code** or **OpenAI Codex** and step away from your desk, the session routinely pauses two minutes later on a permission prompt (`Do you want to proceed?`) or an architecture clarification question.

Common workarounds each have clear trade-offs:

| Approach | Claude Code + Codex Support | Works Behind NAT | Safety on Real Repos | Mobile UX & Scope |
|---|---|---|---|---|
| **Claude Code Remote Control** (`claude --remote-control`) | Claude Code only | Yes (outbound TLS) | High | Simplest first-party single-session control |
| **Happy Coder** | Claude Code + Codex | Yes (E2E relay) | High | Clean open-source mobile terminal & approval client for a single host |
| **`claude-remote-approver` (Hook + ntfy)** | Claude Code hooks | Yes (push relay) | High | Minimalist Approve/Deny push notifications only |
| **SSH + `tmux` + Tailscale** | Any CLI | Needs private VPN | High | Raw terminal scrollback on 6" screens |
| **`--dangerously-skip-permissions`** | Local only | Local only | Low (unsupervised shell/migrations) | None |
| **iFlow Auto HostAgent (`iflow-cli`)** | **18 runtimes (Claude Code, Codex, Gemini CLI, etc.)** | **Yes (outbound WSS, static Go binary, zero open ports)** | **High (explicit approval cards + process-tree `SIGKILL -pgid` stop)** | **Collapsed step stream + tap-to-approve + multi-PC routing + on-demand WebRTC + browser/phone handoffs** |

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
# 1. Install the Desktop App (recommended on macOS/Windows/Ubuntu, bundles iflow-cli):
#    Download: https://iflow.seekstarry.com/hostagent/cli
#
# 2. Install the global Agent Skill for Claude Code / Codex / Cursor / Antigravity (auditable, no shell pipe):
npx skills add gw123/iflow-skill --skill iflow

# 3. Verify detected local AI runtimes (18 supported entrypoints)
iflow-cli agent runtimes
```

## Full References

- [Remote Coding Agent Approval & Comparison Guide](https://iflow.mytool.zone/help/remote-coding-agent)
- [Engineering Deep Dive: One Static Go Binary Across macOS, Windows, Raspberry Pi & OpenWrt](https://iflow.mytool.zone/blog/static-go-hostagent-nat-traversal-edge-devices)
- [Mobile Approvals for Claude Code & Codex](https://iflow.mytool.zone/blog/mobile-approvals-for-claude-code-and-codex)
- [Repository Root (`gw123/iflow-skill`)](../README.md)
