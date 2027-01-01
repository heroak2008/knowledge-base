# Orca 功能详解（Agent Development Environment）

> 分析对象：/Users/acoin/Code/orca v1.4.214（stablyai/orca，MIT）。基于官方用户文档 `docs/site/content/docs/` 与 README，2026-12-31 整理。配套：[[Orca源码解剖]]（架构/集成视角）、[[../50-Docs/02 ai-native工作台/Orca与Multica融合分析|Orca与Multica融合分析]]（与 CoreALM-Next 的关系）。

## 0. 一句话定位
Orca 是 **Agent Development Environment**：把 git worktree、终端/Chat 形态的任意 CLI agent、内置浏览器、Diff 评审、bot（聊天应用里的 agent）、远程主机/手机统一到一个桌面 app + 同一套 CLI + 无头运行时 `orca serve`。
文档自述 "What Orca is not"：不是模型提供商（跑你自己的 CLI 和订阅）、不是 git 替代（标准 git worktree）、**不是团队任务系统**。

## 1. 功能域总览
| 功能域 | 核心功能 | 机制一句话 | 边界/限制 |
|---|---|---|---|
| 工作区与 worktree | Workspace=一个 repo 的一个 git worktree；Project 分组；Task Folder 跨多 repo；tabs/分屏任意组合；会话恢复与休眠；worktree checkpoint 回滚；per-workspace 环境变量/secrets；`orca.yaml` 定义 setup hooks 与 cleanup | 切换 worktree 即恢复 tabs/布局/滚动 | 休眠为实验特性、默认关闭；Cursor/Hermes/Copilot/Trae 不支持休眠 |
| Agent 会话 | Terminal 模式跑任意 CLI agent；Chat UI（native chat）对支持的 agent 提供结构化聊天、slash skills、follow-up 队列、子 agent 视图；Chat↔Terminal 无损切换；working/idle/blocked 状态驱动通知；多账号热切换；usage 跟踪；读取 repo 的 `.claude/`、`.codex/` hooks 与 CLAUDE.md/AGENTS.md；MCP 每主机一份、所有 agent 共用 | Claude 走 SDK、Codex 走 app-server、其余走 ACP 或 PTY+hooks | bot 默认不继承 MCP（需开 "Your MCP servers"） |
| Bots 与连接器 | 见 §2 | | |
| 编排 | 见 §3 | | |
| 远程与移动 | 见 §4 | | |
| 评审与 Git | Annotate AI Diff（行级批注回传 agent）；Diff 内 commit/push、AI 参与署名；GitHub/GitLab/Bitbucket/Azure DevOps/Gitea PR 侧栏（checks、评论、merge）；Linear/Jira 从 issue 派发 agent 或回写 | 批注作为新 prompt 发回该 agent 会话 | Bitbucket 无 draft；Azure DevOps/Gitea 仅 PR 显示 |
| 浏览器与 Computer Use | per-worktree Chromium（tab 按 worktree 隔离）；独立 profile、可从 Chrome/Edge/Vivaldi 导入 cookie；Design Mode 点选元素→selector/DOM/CSS 发给 agent；`orca browser snapshot/click/fill` 让 agent 驾驭同一浏览器；Computer Use 桌面控制；iOS/Android 模拟器让 agent 自测；本地 HTML 分享为 artifact | agent 与人共用同一浏览器实例 | 广告拦截器不生效、Tampermonkey 不可用；artifact ≤10 MiB |
| 自动化 | cron/自然语言/事件触发，在本地或 Remote Orca Server 运行 agent；与 bot 结合把结果推回 Slack/Telegram | automation run 记录 + 重启补偿 | 离线后仅回放最近 30 分钟消息 |
| Skills | `orca skills install --skill orchestration` 等，来源 `npx skills add` | 本地文件，无需 runtime | 官方 skill：orca-cli、orchestration、Computer Use、linear、emulator、plugin-authoring |
| 插件 | theme/icon/syntax/translation、commands、sandboxed panels/editors、**workers（Node 全权限）**；Git catalog 分发；企业可集中管理 catalog 并禁用社区源 | `orca-plugin.json`，Host API 按能力授权 | 插件不能注册 agent provider |
| 管理配置 | MDM（Jamf/Kandji/Intune/GPO/`/etc/orca/managed-policy.json`）：`requireSignIn`、`allowedOrgIds`、`ssoDomainHint`、`offlineGraceHours`(1–720，默认 72)、`disableTelemetry`；fail-closed | 策略损坏即锁，非合规时封锁 shell/PTY IPC/非鉴权 RPC | 仅 5 个键，企业管控刚起步 |
| 通知/活动/遥测 | agent 完成通知+Dock badge；Agents feed / Activity Center（实验）跨 worktree 线索化 inbox，含 bot "Needs you"；遥测伪匿名，排除文件/prompt/输出/repo 名/分支 | | `ORCA_MOBILE_PUSH_MODE=disabled` 主机级关闭推送 |

## 2. Bots 详解（`docs/site/content/docs/bots/*`）
- **是什么**：绑定连接器的**持久 agent**，有身份、记忆和调度；可在桌面或 Remote Orca Server 上运行。README 场景："在 Slack/Linear/GitHub 里让 bot 修 bug，回来拿到一个测过的 PR；它跑在你自己的 Claude Code/Codex 上；在 Orca 里打开它的工作来评审或接手。"
- **创建**：Settings→Bots→New，选 agent（Claude Code/Codex 等）、工作区 repo、连接器；`import.mdx` 可从其他 app 导入。
- **连接器**：Slack、Telegram（BotFather token，默认仅 owner 可提问/审批）、飞书/Lark（beta）、iMessage、Discord、GitHub、Linear 等。GitHub/Linear 请求最多保留 1 天；回复带 "asked by X via Y" 署名。
- **SOUL.md / MEMORY.md**：SOUL 定义人格与边界，MEMORY 是持久记忆，都是可直接读改的 Markdown；Memory upkeep 默认凌晨整理 MEMORY.md，可 Undo。
- **安全模型（acts-for）**：bot 以用户身份行事，但权限仍由底层 agent 决定；需要决策/登录/审批时**在原连接器回答**（如 Slack question card），桌面 Activity inbox 也能答；可选只读/Suggestions 模式。
- **调度与触发**：定时（"每个工作日 9 点"）、PR 打开、check 失败、webhook 触发。
- **与编排的关系**：bot 可作为 coordinator 派 worker 到各 repo（use-cases "coordinate a feature across one or more repos"）；bot 的 worktree 会被自动清理。
- **源码侧补充**（见解剖文档）：连接器事件经**托管 connector 服务**（闭源，stablyai/orca-cloud）推入 Orca，本地没有入站 HTTP——bot 入站事件**不可自托管**。

## 3. 编排 Orchestration（`cli/orchestration.mdx`）
- **启动**：`orca orchestration create` 在当前 workspace 建 coordinator；coordinator 通过 Dispatch 在指定 repo 的**独立 worktree** 里启动 worker 终端 agent（本地/远程/SSH runtime 均可）。
- **Crew**：预定义的 worker 角色集合（repo+agent+prompt），coordinator 按 crew 派发。
- **消息与邮件**：worker 与 coordinator 经 inbox mail 通信，消息类型：status / dispatch / worker_done / escalation / question / heartbeat；`worker_done` 需 taskId+dispatchId，完成权威来自 active dispatch context。
- **Decision gate**：阻塞问题以 Decision gate 提交给 coordinator 拥有者，`orca orchestration decision` 回答；`orca orchestration status/list/focus`（focus 聚焦指派终端，含远程）。
- **推荐循环**：`orca orchestration run-create …` 的 supervised loop。
- **边界**：有未结 dispatch 的 worktree 不休眠；编排依赖活跃终端（本地或 SSH runtime），不是服务端持久 worker 池。
- **源码侧数据模型**：独立 SQLite 表 Run / Task / WorkerDispatch(worktree_id) / Message / Question / DecisionGate / Delivery+MutationReceipt(幂等回执) / FederatedDispatch(跨主机)。

## 4. 远程与移动（`ways-to-run.mdx`、`remote-servers.mdx`、`ssh.mdx`、`wsl-hosts.mdx`、`mobile.mdx`）
| 方式 | 机制 | 差异/限制 |
|---|---|---|
| 本地桌面 | 全功能 | — |
| **Remote Orca Server** | `orca serve`（headless `orcad` 或 desktop 双端，常配 Tailscale），`orca pair` 配对；skills/automations/bots 可在服务器运行；浏览器可 "This device" 渲染（流量走远端）或 "Server (streamed)" | streamed 无密码 vault |
| **SSH host** | SSH 连接，运行时自动部署到对端；"SSH workspaces" 设置决定浏览器流量/DNS 走远端或本机 | 下载留远端、上传先暂存；无 side panel |
| **Cloud VM** | 按 worktree 的临时 VM | 由 Cloud Sandboxes 处理托管数据 |
| **WSL** | Windows 自动安装 Claude/Antigravity/Codex hooks | 遥测有 partial 状态 |
| **Mobile**（iOS/Android） | `orca pair --mobile`，或 `--relay` 经 Orca Relay 连 loopback-bound 服务器；agent 需要人时推送，手机内回复 | 仅配对后可用；relay 部署闭源；手机方法受 allowlist 限制 |

## 5. 支持的 Agent（README "Supported Agents"）
原则："**任何 CLI agent**——能在终端跑就能在 Orca 跑"。官方列出的有 Claude Code、Codex、Grok、Cursor、GitHub Copilot、Muse、**DeepSeek Harness**、ZCode、OpenCode、MiMo Code、MiniMax Code、Amp、OpenClaude、Antigravity、Pi、oh-my-pi、Hermes、Devin、Goose、Auggie、Autohand、Charm、Cline、CodeBuddy、Codebuff、Freebuff、Command Code、Continue、Droid、Kilocode、Kimi、Kiro、Mistral Vibe、Qoder、Qwen Code、Rovo Dev、Prime Agent、Ante、Aider、Reasonix、OpenClaw、Trae 等。
接入分层：Claude 用 `@anthropic-ai/claude-agent-sdk`；Codex 用自研 app-server JSON-RPC 客户端；其余走自研 ACP peer（注册表 `src/main/agent-acp/acp-launch-registry.ts` + 每 agent 的 `*-acp-launch-spec.ts`，并拉取官方 ACP Registry）；用户可在设置里用 `customCliAgents`（command/args/env/permissionModes）接入自定义 ACP agent。

## 6. Orca CLI（`cli/overview.mdx`、`cli/reference.mdx`）
"Orca 里能做的，agent 也能做"：建 worktree、起 worker、驾驭浏览器和桌面应用、调度自动化。命令分组（`src/cli/specs/`）：worktree / workspace / project / terminal / chat / agent-* / orchestration / automation(s) / bot-* / browser / computer / emulator / vm / skills / mcp / plugin-* / serve / pair / teams / slack / lark / telegram / discord / linear / jira / google-* / webhooks / artifacts / diagnostics 等。

## 7. 文档明示的限制与实验特性
- 实验特性：hibernation（默认关闭）、Activity Center。
- 浏览器：广告拦截不生效、Tampermonkey 不可用、macOS/Linux 无系统 passkey、streamed 页与 web client 无密码 vault、导入 cookie 后源浏览器登出会连带失效。
- Bitbucket 无 draft；Azure DevOps/Gitea 仅 PR 显示。
- Telegram 群组消息每条触发一次 run；离线后仅回放 30 分钟消息。
- Bot 默认不继承 MCP。
- 入站事件依赖托管 connector 服务，不可自托管；relay 部署闭源。
- 文档自述"不是团队任务系统"。

## 8. 与多 Agent 任务协同平台（Multica 类）的差异
**Orca 独特之处**
- 以**开发者桌面为中心**：worktree+终端+浏览器+编辑器一体，agent 可实时操作与人相同的浏览器/桌面（Computer Use）。
- **任意 CLI agent 可插拔**，BYO 订阅，多账号热切换，usage 跟踪。
- **人机同屏协作**：Annotate AI Diff、Design Mode 点选元素→agent、Chat↔Terminal 切换、worktree checkpoint 回滚。
- Bots 把 agent 带到 Slack/Telegram/飞书，在聊天里审批。
- 编排提供 coordinator/worker 多 worktree 并行（含跨 repo），但偏"个人指挥多 agent"。
- 远程/移动：手机驾驭桌面 agent；laptop 休眠时 agent 在远端继续。

**Orca 缺失（相对 Multica / CoreALM-Next）**
- 无团队级任务队列/看板/Issue 状态机，无多人角色权限，无 run 历史审计仪表盘。
- 无服务端持久 worker 池；编排依赖活跃终端。
- 无原生 "Issue→自动 PR" 闭环产品化（需连接器 + bot 手动配置）。
- 企业管控刚起步（MDM 5 个键）。
- 对 CoreALM-Next 的取舍见融合分析文档：吸收其 agent 接入分层、git 回退检查点、结构化 journal、PTY 兜底四项设计；Orca 可作为探索空间的可选"接管工作台"。
