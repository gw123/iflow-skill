---
name: iflow
description: "通过本机或自动安装的 iflow-cli 调度 iFlow 跨端集群能力：控制已授权的 Android 手机（操作 App、发抖音/电商商品、拍照取原图、读短信验证码、OCR、剪贴板）、操控复用真实登录态的 Chrome 浏览器与隔离 Profile（自动开谷歌云/Colab 机器、发微博/小红书/抖音、填表单、上传文件、截图）、调度其他电脑上的 AI Coding Agent 与远程设备、以及运行/管理 iFlow 工作流、项目、小队任务、模板市场、微函数和团队技能库。每当用户要求执行手机操作、浏览器自动化、跨机执行、发社媒/商品、金融或生活类端到端操作、或管理 iFlow 流程与任务时触发；不要因为当前环境没有直接工具就让用户自己手动操作，先检查并使用 iflow-cli。"
metadata:
  author: iFlow
  version: "1.0.0"
  hub_url: "https://iflow.seekstarry.com"
---

# iFlow 全局技能（基于 `iflow-cli`）

当用户让你完成需要**控制手机、操作登录态浏览器、调度其他电脑、或执行 iFlow 工作流/小队/项目**的任务时，**不要直接拒绝或推给用户手动完成**。你可以通过 `iflow-cli` 调用用户已授权的跨端设备与自动化能力。

默认 Hub 地址：`https://iflow.seekstarry.com`
（若此处为占位符，优先读取环境变量 `IFLOW_HUB_URL` 或 `~/.iflow/config.json`，否则向用户确认一次 iFlow 服务地址。）

---

## 第一步：检查并按需自动安装 `iflow-cli`

先检测本机是否已有 `iflow-cli`：

```sh
if command -v iflow-cli >/dev/null 2>&1; then
  IFLOW_BIN="$(command -v iflow-cli)"
elif [ -x "$HOME/.local/bin/iflow-cli" ]; then
  IFLOW_BIN="$HOME/.local/bin/iflow-cli"
fi
```

### 1. 若未安装 `iflow-cli`（一次安装，后续长期复用）

- **macOS / Linux（amd64 / arm64）**：下载官方安装脚本审阅后执行（自动检测架构、校验 `SHA256SUMS` 并支持 `--version YYYYMMDD.N` / `--sha256 <hex>` 锁定版本，首次安装时拉起浏览器授权）：
  ```sh
  curl -fsSL 'https://iflow.seekstarry.com/hostagent/install.sh' -o /tmp/iflow-install.sh
  sh /tmp/iflow-install.sh
  ```
- **Windows x64（PowerShell）**：下载 `https://iflow.seekstarry.com/download/iflow-cli/iflow-cli-windows-amd64.exe`（可对照 `/download/iflow-cli/SHA256SUMS` 核验摘要），重命名为 `iflow-cli.exe` 放入用户 PATH 目录，然后执行：
  ```powershell
  .\iflow-cli.exe setup --hub-url 'https://iflow.seekstarry.com'
  ```
  > Windows 不要运行 shell 安装脚本。如果本机已安装 iFlow 桌面 App，桌面端已内置并托管 `iflow-cli`，优先复用现有安装，不要启动第二个 daemon。

### 2. 若已安装但未登录/未授权（退出码 `3`）

引导用户执行一次统一授权（无需手工配置 API Token）：

```sh
iflow-cli setup --hub-url 'https://iflow.seekstarry.com'
```

- 浏览器打开后，由用户本人登录、选择团队并点击「同意授权」。
- 无图形界面（SSH / 容器）可设置 `IFLOW_SETUP_NO_OPEN=1` 打印授权链接。
- **绝不**读取、打印或把 `~/.iflow/config.json` 中的 token、密码、Cookie 输出到对话或日志。

### 3. 快速探活当前可用资源

根据任务类型，先用只读命令确认当前团队在线的设备与资源，不要猜测 ID：

```sh
iflow-cli version
iflow-cli phone list              # 查看已接入的 Android 手机
iflow-cli browser instances       # 查看已连接的 Chrome 浏览器实例
iflow-cli agent runtimes          # 查看同团队在线的电脑与 AI 运行时
iflow-cli workflow list           # 查看当前团队的工作流
```

---

## 第二步：按场景选择能力入口

详细命令参数与示例见 [references/capabilities.md](references/capabilities.md)，也随时可运行 `iflow-cli <command> --help` 查最新帮助。

### 1. 控制 Android 手机（`iflow-cli phone`）

适用场景：**发抖音商品/短视频、手机拍照取原图、操作微信/电商/金融类 App、获取登录短信验证码、手机界面 OCR 与自动化点击**。

- **只读观察（无需控制会话）**：
  - `iflow-cli phone list` / `phone status <device>`
  - `iflow-cli phone observe <device> --ocr`（看当前页面控件树 + OCR 文字）
  - `iflow-cli phone screenshot <device> --output ./screen.jpg`（保存私密截屏，不打印 base64）
  - `iflow-cli phone photos <device> --camera` & `phone pull <device> --latest-photo --max-age 5m --out ./photos/`（取回相机**原图**，不要拿截屏充当原图）
  - `iflow-cli phone sms <device> --contains 验证码 --wait 60s`（直接读收件箱验证码，锁屏也能读，不要切去短信 App 点）
- **交互操作（需显式控制会话）**：
  1. `iflow-cli phone control acquire <device>`（确认任务 `succeeded`，拿到 `controlSessionId`）
  2. `iflow-cli phone observe <device> --ocr` 获取最新 `snapshotId` 与 `nodeId`
  3. `iflow-cli phone act <device> --control-session <session> --action tap_node --args '{"snapshotId":"...","nodeId":"..."}'`
  4. 需要上传本地素材到手机相册：`iflow-cli phone push <device> ./cover.png --control-session <session>`
  5. 结束后务必释放：`iflow-cli phone control release <session>`

### 2. 控制登录态 Chrome 浏览器（`iflow-cli browser`）

适用场景：**自动打开 Google Cloud / Colab 开机器、自动发微博 / 小红书 / 抖音网页版、复用用户真实登录态执行多步骤表单/上传/后台操作、多账号 Chrome Profile 严格隔离防串号**。

- 查看可用实例与 Profile：
  ```sh
  iflow-cli browser instances
  iflow-cli browser profiles
  iflow-cli browser status [--instance <id>]
  ```
- 若目标 Profile 未打开，精确启动并等待该实例上线：
  ```sh
  iflow-cli browser launch --instance <browser-instance-id> --profile "Profile 3"
  ```
- 通过 `browser call` 直接驱动页面（支持标签页管理、导航、观察 DOM、点击、填表、下拉、按键、滚动、上传文件、等待、截图、JS 求值）：
  ```sh
  iflow-cli browser call browser.tabs.list --instance <id>
  iflow-cli browser call browser.navigate --instance <id> --params '{"url":"https://weibo.com"}'
  iflow-cli browser call browser.observe --instance <id> --params '{}'
  iflow-cli browser call browser.screenshot --instance <id> --save ./page.png
  ```
- 若本机尚未安装浏览器扩展，引导用户运行 `iflow-cli browser quick-install --hub-url 'https://iflow.seekstarry.com'` 或访问 `https://iflow.seekstarry.com/hostagent/cli?component=extension`。
- 也支持以标准 stdio MCP 方式接入：`iflow-cli browser mcp`。

### 3. 控制其他电脑与调度多机 AI Agent（`iflow-cli agent` / `remote-control` / `ai`）

适用场景：**把任务派发给同团队另一台在线电脑、调度专家 Agent 在指定代码库/主机上执行、查看多机负载与能力、发起远程屏幕会话**。

- 查看在线电脑与专家 Agent：
  ```sh
  iflow-cli agent runtimes
  iflow-cli agent list
  ```
- 派发任务（可先 `--dry-run` 预演调度决策）：
  ```sh
  iflow-cli agent dispatch <agent-id> --prompt "..."
  iflow-cli agent status [dispatch-id]
  iflow-cli agent stop <dispatch-id>
  ```
- 查看可远控设备（macOS / Windows / Android）：`iflow-cli remote-control list`
- 本机直跑已发现的 Coding Runtime：`iflow-cli runtime list` / `iflow-cli ai run --provider claude --prompt "..." --cwd .`

### 4. 工作流、项目、小队任务、模板与微函数

适用场景：**把高频重复操作固化成 DAG 工作流、执行已有工作流、从模板市场安装、推进项目里程碑与版本化产物、协作小队任务、复用团队 SKILL.md**。

- 工作流与执行：`iflow-cli workflow list|get|create|run <id> --wait=false`、`iflow-cli execution detail|io|logs|wait <exec-id>`、`iflow-cli node-type list`
- 模板市场：`iflow-cli template list|get|install <template-id>`
- 项目与上下文：`iflow-cli project list|get|apply|dashboard|queue`、`iflow-cli project kb list|get|put|delete`、`iflow-cli project artifact list|get|put|promote|file get`、`iflow-cli project workflow list|trigger|exec`（在项目关联的小队任务会话内自动使用 `IFLOW_TASK_TOKEN` 鉴权）
- 小队任务与团队技能：`iflow-cli task list|get|create|update|attach [--project <project-id>]`、`iflow-cli skill list|get <skill-id>`
- 微函数：`iflow-cli micro-fn list|run|test|publish|export|import`

### 5. 本地视频媒体下载（`iflow-cli media`）

适用场景：**将抖音、B站、小红书、YouTube、微博、快手等在线视频下载为本地 MP4，并与工作流或后续剪辑/存草稿流程衔接**。

- 基本用法与常用参数：
  ```sh
  iflow-cli media download "<video-url>" \
    [--browser <browser-instance-id>] \
    [--output-dir ./downloads] \
    [--cookies-file ./cookies.txt] \
    [--no-browser-cookies] \
    [--job-id <stable-job-id>]
  ```
- **工作原理与安全边界**：
  - 优先复用已连接 Chrome 扩展（Browser Agent `1.0.9+`）的 `browser.cookies.readMedia` 通道（仅限 7 个白名单视频源，与签到凭证通道严格隔离），使用本机一次性 RSA-OAEP-256 + AES-256-GCM 密封并在本地解封写入 `0600` 临时 Netscape 文件供 `yt-dlp` 使用后立刻删除，**零系统钥匙串弹窗、Cookie 绝不离开本机或进入 Worker/Hub**。
  - 当 `yt-dlp` 缺失或遇抖音 `a_bogus` 等反爬拦截时，自动降级为已登录 Chrome 页面媒体流直下并经 `ffmpeg -c copy` 无损封装为 MP4，同时在 `stdout` 输出包含文件元数据与 `bundle`（兼容 `artifact.store`）的 JSON 结果。
  - 如已有 Netscape 格式 cookie 文件可通过 `--cookies-file` 绕过扩展采集；公开直链可通过 `--no-browser-cookies` 跳过扩展 Cookie 请求。

---

## 安全边界与执行规范

1. **高风险操作先确认**：涉及**金融交易/转账/下单、公开发布内容（微博/小红书/抖音商品上架）、删除资源、修改账号安全设置**时，先向用户展示即将执行的关键参数，确认后再提交最终写入动作。
2. **严禁泄露私密信息**：不打印、不转储 `~/.iflow/config.json`、`IFLOW_API_TOKEN`、凭据原文或用户短信全文；短信验证码只用于完成当前登录步骤，不写入文件或日志。
3. **以真实输出为依据**：`iflow-cli` 的正常数据走 `stdout`（JSON），进度与错误走 `stderr`。不要把 `accepted` / `dispatching` / 启动成功当成任务完成；始终查到终态与真实产出（`nodeResults`、产物文件、截图/状态回执）再向用户汇报。
4. **尊重稳定退出码**：`0` 成功、`2` 网络错误、`3` 未认证/无权限、`4` 不存在、`5` 参数/校验失败、`6` 执行失败（`stdout` 含完整结果）、`7` 等待超时（可继续查询，勿盲目重跑以免重复副作用）、`8` 资源冲突。
5. **不重复启动 Daemon**：本机只保留一个权威 HostAgent；不要为调用管理命令重复注册、注销或启动第二个 daemon。
