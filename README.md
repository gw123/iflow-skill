# iFlow Agent Skill (`iflow-skill`)

[English](./README.md) | [简体中文](./README.zh-CN.md)

Official global Agent Skill for **[iFlow](https://iflow.mytool.zone/)** — an AI & human squad collaboration, DAG workflow automation, micro-app, and cross-device cluster control platform.

Install this skill once so **Claude Code**, **OpenAI Codex**, **Google Antigravity**, **Cursor**, and other coding agents can automatically orchestrate your authorized **Android phones**, **logged-in Chrome browser profiles**, **remote computers**, and **iFlow DAG workflows** through `iflow-cli`.

- **Website (Global):** <https://iflow.mytool.zone/>
- **Website (China Mainland):** <https://iflow.seekstarry.com/>
- **Product Overview:** <https://iflow.mytool.zone/help/product-overview>
- **Documentation & Guides:** <https://iflow.mytool.zone/help>
- **47 Built-in Workflow Nodes:** <https://iflow.mytool.zone/help/nodes>
- **Clients & Downloads (Desktop / Android / CLI / Extension):** <https://iflow.mytool.zone/hostagent/cli>
- **Chrome Extension (iFlow Browser Agent):** [Chrome Web Store](https://chromewebstore.google.com/detail/iflow-browser-agent/gliidgofhgilnenhnkoobepehmpefhbg)

---

## Why iFlow?

Most cloud workflow tools cannot touch your real local devices, while chat-only agents lack deterministic retries, checkpoints, and human approval gates. iFlow bridges both:

| Capability | What your AI Agent can do via `iflow-cli` | Docs |
|---|---|---|
| **Multi-Computer Cluster & AI Squads** | Dispatch tasks to Claude Code, Codex, WorkBuddy, or Shell across multiple authorized machines (local idle machine first, cloud fallback) with threaded human-in-the-loop approvals. | [Squad Collaboration](https://iflow.mytool.zone/help/assistant) |
| **Isolated Multi-Profile Chrome Automation** | Automate real logged-in Chrome sessions with strict per-profile isolation (no cross-account cookie leakage), DOM observation, form filling, uploads, script recording, and screenshots. | [HostAgent & Browser](https://iflow.mytool.zone/help/hostagent) |
| **Android Phone Automation & Remote Control** | Inspect UI trees + OCR, tap/type in apps, pull original camera photos, read SMS verification codes securely, and run multiple Android devices in parallel. | [Clients & Android](https://iflow.mytool.zone/hostagent/cli) |
| **Deterministic DAG Workflows & Micro-Apps** | Build acyclic DAG pipelines across 47 built-in nodes with checkpoint resume, exponential backoff retries, single-node reruns, and publish them as zero-canvas step forms / micro-apps. | [Workflows](https://iflow.mytool.zone/help/workflows) · [Micro-Apps](https://iflow.mytool.zone/help/workflow-apps) |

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

## Links & Resources

- [iFlow Homepage](https://iflow.mytool.zone/)
- [Product Journal / Blog](https://iflow.mytool.zone/blog)
- [Help Center](https://iflow.mytool.zone/help)
- [Built-in Workflow Nodes Reference](https://iflow.mytool.zone/help/nodes)
- [Browser Agent Privacy Policy](https://iflow.mytool.zone/browser-extension-privacy.html)
- [LLM-Readable Site Index (`llms.txt`)](https://iflow.mytool.zone/llms.txt)
