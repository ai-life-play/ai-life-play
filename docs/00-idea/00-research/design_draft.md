# LifePlay：游戏化 AI agent 养成训练平台 — 设计文档（草案）

* **Author:** backend-bot
* **Status:** Draft
* **Date:** 2026-11-29
* **来源**：[concepts_brief.md](./concepts_brief.md)（v2，EGM Goldfish 七透镜评审后定稿）
* **命名说明（2026-12-06 补注）**：本稿为历史起草记录，正文中的 `lifepay`（模块名、目录名）系 `lifeplay` 的笔误，正文保持原样；正式设计见 [lifeplay-design.md](../../01-scheme/lifeplay-design.md)

--------------------------------------------------------------------------------

## Overview

LifePlay 是一个游戏化的 AI agent 养成训练平台。用户以游戏方式指挥 AI agent 完成"知识/资料整理运用"与"习惯/技能养成"两类训练任务：agent 承担任务发放、资料整理执行、质量验收与反馈前置；真实生活事务经审批管线执行。游戏分只记录过程质量并携带证据等级标签，真实结果独立镜像、永不与游戏分互换。

用户以"教练指挥室"网页界面与系统交互（任务地图、agent 状态卡、每日战报时间线）。落地路径分四阶段：1a 自用单机（发起人本人）→ 1b 家人朋友共享部署（≤20 人）→ 阶段 2 养成深化与凭证档 2 → 阶段 3 多用户产品。本设计文档覆盖阶段 1a（MVP）完整设计，并给出 1b→3 的迁移路径。

## The Problem

三个被调研证实的现实交汇成一个问题：

1. **生活事务的反馈是延迟的**：健身数周见效、理财数月验证、技能积累以年计——人类难以在无反馈的状态下坚持（这正是游戏相对现实的优势：反馈密度）。
2. **AI agent 足以当执行者，但不可靠到可以放手**：编码域任务成功率 ~76% 可用，但通用操作 62% 失败、间接注入"永远无法完全解决"——用户需要"监督 agent"而非"委托 agent"，而监督本身枯燥。
3. **常规游戏化手段会异化动机**：积分外壳让用户"刷分"而非"做成事"（Deci 元分析 d≈−0.4），打卡奖励催生表演性勤奋（Habitica 教训）。

LifePlay 的解法：把"监督与审批 agent"本身做成游戏核心循环（Boss 战式审批、证据等级计分、留证式验收），使安全机制与激励机制同构——监督不再是枯燥的成本，而是游戏玩法本身。

## Goals

* **G1 可上手**：新用户（含非开发者）在 ≤10 分钟内、零自由输入状态下到达第一个被验收的任务（冷启动预置目标模板库）。
* **G2 核心假设可检验**：发起人本人连续 ≥N 天（N 待定，建议 14）日常使用，且 ≥1 个真实交付物被 AC 验收核对——验证"反馈前置能否驱动持续使用"。
* **G3 结算确定性**：100% 的分数变动由纯函数结算器产生（LLM 只产事实输入）；每日"输入快照→重放→比对"对账 job 通过；任一不一致为 Blocker 告警。
* **G4 证据分级**：每个计分事件携带证据等级字段（无凭证自述/文件凭证/第三方凭证），分数语义显式限定于其证据档；纯叙事型诚实用户有独立低价值奖励通道。
* **G5 成本受控**：角色级 token 预算表存在并被遵守；"零活跃账号零 LLM 成本"；单用户日均 LLM 成本有记账遥测。
* **G6 迁移就绪**：八项 schema 字段（user_id/schema_version/timezone/幂等键/evidence_ref/source/per-user 凭证引用/external_identities）在第一行服务层代码前落地；导出迁移包/导入校验通过为阶段 1a 验收条件。

## Non-Goals

* 投资理财场景（后置；agent 不碰真实资金、不给投资建议）
* 用户↔AI 情感依附类功能（Replika 灾难样本）
* 游戏分变现/兑换真钱、排行榜竞争形态（积分永不变现红线；协作优先）
* 多租户、内容审核、支付体系（阶段 3）
* 沉浸式游戏画面（批评 4：效率与沉浸目标冲突；界面是"指挥室"不是"游戏世界"）
* 第三方数据源接入（阶段 3，凭证档 3）
* 外部操作四段安全管线（预演/审批/留证/回滚）——数据档 2 立项前的前置评审条件
* opengame 模板批量 Remix 改造（阶段 2+ 素材库）

## Open Questions

* **Q1（D3）**：G2 中连续使用天数 N 取多少？（建议 14，验收基准的一部分）
* **Q2（D2）**：阶段 1b 密钥归属：服务器托管+按用户限额（适合非开发者）vs 全员 BYOK？（倾向前者）
* **Q3（D4）**：阶段 1b 商业路线：开源免费（家人朋友场景）vs 引入订阅？（倾向免费，阶段 3 再定）
* **Q4**：自建轻量前端技术栈（用户-facing"指挥室"界面）：React/Vue/服务端渲染模板？——实施决策，影响与 opengame Studio 的关系（独立前端 + opengame 仅运维后台）
* **Q5**：每日战报的生成时机与推送通道（阶段 1a 仅界面内展示；阶段 1b 需移动通道）

## Critical User Journeys (CUJs)

### CUJ 1：冷启动到达第一个被验收任务

* **Given**：新装阶段 1a 系统，发起人首次打开浏览器界面
* **When**：从预置目标模板库选择一个目标（如"每周整理 3 份资料"），教练 agent 拆解出首日任务
* **Then**：任务出现在任务地图；用户执行后在界面提交结果（纯对话/手动记录，数据档 1）；教练给出验收结论（AC 逐条核对）；计分事件写入流水（幂等键唯一、证据等级=自述）；每日战报更新

### CUJ 2：日常训练循环（阶段 1a 主循环）

* **Given**：已有进行中的训练计划
* **When**：用户提交当日任务结果 → 教练验收（确定性检查先过滤，LLM 只收不确定案例）→ 纯函数结算器产生分数变动 → 每日战报刷新
* **Then**：拒判时每条拒判配可执行下一步（修正任务），连续 N 次拒判自动降难度；所有状态变更进内部事件账本；对账 job 当日通过

### CUJ 3：知识资料整理与运用（场景 B）

* **Given**：用户给教练一个整理任务（如"搜集 X 主题资料并总结规律"）
* **When**：agent 执行整理 → 产出交付物 → 用户/AC 核对
* **Then**：交付物存档（文件即凭证，证据等级=文件）；过程中暴露的知识缺口写入"待用户确认"的缺口清单（可生成后续训练任务，每日上限）

### CUJ 4：阶段 1b 家人朋友加入

* **Given**：一台共享服务器部署，家人浏览器访问
* **When**：新成员注册（邀请码）→ 建立各自训练计划 → 日常循环同 CUJ 2
* **Then**：用户数据按 user_id 隔离；移动端可审批（邮件/IM 深链）；超时任务"暂缓执行"而非自动批准；停机时用户看到人话状态文案（"教练休息中，数据不会丢失"）

--------------------------------------------------------------------------------

## Technical Plan (Architecture)

### 进程与部署模型（阶段 1a）

```text
┌─ 浏览器（指挥室 UI，自建轻量前端，Q4 定栈）─────────────┐
│  任务地图 / agent 状态卡 / 每日战报时间线 / 审批面板      │
└──────────────────┬───────────────────────────────────────┘
                   │ HTTP (localhost)
┌──────────────────▼───────────────────────────────────────┐
│ lifepay server（localhost API 独立进程，Node 22+ TS）      │
│  ├─ HTTP 层：REST（任务/计划/验收/战报/对账）              │
│  ├─ 服务层（唯一真相源）：SQLite 单文件 + 八项字段锁定      │
│  │   ├─ ledger.ts    append-only 事件账本（幂等键唯一）    │
│  │   ├─ settler.ts   纯函数结算器（LLM 只产事实输入）      │
│  │   └─ reconciler   每日对账 job（快照→重放→比对）        │
│  ├─ 三段管线 pipeline/：工单 → 计划 → AC 验收             │
│  ├─ coach agent（四职能 system prompt + verdict schema 门 │
│  │   + 五元组留证：prompt版本/model_id/输入引用/输出/verdict）│
│  └─ adapter/opengame.ts（防腐层，唯一可 import 上游）      │
└──────────────────┬───────────────────────────────────────┘
                   │ stdio MCP（commit pin + vendored fork）
            opengame 运行时（运维后台，不面向用户）
```

关键架构决策（继承 brief 已裁决项）：

1. **服务层独立进程**（冲突 1 裁决）：前端不是服务层唯一调用方，阶段 1b 可直接挂反代；opengame Studio 仅保留为运维后台
2. **单一真相源分区**（structural 风险 2）：积分/成就/任务状态属主 = 服务层 SQLite；opengame 的 `.state.json` 声明为可抛弃缓存，永不作权威存储；跨侧结算走显式幂等事件
3. **防腐层**（structural）：MCP 调用、opengame 工具 schema、管线段名只允许出现在 `adapter/opengame.ts`；业务代码禁止直接 import 上游符号；升级 = 只改 adapter + schema 快照校验告警
4. **强制力分级**：八项 schema 字段、结算幂等、verdict schema 校验门、审批版本绑定 = **Structured**（代码强制）；教练 prompt 中的语气/建议风格 = Prompted。分级表在实施时逐契约标注

### 数据模型（八项锁定 + 核心表）

所有表必含 `user_id`（阶段 1a 恒填单用户）、`schema_version`。核心表：

```text
users            (user_id PK, timezone, created_at, external_identities NULL)
tickets          (ticket_id PK, user_id, goal_ref, ac_checklist JSON, status)
plans            (plan_id PK, ticket_id FK, content_hash, agent_plan JSON,
                  approval -- NULL=未审, 批准时绑定 content_hash+预演轨迹哈希)
score_events     (event_id PK UNIQUE, user_id, ticket_id, delta, evidence_level
                  [none|file|api], source [auto|manual], verdict_ref FK,
                  created_at)          ← 余额 = 聚合导出，不存独立字段
verdicts         (verdict_id PK, prompt_version, model_id, input_refs JSON,
                  raw_output, verdict, evidence_level)
gap_list         (gap_id PK, user_id, description, status[待确认|已生成任务],
                  daily_quota_used)
daily_reports    (report_id PK, user_id, date, tz_aware, content JSON)
evidence_files   (evidence_id PK, user_id, path, content_hash, record_ref)
```

幂等：score_events 以 event_id 唯一约束实现重放安全；审计 = append-only，禁 UPDATE/DELETE（修正用冲正事件）。

### 三段管线数据流

```text
[工单 ticket] 用户选目标模板或自建（预置库零输入冷启动）
   → agent 拆解（教练·发放职能）→ AC checklist 生成
[计划 plan] agent 产出计划（含每日任务序列）
   → schema 校验门（JSON schema，失败=INVALID 显式状态，禁默认值兜底）
   → 用户确认（阶段 1a 无敏感操作，此为轻确认；版本绑定在此建立）
[验收 acceptance] 用户提交结果（对话/手动记录，数据档 1）
   → 确定性检查（正则/结构核对，如"上传了文件且匹配 AC 条目"）
   → 不确定案例进 LLM 验收（verdict 五元组落盘，词表外=管线错误）
   → 拒判闭环（修正任务生成/三级拒判/连续 N 次降难度）
   → settler 结算 → score_events（证据等级打标）→ 每日战报刷新
```

### 成本预算表（G5，数值为首版估算，实施时校准）

| 调用点 | 频率 | 预算上限 |
|---|---|---|
| 计划拆解（发放职能） | 每工单 1 次 | ≤4K tokens |
| 验收（LLM 仅收不确定案例） | 每任务 ≤1 次 | ≤2K tokens |
| 每日战报 | 每活跃用户 1 次/日 | ≤1.5K tokens，模板填空优先 |
| 缺口诊断 | 待确认队列触发，≤3 次/日 | ≤1K tokens |
| 对账重放 | 纯代码零 LLM | 0 |

沉睡账号零成本：所有定时调用以"当日有用户动作"为触发前置；断签即停调度。

### 概念暴露分级（comprehension 对冲）

第一版自造名词 ≤5：**教练**（agent 人格）、**任务**、**验收**、**战报**、**能量**（积分的显示名）。隐藏概念（AC/证据等级/幂等/防腐层）以自动门与默认值内部运行，仅在"了解更多"入口揭示。游戏词（Boss 战/战利品）阶段 1a 不上屏（待场景 A 成就面板时限量使用）。

--------------------------------------------------------------------------------

## Alternatives Considered

### Alternative A: MVP 仅做知识整理单场景（zoom-out 砍单方案）

* **Pros**：管线机制风险最低（场景 B 交付物可客观核对）；工程量减半；核心假设检验最便宜
* **Cons**：习惯/技能养成是产品核心诉求，砍掉使第一版与"养成训练"定位脱节；双场景的"以用促学"闭环（整理→暴露缺口→训练→再运用）无法验证
* **Reason for Rejection**: Rejected by author——习惯养成是核心诉求，接受机制风险并强制对冲包（证据等级计分/拒判闭环/streak 绑定低门槛行为/两级验收）；残余风险以"打卡异化监测"（自述任务占比、拒判率、计分与凭证档相关性）纳入阶段 1a 验收

### Alternative B: 直接按四阶段终局架构开发（多租户前置）

* **Pros**：无需迁移；一次到位
* **Cons**：违反 YAGNI——评审证实"预留"省下的迁移成本远小于第一版多建的账号服务成本；且在无用户反馈前固化多用户设计，大概率返工
* **Reason for Rejection**: Rejected by author——采纳"八项字段锁定 + 周级迁移"路线，扩展性以 schema 约定承载而非代码预建

### Alternative C: 直接在 opengame Studio 内改造（不建独立服务层）

* **Pros**：复用最多，上手最快
* **Cons**：冲突 1 裁决否决——业务逻辑嵌入 Studio 壳后，阶段 1b 剥离是重写；opengame 无 release 日均 36 commits，深度改造会被上游漂移破坏；Studio 面向游戏运维，不适合生活训练 UI
* **Reason for Rejection**: Rejected by author——服务层独立进程 + 防腐层 + commit pin；opengame 仅作运维后台

### Alternative D: 整套安装 Claude-Code-Game-Studios 组织开发流程

* **Pros**：7 阶段流程 + 阶段门方法论完整
* **Cons**：75 skills 全部进上下文的 token 成本（standard 档 30 文档 58 分钟，作者自测）；深度绑定 Claude Code 宿主
* **Reason for Rejection**: Rejected by author——只借鉴其文档模板（story 契约→AC checklist、verdict 词表→验收协议、写授权三级制→审批设计），以"借思想不装框架"方式落地

### Alternative E: 沉浸式游戏画面先行（原构想"游戏画面"支柱）

* **Pros**：吸引力和情感粘性最强
* **Cons**：批评 4——效率工具用户要快、游戏玩家要慢，目标冲突；且核心假设（反馈前置驱动使用）未验证前，画面投入是最大浪费
* **Reason for Rejection**: Rejected by author——"指挥室"式状态可视化先行；游戏词与装饰画面按概念暴露分级限量进入

--------------------------------------------------------------------------------

## Non-Functional Requirements

* **Security & Privacy**：阶段 1a 单机无外部敏感操作；数据本地 SQLite 文件。阶段 1b 起密钥静态加密、永不入日志、per-user 凭证引用隔离；第三方内容永不进指令通道（注入防线，阶段 3）
* **Performance & Latency**：验收 LLM 判定秒~分钟级——界面即时确认态（"教练正在检查，约需 1 分钟"）+ 完成通知；留证存储分级（结构化元数据 KB 级永久、大文件冷存）
* **Rollout & Rollback**：阶段 1a 数据 = append-only 账本 + 可修正冲正（第一档语义）；导出迁移包为验收条件；上游 opengame 升级只经 adapter，pin 的 commit 可回退
* **可观测性**：五计数器起步（审批→验收→修正漏斗、验收队列积压、按证据等级动作与拒判数、每任务 LLM 成本、对账成败）；结构化 JSON 日志（trace_id/user_id/段名/风险级）

--------------------------------------------------------------------------------

### Additional Resources

* [concepts_brief.md](./concepts_brief.md) — 构想简报 v2（含 Goldfish 评审 57 条发现）
* [01-research-life-play.md](./01-research-life-play.md) — 构想研究（8 条批评 + 延迟反馈三场景）
* [02-research-platform-choice.md](./02-research-platform-choice.md) — 平台选型评估
* [../../ref-projs/00-comparison.md](../../ref-projs/00-comparison.md) — 参考项目对比
* opengame 源码：`ref-projs/opengame/`（commit pin 对象）；Studios：`ref-projs/claude-code-game-studios/`（方法论参考）

### Future Improvements

* **阶段 2 素材**：约 30 个 opengame 养成壳模板的 Remix 改造（人生重开→习惯壳、Earn 100 Million→理财学习壳）
* **逻辑契约迁移**：logic.js 六导出契约用于训练规则验证（tick=天 映射），随游戏壳引入评估
* **WeChat 小游戏交付**：训练游戏壳经 opengame 微信管线发布（阶段 2+）

--------------------------------------------------------------------------------

## Detailed Implementation Plan

### 目标目录与项目结构（阶段 1a，新建独立目录，不动 opengame checkout）

```text
lifepay/
├── server/                      # localhost API 独立进程（Node 22+，--experimental-strip-types）
│   ├── index.ts                 # HTTP 入口与路由挂载
│   ├── db.ts                    # SQLite 连接、八项字段 schema、schema_version 迁移
│   ├── ledger.ts                # append-only 事件账本（幂等键唯一约束、冲正事件）
│   ├── settler.ts               # 纯函数结算器（LLM 只产事实输入）
│   ├── reconciler.ts            # 每日对账 job（快照→重放→比对，不一致=Blocker）
│   ├── pipeline/
│   │   ├── tickets.ts           # 工单：目标模板库、AC checklist 生成
│   │   ├── plans.ts             # 计划：schema 校验门、版本绑定、轻确认
│   │   └── acceptance.ts        # 验收：确定性检查→LLM 分流→拒判闭环→结算触发
│   ├── agent/
│   │   ├── coach.ts             # 教练 agent（四职能 system prompt 装配）
│   │   ├── verdict.ts           # verdict 五元组留证 + 词表 schema 校验门
│   │   └── cost.ts              # 角色级 token 预算记账与硬顶
│   ├── adapter/
│   │   └── opengame.ts          # 防腐层：唯一允许触 opengame MCP/符号的模块
│   └── reports.ts               # 每日战报生成（模板填空优先，活跃触发）
├── web/                         # 指挥室前端（Q4 定栈后建）
│   └── （任务地图/状态卡/战报时间线/审批面板/冷启动模板选择）
├── schema/
│   ├── migrations/              # schema_version 递增迁移脚本
│   └── templates/goals.json     # 预置目标模板库（冷启动 ≤10 分钟验收）
├── tests/
│   ├── ledger.test.ts           # 幂等重放、冲正、对账一致性
│   ├── acceptance.test.ts       # 确定性检查分流、拒判三级、证据等级打标
│   ├── verdict.test.ts          # 词表外输出=管线错误、五元组完整性
│   └── migration.test.ts        # 迁移包导出/导入校验（G6 验收）
└── docs/
    └── enforcement.md           # 强制力分级表（每契约标 Structured/Prompted）
```

### 关键文件说明

#### 1. `lifepay/server/db.ts`（Create）
* **Scope**：数据层基座
* **Changes**：SQLite 建库（node:sqlite 或 better-sqlite3）；八项字段全部落进初始 schema（users.timezone、score_events.evidence_level/source、plans.content_hash、external_identities 可空列）；schema_version 表与迁移骨架

#### 2. `lifepay/server/ledger.ts` + `settler.ts`（Create）
* **Scope**：结算确定性（G3）
* **Changes**：ledger 提供 append-only 写入（event_id 唯一约束、禁 UPDATE/DELETE、冲正 API）；settler 为纯函数（输入=事实记录集合，输出=分数变动事件），禁止在 settler 内调用 LLM 或读网络

#### 3. `lifepay/server/pipeline/acceptance.ts`（Create）
* **Scope**：场景 A/B 共用验收核心
* **Changes**：确定性检查器（按 AC 条目类型注册检查函数）→ 分流不确定案例给 LLM → verdict 落盘 → 拒判三级与修正任务生成 → 触发 settler；拒判率与自述占比计入异化监测指标

#### 4. `lifepay/server/agent/coach.ts`（Create）
* **Scope**：单 agent 人格四职能
* **Changes**：四段 system prompt 装配（发放/验收/研究/诊断）；职能间共享会话上下文；缺口诊断输出默认进待确认队列（daily_quota_used ≤3）；每职能调用经 cost.ts 记账并受预算硬顶（超限降级为"待明日"，非硬断）

#### 5. `lifepay/server/adapter/opengame.ts`（Create）
* **Scope**：防腐层
* **Changes**：封装 stdio MCP 启停（spawn opengame mcp.ts，commit pin 指向 vendored fork）、工具调用、返回 schema 快照校验（字段缺失/新增即告警日志）；**本文件是唯一允许 import opengame 符号的模块**——lint 规则强制

#### 6. `lifepay/web/`（Create，Q4 定栈后）
* **Scope**：指挥室 UI
* **Changes**：冷启动流程（≤10 分钟验收）、任务地图、验收面板（拒判必配下一步）、战报时间线、能量余额（聚合只读）；现实层叙事位（v1=agent 定性成长报告，占视觉主导）

#### 7. `lifepay/tests/migration.test.ts`（Create）
* **Scope**：G6 迁移就绪验收
* **Changes**：导出迁移包（JSONL + 内容文件）→ 新空库导入 → 校验计数与哈希一致——阶段 1a 验收条件

### Verification Plan

* **Build/Lint**：`tsc --noEmit` 通过；自定义 lint 规则——业务代码 import opengame 符号即失败（防腐层强制力验证）
* **Unit**：`node --test tests/`——ledger 幂等重放、settler 纯函数性（同输入同输出）、verdict 词表外拒绝、验收分流正确性
* **对账**：reconciler 对账失败注入测试 → Blocker 告警触发
* **CUJ 手工验收**：CUJ1 ≤10 分钟零输入；CUJ2 连续 3 日循环；G2 验收 = 连续 ≥N 天 + ≥1 交付物 AC 核对（N 待 Q1 裁决）
* **成本验收**：接入真实 LLM 后一周，日均成本 ≤ 预算表；沉睡账号零调用验证

--------------------------------------------------------------------------------

*Drafted with EGM*
