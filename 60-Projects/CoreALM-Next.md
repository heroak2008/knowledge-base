---
type: project
client: 内部产品
date: 2026-11-11
status: active
---

# CoreALM-Next（AI原生 ALM 工作台）

## 一句话
18 模块的 AI 原生研发作业平台，当前聚焦知识工程与 Agent 执行/续作能力。

## 交付物索引
### 02 ai-native工作台
- [[../50-Docs/02 ai-native工作台/CoreALM-Next系统设计方案|系统设计方案]]（18模块与平台边界；2026-12-31 v1.19 纳入双模式治理等级）
- [[../50-Docs/02 ai-native工作台/CoreALM-Next双模式治理等级设计|双模式治理等级设计]]（2026-12-31 新增 v0.3：正式/探索空间、自建Issue、小队快照、空间角色、两套度量、发布评审晋级；已并入系统设计 v1.19）
- [[../50-Docs/02 ai-native工作台/CoreALM-Next功能模块划分|功能模块划分]]（模块责任田，v1.19）
- [[../50-Docs/02 ai-native工作台/CoreALM-Next builtin接入建设任务清单|builtin接入建设任务清单]]
- [[../50-Docs/02 ai-native工作台/SDD工具链系统化方案|SDD工具链系统化方案]]（2026-11-23 新增草案：三通道/六层/十三组件/三期路线，十条一线反馈的系统性解法；已确认 SDD 工具链为独立工具链，以斜杠命令（如 /spec-init）+ Skill 包 + MCP 服务（sdd-skills / sdd-mcp）发布、由 CodeAgent CLI 命令触发、无独立 SDD CLI，引导优先走 CoreALM-Next、本地单独跑保留；平台经 M5 资产登记、M17 镜像预装、M18 基线、M4 断点转决策包接入，不新增模块）
  - 可视化版：[[../50-Docs/02 ai-native工作台/SDD工具链系统化方案.html|方案 A 系统化方案.html]]（12 图：7 张 PlantUML UML + 5 个 HTML 图示；开头有真实变更的终端走读和前后耗时对比）· [[../50-Docs/02 ai-native工作台/SDD工具链与CoreALM-Next结合方案.html|方案 B 与 CoreALM-Next 结合.html]]（9 图：5 张 PlantUML UML + 4 个 HTML 图示；定位边界/两种运行模式/事实归属/MCP 工具面·事件面·决策包契约/组件↔模块映射/对齐表/演进路线）
- [[../50-Docs/02 ai-native工作台/CoreALM-Next 可追溯与可实验方案|可追溯与可实验方案]]（2026-12-08 录入：Workspace/Checkpoint/origin path/Snapshot 主链路，事后复盘与当前决策模拟两种场景，区间实验与策略评估、相似需求决策模拟、三阶段落地；配 [[../50-Docs/02 ai-native工作台/CoreALM-Next-整体方案图.svg|整体方案图 SVG]] 与 [[../50-Docs/02 ai-native工作台/CoreALM-Next 可追溯与可实验方案.html|HTML 版]]，Excalidraw 草图源在同目录 CoreALM-Next可追溯可实验方案草图.md）
- [[../50-Docs/02 ai-native工作台/Orca与Multica融合分析|Orca与Multica融合分析]]（2026-12-31 草案 v0.2：三条路径对比，建议"复用 Multica 源码 + daemon 内吸收 Orca 四项设计（ACP 通用化/git 回退检查点/结构化 journal/PTY 兜底）"，不嵌入 orcad；v0.2 新增第 8 节"人工接管与交还"专题：Multica 统筹 + 原生接管型 attempt + agent CLI 会话 resume 作上下文桥，Orca 定位为探索空间可选接管工作台；含 5 阶段路线与 9 项待确认；源码解剖见 [[../20-Vendors/Orca源码解剖|Orca源码解剖]]、[[../20-Vendors/Multica源码解剖|Multica源码解剖]]；功能视角见 [[../20-Vendors/Orca功能详解|Orca功能详解]]）

### 03 知识工程
- [[../50-Docs/03 知识工程/AI原生研发作业知识工程实施方案|知识工程实施方案]]（来源/装配/消费/治理主合同）
- [[../50-Docs/03 知识工程/研发作业知识管理参考方案|知识管理参考方案]]
- [[../50-Docs/02 ai-native工作台/CoreALM-Next知识工程建设任务清单|知识工程建设任务清单]]
- [[../50-Docs/03 知识工程/CoreALM-Next知识目录与任务续作设计|知识目录与任务续作设计 v1.0]]（2026-11-11 新增）
- [[../50-Docs/03 知识工程/SkillOpt融合分析|SkillOpt融合分析]]（2026-11-13 新增：知识自进化引擎对接 KE 治理流水线）
- [[../50-Docs/02 ai-native工作台/我的工作演进-决策收件箱与自动化分级|我的工作演进：决策收件箱与自动化分级]]（2026-11-17 新增：v1.18 候选设计，方向性决策）
- [[../40-Prototype/corealm-next-ui/README|交互原型 corealm-next-ui]]（2026-11-17 归档：工作台交互演示版 + 14 节功能指导 + 18 张场景截图；同日 v1.17 增量改造：用量统计/持续改进与评测子页/治理裁决队列/决策收件箱/作业现场与会话区/配置对象关联与自助关联/PO 视角三页联动/结对评审修复）

## 关键决策记录
| 日期 | 决策 | 依据 |
|---|---|---|
| 2026-11-17 | 配置管理维度定调：事实归源系统单一写入，平台只存引用；自定义"选"放开（成员提议+管理者确认）、"造"走 M7 接入流程；项目=视图聚合键可虚拟建；任务级临时引用随基线冻结不进配置 | 系统设计方案 §3.6（v1.18） |
| 2026-11-17 | 角色为会话属性：不新增角色页面，只改默认落地页+责任队列粒度+聚合权重；对象页面数据角色无关，PO 对现场只读观察 | 系统设计方案 §09（v1.18） |
| 2026-11-17 | 治理统一裁决面：资产发布/知识固化/改进发布回退三类队列；裁决状态映射回 M2 责任队列，M6 写结果发事件、M2 订阅，不双写 | 系统设计方案 关键交界 M2/M6 |
| 2026-11-11 | 任务续作用每 attempt 一份 resume.md，不用全局 state.md | [[../50-Docs/03 知识工程/CoreALM-Next知识目录与任务续作设计|续作设计§6]] |
| 2026-11-13 | 知识自进化引入 SkillOpt 作为 KE 治理的执行引擎，不新增第19模块 | [[../50-Docs/03 知识工程/SkillOpt融合分析|SkillOpt融合分析]] |
| 2026-11-17 | "我的工作"目标态=决策收件箱（Agent执行/人决策），自动化分级 L1-L4 演进，每级可回退 | [[../50-Docs/02 ai-native工作台/我的工作演进-决策收件箱与自动化分级|决策收件箱设计]] |
| 2026-11-13 | WeLink定位为通知通道（一期）+ 分级受控交互通道（二期，低风险操作原地回复、高风险跳转），通道不是事实源；新增BUILTIN-07接入任务 | [[../50-Docs/02 ai-native工作台/CoreALM-Next系统设计方案|系统设计方案§6.5]] |
| 2026-12-31 | （待评审）Multica 复用适配方式建议定为"复用源码 fork + daemon 内吸收 Orca 设计"，orcad 不整体嵌入，Orca orchestration 不引入，M4 执行状态唯一权威为 agent_task_queue | [[../50-Docs/02 ai-native工作台/Orca与Multica融合分析|Orca与Multica融合分析§0/§3]] |

## 相关概念卡
- [[../70-Knowledge/任务续作与现场隔离|任务续作与现场隔离]]
- [[../70-Knowledge/技能自进化|技能自进化]]（KE 治理的自进化引擎）
- [[../70-Knowledge/CLI中介层|CLI中介层]]、[[../70-Knowledge/薄入口厚语料|薄入口厚语料]]（M5 知识装配可参照）
- [[../70-Knowledge/分级受控交互通道|分级受控交互通道]]（WeLink 两期接入模式，2026-11-13）
