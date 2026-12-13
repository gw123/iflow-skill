# iFlow 全局智能体技能包（`iflow-skill`）

[English](./README.md) | [简体中文](./README.zh-CN.md)

**[iFlow](https://iflow.mytool.zone/)** 官方全局 Agent Skill —— 将 AI 与人类混合小队协作、项目、高可靠 DAG 自动化工作流、微应用与跨端设备集群控制连成一体。

一次安装本技能包后，**Claude Code**、**Codex**、**Antigravity**、**Cursor** 等本地智能体会自动学会通过 `iflow-cli` 调度你已授权的 **Android 手机**、**复用真实登录态的多开 Chrome Profile**、**多台电脑上的 Coding Agent** 与 **iFlow 工作流 / 项目 / 模板市场**。

- **官网主页（海外 / 全球线路）：** <https://iflow.mytool.zone/>
- **官网主页（中国大陆高速线路）：** <https://iflow.seekstarry.com/>
- **完整产品介绍：** <https://iflow.mytool.zone/help/product-overview>
- **帮助中心与使用指南：** <https://iflow.mytool.zone/help>
- **47 个内置工作流节点文档：** <https://iflow.mytool.zone/help/nodes>
- **客户端下载（桌面 App / Android / CLI / 浏览器扩展）：** <https://iflow.mytool.zone/hostagent/cli>
- **Chrome 浏览器扩展（iFlow Browser Agent）：** [Chrome 应用商店](https://chromewebstore.google.com/detail/iflow-browser-agent/gliidgofhgilnenhnkoobepehmpefhbg)

---

## 核心能力一览

| 能力模块 | 智能体可通过 `iflow-cli` 自动完成的任务 | 详细文档 |
|---|---|---|
| **AI 与人类混合小队 & 多机集群** | 按本机空闲优先、云端备选调度多台电脑运行 Claude Code / Codex / WorkBuddy / Shell，通过评论线程协同、实时纠偏与人工拍板。 | [小队协作指南](https://iflow.mytool.zone/help/assistant) |
| **多 Chrome Profile 隔离自动化** | 复用真实登录态操作网页、填表、上传文件、截图与脚本录制，多账号按 Profile 严格隔离绝不串号。 | [HostAgent 与浏览器接入](https://iflow.mytool.zone/help/hostagent) |
| **Android 多手机自动化与远控** | 界面控件树 + OCR 观察、点击输入、拉取相机原图、自动读短信验证码、多手机并行执行与跨网远控。 | [客户端与手机接入](https://iflow.mytool.zone/hostagent/cli) |
| **高可靠 DAG 工作流与微应用** | 47 个内置节点可视化编排，支持检查点续跑、指数退避重试、单节点局部重跑，一键发布为零画布门槛的微应用。 | [工作流文档](https://iflow.mytool.zone/help/workflows) · [微应用文档](https://iflow.mytool.zone/help/workflow-apps) |

---

## 快速安装

### 方式一：一键全局安装（推荐）

自动识别本机已安装的智能体技能目录（`~/.agents/skills`、`~/.claude/skills`、`~/.codex/skills`、`~/.gemini/antigravity/skills`）并写入技能文件：

```bash
# 全球 / 海外线路
curl -fsSL 'https://iflow.mytool.zone/hostagent/install-skill.sh' | sh

# 中国大陆线路
curl -fsSL 'https://iflow.seekstarry.com/hostagent/install-skill.sh' | sh
```

### 方式二：通过 Skills CLI 安装

```bash
npx skills add gw123/iflow-skill
```

### 方式三：手动复制

将本仓库中的 `skills/iflow/` 目录复制到对应工具的 skills 目录（例如 `~/.claude/skills/iflow` 或 `~/.codex/skills/iflow`）。

---

## 安装 `iflow-cli` 与多端客户端

- **macOS / Linux 一键安装 CLI**：
  ```bash
  curl -fsSL 'https://iflow.mytool.zone/hostagent/install.sh' | sh
  ```
- **桌面端（macOS / Windows / Ubuntu）、Android App、Chrome 扩展与智能体安装指令**：
  访问 [iFlow 客户端下载页](https://iflow.mytool.zone/hostagent/cli)。

---

## 更多公开资料

- [产品博客（iFlow Journal）](https://iflow.mytool.zone/blog)
- [项目与知识库文档](https://iflow.mytool.zone/help/projects)
- [模板市场与 Dry Run 安装说明](https://iflow.mytool.zone/help/template-marketplace)
- [Browser Agent 隐私政策](https://iflow.mytool.zone/browser-extension-privacy.html)
- [面向 AI 搜索的站点索引（`llms.txt`）](https://iflow.mytool.zone/llms.txt)
