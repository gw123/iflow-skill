# iFlow CLI 能力与命令速查

本文档为 `skills/iflow/SKILL.md` 的详细命令参考。所有命令均为非交互、JSON-first：`stdout` 输出机器数据，`stderr` 输出进度与诊断。不确定参数时，随时运行 `iflow-cli <command> <subcommand> --help`。

默认 Hub 地址：`https://iflow.seekstarry.com`

---

## 1. 安装、认证与排障

```sh
# macOS / Linux 一键安装或安全升级
curl -fsSL 'https://iflow.seekstarry.com/hostagent/install.sh' | sh

# 统一浏览器授权（获取 HostAgent + 用户管理权限，写入 ~/.iflow/config.json）
iflow-cli setup --hub-url 'https://iflow.seekstarry.com'

# 无图形界面环境（只打印授权链接）
IFLOW_SETUP_NO_OPEN=1 iflow-cli setup --hub-url 'https://iflow.seekstarry.com'

# 状态检查与升级
iflow-cli version
iflow-cli daemon status
iflow-cli daemon logs -f
iflow-cli update
```

CI / 无浏览器环境也可通过环境变量注入管理凭证（勿写入 prompt 或代码）：

```sh
export IFLOW_HUB_URL='https://iflow.seekstarry.com'
export IFLOW_API_TOKEN='<user-session-or-api-token>'
export IFLOW_TEAM_ID='<active-team-id>'
```

---

## 2. Android 手机控制（`iflow-cli phone`）

Phone CLI 复用当前用户的 API Token 与 Team，macOS/Linux 会自动通过本机 HostAgent socket 复用长连接。

### 发现与只读观察（无需控制会话）

```sh
iflow-cli phone list
iflow-cli phone status <device>
iflow-cli phone observe <device> --ocr
iflow-cli phone ocr <device>
iflow-cli phone screenshot <device> --output ./phone-screen.jpg

# 读取手机相机原图（最大 30 MiB，自动校验 SHA-256）
iflow-cli phone photos <device> --camera
iflow-cli phone pull <device> --latest-photo --max-age 5m --out ./photos/
iflow-cli phone pull <device> <photo-id> --out ./photo.jpg

# 直接读取短信收件箱（锁屏也能读；用于验证码等场景，勿泄露全文）
iflow-cli phone sms <device> --latest
iflow-cli phone sms <device> --contains 验证码 --max-age 5m
iflow-cli phone sms <device> --from 10690 --wait 60s
```

### 交互控制与文件推送（需显式控制会话）

```sh
# 1. 申请控制会话（确认返回 succeeded，记录 controlSessionId）
iflow-cli phone control acquire <device>

# 2. 观察页面并执行动作
iflow-cli phone observe <device> --ocr
iflow-cli phone act <device> --control-session <session> --action tap_node \
  --args '{"snapshotId":"<snapshot>","nodeId":"<node>"}'

# 常用 --action 值：tap_node, click_text, long_press, scroll.backward,
# keyboard.hide, uiinfo, screencap, ocr, clipboard.read, clipboard.write
# 含私密内容时用 --file path.json 或 --file -（避免写入 shell 历史）

# 3. 剪贴板读写
iflow-cli phone clipboard read <device> --control-session <session>
iflow-cli phone clipboard write <device> --control-session <session> --file ./clip.json

# 4. 推送本地图片到手机相册（或文件到下载目录）
iflow-cli phone push <device> ./product-cover.png --control-session <session>

# 5. 查询异步任务 / 按 requestId 找回（断线时勿盲目重发写动作）
iflow-cli phone task <task-id>
iflow-cli phone task --device <device> --request-id <request-uuid>
iflow-cli phone cancel <task-id>

# 6. 长时间操作前续租，完成后释放
iflow-cli phone control renew <session>
iflow-cli phone control release <session>
```

---

## 3. 登录态 Chrome 浏览器控制（`iflow-cli browser`）

通过 iflow Browser Agent 扩展直接操作用户已登录的 Chrome，支持多 Chrome Profile 严格隔离。

### 实例发现与启动

```sh
iflow-cli browser instances                       # 列出所有已知扩展实例及在线状态
iflow-cli browser profiles                        # 列出本机 Chrome Profile
iflow-cli browser status [--instance <id>]        # 检查指定实例连接状态
iflow-cli browser launch --instance <id> --profile "Profile 3" --wait 45s
iflow-cli browser open --instance <id>
iflow-cli browser alias --instance <id> --name "小红书运营号"
```

### 页面自动化调用（`browser call`）

```sh
# 标签页管理
iflow-cli browser call browser.tabs.list --instance <id>
iflow-cli browser call browser.tabs.create --instance <id> --params '{"url":"https://console.cloud.google.com"}'
iflow-cli browser call browser.tabs.claim --instance <id> --params '{"tabId":123}'
iflow-cli browser call browser.tabs.release --instance <id> --params '{"tabId":123}'

# 导航、观察与交互
iflow-cli browser call browser.navigate --instance <id> --params '{"url":"https://creator.xiaohongshu.com"}'
iflow-cli browser call browser.observe --instance <id> --params '{}'
iflow-cli browser call browser.click --instance <id> --params '{"selector":"..."}'
iflow-cli browser call browser.fill --instance <id> --params '{"selector":"...","value":"..."}'
iflow-cli browser call browser.select --instance <id> --params '{"selector":"...","value":"..."}'
iflow-cli browser call browser.press --instance <id> --params '{"key":"Enter"}'
iflow-cli browser call browser.scroll --instance <id> --params '{"deltaY":600}'
iflow-cli browser call browser.upload --instance <id> --params '{"selector":"input[type=file]","files":["/abs/path/image.png"]}'
iflow-cli browser call browser.wait --instance <id> --params '{"ms":1500}'
iflow-cli browser call browser.evaluate --instance <id> --params '{"expression":"document.title"}'

# 截图保存到本地（不打印 base64）
iflow-cli browser call browser.screenshot --instance <id> --save ./browser-shot.png
```

### 扩展安装与 MCP 模式

```sh
iflow-cli browser install                                    # 注册 Native Host + Chrome 商店自动触发
iflow-cli browser quick-install --hub-url 'https://iflow.seekstarry.com' # 离线下载解压扩展（无需访问 Google 商店）
iflow-cli browser mcp                                        # 以 stdio MCP Server 暴露全部浏览器工具
```

---

## 4. 远程电脑与专家 Agent 调度（`iflow-cli agent` / `remote-control` / `ai`）

```sh
# 查看同团队在线电脑与运行时能力
iflow-cli agent runtimes
iflow-cli agent list
iflow-cli agent show <agent-id>

# 派发任务到最佳在线电脑（可先 --dry-run 查看调度决策）
iflow-cli agent dispatch <agent-id> --prompt "..." --dry-run
iflow-cli agent dispatch <agent-id> --prompt "..."
iflow-cli agent status [dispatch-id]
iflow-cli agent explain [dispatch-id]
iflow-cli agent stop <dispatch-id>

# 查看可远控设备（macOS / Windows / Android）
iflow-cli remote-control list

# 本机发现与直跑 Coding Runtime（claude / codex / agy / opencode / workbuddy）
iflow-cli runtime list
iflow-cli ai run --provider claude --prompt "修复失败测试" --cwd .
```

---

## 5. 工作流、模板、微函数、项目与小队任务

### 工作流与执行

```sh
iflow-cli node-type list
iflow-cli node-type get <type>

iflow-cli workflow list
iflow-cli workflow get <workflow-id>
iflow-cli workflow validate -f workflow.json
iflow-cli workflow create -f workflow.json
iflow-cli workflow run <workflow-id> --wait=false
iflow-cli workflow run <workflow-id> --wait --timeout 10m --include-log=true

iflow-cli execution get <exec-id>
iflow-cli execution detail <exec-id>
iflow-cli execution io <exec-id>
iflow-cli execution logs <exec-id>
iflow-cli execution wait <exec-id> --timeout 10m
```

### 模板市场与微函数

```sh
iflow-cli template list
iflow-cli template get <template-id>
iflow-cli template install <template-id>

iflow-cli micro-fn list
iflow-cli micro-fn get <id>
iflow-cli micro-fn run <id-or-package.json> --export run --args '{"name":"demo"}'
iflow-cli micro-fn test <id>
iflow-cli micro-fn publish <id>
```

### 项目、知识库、版本化成果、工作流与统一小队任务

> 项目任务已与 Multica 小队任务（`SquadTask`）统一。在已关联项目的 `SquadTask` 会话中，以下 `project get/kb/artifact/workflow` 命令会自动通过 `IFLOW_TASK_TOKEN` 路由到严格限定在本项目的任务作用域端点，无需额外管理凭据。

```sh
# 项目档案与运行态总览
iflow-cli project list
iflow-cli project get <project-id>
iflow-cli project apply -f project.json
iflow-cli project dashboard <project-id>
iflow-cli project queue <project-id>

# 项目知识库（S3 KB 文件树读写）
iflow-cli project kb list <project-id>
iflow-cli project kb get <project-id> README.md
iflow-cli project kb put <project-id> notes/plan.md -f ./plan.md
iflow-cli project kb delete <project-id> notes/old.md --yes

# 项目正式版本化成果与任务附件沉淀
iflow-cli project artifact list <project-id> --task-id <task-id>
iflow-cli project artifact get <project-id> <artifact-id>
iflow-cli project artifact put <project-id> --title "分析报告" --task <task-id> --file report.md
iflow-cli project artifact promote <project-id> <task-id> <attachment-id> --title "正式报告"
iflow-cli project artifact file get <project-id> <artifact-id> <version> <file-id> -o ./out.md

# 直接触发该项目下已启用的工作流并查询执行结果
iflow-cli project workflow list <project-id>
iflow-cli project workflow trigger <project-id> <workflow-id> --input '{"topic":"q4"}'
iflow-cli project workflow exec <project-id> <exec-id>

# 统一小队任务（通过 --project 归属并筛选项目任务）
iflow-cli task list --project <project-id>
iflow-cli task get <task-id>
iflow-cli task create --project <project-id> --title "..." --description "..."
iflow-cli task update <task-id> --project <project-id> --status in_progress
iflow-cli task attach <task-id> --file ./result.png

iflow-cli skill list
iflow-cli skill get <skill-id> --raw
```

---

## 6. 本地视频媒体下载（`iflow-cli media`）

将在线视频下载为本地 MP4，并在 `stdout` 返回包含本地文件路径、SHA-256、Cookie 来源与 `ContentBundle`（兼容 `artifact.store`）的 JSON 结果。

```sh
# 默认使用已连接 Chrome 扩展（1.0.9+）的本地密封 Cookie 桥接 yt-dlp 下载
iflow-cli media download "https://www.douyin.com/video/7400000000000000000"

# 指定浏览器实例、输出目录与稳定任务 ID
iflow-cli media download "https://www.bilibili.com/video/BV1xx411c7mD" \
  --browser <browser-instance-id> \
  --output-dir ./downloads \
  --job-id job-001

# 使用显式 Netscape cookies.txt 文件（绕过 Chrome 扩展采集）
iflow-cli media download "<video-url>" --cookies-file ./cookies.txt --output-dir ./downloads

# 公开链接跳过浏览器 Cookie 请求，并可附带 bundle 标题/描述
iflow-cli media download "<video-url>" --no-browser-cookies --title "素材标题" --body "素材说明"
```

常用参数说明：

- `--browser <id>`：指定 Browser Agent 实例 ID；未指定时优先选择在线且支持 `browser.cookies.readMedia` 的 Chrome 实例。
- `--output-dir, -o <dir>`：下载文件输出目录（自动做绝对路径规范化）。
- `--cookies-file <path>`：可选 Netscape `cookies.txt` 路径，提供后绕过浏览器扩展 Cookie 采集。
- `--no-browser-cookies`：不向已连接 Chrome 扩展请求密封 Cookie。
- `--job-id <id>`：可选稳定任务 ID，用于输出目录命名；另支持 `--title`、`--body` 填充返回 `bundle` 元数据。

安全与降级边界：

- 扩展侧 `browser.cookies.readMedia` 仅放行 7 个白名单视频源（`douyin.com` / `iesdouyin.com` / `bilibili.com` / `xiaohongshu.com` / `youtube.com` / `weibo.com` / `kuaishou.com`），使用本机进程内存一次性 RSA-2048 密钥（RSA-OAEP-256 + AES-256-GCM）密封并在本地解封写入 `0600` 临时文件后立即删除，零系统钥匙串弹窗、明文 Cookie 不出本机也不进入 Worker/Hub。
- 若本机未安装 `yt-dlp` 或遇到抖音 `a_bogus` 等反爬限制，自动降级为从已登录 Chrome 页面直取媒体流并经 `ffmpeg -c copy` 无损封装 MP4。
