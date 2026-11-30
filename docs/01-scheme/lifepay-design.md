# LifePlay：游戏化 AI agent 养成训练平台 — 设计文档

* **Author:** backend-bot
* **Status:** Draft
* **Date:** 2026-11-29
* **来源**：[concepts_brief.md](../00-idea/00-research/concepts_brief.md)（v2，EGM Goldfish 七透镜评审后定稿）
* **起草稿**：[design_draft.md](../00-idea/00-research/design_draft.md)（逐节审批记录所在）

--------------------------------------------------------------------------------

## Overview

LifePlay 是一个游戏化的 AI agent 养成训练平台。用户以游戏方式指挥 AI agent 完成"知识/资料整理运用"与"习惯/技能养成"两类训练任务：agent 承担任务发放、资料整理执行、质量验收与反馈前置；真实生活事务的自动化执行（经审批管线）属平台终局能力，**阶段 1a/1b 不含任何外部操作**（见 Non-Goals）。游戏分只记录过程质量并携带证据等级标签，真实结果独立镜像、永不与游戏分互换。

用户以"教练指挥室"网页界面与系统交互（任务地图、agent 状态卡、每日战报时间线）。落地路径分四阶段：1a 自用单机（发起人本人）→ 1b 家人朋友共享部署（≤20 人）→ 阶段 2 养成深化与凭证档 2（引入 opengame 运行时与对冲包四要素）→ 阶段 3 多用户产品。本设计文档覆盖阶段 1a（MVP）完整设计，并给出 1b→3 的迁移路径。

### 术语分级定义（评审 M-A1 修订）

| 术语 | 含义 | 档位 |
|---|---|---|
| **数据档** | 外部操作风险分级，决定四段安全管线（预演/审批/留证/回滚）何时立项 | 档 1=纯对话+手动记录（1a）；档 2=用户上传文件（阶段 2）；档 3=第三方服务接入（阶段 3） |
| **证据等级**（=凭证档） | 单个计分事件的证据强度 | none=无凭证自述；file=文件凭证（1a 含 agent 交付物存档）；api=第三方凭证（阶段 3） |

两者正交：数据档决定"agent 能不能对外操作"，证据等级决定"这一分可信到什么程度"。"数据档 2 立项前"= 用户上传功能立项评审时，四段管线必须先建成。

## The Problem

三个被调研证实的现实交汇成一个问题：

1. **生活事务的反馈是延迟的**：健身数周见效、理财数月验证、技能积累以年计——人类难以在无反馈的状态下坚持（这正是游戏相对现实的优势：反馈密度）。
2. **AI agent 足以当执行者，但尚不可靠到可以放手**：编码域任务成功率 ~76% 可用，但通用操作 62% 失败、间接注入"永远无法完全解决"——用户需要"监督 agent"而非"委托 agent"，而监督本身枯燥。
3. **常规游戏化手段会异化动机**：积分外壳让用户"刷分"而非"做成事"（Deci 元分析 d≈−0.4），打卡奖励催生表演性勤奋（Habitica 教训）。

LifePlay 的解法：把"监督与验收 agent"本身做成游戏核心循环（证据等级计分、留证式验收、审批仪式），使安全机制与激励机制同构——监督不再是枯燥的成本，而是游戏玩法本身。范围声明：阶段 1a 验证"反馈前置驱动持续使用"假设；"监督即玩法"假设待数据档 2 四段管线引入后检验（防止 G2 通过被误读为全论题成立）。

## Goals

* **G1 可上手**：新用户（含非开发者）在 ≤10 分钟内、零自由输入状态下到达第一个被验收的任务（冷启动预置目标模板库）。
* **G2 核心假设可检验**：发起人本人连续 ≥N_days 天（建议 14，见 Q1）达到"当日使用"标准（操作化定义：当日 ≥1 条 score_events 记录），且 ≥1 个 agent 交付物被 AC 验收核对——验证"反馈前置能否驱动持续使用"。
* **G3 结算确定性**：100% 的分数变动由纯函数结算器产生（LLM 只产事实输入）；每日"输入快照→重放→比对"对账 job 通过；任一不一致触发严重告警（CRITICAL：界面常驻横幅 + 结构化日志 + 失败计数器）。
* **G4 证据分级**：每个计分事件携带证据等级字段（none=无凭证自述 / file=文件凭证 / api=第三方凭证），分数语义显式限定于其证据档；纯叙事型诚实用户的独立低价值奖励通道随对冲包四要素后移至阶段 2（见 Non-Goals）。
* **G5 成本受控**：职能级 token 预算表存在并被遵守（发放/验收/战报/诊断四调用点）；"零活跃账号零 LLM 成本"；单用户日均 LLM 成本有记账遥测（货币换算口径随实施校准后冻结为验收基准）。
* **G6 迁移就绪**：八项 schema 字段在第一行服务层代码前落地（落点映射见数据模型节脚注）；导出迁移包/导入校验通过为阶段 1a 验收条件。

## Non-Goals

* 投资理财场景（后置；agent 不碰真实资金、不给投资建议）
* 用户↔AI 情感依附类功能（Replika 灾难样本）
* 游戏分变现/兑换真钱、排行榜竞争形态（积分永不变现红线；协作优先）
* 多租户、内容审核、支付体系（阶段 3）
* 沉浸式游戏画面（批评 4：效率与沉浸目标冲突；界面是"指挥室"不是"游戏世界"）
* 第三方数据源接入（阶段 3，数据档 3）
* 外部操作四段安全管线（预演/审批/留证/回滚）——数据档 2（用户上传功能）立项前的前置评审条件
* **opengame 接入（2026-11-30 裁决）**：阶段 1a 无任何功能调用 opengame，adapter/防腐层/commit pin/vendored fork 全套后移至阶段 2 引入游戏壳时再建；阶段 1a 仅保留方法论借鉴
* **对冲包四要素（2026-11-30 D1 再裁决 descope）**：streak/断签保护、里程碑"项目完成"事件、成就面板（列表式）、叙事型用户独立低价值奖励通道——后移至阶段 2 与凭证档 2 同批引入（届时文件凭证可判真伪，成就才有非表演性根基）。阶段 1a 反馈 = 即时层 + 每日战报 + 能量余额
* opengame 模板批量 Remix 改造（阶段 2+ 素材库）

## Open Questions

* **Q1（D3）**：G2 中连续使用天数 N_days 取多少？（建议 14，验收基准的一部分）
* **Q2（D2）**：阶段 1b 密钥归属：服务器托管+按用户限额（适合非开发者）vs 全员 BYOK？（倾向前者）
* **Q3（D4）**：阶段 1b 商业路线：开源免费（家人朋友场景）vs 引入订阅？（倾向免费，阶段 3 再定）
* **Q4**：自建轻量前端技术栈（用户-facing"指挥室"界面）：React/Vue/服务端渲染模板？——实施决策，1a 前端独立于 opengame Studio
* **Q5**：每日战报的生成时机与推送通道（阶段 1a 仅界面内展示；阶段 1b 需移动通道）
* **Q6**：阶段 1b 认证方案：邀请码 + 会话机制的具体形态，服务层 user_id 强制隔离的检查点设计

## Critical User Journeys (CUJs)

### CUJ 1：冷启动到达第一个被验收任务

* **Given**：新装阶段 1a 系统，发起人首次打开浏览器界面
* **When**：从预置目标模板库选择一个目标（如"每周整理 3 份资料"），教练 agent 拆解出首日任务
* **Then**：任务出现在任务地图；用户执行后在界面提交结果（纯对话/手动记录，数据档 1）；教练给出验收结论（AC 逐条核对）；计分事件写入流水（幂等键唯一、证据等级=自述）；每日战报更新

### CUJ 2：日常训练循环（阶段 1a 主循环）

* **Given**：已有进行中的训练计划
* **When**：用户提交当日任务结果 → 教练验收（确定性检查先过滤，LLM 只收不确定案例）→ 纯函数结算器产生分数变动 → 每日战报刷新
* **Then**：拒判时每条拒判配可执行下一步（修正任务），连续 K_rejects 次（默认 3，见 Q7）拒判自动降难度；计分与裁决事件进内部事件账本；对账 job 当日通过

### CUJ 3：知识资料整理与运用（场景 B）

* **Given**：用户给教练一个整理任务（如"搜集 X 主题资料并总结规律"）
* **When**：agent 执行整理（第三方网页内容仅作数据处理，不进入指令通道；验收人工兜底）→ 产出交付物 → 用户/AC 核对
* **Then**：交付物存档（文件即凭证，证据等级=file）；交付物核对未通过时走修正任务+降难度（复用拒判闭环）；过程中暴露的知识缺口写入"待用户确认"的缺口清单（可生成后续训练任务，每日上限）

### CUJ 4：阶段 1b 家人朋友加入

* **Given**：共享部署（每用户独立 lifepay 实例 + 反向代理，≤20 人硬上限），家人浏览器访问
* **When**：新成员经邀请码注册（认证方案见 Q6）→ 建立各自训练计划 → 日常循环同 CUJ 2
* **Then**：用户数据按 user_id 隔离；移动端可查看战报与确认计划（邮件/IM 深链）；超时计划确认"暂缓执行"而非自动批准；停机时用户看到通俗状态文案（plain-language，"教练休息中，数据不会丢失"）

--------------------------------------------------------------------------------

## Technical Plan (Architecture)

### 进程与部署模型（阶段 1a）

```text
┌─ 浏览器（指挥室 UI，自建轻量前端，Q4 定栈）─────────────┐
│  任务地图 / agent 状态卡 / 每日战报时间线 / 计划确认面板  │
└──────────────────┬───────────────────────────────────────┘
                   │ HTTP (localhost)
┌──────────────────▼───────────────────────────────────────┐
│ lifepay server（localhost API 独立进程，Node ≥22.18 TS）  │
│  ├─ HTTP 层：REST（任务/计划/验收/战报/对账，见端点表）    │
│  ├─ 服务层（唯一真相源）：SQLite 单文件 + 八项字段锁定      │
│  │   ├─ ledger.ts    append-only 事件账本（幂等键唯一）    │
│  │   ├─ settler.ts   纯函数结算器（LLM 只产事实输入）      │
│  │   └─ reconciler   每日对账（当日首次用户动作触发；      │
│  │       不一致 = 界面横幅 + 结构化日志 + 失败计数器）      │
│  ├─ 三段管线 pipeline/：工单 → 计划 → AC 验收             │
│  ├─ coach agent（四职能 system prompt；验收职能无状态调用  │
│  │   + verdict schema 门 + 五元组留证 + llm.ts 接入层）    │
│  └─ adapter/（预留目录：阶段 2 接入 opengame 时启用，      │
│      1a 不建——2026-11-30 裁决，见决策记录 §5）            │
└──────────────────────────────────────────────────────────┘

注：opengame（GitHub nexu-io/opengame，开源游戏创建运行时，本仓库 ref-projs/
有其源码与分析）在阶段 1a 不接入；其"工单模式/验收分层/门禁"思想已吸收进本
设计。阶段 2 引入游戏壳时经 adapter 接入（commit pin + 防腐层规则届时生效）。
```

关键架构决策（继承 brief 已裁决项 + 2026-11-30 评审裁决）：

1. **服务层独立进程**（冲突 1 裁决）：前端不是服务层唯一调用方，阶段 1b 可直接挂反代
2. **单一真相源分区**（structural 风险 2）：积分/任务状态属主 = 服务层 SQLite；阶段 1a 无第二存储，未来 opengame 的 `.state.json` 类缓存永不作权威存储
3. **opengame 延迟接入**（2026-11-30 B2 裁决）：1a 零调用方，全套防腐设施（adapter/commit pin/vendored fork/lint 规则）后移阶段 2；决策记录见 §Alternatives C 修订
4. **强制力分级**：八项 schema 字段、结算幂等（含 event_id 派生规则）、verdict schema 校验门、语义隔离不变量（游戏分字段与真实结果字段分存，禁止互读写）、计划确认版本绑定 = **Structured**（代码强制，进 enforcement.md）；教练 prompt 中的语气/建议风格 = Prompted

### 数据模型（八项锁定 + 核心表）

规则：自有业务表（tickets/plans/score_events/gap_list/daily_reports/evidence_files）必含 `user_id` 列（阶段 1a 恒填单用户）与 `schema_version` 列（列级，库级另有 pragma user_version，两者以列级为准）；users/verdicts 经外键关联 user（verdicts 属全局裁决记录，经 score_events 间接关联用户）。schema_version 统一为**列级**实现。

```text
users            (user_id PK, timezone, created_at, external_identities NULL)
tickets          (ticket_id PK, user_id, goal_ref, ac_checklist JSON, status
                  [open|planned|in_progress|done|cancelled])
plans            (plan_id PK, user_id, ticket_id FK, content_hash, agent_plan
                  JSON, status [draft|INVALID|confirmed|active|archived],
                  confirmed_at NULL, confirm_hash NULL
                  -- 1a 绑定 content_hash(+ac_checklist 哈希)；
                  -- "预演轨迹哈希"字段数据档 2 引入四段管线时扩展，1a 恒 NULL)
score_events     (event_id PK UNIQUE, user_id, ticket_id, delta, evidence_level
                  [none|file|api], source [auto=事实层|manual=陈述层],
                  verdict_ref FK->verdicts, evidence_ref NULL
                  -- evidence_ref 可空列直接承载 G6 锁定字段：
                  -- file 档指向 evidence_files.evidence_id，
                  -- none 档为 NULL。余额 = 聚合导出，不存独立字段
                  , created_at)
verdicts         (verdict_id PK, prompt_version, model_id, input_refs JSON,
                  raw_output, verdict, created_at)
gap_list         (gap_id PK, user_id, description, status[待确认|已生成任务],
                  daily_quota_used)
daily_reports    (report_id PK, user_id, date, tz_aware, content JSON)
evidence_files   (evidence_id PK, user_id, path, content_hash, record_ref
                  -- record_ref 指向提交记录（ticket 的当日结果记录 id），
                  -- 1a 仅存 agent 交付物，用户上传留阶段 2)
```

幂等与审计：event_id 由**服务端确定性派生**——`hash(ticket_id + 当日任务标识 + verdict_ref + 结算规则版本)`（sha256 截断），同一事实输入重放必得同键；重复 event_id 到达 = 吞掉并返回原事件（幂等去重，非报错）。派生规则列入 enforcement.md 强制力分级表（Structured）。**append-only 审计面 = score_events + verdicts（+冲正事件）**，禁 UPDATE/DELETE，修正用冲正事件（冲正事件结构： reversal_of FK->原 event_id + delta 取反 + 原因码）；plans/gap_list/daily_reports/tickets 为工作态表可 UPDATE。凭证链路：score_events.verdict_ref → verdicts.input_refs（含 evidence_files 路径+哈希）→ evidence_files，evidence_ref 列为直达捷径。

### 三段管线数据流

```text
[工单 ticket] 用户选目标模板或自建（预置库零输入冷启动）
   → agent 拆解（教练·发放职能）→ AC checklist 生成
[计划 plan] agent 产出计划（含每日任务序列）
   → schema 校验门（schema/plans.schema.json 校验 agent_plan；
      失败=plans.status=INVALID 显式状态，禁默认值兜底）
   → 用户轻确认（阶段 1a 无敏感操作；确认时绑定 confirm_hash=
      content_hash+AC 哈希，防"批 A 执行 B"漂移）
[验收 acceptance] 用户提交结果（对话/手动记录，数据档 1；
   agent 交付物自动存档 evidence_files，证据等级=file）
   → 确定性检查（按 AC 条目类型映射检查函数：text=正则/长度、
      file=存在+哈希、number=阈值——1a 三类，switch 实现即可）
   → 不确定案例进 LLM 验收（验收职能无状态调用：固定 prompt
      版本+存储事实输入；verdict 词表 approve/reject/pending
      五元组落盘，词表外=管线错误）
   → 拒判闭环（修正任务生成/三级拒判/连续 K_rejects 次降难度；
      agent 交付物核对 failed 同样走此闭环——失败信号游戏化）
   → settler 结算 → score_events（证据等级打标）→ 每日战报刷新
```

### 成本预算表（G5，职能级=调用点；数值为首版估算，实施校准后冻结为验收基准）

| 调用点 | 频率 | 预算上限 |
|---|---|---|
| 计划拆解（发放职能） | 每工单 1 次 | ≤4K tokens |
| 验收（LLM 仅收不确定案例） | 每任务 ≤1 次 | ≤2K tokens |
| 每日战报 | 每活跃用户 1 次/日（当日首次用户动作触发） | ≤1.5K tokens，模板填空优先 |
| 缺口诊断 | 待确认队列触发，≤3 次/日 | ≤1K tokens |
| 对账重放 | 纯代码零 LLM | 0 |

沉睡账号零成本：所有定时调用以"当日有用户动作"为触发前置；查看战报为纯界面渲染（零 LLM 模板），不产生调用。验收队列"待明日"降级：按提交顺序排空，超 3 日未验任务显式标记逾期并通知；排队状态入对账视野。

### 概念暴露分级（comprehension 对冲）

第一版自造名词 ≤5：**教练**（agent 人格）、**任务**（=内部工单 ticket 的用户面名称）、**验收**、**战报**、**能量**（积分的显示名）。隐藏概念（AC/证据等级/幂等/数据档）以自动门与默认值内部运行，仅在"了解更多"入口揭示。"Boss 战"类游戏词在 1a 文档中仅指审批仪式的设计隐喻，界面不上屏（成就面板后移后随阶段 2 限量启用）。

### REST API 端点表（阶段 1a）

| 端点 | 方法 | 载荷 | 错误码 |
|---|---|---|---|
| /api/goals | GET | —（预置目标模板库列表） | — |
| /api/tickets | POST | {goal_ref 或 自建目标} | 400 无效目标 |
| /api/tickets/:id | GET | —（含计划与验收状态） | 404 |
| /api/tickets/:id/plan/confirm | POST | {content_hash}（版本绑定校验） | 409 哈希不一致 |
| /api/tickets/:id/results | POST | {text, evidence_file_path?} | 400 |
| /api/tickets/:id/acceptance | GET | —（验收结论与修正任务） | 404 |
| /api/reports/today | GET | —（每日战报，零 LLM 渲染） | — |
| /api/balance | GET | —（能量余额，聚合只读） | — |
| /api/reconcile/run | POST | —（手动触发对账，测试用） | — |
| 静态资源 | GET | 前端构建产物由同进程同源托管（express.static 等价） | — |

--------------------------------------------------------------------------------

## Alternatives Considered

### Alternative A: MVP 仅做知识整理单场景（zoom-out 砍单方案）

* **Pros**：管线机制风险最低（场景 B 交付物可客观核对）；工程量减半；核心假设检验最便宜
* **Cons**：习惯/技能养成是产品核心诉求，砍掉使第一版与"养成训练"定位脱节；双场景的"以用促学"闭环（整理→暴露缺口→训练→再运用）无法验证
* **裁决：否决（用户）**——习惯养成是核心诉求，双场景进 MVP。原配套"对冲包四要素（streak/里程碑/成就面板/独立奖励通道）"经 2026-11-30 Goldfish 设计评审后**显式 descope 后移阶段 2**（评审证实其在自述证据下无非表演性根基），双场景保留的对冲 = 证据等级计分 + 拒判闭环 + 两级验收 + 打卡异化监测（自述任务占比、拒判率、计分与凭证档相关性，阈值：自述占比>70% 或连续拒判率>50% 时人工复核——已列入 Verification Plan）

### Alternative B: 直接按四阶段终局架构开发（多租户前置）

* **Pros**：无需迁移；一次到位
* **Cons**：违反 YAGNI——评审证实"预留"省下的迁移成本远小于第一版多建的账号服务成本；且在无用户反馈前固化多用户设计，大概率返工
* **裁决：否决（用户）**——采纳"八项字段锁定 + 周级迁移"路线，扩展性以 schema 约定承载而非代码预建

### Alternative C: 直接在 opengame Studio 内改造（不建独立服务层）/ 及其延伸：1a 即建防腐层接入 opengame

* **Pros**：复用最多，上手最快
* **Cons**：业务逻辑嵌入 Studio 壳后，阶段 1b 剥离是重写；opengame 无 release、日均 36 commits，深度改造会被上游漂移破坏；Studio 面向游戏运维，不适合生活训练 UI。**且 2026-11-30 评审证实（B2）：1a 没有任何功能调用 opengame——adapter/fork/pin/lint 全套防腐设施在 1a 是零调用方代码（纯仪式成本）**
* **裁决：否决（用户 + 评审）**——独立服务层 + 延迟接入：1a 不建 adapter（留决策记录），阶段 2 引入游戏壳时再以 commit pin + 防腐层规则接入 opengame（vendored fork 落点届时定为 vendor/opengame/ 内嵌副本，pin 值记录于 adapter 头注释）

### Alternative D: 整套安装 Claude-Code-Game-Studios 组织开发流程

* **Pros**：7 阶段流程 + 阶段门方法论完整
* **Cons**：75 skills 全部进上下文的 token 成本（standard 档 30 文档 58 分钟，作者自测）；深度绑定 Claude Code 宿主
* **裁决：否决（用户）**——只借鉴其文档模板（story 契约→AC checklist、verdict 词表→验收协议、写授权三级制→审批设计），以"借思想不装框架"方式落地

### Alternative E: 沉浸式游戏画面先行（原构想"游戏画面"支柱）

* **Pros**：吸引力和情感粘性最强
* **Cons**：批评 4——效率工具用户要快、游戏玩家要慢，目标冲突；且核心假设（反馈前置驱动使用）未验证前，画面投入是最大浪费
* **裁决：否决（用户）**——"指挥室"式状态可视化先行；游戏词与装饰画面按概念暴露分级限量进入

--------------------------------------------------------------------------------

## Non-Functional Requirements

* **Security & Privacy**：阶段 1a 单机无外部敏感操作；数据本地 SQLite 文件；LLM 密钥经环境变量/config 文件读取、永不入日志与代码库。阶段 1b 起密钥静态加密、per-user 凭证引用隔离、认证会话机制（Q6）；第三方网页内容仅作数据处理、永不进指令通道，1a 以人工验收兜底注入风险（CUJ3），系统化防线随阶段 3 数据档 3
* **Performance & Latency**：验收 LLM 判定秒~分钟级——界面即时确认态（"教练正在检查，约需 1 分钟"）；LLM 基础设施失败（超时/限流）时任务进入"验收中"状态保留重试路径，不产生计分（错误路径见 Risks 表）；证据存储 = 结构化元数据 SQLite + 大文件本地目录（分层留待真实容量信号）
* **Rollout & Rollback**：阶段 1a 数据 = append-only 账本 + 可修正冲正（第一档语义）；导出迁移包为验收条件；SQLite 文件级备份 = 每日对账 job 顺带复制到 backups/（保留 7 份滚动）
* **可观测性**：五计数器起步（计划确认→验收→修正漏斗、验收队列积压、按证据等级动作与拒判数、每职能 LLM 成本、对账成败）；结构化 JSON 日志（trace_id/user_id/段名/风险级）

## Risks & Mitigations（一行一险）

| 风险 | 缓解 | 归属 |
|---|---|---|
| 验收 LLM 误判（冤枉/放水） | 三级拒判 + 申诉转人工 + 拒判率计数器 | Verification 异化监测 |
| LLM 基础设施失败（超时/限流） | 任务滞留"验收中"状态 + 重试退避 + 不产生计分；连续失败显式报错 | pipeline/acceptance.ts |
| SQLite 文件级损坏（append-only 不防此） | 每日对账 job 顺带文件级复制备份（7 份滚动）+ 迁移包导出 | reconciler.ts |
| 打卡异化（自述刷分） | 异化监测阈值：自述占比>70% 或连续拒判率>50% → 人工复核 | Verification Plan |
| 预置模板库质量不足致 G1 失败 | 模板 ≥10 条验收前人工过一遍；冷启动验收即模板质量的回归测试 | schema/templates/goals.json |
| 单用户成本失控 | 职能级预算硬顶 + per-task 记账 + 沉睡账号零调度 | agent/cost.ts |

--------------------------------------------------------------------------------

## Additional Resources

* [concepts_brief.md](../00-idea/00-research/concepts_brief.md) — 构想简报 v2（含 Goldfish 评审 57 条发现 + 2026-11-30 D1/B2 再裁决）
* [01-research-life-play.md](../00-idea/00-research/01-research-life-play.md) — 构想研究（8 条批评 + 延迟反馈三场景）
* [02-research-platform-choice.md](../00-idea/00-research/02-research-platform-choice.md) — 平台选型评估
* [00-comparison.md](../ref-projs/00-comparison.md) — 参考项目对比
* opengame 源码：仓库根 `ref-projs/opengame/`（阶段 2 接入时的 vendored fork 来源）；Studios：`ref-projs/claude-code-game-studios/`（方法论参考）

## Future Improvements

* **阶段 2**：对冲包四要素（streak/里程碑/成就面板/独立奖励通道）随凭证档 2 引入；opengame 接入（adapter/防腐层/commit pin）；约 30 个养成壳模板 Remix 改造；logic.js 六导出契约（tick=天 映射）用于训练规则验证；用户上传凭证（数据档 2）+ 四段安全管线前置评审
* **阶段 3**：第三方数据源 MCP 接入（每源独立 adapter）；WeChat 小游戏交付；多租户深化

--------------------------------------------------------------------------------

## Detailed Implementation Plan

### 实施前置决策（评审 Blocker 落地，均已写死）

- **B3 LLM 接入**：新增 `server/agent/llm.ts` 模块——provider 为 OpenAI 兼容接口（base_url/model/api_key 从 `.env` 读取，首版模型按用户现有账号配置，实施时在 .env.example 写死字段名）；超时 30s、指数退避重试 ≤2 次、失败任务滞留"验收中"；token 计量从响应 usage 字段采集
- **B4 数据库**：**node:sqlite**（零原生编译依赖，Node ≥22.18 内置；启动 flag `--experimental-sqlite` 写入 package.json scripts）
- **opengame**：1a 不接入（决策记录见 Alternatives C）；`server/adapter/` 目录不建，决策记录注释置于 index.ts 头部

### 目标目录与项目结构（阶段 1a；lifepay/ 建于仓库根 `/data/home/projs/ai-life-play/lifepay/`）

```text
lifepay/
├── package.json                 # 依赖与 scripts（dev/test 均带 --experimental-sqlite --experimental-strip-types）
├── tsconfig.json                # tsc --noEmit 检查配置
├── .env.example                 # LLM_BASE_URL / LLM_MODEL / LLM_API_KEY 字段模板
├── eslint.config.mjs            # 含 no-restricted-imports 预留（阶段 2 opengame 接入时启用规则）
├── server/
│   ├── index.ts                 # HTTP 入口、REST 端点表挂载、静态资源同源托管、决策记录头注释
│   ├── db.ts                    # node:sqlite 连接、八项字段 schema、schema_version 列级迁移
│   ├── ledger.ts                # append-only 账本（event_id 确定性派生、幂等去重、冲正 API）
│   ├── settler.ts               # 纯函数结算器
│   ├── reconciler.ts            # 对账（当日首次用户动作触发；告警=横幅+日志+计数器；顺带 SQLite 文件备份）
│   ├── pipeline/
│   │   ├── tickets.ts           # 工单：目标模板库读取、AC checklist 生成
│   │   ├── plans.ts             # 计划：plans.schema.json 校验门、confirm_hash 版本绑定
│   │   └── acceptance.ts        # 验收：检查映射→LLM 分流→拒判闭环→失败路径→结算触发
│   ├── agent/
│   │   ├── coach.ts             # 教练四职能 prompt 装配（发放/研究共享上下文；验收无状态）
│   │   ├── llm.ts               # LLM 接入层（B3）：OpenAI 兼容 client、重试、token 计量
│   │   ├── verdict.ts           # verdict 词表 approve/reject/pending + 五元组留证
│   │   └── cost.ts              # 职能级预算记账与硬顶（超限降级"待明日"，3 日逾期标记）
│   └── reports.ts               # 每日战报（当日首次用户动作触发，模板填空优先）
├── web/                         # 指挥室前端（Q4 定栈后建，静态产物由 server 同源托管）
├── schema/
│   ├── plans.schema.json        # agent_plan JSON Schema（管线校验门依据）
│   ├── migrations/              # schema_version 递增迁移脚本
│   └── templates/goals.json     # 预置目标模板库（≥10 条，goal_ref→ac_checklist 映射）
├── tests/
│   ├── ledger.test.ts           # 幂等重放、冲正、对账一致性
│   ├── settler.test.ts          # 纯函数性（同输入同输出）
│   ├── reconciler.test.ts       # 对账失败注入→告警三件套
│   ├── acceptance.test.ts       # 检查映射分流、三级拒判、证据打标、失败路径
│   ├── verdict.test.ts          # 词表外拒绝、五元组完整性
│   └── migration.test.ts        # 迁移包导出/导入校验（G6 验收）
└── docs/
    └── enforcement.md           # 强制力分级表（含 event_id 派生规则、语义隔离禁令）
```

### 分阶段实施序（每阶段结束处于可构建可测试状态）

| 阶段 | 内容 | 稳定状态验收 |
|---|---|---|
| P1 数据层 | package.json/tsconfig/db.ts/ledger.ts + ledger.test | 建库、幂等重放、冲正测试通过；`tsc --noEmit` 通过 |
| P2 结算 | settler.ts/reconciler.ts + 两测试 | 纯函数性与对账注入测试通过 |
| P3 管线 | pipeline/ 三文件 + plans.schema.json + goals.json + acceptance.test | 三段管线可跑通（agent 打桩），schema 门与拒判闭环测试通过 |
| P4 agent | coach.ts/llm.ts/verdict.ts/cost.ts + verdict.test | 接真实 LLM，四职能可用，verdict 词表测试通过 |
| P5 服务面 | index.ts/reports.ts + 端点联调 | REST 端点全通，静态托管 |
| P6 前端 | web/（Q4 定栈后） | CUJ1 ≤10 分钟冷启动验收 |
| P7 验收 | migration.test + Verification Plan 全项 | G1-G6 验收 |

### 关键文件说明（全部 17 个）

1. **index.ts**：挂载端点表、同源静态托管、启动时校验 .env 完整性；头部注释保留 opengame 延迟接入决策记录
2. **db.ts**：node:sqlite 初始化、八项字段初始 schema（见数据模型节）、schema_version 列级迁移框架
3. **ledger.ts**：append-only 写入（event_id 服务端确定性派生 `hash(ticket_id+当日任务标识+verdict_ref+结算规则版本)`、重复=返回原事件）、冲正 API（reversal_of + delta 取反 + 原因码）
4. **settler.ts**：纯函数——输入 `{ticket, plan, acceptance_result, evidence_level, source}`，输出 `{event_id, delta}`；禁 LLM/网络调用（测试强制）
5. **reconciler.ts**：当日首次用户动作触发；重放 append-only 面（score_events+verdicts）比对聚合余额；不一致→界面横幅+结构化日志+失败计数器；顺带 SQLite 文件备份（7 份滚动）
6. **pipeline/tickets.ts**：goals.json 读取与校验、工单创建、AC checklist 生成
7. **pipeline/plans.ts**：agent_plan 过 plans.schema.json 校验门（失败=INVALID）、confirm_hash 绑定（content_hash+AC 哈希）、轻确认流程
8. **pipeline/acceptance.ts**：AC 类型→检查函数映射（text/file/number 三类 switch）、LLM 分流（仅不确定案例）、verdict 落盘、三级拒判（轻微=自动放行+提示 / 明显=修正任务 / 争议=转人工申诉）、K_rejects 降难度、agent 交付物 failed 复用同闭环、异化监测指标产出
9. **agent/coach.ts**：四职能 system prompt 装配；发放/研究共享会话上下文，**验收职能无状态调用**（固定 prompt 版本+存储事实输入）；缺口诊断进待确认队列（≤3 次/日）
10. **agent/llm.ts**：OpenAI 兼容 client（.env 配置）、30s 超时、指数退避 ≤2 次、usage 字段 token 计量接口
11. **agent/verdict.ts**：词表 approve/reject/pending 的 schema 校验（词表外=管线错误）、五元组（prompt_version/model_id/input_refs/raw_output/verdict）落盘
12. **agent/cost.ts**：职能级 token 记账、预算硬顶、超限降级"待明日"（3 日逾期标记）、入对账视野
13. **reports.ts**：当日首次用户动作触发的战报生成（数据聚合走代码，LLM 仅叙事填空 ≤1.5K tokens 可缓存）
14. **web/**：冷启动（≤10 分钟验收）、任务地图、计划确认面板、验收面板（拒判必配下一步）、战报时间线、能量余额（聚合只读）、现实层叙事位（v1=模板化成长报告，首屏主栏位置）
15. **tests/**（6 文件）：见目录树注记；`node --test --experimental-sqlite --experimental-strip-types tests/`
16. **schema/**：plans.schema.json（计划校验门）、migrations/、goals.json（条目格式：`{goal_id, title, ac_templates:[{type:text|file|number, spec}]}`）
17. **docs/enforcement.md**：强制力分级表——event_id 派生规则/结算幂等/verdict 校验门/语义隔离禁令/确认版本绑定 = Structured；prompt 语气 = Prompted

### Verification Plan

* **Build**：`tsc --noEmit` 通过（eslint.config.mjs 就位，阶段 2 启用 opengame import 禁令）
* **Unit**：`node --test --experimental-sqlite --experimental-strip-types tests/`——ledger 幂等重放/冲正、settler 纯函数性、verdict 词表外拒绝、验收分流与三级拒判、对账失败注入→告警三件套
* **CUJ 手工验收**：CUJ1 ≤10 分钟零输入；CUJ2 连续 3 日循环；G2 = 连续 ≥N_days 天"当日 ≥1 条 score_events" + ≥1 个 agent 交付物 AC 核对（N_days 待 Q1）
* **异化监测验收（新增）**：自述任务占比、拒判率、计分-凭证档相关性三项指标可从计数器导出；阈值触发人工复核流程演练一次
* **成本验收**：LLM 接入后一周日均成本 ≤ 预算表（校准冻结后）；沉睡账号零调用日志验证
* **迁移验收（G6）**：导出迁移包→新空库导入→计数与哈希一致

--------------------------------------------------------------------------------

*Drafted with EGM*
