# Multica 源码解剖（供 Orca 融合评估）

> 分析对象：/Users/acoin/Code/multica（multica-ai/multica，v0.2.0）。只读分析，路径均相对仓库根。分析日期 2026-12-31。
> 配套文档：[[Orca源码解剖]]、[[../50-Docs/02 ai-native工作台/Orca与Multica融合分析|Orca与Multica融合分析]]

## 1. 仓库结构与技术栈

| 目录 | 技术栈 | 职责 |
|---|---|---|
| `server/` | **Go 1.26**（go.mod），chi 路由，sqlc + Postgres，golang-migrate | 单体后端：HTTP API、WebSocket 实时、daemon 协议、MCP、调度器；`server/cmd/multica` 同时是 CLI 与本机 daemon |
| `apps/web` | Next.js | 主 Web UI |
| `apps/desktop` | Electron ^44.9 | 桌面壳 |
| `apps/mobile` | Expo ~57 / RN 0.86 | 移动端 |
| `apps/collab` | Hocuspocus/Yjs | 文档协同服务 |
| `packages/core` | TS | API client（`api/schema.ts`）、realtime、领域类型（`types/*.ts`） |
| `packages/ui` / `views` | shadcn / 编辑器 schema | 共享 UI 与视图 |
| `packages/plugin-sdk` | TS | 插件运行时 SDK（iframe postMessage） |
| `packages/ee` + `server/ee` | TS/Go | 企业功能：project-folders、secret-scanning |
| `deploy/helm`, `docker/`, `docker-compose.selfhost.yml` | — | 自托管：postgres + backend(:8080) + collab + frontend(:3000) |

工具链：Node ≥22（`.nvmrc`），pnpm 10.28 + turbo。文档：`SELF_HOSTING_AI.md` 是"让 agent 自己部署"的指南，前提是机器上已装并登录 `claude`/`codex` CLI。

## 2. 核心领域模型

- **Schema 位置**：`server/migrations/`（~953 个迁移）；查询层 `server/pkg/db/queries`（sqlc 生成）；TS 镜像 `packages/core/types/{workspace,agent,squad}.ts`。
- **Workspace / Member / Role**：`member.role` CHECK IN (`owner`,`admin`,`member`)，TS 多一个 `guest`（`packages/core/types/workspace.ts:5`）。
- **Project**：项目 = 仓库集合 + 工作流状态；`issue.status` CHECK IN (`backlog`,`todo`,`in_progress`,`in_review`,`done`,`blocked`,`cancelled`)。
- **Issue → Run**：Run 即 `agent_task_queue` 一行，`status IN (queued, dispatched, running, completed, failed, cancelled)`；字段含 `attempt`/`max_attempts`(默认 2)、`parent_task_id`（"back-pointer to the task that this one re-attempts"）、`session_id`、`work_dir`。重试是**新行 + parent_task_id 回指**，无独立 Attempt 表。子任务（leader/squad 派发）同样落队，`IsLeaderTask` 标记。
- **Agent**：`agent` 表绑定 `runtime_id` → `agent_runtime`（`runtime_mode CHECK IN ('local','cloud')`、`provider`、`daemon_id`）；可选 `runtime_profile`（`protocol_family` + `command_name` + `fixed_args`，仅允许包装已有协议族）。`daemon_connection` 记录心跳与 `runtime_info JSONB`。
- **Squad**：`squad(leader_id→agent)` + `squad_member(member_type agent|member, role)`；交接模式 `leader | direct`。
- 实时事件名见 `server/pkg/protocol/events.go`：`task:queued → dispatch → running → completed|failed|cancelled`。

## 3. Agent 执行链路

1. **入队**：评论 @mention（`server/internal/handler/comment.go:1866`）→ `service/task.go` `EnqueueTaskForMention/ForIssue`，写 `agent_task_queue`。
2. **分发协议**：daemon 用 `mdt_` daemon token 注册 `POST /api/daemon/register`（`DaemonRegisterPayload{DaemonID, AgentID, Runtimes[]}`，`server/pkg/protocol/messages.go`），心跳 `POST /api/daemon/heartbeat`。拉任务采用 **WS 优先 + HTTP 轮询兜底**：`server/internal/daemonws/hub.go` `WatchTaskAvailable(runtimeID)` 推送 `task:available` 唤醒，daemon 收到后调用 `ClaimTasksWSFirst`（`server/internal/daemon/wsrpc.go:374`），失败则 `POST /api/daemon/tasks/claim`（`daemon/client.go`），另有秒级 poller。任务体为 `daemon/types.go` 的 `Task` 结构（~140 字段，含 repos、issue brief、MCP 连接、plugin hook tools、`mat_` 任务令牌）。
3. **CLI 适配层**：`server/pkg/agent/agent.go` 定义 `Backend.Execute(ctx, prompt, ExecOptions) (*Session, error)`；`SupportedTypes`（agent.go:466–498）列出 **31 种** provider（claude、codex、cursor、copilot、opencode、gemini 系、kimi、qwen、amp、droid、devin、kiro、antigravity、qoder…），`New()` switch（agent.go:559–617）**硬编码**每个 case 到独立 Go 文件。协议：Claude 用 `stream-json` stdin/stdout，Codex 用 `app-server` JSON-RPC，**仅 OpenCode 走 ACP**（`opencode_acp.go`），其余为各家 CLI flag。`builtin_runtimes.go` 用描述符注册"同协议族"的衍生 CLI。
4. **Worktree**：daemon 端 `server/internal/daemon/worktreemat/`：从 `repocache` 的 bare 仓库以 clonefile/reflink 物化每任务 worktree，完成后 `git worktree remove --force`，`gc.go` 定期修剪。
5. **回传**：daemon 调 `/api/daemon/tasks/{id}/{start,progress,messages,complete,fail,usage}`；`complete` 带 `PRURL/Output/SessionID/WorkDir/BranchName`。评论与 PR 由 agent 自己通过 `multica` CLI（持 `mat_` 令牌调 `/api/issues/{id}/comments`）完成；PR 关联靠 `issue_pull_request` 表。

## 4. API 面

- **REST**：`server/cmd/server/router.go`（chi，3.5K 行）。认证 `middleware/auth.go:~192`：`mul_` PAT（可带 scope）、JWT、`mat_` 任务令牌、`mdt_` daemon 令牌。
- **公开 API v1**：`server/pkg/publicapi/v1/`（`openapi.yaml`、`routes.go`，前缀 `/v1`）：`GET /context`、`GET|PATCH /issues/{ref}`、`GET|POST /issues/{ref}/comments`、`GET /tasks/{id}/messages`、`/storage/{scope}/{key}`。凭证：UserOAuth / PAT / PluginInstall / PluginInvocation。**注意**：README 明言 issue **创建**、搜索、Agents/Squads/Tasks 等为"后续切片"，尚未上线。
- **MCP**：`/mcp`、`/api/mcp`、OAuth2 元数据端点；内置 MCP 工具见 `server/internal/publicmcp/tools.go`（`list_issues`、`get_issue`、**`create_issue`**、`update_issue`、`add_comment` 等）——第三方建 Issue 目前走 MCP 而非 REST。
- **Webhook**：`/api/webhooks/github`、`/api/webhooks/vcs/{connectionId}`、`/api/webhooks/autopilots/{token}`、`/api/webhooks/stripe`；Slack/Linear 类渠道在 `server/internal/integrations/{slack,lark,dingtalk,telegram,wecom,composio}`，**无 Linear 原生 webhook**。

## 5. 云端 vs 本机执行

统一抽象 = **"任何执行体都是一个 daemon"**。`server/cmd/qoder-runtime`（README 自称 PoC）+ `server/internal/qoderruntime/` 是一个独立 Go 二进制，不跑本地 CLI，而是：用 PAT 注册 `qoder_cloud` runtime → 心跳 → claim 任务 → 调 Qoder Cloud API → 以 daemon 身份上报 progress/complete。服务端**没有通用容器 runner**，`runtime_mode='cloud'` 只是对该 bridge 的标识。Orca 的 `orcad` 可用完全相同的方式接入。

## 6. 扩展点与硬编码

- **plugin-sdk**（`packages/plugin-sdk`、清单 `server/pkg/plugincontract/manifest.go`）：单个脚本运行在 `sandbox="allow-scripts"` iframe，经 `postMessage` 桥（`protocol.ts`）调用 `multica.issue.get/comment`、`storage`；hook 触发器 `ui|manual|agent|event|schedule`，transport `http|mcp`；scope 含 `issues/comments/tasks/... read|write`、`net:`。能力白名单 `plugincontract/capabilities.go`（surface 仅 `issue_panel|modal`，resource 仅 `skill`），超出即拒装。**不能注册新 agent runtime**。
- **事件总线**：进程内 `server/internal/events/bus.go` → realtime Hub / Redis streams。
- **存储**：Postgres（必需）；**队列**：DB 表 `agent_task_queue` + WS 唤醒，无独立 MQ。
- **调度**：`server/internal/scheduler`（cron：autopilot、wakeup、plugin_hook）。
- **EE 钩子**：`server/internal/extension/extension.go` 编译期注册，`-tags oss` 可剔除。
- **硬编码难点**：`agent.New()` switch、`runtime_profile.protocol_family` CHECK 列表（迁移注释要求与 switch 同步）、`router.go` 单文件、handler 层 124K 行 Go。

## 7. 许可证与规模

- **LICENSE = "Multica License"**（非 FSL/BSL/Elastic）：Apache-2.0 全文 + 附加条款。(1a) 商用免费，但**向第三方提供托管服务或嵌入商业分发产品需 Index Labs (Hong Kong) 商业授权**；单组织内部使用无需授权，公开 fork 源码不算托管。(1b) 不得移除 `apps/web|desktop|mobile`、`packages/views|ui` 中的 logo/产品名/版权（仅跑 server/daemon/CLI 不受限）。(1c) 非 UI 使用须保留声明并标注 "built on Multica"。(1d) 品牌豁免 ≠ 商业授权。贡献自动适用本许可。`NOTICE`：© 2025-2026 Index Labs (Hong Kong) Limited。
- `server/ee/LICENSE` 为"EE 过期条款"，目前免 key 可用，但受 1a–1d 约束。`packages/plugin-sdk` 单独 Apache-2.0。
- **规模**：Go 非测试 557K 行 / 测试 692K；TS/TSX 非测试 521K；SQL 22K。**结论：Orca 若作为内部平台融合，法律风险低；若对外 SaaS 化需商业授权。**

## 8. 可集成外部运行时/执行环境的接入点清单

| # | 接入点 | 路径 | 适合 Orca 的方式 |
|---|---|---|---|
| 1 | **Daemon 协议桥**（推荐） | `POST /api/daemon/{register,heartbeat,tasks/claim}`、`GET /api/daemon/ws`、`tasks/{id}/{start,progress,messages,complete,fail}`（`router.go:1865+`，`protocol/messages.go`） | 把 `orcad` 包装为 Multica daemon：注册 `runtimes[].type`，claim 后在 Orca 的 worktree/bot 体系内执行，用 `mat_` 令牌回传评论/PR。零改服务端，参照 `server/cmd/qoder-runtime` |
| 2 | 新 provider backend | `server/pkg/agent/agent.go` `New()` + `SupportedTypes` + `runtime_profile` CHECK | 若想让 Multica daemon 直接拉起 Orca CLI/ACP；需 Go 侧加 case + 迁移 |
| 3 | ACP 通用 backend | `server/pkg/agent/opencode_acp.go` | 把 ACP 从 OpenCode 专属提升为通用协议族，Orca 若讲 ACP 可复用 |
| 4 | 公开 REST v1 | `server/pkg/publicapi/v1/` | Orca 作为 OAuth/PAT 客户端读写 Issue/评论；issue 创建尚未开放 |
| 5 | MCP 客户端 | `/mcp` + `server/internal/publicmcp/tools.go` | Orca 内 agent 通过 MCP `create_issue/add_comment` 操作 Multica |
| 6 | 插件 hook | `multica.plugin.json` hooks（`event: task completed` 等，transport `http|mcp`） | 任务完成/失败时回调 Orca 手机中继或通知；最小 cron 5 分钟 |
| 7 | Webhook | `/api/webhooks/vcs/{connectionId}`、`autopilots/{token}` | 事件入口；Linear 需经 composio 或自写 |
| 8 | 实时事件流 | `server/pkg/protocol/events.go` `task:*` | 手机端订阅运行状态 |
| 9 | EE 扩展钩子 | `server/internal/extension/extension.go` | 内部 fork 放 Orca 专属路由（受许可证 1a 约束） |

**关键风险**：`agent_runtime.provider`、`runtime_profile.protocol_family` 与 `agent.New()` switch 三处需同步修改；公开 API 功能面窄；plugin-sdk 不能定义运行时；所有 UI 改动受品牌条款限制。
