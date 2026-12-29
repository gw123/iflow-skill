# iFlow CLI 能力与命令速查

本文档为 `skills/iflow/SKILL.md` 的详细命令参考。绝大多数命令为非交互、JSON-first：`stdout` 输出机器数据，`stderr` 输出进度与诊断（`template install` 对含必填变量/凭据的模板仍需交互终端，无必填变量时可配合 `-f draft.json` 非交互执行）。不确定参数时，随时运行 `iflow-cli <command> <subcommand> --help`。

默认 Hub 地址：`https://iflow.seekstarry.com`

---

## 1. 安装、认证与排障

```sh
# macOS / Linux 安全安装或升级 iflow-cli（先下载到本地审阅/校验后再执行）
curl -fsSL 'https://iflow.seekstarry.com/hostagent/install.sh' -o /tmp/iflow-install.sh
sh /tmp/iflow-install.sh
rm -f /tmp/iflow-install.sh

# 安装或升级本机全局 iflow Skill（脚本内置 SHA-256 校验；可对照 SHA256SUMS 独立核验）
# 可选附加 --prefer-browser，幂等写入 ~/.gemini/GEMINI.md、~/.codex/AGENTS.md、~/.claude/CLAUDE.md 启用用户态浏览器优先策略
curl -fsSL 'https://iflow.seekstarry.com/download/iflow-skill/SHA256SUMS' -o /tmp/iflow-skill.SHA256SUMS
curl -fsSL 'https://iflow.seekstarry.com/hostagent/install-skill.sh' -o /tmp/install-skill.sh
sh /tmp/install-skill.sh --prefer-browser
rm -f /tmp/install-skill.sh /tmp/iflow-skill.SHA256SUMS

# 统一浏览器授权（获取 HostAgent + 用户管理权限，写入 ~/.iflow/config.json）
iflow-cli setup --hub-url 'https://iflow.seekstarry.com'

# 无图形界面环境（只打印授权链接）
IFLOW_SETUP_NO_OPEN=1 iflow-cli setup --hub-url 'https://iflow.seekstarry.com'

# 状态检查、守护进程管理、脱敏故障上报、本地配置与团队管理
iflow-cli version
iflow-cli daemon status
iflow-cli daemon logs -f
iflow-cli daemon autostart status
iflow-cli daemon keep-awake tasks
iflow-cli daemon recover
iflow-cli report --dry-run -m "描述遇到的问题"
iflow-cli update
iflow-cli config get
iflow-cli config set team-id <team-id>
iflow-cli team list
iflow-cli team switch <team-id>
iflow-cli team get <team-id>
iflow-cli team invite <team-id> --email user@example.com --role developer
iflow-cli team invites
iflow-cli team join-code <team-id>
iflow-cli team join-by-code <code>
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
iflow-cli phone list --tag <标签> --tag-mode all --online
iflow-cli phone status <device>
iflow-cli phone observe <device> --compact          # 推荐默认：精简可见/可交互节点，节省上下文
iflow-cli phone observe <device> --compact --ocr    # 仅在节点缺失或需识别图片内文字时加 --ocr
iflow-cli phone observe <device> --compact --ocr --ocr-region 0,200,1080,1800 --ocr-max-width 720
iflow-cli phone observe <device> --full-ui          # 禁用空容器裁剪，查看完整无障碍树
iflow-cli phone ocr <device> --region 0,200,1080,1800 --max-width 720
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

> **端侧视频完播遥测（Android Phone Agent 新版可选字段）**：在 `observe`（含 `--ocr`）与 `ocr` 已有截屏路径上零额外截屏透传可选字段：`frameHash`（中屏视频视口 64-bit `dHash`，屏蔽顶栏/侧栏/底栏 UI）与 `progressRatio`（底部细进度条比例 `0.03–0.98`，`observe` 顶层优先采用无障碍 `SeekBar`/`ProgressBar` 的 `range` 即 `rangeInfo`，无则回退像素进度条）。

### 端侧 QuickJS 脚本执行（`phone script`，`mobile.script.v2` / `mobile.script.v1`，支持单机与按标签并发批量）

> 新版 Android Phone Agent 同时上报 `mobile.script.v2` 与 `mobile.script.v1`（完全向下兼容）：`v2` 支持端侧 SHA-256 缓存（命中缓存零带宽启动）及经 WSS 主动推送终态/升级事件；CLI 均透明复用。

```sh
iflow-cli phone script run <device> -f ./task.js --mode autonomous --max-duration 30m --input '{"limit":10}'
iflow-cli phone script run <device> -f ./task.js --mode lease_bound --follow-logs
iflow-cli phone script run --tag <标签> --tag-mode all -f ./task.js --mode autonomous --concurrency 5
iflow-cli phone script status <device>
iflow-cli phone script status --tag <标签>
iflow-cli phone script logs <device> -f
iflow-cli phone script stop <device>
iflow-cli phone script stop --tag <标签>
```

### 交互控制与文件推送（需显式控制会话）

```sh
# 1. 申请控制会话（确认返回 succeeded，记录 controlSessionId）
iflow-cli phone control acquire <device>

# 2. 观察页面并执行动作（尽量单条命令串联相邻动作，如 act && sleep 1.5 && observe --compact）
iflow-cli phone observe <device> --compact
iflow-cli phone act <device> --control-session <session> --action tap_node \
  --args '{"snapshotId":"<snapshot>","nodeId":"<node>"}'

# 常用 --action 与精确 --args 键名（含私密内容时改用 --file path.json 或 --file -）：
#   app.launch      {"packageName":"com.ss.android.ugc.aweme"}  # 若报 APP_LAUNCH_NOT_FOREGROUND，勿重试或改键名，改走 home + 桌面搜索/图标
#   tap_node        {"snapshotId":"<id>","nodeId":"n12"}        # 首选
#   tap             {"x":540,"y":1200}                          # 物理像素坐标（以 observe screen/bounds 为准）
#   long_press      {"x":540,"y":1200,"durationMs":800}
#   swipe           {"x":540,"y":1800,"endX":540,"endY":600,"durationMs":300}
#   click_text      {"text":"确定","exact":false}
#   set_text        {"text":"进京证","targetViewId":"..."}      # targetViewId 可选
#   submit_text     {"targetViewId":"..."}                      # targetViewId 可选
#   scroll.forward / scroll.backward  {"targetViewId":"..."}
#   back / home / keyboard.hide       {}
#   clipboard.read  {}  |  clipboard.write  {"text":"..."}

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

## 3. 登录态 Chrome 浏览器控制（`iflow-cli browser` / `iflow-browser` MCP）

通过 iflow Browser Agent 扩展直接操作用户已登录的 Chrome，支持多 Chrome Profile 严格隔离。

> **用户态浏览器优先策略**：凡涉及打开网页、浏览/交互 Web 应用、登录态站点或跨账号操作，先探测 `iflow-browser` MCP（`browser_instances`）或 `iflow-cli browser instances`；有在线或可 `iflow-cli browser launch` 拉起的用户态 Chrome 实例时优先使用 iFlow 用户态浏览器；仅在无可用实例、未安装扩展且不适合现装、或用户明确要求干净无痕/内置浏览器时，才回退到各 Agent 自己的内置浏览器。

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

# 导航、观察与交互（复用用户已打开并登录的标签页时，先用 browser.tabs.list 获取 tabId 并透传 {"tabId":123}）
iflow-cli browser call browser.navigate --instance <id> --params '{"url":"https://creator.xiaohongshu.com"}'
iflow-cli browser call browser.text --instance <id> --params '{"tabId":123}'
iflow-cli browser call browser.observe --instance <id> --params '{"tabId":123}'
iflow-cli browser call browser.observe --instance <id> --params '{}'
iflow-cli browser call browser.click --instance <id> --params '{"selector":"..."}'
iflow-cli browser call browser.hover --instance <id> --params '{"selector":"..."}'
iflow-cli browser call browser.drag --instance <id> --params '{"ref":"e1","deltaX":240}'
iflow-cli browser call browser.fill --instance <id> --params '{"selector":"...","text":"..."}'
iflow-cli browser call browser.select --instance <id> --params '{"selector":"...","text":"..."}'
iflow-cli browser call browser.press --instance <id> --params '{"key":"Enter"}'
iflow-cli browser call browser.dismiss --instance <id> --params '{}'
iflow-cli browser call browser.scroll --instance <id> --params '{"deltaY":600}'
iflow-cli browser call browser.upload --instance <id> --params '{"selector":"input[type=file]","paths":["/abs/path/image.png"]}'
iflow-cli browser call browser.wait --instance <id> --params '{"ms":1500}'

# 内容提取、GET 拉取与 JS 求值
iflow-cli browser call browser.text --instance <id> --params '{"offset":0,"limit":20000}'
iflow-cli browser call browser.extractTable --instance <id> --params '{"tableIndex":0}'
iflow-cli browser call browser.fetch --instance <id> --params '{"url":"https://example.com/api/data","method":"GET"}'
# 默认 mode="body" 须包含 return；若使用单表达式模式，需显式传 {"script":"document.title","mode":"expression"}
iflow-cli browser call browser.evaluate --instance <id> --params '{"script":"return document.title"}'

# 截图保存到本地（不打印 base64）
iflow-cli browser call browser.screenshot --instance <id> --save ./browser-shot.png
```

### 持久浏览器事件源（`browser sources`）

```sh
iflow-cli browser sources list
iflow-cli browser sources get <source-id>
iflow-cli browser sources create ./source.json
iflow-cli browser sources start <source-id>
iflow-cli browser sources stop <source-id>
iflow-cli browser sources status <source-id>
iflow-cli browser sources install-builtin
iflow-cli browser sources resume-delivery <source-id>
```

### 扩展安装、更新与 MCP 模式

```sh
iflow-cli browser install                                    # 注册 Native Host + Chrome 商店自动触发
iflow-cli browser quick-install --hub-url 'https://iflow.seekstarry.com' # 离线下载解压扩展（无需访问 Google 商店）
iflow-cli browser update check                               # 检查离线解压扩展更新
iflow-cli browser update policy notify                       # 设置更新策略（off / notify / auto）
iflow-cli browser mcp                                        # 以 stdio MCP Server 暴露全部浏览器工具
```

在支持 MCP 的客户端（Claude Code / Codex / Antigravity / Cursor 等）中，可将 `iflow-browser` 注册为标准 stdio MCP Server：

```json
{
  "mcpServers": {
    "iflow-browser": {
      "command": "iflow-cli",
      "args": ["browser", "mcp"]
    }
  }
}
```

`iflow-browser` MCP 暴露的主要工具：`browser_instances`、`browser_status`、`browser_tabs`、`browser_create_tab`、`browser_claim_tab`、`browser_release_tab`、`browser_navigate`、`browser_observe`、`browser_click`、`browser_hover`、`browser_drag`、`browser_fill`、`browser_select`、`browser_press`、`browser_scroll`、`browser_upload`、`browser_wait`、`browser_screenshot`、`browser_evaluate`、`browser_term_send` / `browser_term_read` / `browser_term_wait`、`browser_capture_*`、`browser_call`、`browser_audit`、`browser_act`、`browser_finish`。

---

## 4. 远程电脑、专家 Agent 与本机 Runtime（`iflow-cli agent` / `remote-control` / `runtime` / `ai`）

```sh
# 查看同团队在线电脑、运行时能力、槽位与告警
iflow-cli agent runtimes
iflow-cli agent runtimes-refresh --force
iflow-cli agent list
iflow-cli agent show <agent-id>
iflow-cli agent stats <agent-id>
iflow-cli agent slots
iflow-cli agent alerts --status open
iflow-cli agent alert-ack <alert-id>
iflow-cli agent alert-resolve <alert-id>
iflow-cli agent host-projects <host-id>

# 创建、AI 起草、探活与记忆维护
iflow-cli agent draft --goal "每周生成竞品变化摘要"
iflow-cli agent create --file ./agent.json
iflow-cli agent probe <agent-id> --runtime <runtime-id>
iflow-cli agent self-check --dry-run
iflow-cli agent memory <agent-id> --file ./entries.json --expected-revision 1
iflow-cli agent archive <agent-id>
iflow-cli agent restore <agent-id>

# 派发任务到最佳在线电脑（可先 --dry-run 查看调度决策；长描述可用 --brief-file <path>）
iflow-cli agent dispatch <agent-id> --brief "..." --dry-run
iflow-cli agent dispatch <agent-id> --brief "..."
iflow-cli agent status [dispatch-id]
iflow-cli agent explain [dispatch-id]
iflow-cli agent stop <dispatch-id>
iflow-cli agent release <dispatch-id>              # 强制释放卡住或不确定态的派发并回收槽位

# 查看、分组打标、重命名与共享授权可远控设备（macOS / Windows / Android）
iflow-cli remote-control list
iflow-cli remote-control list --tag <标签> --online
iflow-cli remote-control tag-groups --online
iflow-cli remote-control batch-tags --host <id1> --host <id2> --add <标签> --remove <旧标签>
iflow-cli remote-control tags <host> <tag1> <tag2>
iflow-cli remote-control rename <host> "新设备名称"
iflow-cli remote-control sharing <host> team
iflow-cli remote-control team-control <host> consent
iflow-cli remote-control device-grant <host> user@example.com consent read
iflow-cli remote-control browser-grant <host> user@example.com operate
iflow-cli remote-control team-default
iflow-cli remote-control my-device

# 本机 Coding Runtime 发现、连通性体检、WorkBuddy 桌面端排障与直跑
# ai run 支持 provider：claude / codex / gemini / antigravity-gemini / antigravity-claude /
#   opencode / workbuddy / codebuddy / cursor / qwen / traecli / kimi / hermes / openclaw / grok / pi / dsh / acp
iflow-cli runtime list
iflow-cli runtime status
iflow-cli runtime agent-connection status
iflow-cli runtime agent-connection check --provider codex
iflow-cli runtime agent-connection test --provider codex
iflow-cli runtime workbuddy-desktop status
iflow-cli runtime workbuddy-desktop open
iflow-cli runtime workbuddy-desktop test
iflow-cli runtime workbuddy-desktop release-hold --confirm  # 仅人工核实原任务未在运行后使用，绝不重放
iflow-cli runtime credential push codex --dry-run
iflow-cli runtime login workbuddy --api-key-stdin
iflow-cli ai run --provider claude --prompt "修复失败测试" --cwd .
```

---

## 5. 工作流、模板、微函数、项目、小队任务与团队技能库

### 工作流与执行

```sh
iflow-cli node-type list
iflow-cli node-type get <type>

iflow-cli workflow list
iflow-cli workflow get <workflow-id>
iflow-cli workflow nodes <workflow-id>
iflow-cli workflow validate -f workflow.json
iflow-cli workflow create -f workflow.json
iflow-cli workflow activate <workflow-id>
iflow-cli workflow deactivate <workflow-id>
iflow-cli workflow authorize <workflow-id>          # 缺手机/电脑权限或凭据时：自动弹浏览器授权页并回绑工作流
iflow-cli workflow authorize --installation-id <id> # 按能力市场安装记录一键发起授权与绑定
iflow-cli workflow run <workflow-id> --wait=false
iflow-cli workflow run <workflow-id> --wait --timeout 10m --include-log=true
iflow-cli workflow history <workflow-id> --days 7
iflow-cli workflow active-executions <workflow-id>

# 凭据只读检查与连通性探测（支持 hostagent 凭据直接校验设备在线、API Key 有效性与 ACL）
iflow-cli credential list
iflow-cli credential catalog
iflow-cli credential test <credential-id>

iflow-cli execution get <exec-id>
iflow-cli execution detail <exec-id>
iflow-cli execution io <exec-id>
iflow-cli execution node-io <exec-id> <node-id>
iflow-cli execution graph <exec-id>
iflow-cli execution logs <exec-id>
iflow-cli execution wait <exec-id> --timeout 10m
iflow-cli execution rerun <exec-id> --from-node <node-id>
iflow-cli execution cancel <exec-id>
```

### 模板市场与微函数

> `template install` 交互边界：无必填变量的模板可配合 `-f draft.json` 非交互安装；含必填变量或凭据绑定的模板需在交互终端执行（可先用 `template get` / `template preflight -f draft.json` / `template dry-run` 校验）。

```sh
iflow-cli template list
iflow-cli template get <template-id>
iflow-cli template preflight <template-id> -f draft.json
iflow-cli template dry-run <template-id> -f draft.json
iflow-cli template install <template-id> -f draft.json
iflow-cli template install <template-id>            # 含必填变量/凭据时需交互终端

iflow-cli micro-fn list
iflow-cli micro-fn get <id>
iflow-cli micro-fn run <id-or-package.json> --export run --args '{"name":"demo"}'
iflow-cli micro-fn test <id>
iflow-cli micro-fn publish <id>
iflow-cli micro-fn export <id> -o package.json
iflow-cli micro-fn import package.json --id <new-id>
```

### 项目、知识库、版本化成果、工作流、统一小队任务与团队技能库

> 项目任务已与 Multica 小队任务（`SquadTask`）统一。在已关联项目的 `SquadTask` 会话中，以下 `project get/kb/artifact/workflow` 命令会自动通过 `IFLOW_TASK_TOKEN` 路由到严格限定在本项目的任务作用域端点，无需额外管理凭据。项目定时自动化批次产物归档在独立配额的 `automations/<slug>/<日期>/<时刻>_<ID>/`（含 `input.json`、`summary.md` 与可清理的 `temp/`）。

```sh
# 项目档案、README、资源依赖与运行态总览
iflow-cli project list
iflow-cli project get <project-id>
iflow-cli project apply -f project.json
iflow-cli project update <project-id> -f patch.json
iflow-cli project dashboard <project-id>
iflow-cli project queue <project-id>
iflow-cli project resources <project-id>
iflow-cli project readme get <project-id>
iflow-cli project readme put <project-id> -f README.md
iflow-cli project drives list <project-id>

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

# 统一小队任务、评论线程与小队编排（通过 --project 归属并筛选项目任务）
iflow-cli squad list
iflow-cli squad get <squad-id>
iflow-cli squad create -f squad.json
iflow-cli squad update <squad-id> -f squad.json
iflow-cli squad delete <squad-id>
iflow-cli squad briefs <squad-id>
iflow-cli squad activity <task-id> action --summary "已完成阶段检查"

iflow-cli comment list <task-id> --roots-only --summary
iflow-cli comment list <task-id> --thread <comment-id>
iflow-cli comment create <task-id> --body "进展更新"

iflow-cli task list --project <project-id>
iflow-cli task get <task-id>
iflow-cli task create --project <project-id> --title "..." --description "..."
iflow-cli task update <task-id> --project <project-id> --status in_progress
iflow-cli task attach <task-id> --file ./result.png
iflow-cli task attachment get <task-id> <attachment-id> --out ./result.png
iflow-cli task ask <task-id> --title "确认发布策略" --reason "两个方案影响范围不同" --option "方案A|说明|recommended" --option "方案B|说明"
iflow-cli task advance <task-id> --note "阶段检查通过"
iflow-cli task subtask create <parent-task-id> --title "..." --assignee agent:<agent-id> --stage 1 --status todo
iflow-cli task stop <task-id>
iflow-cli task activities <task-id> --limit 20

# 团队技能库管理、挂载与跨机扫描导入
iflow-cli skill list
iflow-cli skill get <skill-id> --raw
iflow-cli skill create --file ./skill.json
iflow-cli skill update <skill-id> --file ./skill.json --expected-version 1
iflow-cli skill import ./my-skill
iflow-cli skill import-url --file ./import-url.json
iflow-cli skill attach <skill-id> <agent-id>
iflow-cli skill detach <skill-id> <agent-id>
iflow-cli skill local-hosts
iflow-cli skill runtime-list --host <host-id> --provider codex
iflow-cli skill runtime-preview --host <host-id> --provider codex --key <key>
iflow-cli skill runtime-import --host <host-id> --file ./runtime-import.json
```

### 团队/个人云盘大文件直传（`iflow-cli drive`）

```sh
iflow-cli drive folders
iflow-cli drive ls drive://<别名>/<目录>
iflow-cli drive mkdir drive://<别名>/<目录>
iflow-cli drive pull drive://<别名>/<路径> -o ./local.file
iflow-cli drive push ./local.file drive://<别名>/<路径>
iflow-cli drive mv drive://<别名>/<源路径> drive://<别名>/<目标路径>
iflow-cli drive rm drive://<别名>/<路径> --reason "清理过期文件"
iflow-cli drive mount status
iflow-cli drive connections
iflow-cli drive connection test <connection-id>
iflow-cli drive folder usage <folder-id>
iflow-cli drive providers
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
