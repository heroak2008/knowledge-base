# Orca 源码解剖（供平台集成评估）

> 分析对象：/Users/acoin/Code/orca（stablyai/orca，v1.4.214，MIT，© Lovecast Inc. 2026）。只读分析，路径均相对仓库根。分析日期 2026-12-31。
> 配套文档：[[Multica源码解剖]]、[[../50-Docs/02 ai-native工作台/Orca与Multica融合分析|Orca与Multica融合分析]]

## 0. 一句话结论
Orca 是一个 **TypeScript 单体仓库**（`src` 约 585 万行，含 vendored xterm 与测试；不含测试净量约 35 万行）：核心是 `OrcaRuntimeService`（`src/main/runtime/orca-runtime.ts`），一个由 ~51 个命名 part 组成的无状态门面，对上只暴露 **一套自有 RPC**（~1009 个方法、60 个域）。桌面 Electron、无头 `orcad`、CLI、手机全部是它的客户端。**没有 HTTP/OpenAPI，没有发布为 npm 库**；第三方集成只有两条路：作为客户端讲它的 WebSocket / Unix-socket JSON RPC，或借鉴其 agent 接入设计。

## 1. 进程与运行时架构（docs/ARCHITECTURE.md、docs/GLOSSARY.md）
进程：Electron main（默认承载 runtime）｜Backend（可选，`ORCA_DESKTOP_CORE_OWNER=backend` 时整体搬入）｜Terminal daemon（`src/main/daemon`，脱离 app 保活 PTY）｜`orca-terminal-host`（Rust，`native/orca-terminal-host`）｜`orcad`（`src/main/orcad`）｜preload/renderer（React 19）｜CLI（`src/cli`）｜Mobile（RN，`mobile/`）｜Relay（`cloud/`）｜WSL guest（`src/wsl-guest`）。所有子进程经 `@orca/process-host`。

Parts（`src/main/runtime/parts/runtime-part-list.ts`，按构建顺序分组）：
- ground：mainSurfaces · window · host(存储/身份) · orchestration · records(PTY/leaf/tab) · catalog(repo/worktree 解析) · events
- terminals：ptyHost · sessions · output · screens(无头屏幕模型) · agents · views · input
- conversations：bots · phoneAlerts · mail(编排邮件投递)
- tabs：browser · layout · tabs · queries · tabEdits · chatHost · chats · tabClose
- launches：restoredPanes · startupPrompts · launches · resume(休眠 agent 唤醒) · mobileTerminals · restarts
- work：stops · commands(file/git/review/skill) · workers · recovery · usageLimits(额度耗尽换账号) · crew · workspaceRemoval · projects · workspaces · threads · overview · hostMoves(跨机迁移) · sidebar · workspaceCreation
- sequences：ingestion → pruning → ending → registry → exits · graph

每个 part 两文件：`<n>-contract.ts` + `<n>-part.ts`；runtime 禁止 import electron（CI 检查）。

RPC 协议（`src/shared/rpc-contract`、`src/main/runtime/rpc`）：
- 域清单（按方法数）：browser 96、agentSession 67、accounts 59、git 58、orchestration 54、terminal 48、linear/github/jira/gitlab/bitbucket、files 38、emulator 30、repo 27、plugins 27、worktree 24、skills、mcpServers、computer、bots、webhooks、automations、structured-sessions、pairing、host-management、orcad、ssh、updater 等。
- 传输：Unix socket/命名管道 **NDJSON**（1MB 帧、512 连接、mode 0600，`rpc/transports/unix-socket-transport.ts`）；WebSocket（默认 loopback，配对时 widen）；relay 传输。信封 `{id, method, params}` → `{id, ok:true, result}` | `{id, ok:false, error:{code}}`（`src/shared/remote-runtime/rpc/runtime-rpc-envelope.ts`）。协议版本 3，最低兼容 2；新能力靠 capabilities 协商，老主机返回 `method_not_found`。
- 方法定义在 `rpc/methods/<domain>/`，用 `defineMethod({name, permission, share, callers})`；参数为 zod，汇总到生成的 `rpc-params-catalog.generated.ts`。
- **鉴权模型**（`rpc/callers/rpc-method-permission.ts`、`rpc-method-callers.ts`、`rpc-caller-scope.ts`）：`permission` 8 级——workspace(944 个，等于以主机用户身份执行命令)、accounts-admin(94)、host-admin(45)、desktop-control(22)、pairing-admin(14)、skills-admin(12)、settings-write(10)、device-self(4)。`share` 目前全部 `not-shared`。`callers.phone`：每方法声明可路由的主机或 `refused`，再加手机端 allowlist；`callers.teammate`：`{class: scoped|filtered|own, hostWindow, homeTabs, member}`，由 `src/main/bots/team-share/teammate-call-admission.ts` 在入口一次裁定。配对设备仅在配对时授予 `desktop-control`，永不给 pairing-admin。

## 2. Agent 接入方式（src/main/native-chat/README.md）
两条链路：**structured session**（无 PTY，Orca 直接对话并存 SQLite journal，引擎 `StructuredAgentSessionHost`）和 **PTY + agent hooks**（agent 跑在终端，靠 hook/插件回报状态 `src/main/agent-hooks`，只读 transcript）。各 agent 实现 `StructuredAgentSessionAdapter`（`native-chat/agent-session-wire/providers/structured-agent-session-adapter.ts`）。三条技术路线：

| 路线 | 代表 | 实现 |
|---|---|---|
| 厂商 SDK | Claude | `@anthropic-ai/claude-agent-sdk@0.3.346`（动态加载 `claude-agent-sdk-loader.ts`），适配器 `src/main/claude/structured/claude-structured-session-adapter.ts`；强制使用用户本机 Claude CLI |
| 自研协议客户端 | Codex | `codex app-server` JSON-RPC(stdio) 客户端 `src/main/codex/app-server/codex-app-server-client.ts`，**未使用** @openai/codex-sdk |
| ACP（Agent Client Protocol） | 其余全部 | 自研 JSON-RPC peer（`src/main/acp/transport/acp-json-rpc-peer.ts`，未依赖 @agentclientprotocol npm 包），注册表 `src/main/agent-acp/acp-launch-registry.ts` + 每 agent 的 `*-acp-launch-spec.ts`：antigravity、copilot、kimi、cursor、hermes、kiro、goose、auggie、kilo、mimo、minimax-code、gemini、droid、qwen-code、cline、devin、grok、opencode、omp 等；另拉取官方 ACP Registry（`acp/registry/acp-registry-catalog.ts`）做安装分发 |

**扩展点**：① 用户自定义 ACP agent：设置项 `customCliAgents` / `CustomAcpAgentConfig`（`src/shared/acp/custom-acp-agents.ts`）→ `buildCustomAcpLaunchSpec`（`src/main/acp/launch/custom-acp-launch-spec.ts`），声明 command/args/env/permissionModes 即接入；② 仅 PTY 的自定义 CLI（`src/main/agent-launch/custom-cli-agent-registry.ts`）；③ 插件系统（`src/shared/plugins/contributions`：command/panel/hook/event/MCP server/chat-app/status bar/custom editor/VM recipe，Host API 见 `docs/reference/plugin-host-api.md`，`orca.host.call` 按能力授权）——**插件不能注册 agent provider**。

## 3. Bots 与编排
- **Bots**（`src/main/bots/`README.md）：bot = 保存的 agent + 名称 + home 目录（SOUL.md/MEMORY.md）+ 自有会话；每人与 bot 有唯一 Home Chat。一个 turn 的生命：触发（人/automation/聊天应用/其他 bot）→ 记录 acts-for → 投递（`send-agent-turn.ts`）→ preamble/turn-context → agent 运行（`session-mcp-launch.ts` 装 MCP；带登录的工具经 bot-tool-relay 在 agent 外加签）→ 审批/提问为 journal item，可在 Orca 或聊天应用回答 → turn 结束结算。Slack/Linear/GitHub 事件经 **托管 connector 服务**（契约 `cloud/packages/connector-contract`，服务端闭源在 stablyai/orca-cloud）推送到 Orca——**本地没有入站 HTTP，入站事件不可自托管**。入站 webhook 适配器 standard/github/sentry/linear/pagerduty/stripe（`src/shared/connector-webhook-contract.ts`）。
- **Automations**（`src/main/automations`）：`automation-service.ts`、`run-history/run-writer.ts`；run 状态 pending→dispatching→dispatched→completed/dispatch_failed/skipped_*，重启补偿 `automation-restart-catch-up.ts`。
- **Orchestration**（`src/main/runtime/orchestration`，表定义 `db/orchestration-records.ts`，独立 SQLite）：`RunRow`(objective, coordinator handle/session) · `TaskRow`(spec, deps, pending/ready/dispatched/completed/failed/blocked) · `WorkerDispatchRow`(**worktree_id**, agent_terminal_handle, state/stage/effects) · `MessageRow`(status/dispatch/worker_done/merge_ready/escalation/handoff/decision_gate/question/heartbeat，带优先级) · `QuestionRow` · `DecisionGateRow` · `DeliveryRow`/`MutationReceiptRow`（投递与幂等回执）· `FederatedDispatchRow`（跨主机）。attempt 级观察 `db/attempt-observation-store.ts`。RPC 域 `orchestration.*`(54) 与 `bots.*`。**与 worktree 关系**：每个 worker dispatch 绑定一个 worktree（cow clone 创建），coordinator 通过 mail 部分（`orchestration/mailbox`）向终端/聊天投递消息。
- **检查点/回退**（`src/main/native-chat/checkpoints/`）：基于 git 的会话回退检查点——`rewind-checkpoint-{service,storage,sqlite,schema,capture-transaction,restore-transaction,workspace-fence,workspace-scope,host,budget,cleaner}.ts`，捕获/恢复为事务，带工作区围栏（workspace fence）防止越界改动。
- 存储：bot 记录在 profile persistence；items/work 库在 worker 线程（`bots/db-worker`）；聊天 journal 在 `native-chat/agent-session-journal`。

## 4. 无头运行时 orcad（`orca serve`）
入口 `src/main/orcad/main.ts`（`launcher.cjs`），CLI 侧 `src/cli/runtime/serve`，参数 `serve-startup/orcad-command-arguments.ts`：`--port --bind --allow-public/--refuse-public --no-pairing --mobile-pairing --grant-desktop-control --project-root --web-client-root --pairing-address --json`。暴露同一套 RPC 的 **WebSocket**（默认 loopback）+ **Unix socket NDJSON**；`--web-client-root` 可直接服务 Web 版 UI（`src/renderer/src/web/web-preload-api.ts` 用 runtime 连接重实现 `window.api`）。桌面↔orcad 走 WS（直连或 SSH/wsl 隧道）；远程安装由 `src/main/managed-server` 管理。
**认证**：Unix socket 靠文件权限 0600 + 运行时元数据文件定位；WS 靠**配对**：设备注册表 `rpc/server/pairing/device-registry.ts`、配对票交换 `runtime-rpc-pairing-ticket-exchange.ts`、X25519 主机密钥 + E2EE 帧（`src/shared/remote-runtime/e2ee/`）、手机 pass `pairing.renewPhonePass`。**无 HTTP/OpenAPI**；**未作为 npm 库发布**；`orca serve` 自带 supervisor 可被当子进程托管（`src/cli/runtime/serve/supervision`）。

## 5. 远程/中继（cloud/README.md）
`cloud/` 是独立 pnpm workspace（约 8.3 万行）：`apps/relay`（按 `ORCA_RELAY_ROLE` 分 director/cell，转发帧）、`packages/relay-contract`、`apps/push`+`push-contract`（APNs/FCM）、`connector-contract`、`relay-edge/push-edge/relay-ingress/relay-fence-broker`。Relay 鉴权用 OIDC JWT。**部署 Terraform 在闭源仓**。客户端侧"配对服务器"模型在 `src/main/runtime/environments`。手机权限：配对→设备 token→方法 allowlist+permission 分级；队友共享 bot 的角色 full/member/paused/none（`src/main/bots/team-share/bot-share-roles.ts`）。

## 6. 可复用模块
`src/packages/` 只有两个包：**@orca/process-host**（子进程 spawn/fork、输出上限、取消、Windows 参数、进程树终止；零依赖，Node 18 起可用）、**@xterm/xterm**（vendored 分支）。browser/computer-use/journal-file-lock/worktree-cow-clone **都不是独立包**，全是应用内模块，通过 `#shared/*` 别名引用：browser→`src/main/browser`；computer-use→`src/main/computer`；journal 锁→`native-chat/agent-session-journal/legacy-retirement/journal-legacy-file-lock.ts`；cow clone→`src/main/git/worktrees/creation/worktree-cow-clone-helper.ts`、`worktree-cow-add.ts`、`src/main/workspaces/linked-paths/worktree-apfs-clone.ts`。

## 7. Worktree / workspace 模型
`src/shared/worktree/types.ts`、`id.ts`（folder workspace 路径加 `::workspace:<uuid>` 后缀）、`lineage-types.ts`、`meta-types.ts`；folder workspace `src/shared/folder-workspaces/folder-workspace-types.ts`；`src/shared/workspace-layout/workspace-layout-model.ts`；person workspace `src/shared/workspace/identity/person-workspace-key.ts`。主进程实现 `src/main/git/worktrees/*`、`src/main/workspaces/creation/*`。

## 8. 许可证 / 规模 / 技术栈
MIT（cloud/ 同许可）。栈：electron 45.8.2、react ~19.3.1、typescript ^7.0.2、node 24、pnpm 12.18、electron-vite 6、vite 8、zustand 5、tailwind 4、zod 4、ws 8、@modelcontextprotocol/sdk 1.32.2。

## 9. 可供第三方集成的接口（明确清单）
| 接口 | 协议/入口 | 鉴权 | 稳定性 |
|---|---|---|---|
| 本地 RPC | Unix socket/命名管道，NDJSON，信封 `runtime-rpc-envelope.ts` | 文件系统 0600 | 内部协议 v3，无公开 spec；方法目录由 `rpc-params-catalog.generated.ts` 生成 |
| 远程 RPC | `orcad` WebSocket（`orca serve --port --bind`） | 配对设备 token / E2EE / pairing ticket；`--grant-desktop-control` | 同上 |
| 中继 | `cloud/apps/relay` + `relay-contract` | OIDC JWT + X25519 | 契约公开，部署闭源 |
| Agent 接入 | 自定义 ACP 配置 `customCliAgents`；MCP（Orca 既作 client 也作 server，`src/cli/mcp`） | 用户设置 | 最接近"注册外部 agent"的正式口子 |
| 插件 | `orca.host.call` Host API 1.11 | 能力授权 | 不含 agent provider |
| 入站事件 | 仅托管 connector / webhook 适配器，无本地 HTTP | — | 不可自托管 |

**初步判断**：直接嵌入 orcad 需讲其未文档化的 JSON RPC（方法多、随版本漂移），风险高；更可行的是复用其 **agent 分层策略**（Claude 走 SDK、Codex 走 app-server JSON-RPC、长尾走 ACP + 用户自定义 ACP 命令）、**git 回退检查点**和 process-host 的子进程治理思路。详见融合分析文档。
