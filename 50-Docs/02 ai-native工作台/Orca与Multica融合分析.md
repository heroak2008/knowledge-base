# Orca 与 Multica 融合分析：能否纳入 CoreALM-Next

> 版本 v0.2（2026-12-31，草案，待评审；v0.2 新增第 8 节"人工接管与交还"专题，并修正 Orca 定位为"可选接管工作台"）。基于 [[../../20-Vendors/Orca源码解剖|Orca源码解剖]]（v1.4.214，提交 71969499）与 [[../../20-Vendors/Multica源码解剖|Multica源码解剖]]（v0.2.0，提交 0a3e0b473）。上游设计依据：[[CoreALM-Next系统设计方案]] v1.19、[[CoreALM-Next 可追溯与可实验方案]]。只读源码分析，未做真实联调。

## 0. 结论先行

1. **能融合，但不建议把 Orca 整体嵌进来。** Orca 是一个 585 万行的 Electron/TS 单体，只暴露自有未文档化 RPC（1009 个方法、60 个域），没有 HTTP/OpenAPI、不发布为库，入站事件依赖闭源托管 connector，中继部署闭源。把它作为 CoreALM-Next 的"运行端"等于在 Multica daemon 之上再压一层平台，与 v1.19 §01 "平台承担边界不承担 Agent 内部循环""可配置不可 fork"的原则相悖。
2. **真正值得拿的是 Orca 的四项设计，而不是它的代码**：① Agent 接入分层策略（SDK / 自研协议 / ACP 长尾 + 用户自定义 ACP 配置）；② 基于 git 事务的会话回退检查点；③ 结构化会话 journal（SQLite、turn 生命周期、审批/提问作为 journal item）；④ PTY + agent hooks 兜底模式。这四项分别落到 M17 能力配置、M11/M17 快照与 try path、M11/M18 执行记录与基线、M4 provider 兜底。
3. **执行权威只有一个**：M4 执行状态必须以 Multica `agent_task_queue` 为唯一权威（§5.3），Orca 的 orchestration（Run/Task/WorkerDispatch/mail）**不引入**，只借鉴其 DecisionGate/Question/escalation 消息类型来丰富 AI 断点→M2 人工待办的表达。
4. **保留一个低成本验证口**：参照 Multica 已有的 `qoder-runtime` 先例，做一个 "orcad-as-daemon" 桥接 PoC（约 2 周），只用来验证"恢复现场/续作"体验是否值得在平台内自建，不作为目标架构。
5. 对 v1.19 §10.2 待确认项"Multica 复用的具体适配方式"，本分析建议：**复用 Multica 源码（fork）+ 在 Go daemon 内吸收 Orca 设计**，不嵌入 orcad，不参照重写。
6. **人工接管与交还（v0.2 新增，见第 8 节）**：以 Multica 为任务统筹、人中途接管现场再交还是可行的，但接管机制应做成 Multica 原生的"接管型 attempt"（AI 断点的一种），而不是由 Orca 承担；Orca 定位为探索空间/个人机上的**可选接管工作台**，不是接管机制本身。上下文桥依赖 agent CLI 自带的会话 resume（Claude `--resume`、Codex `resume`、ACP `session/load`），Multica 已存 `session_id`/`work_dir`，无需 Orca 即可搭建。

## 1. 三者对照

| 维度 | Orca | Multica | CoreALM-Next 期望（v1.19） |
|---|---|---|---|
| 产品定位 | 个人/小队 ADE（Agent Development Environment），桌面优先 | 多人、多 agent 团队工作台，Issue 驱动 | 产业装备部研发作业平台，18 模块 |
| 架构 | TS 单体；runtime 门面 + 51 parts；自有 RPC | Go 单体服务端 + Next.js；Go daemon 协议 | 基于 Multica fork，保持 core/views/ui 分工 |
| Agent 接入 | Claude SDK / Codex app-server 自研 / 其余 ACP；用户可配 ACP | 31 种 provider 硬编码在 `agent.New()` switch；仅 OpenCode 走 ACP | 可配置、不可 fork；M17 登记能力 |
| 执行模型 | Run→Task→WorkerDispatch（每 worker 一 worktree）；bot turn | Issue→`agent_task_queue` Run（queued/dispatched/running/completed/failed/cancelled）；Squad leader/member | M4 ExecutionAttempt，默认一 Task 单活跃执行 |
| 现场与回退 | git 回退检查点（捕获/恢复事务、工作区围栏） | 无检查点；worktree reflink 物化 + GC | Checkpoint/Snapshot/origin path/try path |
| 过程记录 | 结构化会话 journal（SQLite）；PTY 模式只读 transcript | `/api/daemon/tasks/{id}/messages` 回传；事件 `task:*` | M11 原始事件、ObservedStep、ProvenanceEvent |
| 远程/移动 | relay + push（部署闭源） | Web/Desktop/Mobile 客户端直连服务端 | WeLink 通知/受控交互 |
| 入站事件 | 托管 connector（闭源） | Webhook + Slack/Lark/DingTalk/WeCom/Composio | M7 builtin 接入 |
| 许可 | MIT | Multica License（内部使用免费；对外托管/嵌入商业分发需授权；UI 品牌） | 内部平台，两者法律风险均低 |
| 规模 | 585 万行（含测试/vendored） | Go 557K + TS 521K（非测试） | — |

## 2. Orca 的哪些能力对 CoreALM-Next 有价值

按 v1.19 §01 "平台化 harness 边界" 六项边界逐一对照：

| 边界 | Orca 对应实现 | 对 CoreALM-Next 的价值 | 处置 |
|---|---|---|---|
| 上下文供给 | 无特别设计（bot 的 SOUL.md/MEMORY.md 是人格，不是任务上下文） | 低 | 不引入；上下文由 M5/M18 负责 |
| 工具动作边界 | `defineMethod` 的 permission 8 级 + callers（phone/teammate）裁定；bot-tool-relay 在 agent 外加签 | 中：方法级权限与"在 agent 外代签凭据"思路可参考 M9/M7 受控 Action | 借鉴思路 |
| 验证护栏 | 无 | — | — |
| 执行记录 | **结构化会话 journal**、attempt 级观察、turn 生命周期（审批/提问作为 journal item） | **高** | 借鉴数据模型 → M11/M4 |
| 模型网关 | usageLimits part（额度耗尽换账号） | 低-中：M10/M14 可参考"账户池轮转" | 一期不做 |
| 运行环境 | **git 回退检查点**、worktree cow clone、hostMoves 跨机迁移、`orca serve` 无头运行时 | **高**（检查点）；中（无头运行时，见 §4） | 检查点借鉴 → M17；orcad 不嵌入 |

另有两项边界之外、但与在研方案直接相关的价值：
- **Agent 接入分层 + 自定义 ACP**：直接回应 Multica "31 个 provider 硬编码、三处需同步修改"的扩展性痛点，也回应 §10.2 "执行器可控及可观察范围"。
- **编排消息类型**（decision_gate / question / escalation / handoff / heartbeat）：是"AI 断点→M2 人工待办"的现成词汇表，可映射到双模式治理的裁决队列。

明确**不引入**的部分：Orca orchestration 调度器、bots 的 Slack/Linear 连接器（依赖闭源服务）、relay/push（部署闭源）、Electron 桌面壳与 renderer、浏览器/computer-use 模块（与研发作业主线无关）。

## 3. 可行的融合路径

### 路径 A：整体嵌入——orcad 作为 Multica 的一个 daemon
- 做法：写一个 Go（或 TS）桥接进程，以 `mdt_` 令牌向 Multica 注册 `runtime_mode='cloud'`、provider=`orca` 的 runtime，claim 任务后在 orcad 中建 worktree、起 structured session，把 orca 的 agentSession 事件翻译成 `/api/daemon/tasks/{id}/progress|messages|complete` 回传。
- 优点：服务端零改动（参照 `server/cmd/qoder-runtime` 先例）；立刻获得 Orca 的回退、PTY 体验、手机配对。
- 缺点：(1) 要讲 1009 个方法、随版本漂移且无 spec 的 RPC，`protocol-version` 只保证最低兼容；(2) Orca 的权限模型是"以主机用户身份执行命令"（944 个 workspace 级方法），与 §6.2/§6.4 iRight + MaaS 认证无法对齐；(3) 执行可见性只在 Orca 侧，Multica 看到的是翻译后的事件，M11 原始事件与 M18 ContextManifest 难以完整；(4) 开发机需常驻 Node 24 + 585 万行依赖；(5) 入站事件仍走闭源 connector。
- 结论：**不作为目标架构**，仅作 §5 阶段 0 的体验验证。

### 路径 B：设计吸收——在 Multica fork 内实现四项能力（推荐）
以 Multica daemon 为唯一执行端，在 Go 侧吸收 Orca 的设计：

| # | 吸收项 | 落点 | 具体做法 | 改动面 |
|---|---|---|---|---|
| B1 | ACP 通用化 + 自定义 agent 配置 | M17 能力配置 / M4 provider | 把 `agent/opencode_acp.go` 提炼为通用 `acp` backend；`runtime_profile` 从"只能包装已有协议族"放开为可声明 `protocol_family=acp` + command/args/env/permissionModes（对应 Orca `CustomAcpAgentConfig`）；`agent.New()` 增加 default 分支走 ACP | Go：`agent.go`、`opencode_acp.go`、`builtin_runtimes.go`；迁移：`protocol_family` CHECK |
| B2 | git 回退检查点 | M17 快照 / 可追溯方案 Checkpoint | 在 daemon 侧实现 capture-transaction（工作区围栏内 `git stash`/临时 commit + 元数据）与 restore-transaction；每次 attempt 结束、AI 断点前、人工介入前捕获；恢复默认新 attempt（与 M17 "快照恢复=新环境+新执行尝试"一致） | Go：daemon 新包；服务端表 `checkpoint`（或复用 `storage_snapshot`） |
| B3 | 结构化会话 journal → 执行记录 | M11 ObservedStep / M18 ContextManifest | daemon 本地 SQLite journal 保存原始事件（prompt、tool call、审批、提问、用量），按 attempt 上传为 M11 原始事件；journal 中的 prompt/系统提示/工具清单即 ContextManifest `actual` 的来源 | Go：daemon journal；服务端 `task:*` 事件扩展 |
| B4 | PTY + hooks 兜底模式 | M4 provider | 对没有结构化协议的内部 agent（如经 MaaS 网关封装的 CLI），daemon 以 PTY 启动并通过 hooks/转录文件只读采集状态，作为 `protocol_family=pty` 的最低可观察档位 | Go：daemon 新 backend |

- 优点：保持单一执行权威；改动集中在 daemon 与少量迁移，符合 "core/views/ui 分工不变"；不引入 Node 运行时；许可无额外负担。
- 缺点：四项都要自己写；B2/B3 的数据模型需要与可追溯方案（draft 2026-12-08）对齐后再定。

### 路径 C：参照重写 Orca 的运行时
- 把 Orca 的 parts/RPC/worktree 整套在 Go 里重写。规模与收益严重不匹配，**否决**。

### 路径对比
| | A 整体嵌入 | B 设计吸收 | C 重写 |
|---|---|---|---|
| 服务端改动 | 零 | 中（daemon + 迁移） | 大 |
| 与 v1.19 边界一致性 | 差（双层平台） | 好 | 好 |
| M11/M18 完整性 | 差 | 好 | 好 |
| 运行时依赖 | Node 24 + orcad | 无新增 | 无新增 |
| 维护风险 | 高（RPC 漂移） | 中 | 高 |
| 许可 | MIT，无风险 | 无 | 无 |

## 4. 关键交界与冲突点

1. **执行状态双权威**：Orca orchestration 的 TaskRow 状态机与 Multica `agent_task_queue` 并存会违反 §5.3 "M4 执行状态只有一个权威"。桥接模式下 orcad 只能作为"执行体"，不得持有任务状态。
2. **编排重叠**：Orca coordinator/worker + mail vs Multica Squad leader/member。v1.19 已明确"队长按 Multica 规则派活""不再配置一套等价的内部编排"，Orca 编排整体不进。
3. **AI 断点表达**：Orca 的 question/decision_gate/escalation 三类消息 + "可在 Orca 或聊天应用回答"的双入口审批，比 Multica 当前"评论 @mention"更细。建议在 M4 AI 断点、M2 人工待办、决策收件箱设计里采用这三类词汇，并明确 WeLink 作为二期回答入口。
4. **检查点 vs 快照**：M17 定义"存储快照≠进程/内存检查点"，Orca 的 git 检查点正好是"文件状态 + 可导出会话上下文"级别，与可追溯方案 Snapshot 恢复范围表的第 1、2 行吻合；进程/内存级别不做。
5. **权限模型不对齐**：Orca 面向单机单用户（workspace 权限=用户本人），CoreALM-Next 需要 iRight 身份、领域授权、受控 Action。这是否决路径 A 的核心理由之一。
6. **入站事件**：Orca 的 Slack/Linear/GitHub bots 依赖闭源 connector，CoreALM-Next 事件入口继续走 Multica webhook + integrations；Linear 若需要，走 Composio 或自建 webhook 适配器。
7. **许可**：Orca MIT 可自由借鉴；Multica License 对单组织内部使用免费，但 UI 改动不得移除品牌，对外托管需 Index Labs 授权——CoreALM-Next 为内部平台，风险低，需在 60-Projects 台账记录。

## 5. 建议路线

| 阶段 | 内容 | 产出 | 验证 |
|---|---|---|---|
| 0 体验验证（~2 周） | orcad-as-daemon 桥接 PoC：注册 runtime → claim → orcad worktree 起 Claude session → 回传 complete；同时试一次 rewind 检查点 | PoC 代码 + 体验评估（恢复现场是否值得自建） | 用 Multica 公开 v1 `GET /tasks/{id}/messages` 看到回传 |
| 1 ACP 通用化（M17/M4） | B1：通用 ACP backend + `runtime_profile` 放开 + `agent.New()` default 分支 | 内部 agent（经 MaaS 封装的 CLI）零 Go 改动接入 | 新 agent 只写一份配置即可被 claim |
| 2 执行记录与基线（M11/M18） | B3：daemon journal + 原始事件上传 + ContextManifest actual | attempt 级原始事件可在工作台查看 | 每个 attempt 可导出 journal |
| 3 回退检查点（M17） | B2：capture/restore 事务 + 工作区围栏；与可追溯方案 Checkpoint/Snapshot 对齐 | AI 断点前/结束后可回退，恢复=新 attempt | 从检查点派生 try path 并跑一次 |
| 4 PTY 兜底（M4） | B4：`protocol_family=pty` + hooks/转录只读采集 | 无结构化协议的 agent 有最低可观察档位 | 内部 agent 在 PTY 模式下状态可见 |

阶段 0 与阶段 1 可并行；阶段 2、3 依赖可追溯方案定稿。

## 6. 待确认项（提交评审）

1. 是否接受"复用 Multica 源码（fork）+ daemon 内吸收 Orca 设计"作为 §10.2 "Multica 复用适配方式"的定稿方向。
2. 阶段 0 的 orcad PoC 是否要做；若不做，直接进阶段 1。
3. B2 检查点的触发时机（attempt 结束 / AI 断点前 / 人工介入前 / 定时）与保留策略（数量、时长）。
4. B3 journal 中 ContextManifest `actual` 的采集范围：prompt、系统提示、工具清单、MCP 配置、模型参数，哪些进基线。
5. `protocol_family` 新增 `acp`/`pty` 对 `builtin_runtimes.go`、`agent_runtime.provider`、`New()` 三处同步修改的迁移方案。
6. Multica License 的品牌条款对 CoreALM-Next 前端改名/换 logo 的约束范围（仅 UI 层），需法务确认。

## 7. 来源材料
- Orca：/Users/acoin/Code/orca v1.4.214（提交 71969499），docs/ARCHITECTURE.md、src/main/runtime/parts/runtime-part-list.ts、src/shared/rpc-contract、src/main/native-chat/README.md、src/main/bots/README.md、src/main/orcad、cloud/README.md。解剖全文见 [[../../20-Vendors/Orca源码解剖]]。
- Multica：/Users/acoin/Code/multica v0.2.0（提交 0a3e0b473），server/pkg/agent/agent.go、server/pkg/protocol/messages.go、server/cmd/qoder-runtime、daemon/worktreemat、LICENSE。解剖全文见 [[../../20-Vendors/Multica源码解剖]]。
- CoreALM-Next：[[CoreALM-Next系统设计方案]] v1.19 §01/§5.3/§10.2，[[CoreALM-Next 可追溯与可实验方案]]，[[CoreALM-Next功能模块划分]]，[[../03 知识工程/CoreALM-Next知识目录与任务续作设计|知识目录与任务续作设计]]。
- 边界声明：本分析为只读源码阅读，未做真实 CLI 联调、安全审计或许可法律意见。

## 8. 专题：人工接管与交还（Multica 统筹 + 人中途接管）

### 8.1 问题定义
"用 Multica 做任务统筹管理，部分执行过程中人接管现场、完成部分任务后再把控制权交还 Multica"是否可行？Orca 是否擅长？有无更优方案？

先区分两层概念：
- **会话级接管**：人接管某个 agent 会话（同一 CLI 会话续作）。Orca 的 Chat↔Terminal 切换、rewind、diff 批注都在这一层。
- **任务级接管**：人接管某个任务的现场与控制权，带治理记录，再交还调度系统。CoreALM-Next 需要的是这一层。

Orca 擅长前者，没有后者的概念（它没有"任务/控制权/交还"对象）。因此**可行，但接管机制不应由 Orca 承担**。

### 8.2 接管所需的四要素与来源
| 要素 | 含义 | 提供方 | 现状 |
|---|---|---|---|
| 现场 | 人和 agent 看到同一 worktree / 分支 | Multica daemon（`daemon/worktreemat` 物化，任务完成后 `gc.go` 回收） | 已有；需增加"接管期间不回收"保留策略 |
| 上下文 | 人知道 agent 为何停；agent 接手时知道人改了什么 | agent CLI 会话 resume + handoff 记录 | Multica run 完成时已上报 `SessionID`、`WorkDir`、`PRURL`；Claude `--resume <id>`/`--fork-session`、Codex `resume`、ACP `session/load` 均原生支持续会话 |
| 控制权 | 执行状态唯一权威，接管/交还有记录 | Multica `agent_task_queue`（M4） | 已有状态机；缺"人工接管"状态与 handoff 字段 |
| 工具 | 人在哪里动手 | 任意：IDE、终端、Orca | 不受限 |

关键判断：**上下文桥不需要 Orca 就能搭**——人在同一 worktree 里 `claude --resume` 干一段并提交，下一个 run 以同一 `session_id` resume，agent 天然看到人的操作与提交。

### 8.3 Orca 在接管场景的能力对照
| Orca 能力 | 对接管的价值 | 不匹配点 |
|---|---|---|
| Chat↔Terminal 同会话切换（`--resume` 的 UI 封装） | 高：单机单 agent 体验最好 | 会话 journal 在 Orca 自有 SQLite，Multica run 记录在 Postgres，两边各一份 |
| diff 行级批注回传 agent | 中：可用于交还时给 agent 精确反馈 | 批注只回 Orca 内会话，不进 M11 |
| rewind 检查点 | 中：人改坏可回退 | 检查点元数据在 Orca 侧 |
| 打开 Multica 的现场 | 需通过 orcad 未文档化 RPC "打开 worktree + resume 会话" | 版本漂移风险；仅建议人手操作（两条命令），不走自动化 |
| 任务/控制权/交还 | 无此概念 | 交还动作得由人另开 multica CLI 或回 Web 触发 |

### 8.4 推荐方案：三层，由轻到重
**A. 基线——Multica 原生"接管型 attempt"（所有空间推荐）**
1. agent run 以 `blocked`/`in_review` 结束，评论中写 handoff 说明（为何停、建议人做什么）。
2. 任务进入 `human_hold` 状态；daemon 对该 `work_dir` 挂起 GC（保留策略：至交还或超时）。
3. 人用任意工具在现场干活并提交。
4. 人 @mention agent 或点"交还" → 新 run（`parent_task_id` 回指原 run），brief 自动附带：接管期间 commit 范围（diff 摘要）、人工备注、原 handoff 说明；daemon 传 `--resume <session_id>` 续会话。
5. 对应 v1.19 §4.4 "AI 断点保留现场→M2 人工待办""不支持原地恢复时新建关联尝试"，以及续作设计"每 attempt 一份 resume.md"。
改动面：daemon GC 保留策略、`agent_task_queue` 新状态与 handoff 字段、`EnqueueTaskForIssue` 读取上一 run 的 `session_id`。

**B. PTY 模式——tmux attach 当场接管（本机 daemon，B4 兜底模式配套）**
daemon 把无结构化协议的 agent 跑在 tmux 会话里；断点时人 `tmux attach` 到同一终端，在 agent 交互界面直接敲下一句。最接近"接管再交还"的体验，对任何 CLI agent 通用。限制：仅本机；人在 REPL 的操作需靠 hooks/转录文件采集才能进 M11；仍需在 Multica 侧登记接管与交还。

**C. Orca 作为探索空间/个人机的可选接管工作台**
在 A 之上，探索空间允许人用 Orca 打开 Multica 的 `work_dir` 并 resume（人手操作，不经 RPC 自动化），获得回退与批注体验。正式空间不依赖 Orca。若 §5 阶段 0 的 PoC 证明 Orca 的回退体验显著优于自建 B2，再把 B2 的实现范围收窄为"仅 Multica 内触发、Orca 内查看"。

### 8.5 对 CoreALM-Next 的映射
| 模块 | 调整 |
|---|---|
| M4 作业执行 | 新增 AI 断点类型"人工接管"；接管与交还都是 ExecutionAttempt，状态权威不变；不支持原地恢复的 agent 走新 attempt |
| M11 执行记录 | 接管期间 commit 范围作为 ObservedStep（来源=human）；PTY 模式下靠转录采集 |
| M18 执行基线 | handoff 说明与人工备注追加进 ContextManifest，不覆盖 |
| M17 运行环境 | `human_hold` 期间 worktree 保留策略；超时归档为存储快照 |
| M2 任务协同 | 接管任务进"我的工作"责任队列；交还后回 Agent 执行队列 |
| 双模式治理 | 探索空间接管自由；正式空间登记接管人、时长、变更范围，交还走裁决队列——与决策收件箱 L1-L4 分级对齐 |
| WeLink | 二期可承接"是否接管/何时交还"的低风险原地回复 |

### 8.6 不推荐的替代方案
- **IDE 插件（Cline/Roo/Continue 等）作为接管面**：各自有私有会话格式，与 Claude/Codex CLI 会话不互通，上下文桥断裂。
- **VS Code Remote / 云 IDE 直接挂 daemon worktree**：可行但只解决"现场"，不解决控制权与记录；可作为 A 的工具之一。
- **把 Orca 当接管机制本身**：双记录、RPC 漂移、无控制权概念，见 8.3。

### 8.7 新增待确认项
7. `human_hold` 的超时与归档策略（多久未交还转为存储快照并释放计算资源）。
8. 哪些 provider 允许 `--resume` 续会话（Claude、Codex 已确认支持；其余 ACP agent 视 `session/load` 实现而定），不支持的走"新 attempt + handoff brief"降级。
9. PTY/tmux 模式是否进一期，还是随 B4 一起排期。
