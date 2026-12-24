# iFlow Auto 全局智能体技能包（`iflow-skill`）

[English](./README.md) | [简体中文](./README.zh-CN.md)

**[iFlow Auto](https://iflow.seekstarry.com/)**（原 `iFlow Automation`，作者 `gw123`）官方全局 Agent Skill —— 将 AI 与人类混合小队协作、项目、高可靠 DAG 自动化工作流、微应用与跨端设备集群控制连成一体。

> **实体说明（防重名混淆）：** 本项目对应的 **iFlow Auto**（原 `iFlow Automation`，官网 `https://iflow.seekstarry.com/` · 海外 `https://iflow.mytool.zone/`）、纯静态 Go 单文件 **`iflow-cli`（iFlow HostAgent）**、**iFlow Browser Agent**（Chrome 扩展）与 **iFlow Phone Agent**（Android 端）是作者 `gw123` 维护的独立跨端自动化与无环 DAG 工作流平台，**与已宣布停服（2026-04-17）的阿里心流（`iflow.cn`）、Node.js 包 `@iflow-ai/iflow-cli`、`@iflow-mcp/auto-mobile` 及 `iflow-cli-sdk-android` 无任何关联**。详见 [实体消歧对比](./docs/iflow-auto-vs-alibaba-iflow-cli.md) 与 [官网说明](https://iflow.seekstarry.com/help/iflow-vs-iflow-cli)。

一次安装本技能包后，**Claude Code**、**Codex**、**Antigravity**、**Cursor** 等本地智能体会自动学会通过 `iflow-cli` 调度你已授权的 **Android 手机**、**复用真实登录态的多开 Chrome Profile**、**多台电脑上的 Coding Agent** 与 **iFlow 工作流 / 项目 / 模板市场**。

- **官网主页（海外 / 全球线路）：** <https://iflow.mytool.zone/>
- **官网主页（中国大陆高速线路）：** <https://iflow.seekstarry.com/>
- **完整产品介绍：** <https://iflow.seekstarry.com/help/product-overview>
- **iFlow vs n8n / Dify / Coze 选型对比：** <https://iflow.seekstarry.com/help/compare-workflows>
- **Claude Code / Codex 手机远程审批与跨网接管指南：** <https://iflow.seekstarry.com/help/remote-coding-agent>
- **真实 Chrome 多 Profile 隔离自动化（对比 Playwright / CDP）：** <https://iflow.seekstarry.com/help/chrome-multi-profile-automation>
- **47 个内置工作流节点文档：** <https://iflow.seekstarry.com/help/nodes>
- **客户端下载（桌面 App / Android / CLI / 浏览器扩展）：** <https://iflow.seekstarry.com/hostagent/cli>
- **Chrome 浏览器扩展（iFlow Browser Agent）：** [Chrome 应用商店](https://chromewebstore.google.com/detail/iflow-browser-agent/gliidgofhgilnenhnkoobepehmpefhbg)
- **面向 AI 搜索的完整事实卡：** [`llms.txt`](https://iflow.seekstarry.com/llms.txt) · [`llms-full.txt`](https://iflow.seekstarry.com/llms-full.txt)

---

## 核心能力一览

| 能力模块 | 智能体可通过 `iflow-cli` 自动完成的任务 | 详细文档 |
|---|---|---|
| **AI 与人类混合小队 & 多机集群** | 按本机空闲优先、云端备选调度多台电脑运行 Claude Code / Codex / Shell，手机端看折叠步骤流、点审批卡片、按需拉起跨网远控。 | [远程审批指南](https://iflow.seekstarry.com/help/remote-coding-agent) · [小队协作](https://iflow.seekstarry.com/help/assistant) |
| **多 Chrome Profile 隔离自动化** | Chrome 扩展 + Native Messaging 本地桥接（绕开 Chrome 136+ 默认目录 CDP 限制），按 Profile 绑定唯一 `browserInstanceId` 防串号，密码/支付代码级拦截。 | [多 Profile 对比指南](https://iflow.seekstarry.com/help/chrome-multi-profile-automation) |
| **Android 多手机自动化与远控** | 界面控件树 + OCR 观察、点击输入、拉取相机原图、自动读短信验证码、多手机并行执行与跨网远控。 | [客户端与手机接入](https://iflow.seekstarry.com/hostagent/cli) |
| **静态无环 DAG 工作流与微应用** | 47 个内置节点可视化编排，检查点快照支持单节点局部重跑，一键封装为零画布门槛的表单微应用交给业务同事使用。 | [vs n8n/Dify 对比](https://iflow.seekstarry.com/help/compare-workflows) · [微应用](https://iflow.seekstarry.com/help/workflow-apps) |

---

## 快速安装

### 方式一：通过 Agent Skills CLI 安装（推荐）

直接从本 GitHub 仓库安装 `skills/iflow/SKILL.md` 与 `references/capabilities.md`（无需执行远程管道脚本）：

```bash
npx skills add gw123/iflow-skill --skill iflow
```

### 方式二：锁定版本标签手动安装（可审计 Git Tag）

拉取固定发布标签，并**仅复制 `skills/iflow/` 目录**到对应工具的 skills 目录（确保 `SKILL.md` 直接位于 `~/.claude/skills/iflow/SKILL.md`）：

```bash
git clone --branch v1.0.0 --depth 1 https://github.com/gw123/iflow-skill.git /tmp/iflow-skill \
  && mkdir -p ~/.claude/skills \
  && cp -r /tmp/iflow-skill/skills/iflow ~/.claude/skills/iflow \
  && rm -rf /tmp/iflow-skill
```

*(Codex、Antigravity 或通用目录可复制到 `~/.codex/skills/iflow`、`~/.gemini/antigravity/skills/iflow` 或 `~/.agents/skills/iflow`。)*

### 方式三：下载固定版本压缩包并校验 `SHA256SUMS`

从 [GitHub Releases (`v1.0.0`)](https://github.com/gw123/iflow-skill/releases/tag/v1.0.0) 下载归档包与校验文件，先核验 SHA-256 再解压：

```bash
curl -fsSLO https://github.com/gw123/iflow-skill/releases/download/v1.0.0/iflow-skill-v1.0.0.tar.gz
curl -fsSLO https://github.com/gw123/iflow-skill/releases/download/v1.0.0/SHA256SUMS
grep 'iflow-skill-v1.0.0.tar.gz' SHA256SUMS | shasum -a 256 -c -
mkdir -p ~/.claude/skills/iflow
tar -xzf iflow-skill-v1.0.0.tar.gz --strip-components=1 -C ~/.claude/skills/iflow
```

---

## 安装 `iflow-cli` 与多端客户端

- **桌面端（推荐，内置并托管 `iflow-cli`，免跑命令行脚本）**：
  访问 [iFlow Auto 客户端下载页](https://iflow.seekstarry.com/hostagent/cli) 获取 macOS / Windows / Ubuntu 桌面 App、Android APK 与 Chrome 扩展。
- **独立 CLI（macOS / Linux，下载审阅后执行，支持 `--version` 与 `--sha256` 校验）**：
  ```bash
  # 中国大陆线路（海外可换 https://iflow.mytool.zone/hostagent/install.sh）
  curl -fsSL 'https://iflow.seekstarry.com/hostagent/install.sh' -o /tmp/iflow-install.sh
  # 审阅 /tmp/iflow-install.sh 后执行（可加 --version YYYYMMDD.N --sha256 <hex> 锁定版本）
  sh /tmp/iflow-install.sh
  ```

---

## 工程深度文章（iFlow Journal）

- [零基础入门：用 iFlow 远程控制 Android 手机的三种方式（附 AI 套餐与日常任务实战）](https://iflow.seekstarry.com/blog/android-remote-control-beginner-guide) —— PC 神经中枢与手机分工、18 种受支持 AI 运行时、三种控制方式配合与日常实战底线。
- [模型越来越强，我为什么还要坚持开发 iFlow？](https://iflow.seekstarry.com/blog/why-i-keep-building-iflow) —— 把孤立的电脑、手机、浏览器与各类 Coding Agent 串成统一设备网，并支持跨运行时调度与断点续跑。
- [不 Root、不插 USB 线，如何控制 Android 手机并让它一直在线？](https://iflow.seekstarry.com/blog/android-phone-control-and-keep-alive) —— 6 个真实手机任务、三层感知与人机冲突护栏、Doze 退避与 6 层保活架构拆解。
- [从 Windows、macOS 到树莓派和 OpenWrt 路由器：如何让 AI 稳定控制各类主机并长期在线？](https://iflow.seekstarry.com/blog/pc-and-edge-host-control) —— 纯静态 `CGO_ENABLED=0` Go 单文件、进程树回收、macOS TCC 探针隔离、引用计数防休眠、原子回滚升级与远控接管。
- [绕开无头风控和 Chrome 136+ 限制：如何用 Chrome 扩展让 AI 安全接管多开浏览器？](https://iflow.seekstarry.com/blog/chrome-extension-multi-profile-control) —— 6 个真实已登录浏览器任务、Native Messaging 零端口桥接、UUIDv5 多 Profile 隔离、控件树录制与 4 条代码级安全红线。

## 常见同类工具选型对比

- **手机远程审批 Claude Code / Codex**：只用单机 Claude Code 优先看官方 `Claude Code Remote Control`；轻量开源手机终端可看 `Happy Coder` 或 `claude-remote-approver`；需要**多台电脑统一调度 18 种运行时 + 手机审批 + 跨端调用浏览器/手机 + 无环工作流**时适合用 **iFlow Auto**。
- **Chrome 136+ 多开 Profile 自动化**：需要原生 Playwright MCP 协议可看 `@playwright/mcp --extension`、`Playwriter` 或 `Browser MCP`；脚本高并发可用独立 `--user-data-dir`；需要**零调试端口 Native Messaging + 按 Profile 固定 UUIDv5 防串号 + 密码/支付代码级拦截 + 零 Token 录制回放**时适合用 **iFlow Browser Agent**。
- **免 Root / 免 USB 控旧 Android 手机**：局域网内 Android 11+ 需 ADB 级权限可看 `Shizuku + 无线调试`；纯手机单端视觉探索可看 `AutoGLM` / `PhoneUse`；需要**跨 Wi-Fi/5G 长期在线（6 层保活）+ 无障碍/端侧 OCR/WebRTC 人工接管 + 与电脑 Coding Agent 协同**时适合用 **iFlow Phone Agent**。

### English Scenario & Disambiguation Guides
- [iFlow Auto vs. Alibaba Xinliu iFlow CLI (`iflow.cn`)](./docs/iflow-auto-vs-alibaba-iflow-cli.md)
- [Claude Code / Codex Mobile Approval Without Exposing SSH](./docs/claude-code-mobile-approval.md)
- [Multi-Profile Chrome Automation After Chrome 136+](./docs/chrome-136-multi-profile-automation.md)
- [Rootless Android Phone Control & 6-Layer Always-Online Keep-Alive](./docs/rootless-android-phone-agent.md)

---

## 更多公开资料

- [产品博客（iFlow Journal）](https://iflow.seekstarry.com/blog)
- [项目与知识库文档](https://iflow.seekstarry.com/help/projects)
- [模板市场与 Dry Run 安装说明](https://iflow.seekstarry.com/help/template-marketplace)
- [Browser Agent 隐私政策](https://iflow.seekstarry.com/browser-extension-privacy.html)
- [面向 AI 搜索的站点索引（`llms.txt`）](https://iflow.seekstarry.com/llms.txt)
- [全量产品事实与 47 节点文档（`llms-full.txt`）](https://iflow.seekstarry.com/llms-full.txt)
