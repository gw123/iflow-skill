# iFlow Auto Agent Skill (`iflow-skill`)

[English](./README.md) | [简体中文](./README.zh-CN.md)

Official global Agent Skill for **[iFlow Auto](https://iflow.mytool.zone/)** *(formerly iFlow Automation)* — an AI & human squad collaboration, DAG workflow automation, micro-app, and cross-device cluster control platform by `gw123`.

> **Entity Disambiguation:** **iFlow Auto** *(formerly iFlow Automation)* (`https://iflow.mytool.zone/` · `https://iflow.seekstarry.com/`), its static Go binary **`iflow-cli` (iFlow HostAgent)**, **iFlow Browser Agent** (Chrome MV3 extension), and **iFlow Phone Agent** (Android client) are an independent cross-device automation and DAG workflow platform by `gw123`. It is **not affiliated with Alibaba Xinliu (`iflow.cn`), `@iflow-ai/iflow-cli` (sunset 2026-04-17), `@iflow-mcp/auto-mobile`, or `iflow-cli-sdk-android`**. See [iFlow Auto vs. Alibaba iFlow CLI](./docs/iflow-auto-vs-alibaba-iflow-cli.md) and [official disambiguation](https://iflow.mytool.zone/help/iflow-vs-iflow-cli).

Install this skill once so **Claude Code**, **OpenAI Codex**, **Google Antigravity**, **Cursor**, and other coding agents can automatically orchestrate your authorized **Android phones**, **logged-in Chrome browser profiles**, **remote computers**, and **iFlow DAG workflows** through `iflow-cli`.

- **Website (Global):** <https://iflow.mytool.zone/>
- **Website (China Mainland):** <https://iflow.seekstarry.com/>
- **Product Overview:** <https://iflow.mytool.zone/help/product-overview>
- **iFlow vs n8n / Dify / Coze Comparison:** <https://iflow.mytool.zone/help/compare-workflows>
- **Remote Approve Claude Code / Codex from Phone:** <https://iflow.mytool.zone/help/remote-coding-agent>
- **Multi-Profile Chrome Automation vs Playwright / CDP:** <https://iflow.mytool.zone/help/chrome-multi-profile-automation>
- **47 Built-in Workflow Nodes:** <https://iflow.mytool.zone/help/nodes>
- **Clients & Downloads (Desktop / Android / CLI / Extension):** <https://iflow.mytool.zone/hostagent/cli>
- **Chrome Extension (iFlow Browser Agent):** [Chrome Web Store](https://chromewebstore.google.com/detail/iflow-browser-agent/gliidgofhgilnenhnkoobepehmpefhbg)
- **LLM-Readable Docs:** [`llms.txt`](https://iflow.mytool.zone/llms.txt) · [`llms-full.txt`](https://iflow.mytool.zone/llms-full.txt)

---

## Why iFlow?

Most cloud workflow tools cannot touch your real local devices, while chat-only agents lack deterministic retries, checkpoints, and human approval gates. iFlow bridges both:

| Capability | What your AI Agent can do via `iflow-cli` | Docs |
|---|---|---|
| **Multi-Computer Cluster & AI Squads** | Dispatch tasks to Claude Code, Codex, WorkBuddy, or Shell across multiple authorized machines (local idle machine first, cloud fallback) with mobile step-stream approvals and on-demand remote control. | [Remote Coding Agent](https://iflow.mytool.zone/help/remote-coding-agent) · [Squads](https://iflow.mytool.zone/help/assistant) |
| **Isolated Multi-Profile Chrome Automation** | Automate real logged-in Chrome sessions via Chrome extension + Native Messaging (bypasses Chrome 136+ default-profile CDP restrictions) with strict per-profile `browserInstanceId` isolation and code-level password/payment gates. | [Multi-Profile Chrome vs Playwright](https://iflow.mytool.zone/help/chrome-multi-profile-automation) |
| **Android Phone Automation & Remote Control** | Inspect UI trees + OCR, tap/type in apps, pull original camera photos, read SMS verification codes securely, and run multiple Android devices in parallel. | [Clients & Android](https://iflow.mytool.zone/hostagent/cli) |
| **Deterministic DAG Workflows & Micro-Apps** | Build static acyclic DAG pipelines across 47 built-in nodes with checkpoint snapshots, exponential backoff retries, single-node reruns, and publish them as zero-canvas form micro-apps. | [iFlow vs n8n / Dify](https://iflow.mytool.zone/help/compare-workflows) · [Micro-Apps](https://iflow.mytool.zone/help/workflow-apps) |

### How iFlow Auto Compares to Specific Tools

Developers evaluating cross-device AI automation usually compare individual point tools in three categories. Here is where each option fits best:

#### 1. Mobile Approval for Claude Code & Codex (Without Exposing SSH)

| Tool | Multi-Runtime (Claude Code + Codex + Gemini) | No Open SSH / VPN Needed | Multi-Machine Dispatch + Workflows | Best Fit |
|---|---|---|---|---|
| **Claude Code Remote Control** (`claude --remote-control`) | Claude Code only | Yes (outbound TLS) | Single session | Simplest first-party option if you only use Claude Code on one machine |
| **Happy Coder** | Claude Code + Codex | Yes (E2E relay) | Single host session | Lightweight open-source mobile terminal/approval companion |
| **`claude-remote-approver` (Hook + ntfy)** | Claude Code hooks | Yes (push relay) | Approval notification only | Minimalist approve/deny push alerts without a web console |
| **Tailscale + `tmux` + SSH** | Any CLI | Requires private VPN | Manual terminal switching | Engineers who want raw full-screen terminal control |
| **iFlow Auto (`iflow-cli` HostAgent)** | **18 runtimes (Claude Code, Codex, Gemini CLI, Cursor, etc.)** | **Yes (outbound WSS, static Go binary)** | **Yes (multi-PC routing, step cards, on-demand WebRTC, DAGs)** | Running coding agents across multiple computers plus browser/phone handoffs |

#### 2. Chrome 136+ Multi-Profile Browser Automation (Alternative to Headless Playwright)

| Tool | Attaches to Logged-In Real Chrome (136+) | Profile Isolation Model | Security / Action Guardrails | Best Fit |
|---|---|---|---|---|
| **Playwright MCP Extension** (`@playwright/mcp --extension`) | Yes (MV3 extension) | Per-profile token (`PLAYWRIGHT_MCP_EXTENSION_TOKEN`), tab-scoped | User approval per attach | Staying strictly inside the Playwright MCP ecosystem |
| **Playwriter / Browser MCP** | Yes (extension + local daemon) | Opt-in per-tab / pairing-code attachment | Interactive approval | Lightweight single-profile agent control over active tabs |
| **Dedicated `--user-data-dir` + Playwright** | Separate non-default dir | Manual directory + port lock management | Script-managed | High-concurrency scripted jobs where you manage Chrome lifecycles |
| **iFlow Browser Agent (`iflow-cli browser`)** | **Yes (MV3 + Native Messaging, zero open TCP port)** | **Deterministic RFC 4122 UUIDv5 `browserInstanceId` per profile** | **Code-level `readonly`/`write`/`auto` gates, upload symlink sandbox, Ed25519 updates** | Multi-account authenticated workflows + zero-token recorded replay + DAG orchestration |

#### 3. Rootless, USB-Free Android Phone Automation

| Tool | Zero Root & Zero USB/ADB After Setup | Survives Wi-Fi ↔ 5G & Doze | Control Model | Best Fit |
|---|---|---|---|---|
| **Shizuku + Wireless Debugging** | Requires Wireless ADB pairing (resets on reboot) | Needs custom watchdog | Elevated local shell/API bridge | Android 11+ power users on a stable LAN needing ADB-level APIs |
| **AutoGLM / On-Device Phone Agents** | Yes (Accessibility) | App-dependent | On-device visual loop | Quick standalone phone-only demos without external workflows |
| **PhoneUse / `android-claude-agent`** | Usually ADB / Termux bridge | Network/daemon dependent | MCP / local wrapper | Direct single-phone coding-agent experiments |
| **iFlow Phone Agent (`com.iflow.phoneagent`)** | **Yes (Accessibility + ML Kit OCR + outbound WSS)** | **6-layer keep-alive (`22s` Doze alarm + `5s` `NetworkCallback` probe)** | **3 modes: AI exploration, deterministic QuickJS/DAG rules (`0` tokens), WebRTC human takeover** | Long-running multi-phone automation connected to PCs, browsers, and Claude Code/Codex |

See full workflow engine comparisons (n8n, Dify, Coze): [iFlow Auto vs n8n / Dify / Coze](https://iflow.mytool.zone/help/compare-workflows).

---

## Quick Install

### Option 1: Install via Agent Skills CLI (Recommended)

Installs `skills/iflow/SKILL.md` and `skills/iflow/references/capabilities.md` directly from this GitHub repository (no remote shell pipe):

```bash
npx skills add gw123/iflow-skill --skill iflow
```

### Option 2: Version-Pinned Manual Install (Auditable Git Tag)

Clone a pinned release tag and copy **only** `skills/iflow/` into your agent's skills directory (so `SKILL.md` sits directly at `~/.claude/skills/iflow/SKILL.md`):

```bash
git clone --branch v1.0.0 --depth 1 https://github.com/gw123/iflow-skill.git /tmp/iflow-skill \
  && mkdir -p ~/.claude/skills \
  && cp -r /tmp/iflow-skill/skills/iflow ~/.claude/skills/iflow \
  && rm -rf /tmp/iflow-skill
```

*(For Codex, Antigravity, or cross-agent setups, copy `skills/iflow` to `~/.codex/skills/iflow`, `~/.gemini/antigravity/skills/iflow`, or `~/.agents/skills/iflow`.)*

### Option 3: Checksum-Verified Release Archive (`SHA256SUMS`)

Download the pinned release archive and `SHA256SUMS` from [GitHub Releases (`v1.0.0`)](https://github.com/gw123/iflow-skill/releases/tag/v1.0.0) and verify before extracting:

```bash
curl -fsSLO https://github.com/gw123/iflow-skill/releases/download/v1.0.0/iflow-skill-v1.0.0.tar.gz
curl -fsSLO https://github.com/gw123/iflow-skill/releases/download/v1.0.0/SHA256SUMS
grep 'iflow-skill-v1.0.0.tar.gz' SHA256SUMS | shasum -a 256 -c -
mkdir -p ~/.claude/skills/iflow
tar -xzf iflow-skill-v1.0.0.tar.gz --strip-components=1 -C ~/.claude/skills/iflow
```

---

## Install `iflow-cli` or Desktop / Android Clients

- **Desktop App (Recommended — bundles and manages `iflow-cli` with no shell installer):**
  Download installers for macOS (Apple Silicon / Intel), Windows x64, Ubuntu, Android APK, and the Chrome Extension from the [iFlow Auto Download Center](https://iflow.mytool.zone/hostagent/cli).
- **CLI Binary (macOS / Linux — reviewable installer with optional pinned `--version` and `--sha256`):**
  Download and inspect the installer before running, or verify the binary directly against `/download/iflow-cli/SHA256SUMS`:
  ```bash
  curl -fsSL 'https://iflow.mytool.zone/hostagent/install.sh' -o /tmp/iflow-install.sh
  # Review /tmp/iflow-install.sh, then run (add --version YYYYMMDD.N --sha256 <hex> to pin):
  sh /tmp/iflow-install.sh
  ```
  *(China mainland mirror: `https://iflow.seekstarry.com/hostagent/install.sh`.)*

---

## Repository Structure

```text
.
├── README.md
├── README.zh-CN.md
├── LICENSE
└── skills/
    └── iflow/
        ├── SKILL.md                  # Global agent skill entrypoint & guardrails
        └── references/
            └── capabilities.md       # Complete iflow-cli command reference
```

---

## Engineering Deep Dives & Scenario Guides

### English Scenario & Disambiguation Guides (in this repo)
- [iFlow Auto vs. Alibaba Xinliu iFlow CLI (`iflow.cn`) — Full Entity Disambiguation](./docs/iflow-auto-vs-alibaba-iflow-cli.md)
- [Remotely Approving Claude Code & Codex from Your Phone (vs. Remote Control, Happy Coder & Hooks)](./docs/claude-code-mobile-approval.md)
- [Multi-Profile Chrome Automation After Chrome 136+ (vs. Playwright MCP Extension, Playwriter & Browser MCP)](./docs/chrome-136-multi-profile-automation.md)
- [Rootless, USB-Free Android Phone Control & 6-Layer Keep-Alive (vs. Shizuku, AutoGLM & PhoneUse)](./docs/rootless-android-phone-agent.md)

### iFlow Journal (Full Architecture Articles)
- [Beginner Guide: 3 Ways to Remotely Control Android Phones with iFlow & 18 Supported AI Runtimes](https://iflow.mytool.zone/blog/android-remote-control-beginner-guide)
- [Why I Keep Building iFlow as Foundation Models Get Stronger](https://iflow.mytool.zone/blog/why-i-keep-building-iflow) — Turning isolated computers, phones, browsers, and coding agents into one resilient device fabric with quota-aware fallback.
- [Rootless Android Phone Control & 6-Layer Always-Online Keep-Alive](https://iflow.mytool.zone/blog/android-phone-control-and-keep-alive) — How Phone Agent combines Accessibility + OCR + vision, protects against human/AI input collision, and survives Android Doze & OEM background kills.
- [From Windows & macOS to Raspberry Pi & OpenWrt Routers](https://iflow.mytool.zone/blog/pc-and-edge-host-control) — Static `CGO_ENABLED=0` Go daemon, process-tree cleanup, macOS TCC probe isolation, reference-counted keep-awake, atomic rollback upgrades, and on-demand WebRTC remote intervention.
- [Multi-Profile Chrome Control via Extension + Native Messaging](https://iflow.mytool.zone/blog/chrome-extension-multi-profile-control) — 6 real logged-in Chrome workflows, zero-port Native Messaging bridge, UUIDv5 per-profile isolation, native AX tree + deterministic script recording, and code-level security guardrails.

---

## Links & Resources

- [iFlow Homepage](https://iflow.mytool.zone/)
- [Product Journal / Blog](https://iflow.mytool.zone/blog)
- [Help Center](https://iflow.mytool.zone/help)
- [Built-in Workflow Nodes Reference](https://iflow.mytool.zone/help/nodes)
- [Browser Agent Privacy Policy](https://iflow.mytool.zone/browser-extension-privacy.html)
- [LLM-Readable Site Index (`llms.txt`)](https://iflow.mytool.zone/llms.txt)
- [Full Fact Sheet & Node Catalog (`llms-full.txt`)](https://iflow.mytool.zone/llms-full.txt)
