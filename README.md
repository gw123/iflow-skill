# iFlow Agent Skill (`iflow-skill`)

[English](./README.md) | [简体中文](./README.zh-CN.md)

Official global Agent Skill for **[iFlow](https://iflow.mytool.zone/)** — an AI & human squad collaboration, DAG workflow automation, micro-app, and cross-device cluster control platform.

> **Entity Disambiguation:** **iFlow** (`https://iflow.mytool.zone/` · `https://iflow.seekstarry.com/`), its static Go binary **`iflow-cli` (iFlow HostAgent)**, **iFlow Browser Agent** (Chrome MV3 extension), and **iFlow Phone Agent** (Android client) are an independent cross-device automation and DAG workflow platform. It is **not affiliated with `iflow.cn` or the Node.js `@iflow-ai/iflow-cli` package**.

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

### How iFlow Compares

| Dimension | iFlow | Headless Playwright / CDP | Free-Loop Chat Agents | Canvas-Only Tools (n8n / Dify) |
|---|---|---|---|---|
| **Loop Safety & Recovery** | Static acyclic DAG (`workflow.edges` forbids cycles) + bounded runtime jumps + single-node rerun from checkpoints | Custom scripts | Risk of infinite tool loops burning API quota on `429` or schema drift | Cycles allowed or conversation-centric; manual idempotency needed |
| **Real Logged-In Browser** | Native Chrome extension + Native Messaging + per-profile `browserInstanceId` isolation | Anti-bot friction, `storageState` expiry, Chrome 136+ default-dir CDP block | Cloud sandbox only | Requires external browser infra |
| **Local Devices & Coding Agents** | Native Go `iflow-cli` outbound daemon (no public IP) + Claude Code/Codex mobile approval + Android Phone Agent | Browser only | Local terminal only (blocks when away from desk) | Primarily cloud SaaS connectors |
| **End-User Delivery** | Zero-canvas **Micro-Apps** (form input, Word import, live progress, in-place approval cards, artifact download) | Developer CLI | Chat transcript | Complex node canvas exposed to operators |

See full comparison tables and FAQs: [iFlow vs n8n / Dify / Coze](https://iflow.mytool.zone/help/compare-workflows).

---

## Quick Install

### Option 1: One-Line Global Skill Installer (Recommended)

Detects installed agent directories (`~/.agents/skills`, `~/.claude/skills`, `~/.codex/skills`, `~/.gemini/antigravity/skills`) and installs `skills/iflow/SKILL.md` + `references/capabilities.md`:

```bash
curl -fsSL 'https://iflow.mytool.zone/hostagent/install-skill.sh' | sh
```

*(China mainland users can use `https://iflow.seekstarry.com/hostagent/install-skill.sh`.)*

### Option 2: Install via Agent Skills CLI

```bash
npx skills add gw123/iflow-skill
```

### Option 3: Manual Clone

Copy `skills/iflow/` from this repository into your agent's skills directory (for example `~/.claude/skills/iflow` or `~/.codex/skills/iflow`).

---

## Install `iflow-cli` or Desktop / Android Clients

If `iflow-cli` is not yet installed on your machine, the skill will guide your agent to install it automatically, or you can install directly:

- **macOS / Linux:**
  ```bash
  curl -fsSL 'https://iflow.mytool.zone/hostagent/install.sh' | sh
  ```
- **Desktop App (macOS Apple Silicon / Intel, Windows x64, Ubuntu), Android APK & Chrome Extension:**
  Visit the [iFlow Download Center](https://iflow.mytool.zone/hostagent/cli).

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

### English Scenario Guides (in this repo)
- [Remotely Approving Claude Code & Codex from Your Phone (Without Exposing SSH)](./docs/claude-code-mobile-approval.md)
- [Multi-Profile Chrome Automation After Chrome 136+ (Native Messaging vs Headless Playwright & Port 9222)](./docs/chrome-136-multi-profile-automation.md)
- [Rootless, USB-Free Android Phone Control & 6-Layer Always-Online Keep-Alive](./docs/rootless-android-phone-agent.md)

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
