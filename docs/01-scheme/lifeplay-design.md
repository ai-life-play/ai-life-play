# LifePlay：游戏化 AI agent 养成训练平台 — 设计文档

* **Author:** backend-bot
* **Status:** Draft（2026-12-06 按实施就绪裁决修订；2026-12-27 按案例对照做增量修订；修订版尚未重跑 Stage 9 放行门——原 PASS 针对修订前版本）
* **Date:** 2026-11-29（初稿）· 2026-12-06（修订）· 2026-12-27（案例对照修订）
* **来源**：[concepts_brief.md](../00-idea/00-research/concepts_brief.md)（v2，EGM Goldfish 七透镜评审后定稿）
* **起草稿**：[design_draft.md](../00-idea/00-research/design_draft.md)（逐节审批记录所在）
* **裁决来源**：2026-12-06 实施就绪评审（地图 lifeplay-arch-review，票据存于本地 `.scratch/lifeplay-arch-review/issues/`，不入库；各票 Answer 为裁决唯一存放处）
* **案例对照**：[案例对照研究笔记](01-research/02-research-case-review-for-design.md)（2026-12-27；依据 [14 篇案例拆解](01-research/case/00-index.md)）。标"2026-12-27 案例对照"的改动由它而来，四项取舍的裁决见 Open Questions

--------------------------------------------------------------------------------

## Overview

LifePlay 是一个游戏化的 AI agent 养成训练平台。用户以游戏方式推进"知识/资料整理运用"与"习惯/技能养成"两类训练：agent 承担计划发放、质量验收、缺口诊断与反馈前置；1a 的资料整理交付物由用户用已有 AI 工具完成（教练不执行资料整理），LifePlay 负责登记、验收、计分；真实生活事务的自动化执行（经审批管线）属平台终局能力，**阶段 1a/1b 不含任何外部操作**（见 Non-Goals）。游戏分只记录过程质量并携带证据等级标签，真实结果独立镜像、永不与游戏分互换。

用户以"教练指挥室"网页界面与系统交互（任务地图、agent 状态卡、每日战报时间线）。落地路径分四阶段：1a 自用单机（发起人本人）→ 1b 家人朋友共享部署（≤20 人）→ 阶段 2 养成深化与凭证档 2（引入 opengame 运行时与对冲包四要素）→ 阶段 3 多用户产品。本设计文档覆盖阶段 1a（MVP）完整设计，并给出 1b→3 的迁移路径。

### 术语分级定义（评审 M-A1 修订）

| 术语 | 含义 | 档位 |
|---|---|---|
| **数据档** | 外部操作风险分级，决定四段安全管线（预演/审批/留证/回滚）何时立项 | 档 1=纯对话+手动记录（1a）；档 2=用户上传文件（阶段 2）；档 3=第三方服务接入（阶段 3） |
| **证据等级**（=凭证档） | 单个计分事件的证据强度 | none=无凭证自述；file=文件凭证（1a 为经收件箱登记的交付物）；api=第三方凭证（阶段 3，1a 仅预留枚举） |

两者正交：数据档决定"agent 能不能对外操作"，证据等级决定"这一分可信到什么程度"。"数据档 2 立项前"= 用户上传功能立项评审时，四段管线必须先建成。

## The Problem

三个被调研证实的现实交汇成一个问题：

1. **生活事务的反馈是延迟的**：健身数周见效、理财数月验证、技能积累以年计——人类难以在无反馈的状态下坚持（这正是游戏相对现实的优势：反馈密度）。
2. **AI agent 足以当执行者，但尚不可靠到可以放手**：编码域任务成功率 ~76% 可用，但通用操作 62% 失败、间接注入"永远无法完全解决"——用户需要"监督 agent"而非"委托 agent"，而监督本身枯燥。
3. **常规游戏化手段会异化动机**：积分外壳让用户"刷分"而非"做成事"（Deci 元分析 d≈−0.4），打卡奖励催生表演性勤奋（Habitica 教训）。

LifePlay 的解法：把"监督与验收 agent"本身做成游戏核心循环（证据等级计分、留证式验收、审批仪式），使安全机制与激励机制同构——监督不再是枯燥的成本，而是游戏玩法本身。范围声明：阶段 1a 验证"反馈前置驱动持续使用"假设；"监督即玩法"假设待数据档 2 四段管线引入后检验（防止 G2 通过被误读为全论题成立）。

## Goals

* **G1 可上手**：新用户（含非开发者）在 ≤10 分钟内到达 G1 终点——首个行动通过验收并看到能量到账（2026-12-27 案例对照：原终点为"提交并收到验收结论"；首日需要一次即时、确定的奖励，见案例对照研究笔记取舍 1）；到达提交前零自由输入（冷启动直达预置目标模板库，首日行动 3 分钟内可完成，且其 AC 全部为 rule 判定，首次验收即时完成、不调 LLM）。
* **G2 核心假设可检验**：发起人本人连续 ≥14 天达到"当日使用"标准——当日至少 1 次提交（被拒、待补充、验收失败的提交都算，仅点"跳过"不算），严格连续（漏一天即中断、从下一个有提交的日子重新计数，无宽限日），且 ≥1 个交付物被 AC 验收核对——验证"反馈前置能否驱动持续使用"。观察期 60 个自然日，自 P7a 功能验收通过之日起算；期内未出现则 G2 记为未通过，不自动延长观察期、不自动降低天数，是否进入 1b 届时由用户裁决。
* **G3 结算确定性**：100% 的分数变动由纯函数结算器产生（LLM 只产事实输入）；每日对账通过——对每个已落库的计分事件，用其裁决、提交与事件自带的规则版本重跑结算器，比对 event_id 与 delta；任一不一致触发严重告警（CRITICAL：界面常驻横幅 + 结构化日志 + reconcile_runs 记失败）。
* **G4 证据分级**：每个计分事件携带证据等级字段（none=无凭证自述 / file=文件凭证 / api=第三方凭证），分数语义显式限定于其证据档；证据等级不做倍率，余额按证据档分两档显示；纯叙事型诚实用户的独立低价值奖励通道随对冲包四要素后移至阶段 2（见 Non-Goals）。
* **G5 成本受控**：三层预算硬顶存在并被遵守（单次调用 / 每用户每职能每日 / 每用户每日总，初值见成本预算表；发放/验收/战报/诊断四调用点）；每次 LLM 调用（含重试）逐条落 llm_usage，计数由 llm_usage 聚合（进程重启不清零）；"零活跃账号零 LLM 成本"；单用户日均 LLM 用量有记账遥测（中转单价未知，首版以 token 计量；货币换算口径随 P7b 校准后冻结为验收基准）。
* **G6 迁移就绪**：八项 schema/接口锁定在第一行服务层代码前落地（user_id、库级 schema 版本、timezone、幂等键、evidence_ref、source、per-user 凭证引用接口、external_identities——落点见数据模型节）；导出迁移包（sqlite.backup() 库文件 + 证据目录 + 清单）/导入校验通过为阶段 1a 验收条件。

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
* **教练执行资料整理（2026-12-06 裁决）**：1a 教练只有发放、验收、诊断三职能（加战报叙事），不执行资料整理，不设"研究"职能与会话上下文；交付物由用户用已有 AI 工具完成并放入收件箱。研究/执行职能与会话上下文留到阶段 2 接入外部 agent 工具协议时再设计
* opengame 模板批量 Remix 改造（阶段 2+ 素材库）

## Open Questions

2026-12-06 全部落定（Q5 的 1b 推送通道除外，留 1b 实施时再定）：

* **Q1（D3，已落定）**：N_days = 14，严格连续（漏一天即中断、只跳过不算使用、无宽限日）；观察期 60 个自然日自 P7a 起算，未通过不自动延期或降标，是否进入 1b 届时由用户裁决；goals.json 至少 2 个预置目标行动数不少于 14 且冷启动直达。详见 G2 与 Verification Plan
* **Q2（D2，已落定）**：阶段 1b 采用服务器托管统一密钥 + 按用户限额——软限为每用户每日预算的 80%（提醒本人），硬限 100%（到点拒单），计量来自 llm_usage；key 放在实例之外，不入 sqlite、不入浏览器、不入日志，部署时 Linux 且 systemd 不低于 250 用 systemd-creds 加密存放，否则退回权限 600 的 env 文件；中转为用户自建，家人共用无条款障碍；BYOK 保留为 llm.ts 凭证引用接口的演进路径
* **Q3（D4，已落定）**：阶段 1b 免费开源——家人朋友免费使用，LLM 中转费用由发起人承担；不做支付、不做订阅；商业路线留到阶段 3 再评估
* **Q4（已落定）**：Vue 3（组合式 API）+ TypeScript + Vite；前后端共用类型放 `shared/types.ts`（前端只做 `import type` 引入，后端以 strip-types 直跑）；1a 不引入组件库、状态库、路由库，界面以表单、列表、时间线为主，单页加简单视图切换；产物为纯静态文件，由 server 同源托管，不做 Node 侧 SSR
* **Q5（1a 部分已落定）**：`/api/reports/today` 恒为纯代码实时聚合（零 LLM）；LLM 叙事只对"昨日"生成一次，由次日首次用户动作触发，失败回落模板。1b 推送通道未定——局域网阶段是否做推送，留 1b 实施时再定
* **Q6（已落定）**：认证由每个实例自己做（可开关的会话中间件，1a 默认关闭）：邀请码开会话，首次输入正确即建立会话、不另设密码、不自动过期；cookie 为 HttpOnly + SameSite=Lax、30 天滑动有效，Secure 仅在 HTTPS 下启用，不用 JWT。1b 局域网阶段不引入反向代理，一人一端口；用户数据隔离靠四条检查点强制；局域网明文传输作为已接受的边界，硬规则为"不得把 HTTP 服务直接暴露公网"。详见 NFR
* **A4 LLM provider（已落定）**：见实施前置决策 B3

**2026-12-27 案例对照后的四项取舍（已落定，用户按研究笔记的推荐裁决）**，详见[案例对照研究笔记](01-research/02-research-case-review-for-design.md)第三节：

* **C1 周成长报告**：不进 1a。列为 G2 未通过后下一轮的第一候选
* **C2 心愿单**：维持阶段 2，不提前到 1a。列为第二候选；它不需要证据等级，阶段 2 引入时不必等凭证档 2
* **C3 每日投入档位**：预置目标加 `daily_load` 字段（low / mid / high），只用于展示和筛选，不参与排期、计分与验收
* **C4 连续记录露面**：1a 不显示"本周提交点阵"，维持后移阶段 2 的裁决

## Critical User Journeys (CUJs)

### CUJ 1：冷启动到达第一个被验收的行动（G1 终点）

* **Given**：新装阶段 1a 系统，发起人首次打开浏览器界面
* **When**：从预置目标模板库直达并选择一个目标（如"每周整理 3 份资料"），系统实例化行动计划（不调 LLM）→ 用户轻确认 → 执行首日行动并在界面提交结果（纯对话/手动记录，数据档 1）
* **Then**：行动出现在任务地图；提交后立即收到验收结论（首日行动的 AC 全部为 rule 判定，不调 LLM；AC 逐条判定，结论落 verdicts）；通过则计分事件写入流水（幂等键唯一、证据等级=自述），界面呈现一次能量到账；当日战报实时更新

### CUJ 2：日常训练循环（阶段 1a 主循环）

* **Given**：已有激活中的训练计划
* **When**：用户对今日行动发起行动级提交 → 验收（AC 自带 judge：rule 走确定性检查，llm 走规则/LLM；规则、LLM、人工的每次结论都写 verdicts）→ 纯函数结算器产生分数变动（通过每行动 +10；轻微拒判按通过结算；明显拒判 0 分且不产生事件）→ 当日战报实时刷新
* **Then**：明显拒判必配可执行下一步（next_step 即修正建议），行动保持未完成，用户对同一行动重新提交；连续 3 次明显拒判转"宽松验收"（只改验收提示词，不动计划、AC、分值）；裁决与计分事件同一事务入账；当日首次用户动作触发对账并通过

### CUJ 3：知识资料整理与运用（场景 B）

* **Given**：用户自建一个整理目标（如"搜集 X 主题资料并总结规律"），发放职能一次 LLM 调用产出 AC 与行动计划并过校验门
* **When**：用户用已有 AI 工具完成交付物并放入收件箱目录 → 提交时从收件箱选文件（服务端校验真实路径并复制入库）→ 验收（file 型 AC 走规则"存在且已登记"；文本类 AC 走 LLM，交付物正文截断后入验收）
* **Then**：交付物存档（文件即凭证，证据等级=file）；核对未通过走拒判闭环（修正建议，对同一行动重交）；过程中暴露的知识缺口进"待用户确认"的缺口清单（用户手动登记，或验收 LLM 输出候选缺口）；用户确认后由诊断职能生成训练目标草案，走自建目标流程建新工单（每日经缺口新建工单上限 1 个）

### CUJ 4：阶段 1b 家人朋友加入

* **Given**：共享部署（每用户独立 lifeplay 实例，局域网内一人一端口，≤20 人硬上限，无反向代理），家人浏览器访问 `http://<服务器局域网地址>:<端口>/`
* **When**：新成员输入邀请码建立会话（认证方案见 Q6）→ 建立各自训练计划 → 日常循环同 CUJ 2
* **Then**：用户数据隔离由四条检查点强制（见 NFR）；家人在局域网内用浏览器查看战报与确认计划；推送通道（邮件/IM 深链）是否提供留 1b 实施时再定，若提供则超时计划确认为"暂缓执行"而非自动批准；停机时用户看到通俗状态文案（plain-language，"教练休息中，数据不会丢失"）

--------------------------------------------------------------------------------

## Technical Plan (Architecture)

### 进程与部署模型（阶段 1a）

```text
┌─ 浏览器：指挥室 UI（Vue 3 组合式 API + TypeScript + Vite，纯静态产物）─┐
│  任务地图 / 提交与验收 / 每日战报时间线 / 计划确认面板                │
│  收件箱选文件 / 缺口清单 / 现实记录                                   │
└──────────────────────────┬───────────────────────────────────────────┘
                           │ HTTP（localhost；校验 Host 头、仅收 JSON）
┌──────────────────────────▼───────────────────────────────────────────┐
│ lifeplay server（localhost API 独立进程，Node ≥22.18 TS）             │
│  ├─ HTTP 层：REST（工单/提交/验收/战报/对账，见端点表）                │
│  ├─ 服务层（唯一真相源）：SQLite 单文件，12 张表                       │
│  │   ├─ db.ts          库级 schema 版本（PRAGMA user_version）        │
│  │   │                 + append-only 触发器                           │
│  │   ├─ ledger.ts      append-only 事件账本（只插入与去重）            │
│  │   ├─ settler.ts     纯函数结算器（LLM 只产事实输入；派生 event_id）  │
│  │   └─ reconciler.ts  对账 = 真重放（当日首次用户动作触发；            │
│  │                     不一致 = 横幅 + 结构化日志 + reconcile_runs）    │
│  ├─ 三段管线 pipeline/：工单 → 计划 → 行动级提交与 AC 验收              │
│  ├─ coach agent：三职能（发放/验收/诊断）+ 战报叙事；                   │
│  │   验收无状态调用 + json_schema strict + 本地 schema 门               │
│  │   + 裁决落 verdicts + llm.ts 接入层 + cost.ts 三层硬顶               │
│  ├─ logger.ts         结构化 JSON 日志（trace_id/user_id/段名/风险级）   │
│  └─ adapter/（预留目录：阶段 2 接入 opengame 时启用，                   │
│      1a 不建——2026-11-30 裁决，见决策记录 §5）                          │
└───────────────────────────────────────────────────────────────────────┘

注：opengame（GitHub nexu-io/opengame，开源游戏创建运行时，本仓库 ref-projs/
有其源码与分析）在阶段 1a 不接入；其"工单模式/验收分层/门禁"思想已吸收进本
设计。阶段 2 引入游戏壳时经 adapter 接入（commit pin + 防腐层规则届时生效）。
```

关键架构决策（继承 brief 已裁决项 + 2026-11-30 评审裁决 + 2026-12-06 实施就绪裁决）：

1. **服务层独立进程**（冲突 1 裁决）：前端不是服务层唯一调用方；1b 局域网阶段每个实例直接开放自己的端口，不引入反向代理（反代留到需要外网访问或 HTTPS 时）
2. **单一真相源分区**（structural 风险 2）：积分/任务状态属主 = 服务层 SQLite；阶段 1a 无第二存储，未来 opengame 的 `.state.json` 类缓存永不作权威存储
3. **opengame 延迟接入**（2026-11-30 B2 裁决）：1a 零调用方，全套防腐设施（adapter/commit pin/vendored fork/lint 规则）后移阶段 2；决策记录见 §Alternatives C 修订
4. **强制力分级**：八项 schema/接口锁定（schema 版本改库级）、append-only 触发器、结算幂等（event_id 由 settler 派生）、verdict schema 校验门、语义隔离不变量（score_events 与 reality_entries 分存，禁止互读写）、提交状态机、计划确认版本绑定 = **Structured**（代码强制，进 enforcement.md）；教练 prompt 中的语气/建议风格 = Prompted

### 命名约定与数据模型（八项锁定落点 + 12 张表）

命名约定（2026-12-06 裁决）：工单在界面继续叫「任务」，"任务"只指工单；计划内每个条目叫「行动」，身份是计划 JSON 内由校验门保证唯一的 task_id，不单独建表；用户对某行动的一次结果提交叫「提交」，是一等实体（submissions 表）；原"修正任务"改称「修正建议」；「交付物」指用户用已有 AI 工具完成、放入收件箱目录的文件。

规则：ID 统一 TEXT；时间戳存 UTC ISO 8601；日期按 users.timezone 计算；自有业务表必含 `user_id` 列（阶段 1a 恒填单用户）。八项锁定的落点——user_id（各业务表列）· schema 版本（库级 PRAGMA user_version，另以 score_events.rules_version 与 llm_usage.price_version 记规则与价格版本）· timezone（users.timezone）· 幂等键（score_events.event_id）· evidence_ref（score_events.evidence_ref）· source（score_events.source）· per-user 凭证引用（llm.ts 接口，不是列）· external_identities（users.external_identities，NULL）。列类型、约束与索引级 DDL 属实施（P1）。

| 表 | 性质 | 列 |
|---|---|---|
| users | 工作态 | user_id PK · timezone · created_at · external_identities NULL |
| tickets | 工作态 | ticket_id PK · user_id · goal_ref NULL（预置目标）· goal_text NULL（自建）· status（open/in_progress/done/cancelled）· created_at |
| plans | 内容列写入后不可改，仅 status 可变 | plan_id PK · user_id · ticket_id FK · content_hash · agent_plan JSON · status（draft/INVALID/active/archived）· created_at |
| submissions | 内容列写入后不可改，仅 status 可变 | submission_id PK · user_id · ticket_id FK · plan_id FK · task_id · text · value NULL（number 型 AC 的数值）· evidence_id NULL · status（queued/approved/rejected/needs_info/failed/skipped）· created_at |
| verdicts | append-only | verdict_id PK · user_id · submission_id FK · judge（rule/llm/human）· prompt_version NULL · model_id NULL · input_refs JSON · raw_output · verdict（approve/reject/pending）· severity NULL（minor/major，仅在 reject 时有意义）· next_step NULL · created_at |
| score_events | append-only | event_id PK · user_id · ticket_id · submission_id FK · delta · evidence_level（none/file，api 预留）· source（auto/manual）· verdict_ref FK · evidence_ref NULL · rules_version · reversal_of NULL · reason_code NULL · created_at |
| evidence_files | append-only | evidence_id PK · user_id · submission_id FK · original_name · path · content_hash · size · created_at |
| gap_list | 工作态 | gap_id PK · user_id · description · origin（user/verdict）· verdict_ref NULL · status（待确认/已确认/已生成任务/已忽略）· ticket_id NULL · created_at |
| daily_reports | 写入后不变 | report_id PK · user_id · date · timezone · content JSON · generated_at；UNIQUE(user_id, date) |
| reality_entries | 工作态 | entry_id PK · user_id · date · text · created_at |
| llm_usage | append-only | usage_id PK · user_id · function（issue/accept/report/diagnose）· ticket_id NULL · submission_id NULL · model_id · tokens_in · tokens_out · cost_est NULL · price_version · attempt_no · created_at |
| reconcile_runs | append-only | run_id PK · user_id · run_date · started_at · finished_at · ok · mismatch_count · detail JSON |

随之取消五个旧设计：tickets.ac_checklist（AC 进入计划内的行动）、plans.confirm_hash 与 confirmed_at（content_hash 已覆盖 AC，且内容列写入后不可改）、evidence_files.record_ref（改由 submission_id 关联）、gap_list.daily_quota_used（每日上限由当日经缺口新建的工单数推算）、daily_reports.tz_aware（改为 timezone）。

两个状态机（2026-12-06 裁决）：

* **tickets**：open / in_progress / done / cancelled（去掉原 planned）；done 条件为全部行动通过或被跳过
* **plans**：draft / INVALID / active / archived（去掉原 confirmed）；计划生成过校验门后为 draft，用户轻确认后 active；已激活计划不可修改，要改就归档重建；校验失败重试 1 次仍失败则为 INVALID，此时工单留 open，可重试一次

计分规则书 v1（规则全文与版本常量进 enforcement.md，版本随事件落库）：通过每行动 +10；拒判 0 分、不扣分、不留 score_events；证据等级不做倍率，余额按证据档分两档显示；人工改判按 source=manual、evidence_level=none。证据打标规则：证据等级看提交物（纯文本 none，带已登记文件 file）；来源看裁决是否人工（人工 manual，其余 auto）。

幂等与审计：event_id 由**settler 派生**——`sha256(规范化 JSON { ticket_id, task_id, verdict_id, rules_version })` 取前 32 位十六进制（规范化 JSON = 键按字典序、无多余空白）；同一事实输入重放必得同键；ledger 只负责插入与去重，重复 event_id 到达 = 吞掉并返回原事件（幂等去重，非报错）。派生规则列入 enforcement.md 强制力分级表（Structured）。**append-only 审计面 = verdicts + score_events + evidence_files + llm_usage + reconcile_runs**，由 SQLite 触发器禁 UPDATE/DELETE；修正用冲正事件（冲正事件结构：reversal_of FK→原 event_id + delta 取反 + reason_code，event_id = `sha256(规范化 JSON { reversal_of, reason_code, rules_version })` 取前 32 位；冲正 API 仅维护场景使用）。plans/submissions 内容列写入后不可改；users/tickets/gap_list/reality_entries 为工作态表可 UPDATE；daily_reports 写入后不变。余额不存独立字段，由 score_events 聚合导出。提交以 plan_id + task_id 指向计划内的行动：计划内容不可改，提交所依据的 AC 由此冻结，不另存快照列。凭证链路：score_events.verdict_ref → verdicts（judge、input_refs、raw_output）→ submissions → evidence_files，score_events.evidence_ref 为直达捷径。裁决与计分事件同一事务写入，崩溃后不留"有裁决无事件"的悬空记录。

### 三段管线数据流

```text
[工单 ticket] 用户选预置目标，或自建目标（一句话 goal_text）
   预置：goals.json 条目（行动 + AC）由代码实例化成计划，不调 LLM
   自建：发放职能一次 LLM 调用产出 AC 与计划
   → 创建接口立即返回；计划后台生成，界面轮询
[计划 plan] 计划 JSON 过校验门（schema/plans.schema.json 校验 agent_plan；
      失败=自动重试 1 次，仍失败则 plans.status=INVALID，
      工单留 open 可重试一次；禁默认值兜底）
   → 用户轻确认（draft → active；内容列写入后不可改，要改就归档重建）
[提交 submission] 用户对今日行动发起行动级提交
   （今日行动 = 计划中第一个未完成的行动，按顺序推进，不绑定日历日期；
     每个计划每日最多完成 1 个行动；
     同一行动同时只允许一条 queued 提交，冲突 409）
   → 载荷：文本 + number 型数值（value）+ 收件箱文件
     （服务端校验真实路径并复制入库 → evidence_files）
[验收 acceptance] 按行动级 AC 的 judge 判定，每次结论写 verdicts
   judge=rule：确定性检查（text 长度/正则、number 阈值、file 存在且已登记）
   judge=llm ：text 先过长度前置检查再判质量
               （json_schema strict + 本地 schema 门；词表外=管线错误；
                 输入含交付物正文摘录，截断）
   人工：申诉或人工核对 AC（judge=human）
   → 提交状态机（见下）
   → 拒判闭环：明显拒判的 next_step 即修正建议，对同一行动重交；
     连续 3 次明显拒判转"宽松验收"（只改验收提示词，不动计划、AC、分值）
   → settler 结算（approve 或 reject+minor：+10；reject+major 与 pending 不产生事件）
   → score_events（证据等级打标，与裁决同一事务）→ 当日战报实时刷新
```

**计划 schema 最小形态（plans.schema.json）**：计划 = `{ goal_title, actions: [ { task_id, title, ac: [ { ac_id, type, judge, spec } ] } ] }`。约束：行动 1–30 个；task_id 形如 a1、a2 且计划内唯一；每行动 1–5 条 AC；type 取 text / number / file；judge 取 rule / llm。spec：text 为 `{ min_len?, max_len?, regex? }`；number 为 `{ min?, max?, unit? }`；file 为 `{ max_bytes?, extensions? }`。判定规则：number 与 file 型必须为 rule；text 型可 rule（仅长度与正则）或 llm（先过长度前置检查，再判质量）；自述类文本 AC 一律 llm。AC 下放到行动级，跨提交才能判的目标不写成 AC。

**提交状态机**：

* queued（已提交，待验收、验收中或排队）→ approved：裁决 approve，或 reject 且 minor
* queued → rejected：reject 且 major；对同一行动重新提交时新开一条提交
* queued → needs_info：pending（信息不足）；用户补充后重新提交
* queued → failed：重试后仍失败；用户点"重试验收"回到 queued
* queued → skipped：仅用户主动跳过
* 同一行动同时只允许一条 queued 状态的提交

**三级拒判**：轻微（minor）= 提交记 rejected，但按通过结算且不计连续拒判；明显（major）= 行动保持未完成，next_step 即修正建议，对同一行动重交，规则判定拒判恒为 major；争议 = 申诉为用户自裁，强制 judge=human、source=manual、evidence_level=none，并计入人工改判率。pending 不计分、不计入连续拒判。

**结算器签名**：输入 `{ rules_version, submission: { submission_id, ticket_id, task_id, evidence_level }, verdict: { verdict_id, verdict, severity, judge } }`；输出 `{ event_id, delta, evidence_level, source }`。delta：approve 或 reject+minor 为 +10；reject+major 与 pending 不产生事件。source：judge 为 human 时是 manual，否则 auto。

**四个 LLM 调用点**（输入、输出与失败路径）：

| 调用点 | 输入 | 输出 | 失败路径 |
|---|---|---|---|
| 发放（仅自建目标） | goal_text | 计划 JSON（同一 schema） | 校验失败重试 1 次，仍失败则计划 INVALID、工单留 open |
| 验收 | 行动标题、该行动 AC、提交文本与数值、交付物正文摘录（截断）、是否宽松验收 | { verdict, severity, next_step, issues[], gap? } | 重试后仍失败则提交 failed，用户可手动重试 |
| 诊断 | 已确认的缺口描述、近 7 日拒判理由摘要 | { goal_title, actions[] }（同一 schema） | 失败则缺口留"已确认"，可重试 |
| 战报叙事 | 昨日聚合数据、昨日现实记录 | { narrative }，不超过 200 字 | 失败回落模板 |

LLM 验收输出固定为 `{ verdict, severity, next_step, issues }` 外加可选 `gap`（候选缺口）；reject 必带 next_step；severity 仅在 reject 时有意义。

**语气约束（Prompted，2026-12-27 案例对照）**：修正建议（next_step）与战报叙事的措辞只陈述事实和下一步——写明做到了什么、还差什么；不催促、不责备，不用"再不来就中断""又没做到"这类制造内疚的说法；不做情绪陪伴，不表达对用户的想念或担心。依据是三个反例：Duolingo 的内疚式推送与连胜焦虑、Habitica 的惩罚滚雪球、RPGLife.ai 把"AI 陪伴"做成卖点（撞上本设计的排除项）。措辞要求写进 prompt，不设代码门。

**缺口闭环**：缺口来源为用户手动登记，加验收 LLM 可选输出的候选缺口（进待确认队列）；用户确认后由诊断职能生成训练目标草案，走自建目标流程建新工单；每日经缺口新建工单上限 1 个；诊断预算为每日不超过 3 次。

**现实层数据源**：reality_entries 存用户手写的当日现实记录，永不计分；叙事位展示其时间线；语义隔离 lint 以 score_events 与 reality_entries 为对象（禁止互读写）。

### 成本预算表（G5，职能级=调用点；三层硬顶，数值为首版初值，P7b 校准后冻结为验收基准）

| 调用点 | 频率 | 单次调用上限 | 每用户每日次数（初值） | 推理（初值） |
|---|---|---|---|---|
| 计划发放（发放职能，仅自建目标） | 每工单 1 次 | ≤4K tokens | 2 次 | 关 |
| 验收（rule 判定的提交不耗 LLM） | 每份提交 ≤1 次 | ≤5K tokens（需容纳交付物摘录） | 5 份 | 开 |
| 每日战报叙事（只对"昨日"） | 每活跃用户 1 次/日（次日首次用户动作触发） | ≤1.5K tokens，失败回落模板 | 1 次 | 关 |
| 缺口诊断 | 已确认缺口触发 | ≤1K tokens | 3 次 | 开 |
| 对账重放 / 当日战报聚合 | 纯代码零 LLM | 0 | — | — |
| **每用户每日总上限** | — | — | **最坏情况合计约 37.5K tokens/日** | — |

三层硬顶：① 单次调用上限；② 每用户每职能每日次数；③ 每用户每日总量。重试计入用量与预算。超限降级：发放提示明日、验收排队、战报模板版、诊断跳过。计数从 llm_usage 聚合，不存内存计数器（进程重启不清零）。验收预算按每份提交计，交付物正文截断后入验收。推理策略为初值（P7b 校准期可调）：验收与诊断开推理（质量优先）；自建目标发放与战报叙事关推理（省 token 与等待时间）。模型默认先推理再回答，推理 token 占输出的七到八成，实施时输出上限必须为推理留余量。

沉睡账号零成本：所有 LLM 调用以"当日有用户动作"或用户发起为触发前置；查看当日战报为纯代码实时聚合（零 LLM），不产生调用。验收队列"待明日"降级：按提交顺序排空，超 3 日未验提交显式标记逾期并通知；排队状态入对账视野。

### 概念暴露分级（comprehension 对冲）

第一版自造名词 ≤5：**教练**（agent 人格）、**任务**（=内部工单 ticket 的用户面名称）、**验收**、**战报**、**能量**（积分的显示名）。隐藏概念（AC/证据等级/幂等/数据档）以自动门与默认值内部运行，仅在"了解更多"入口揭示。"Boss 战"类游戏词在 1a 文档中仅指审批仪式的设计隐喻，界面不上屏（成就面板后移后随阶段 2 限量启用）。

### REST API 端点表（阶段 1a）

| 端点 | 方法 | 载荷 | 错误码 |
|---|---|---|---|
| /api/goals | GET | —（预置目标模板库列表，冷启动直达；可按每日投入档位 `daily_load` 筛选） | — |
| /api/tickets | GET | —（工单列表） | — |
| /api/tickets | POST | {goal_ref}（预置）或 {goal_text}（自建）；立即返回，计划后台生成、界面轮询 | 400 无效目标 |
| /api/tickets/:id | GET | —（工单详情：计划、行动、提交与验收状态） | 404 |
| /api/tickets/:id/plan/confirm | POST | {content_hash}（版本绑定校验；draft → active） | 409 哈希不一致 |
| /api/tickets/:id/plan/retry | POST | —（计划 INVALID 后重试生成，限一次） | 409 |
| /api/tickets/:id/cancel | POST | —（取消工单） | 409 |
| /api/submissions | POST | {ticket_id, task_id, text, value?, inbox_file?}（行动级提交；inbox_file 为收件箱内文件，服务端校验真实路径并复制入库；异步验收） | 400；409 同一行动已有 queued 提交 |
| /api/submissions/:id | GET | —（提交、验收结论与修正建议） | 404 |
| /api/submissions/:id/retry | POST | —（重试验收：failed → queued） | 409 |
| /api/submissions/:id/appeal | POST | {verdict}（申诉：用户自裁，judge=human） | 409 |
| /api/submissions/:id/ac-check | POST | {ac_id, verdict}（人工核对 AC，judge=human） | 400；409 |
| /api/tickets/:id/actions/:task_id/skip | POST | —（跳过行动，仅用户主动；记一条 skipped 提交） | 409 |
| /api/inbox | GET | —（收件箱目录文件列表） | — |
| /api/gaps | GET | —（缺口清单，按状态） | — |
| /api/gaps | POST | {description}（手动登记缺口） | 400 |
| /api/gaps/:id/confirm | POST | —（确认缺口，诊断职能生成训练目标草案） | 409 |
| /api/gaps/:id/dismiss | POST | —（忽略缺口） | 409 |
| /api/reality-entries | GET / POST | — / {date, text}（现实记录，永不计分） | 400 |
| /api/reports/today | GET | —（当日战报，纯代码实时聚合，零 LLM） | — |
| /api/reports | GET | —（战报历史，含昨日 LLM 叙事） | — |
| /api/balance | GET | —（能量余额，聚合只读，按证据档分两档） | — |
| /api/status | GET | —（系统状态：对账结果、验收队列、LLM 用量与预算、教练状态） | — |
| /api/profile | GET / PATCH | {timezone}（个人资料；日界依据） | 400 |
| /api/reconcile/run | POST | —（手动触发对账，测试用） | — |
| 静态资源 | GET | 前端构建产物（Vue 3 + Vite）由同进程同源托管，前端只用相对地址 | — |

注：票据只列出须补的用途（工单列表、取消、跳过、申诉、人工核对 AC、收件箱列表、缺口查看与确认、战报历史、系统状态、个人资料）；路径为本次修订所定命名。计划重试、重试验收、忽略缺口、手动登记缺口、现实记录五项由对应裁决直接推出。

--------------------------------------------------------------------------------

## Alternatives Considered

### Alternative A: MVP 仅做知识整理单场景（zoom-out 砍单方案）

* **Pros**：管线机制风险最低（场景 B 交付物可客观核对）；工程量减半；核心假设检验最便宜
* **Cons**：习惯/技能养成是产品核心诉求，砍掉使第一版与"养成训练"定位脱节；双场景的"以用促学"闭环（整理→暴露缺口→训练→再运用）无法验证
* **裁决：否决（用户）**——习惯养成是核心诉求，双场景进 MVP。原配套"对冲包四要素（streak/里程碑/成就面板/独立奖励通道）"经 2026-11-30 Goldfish 设计评审后**显式 descope 后移阶段 2**（评审证实其在自述证据下无非表演性根基），双场景保留的对冲 = 证据等级计分 + 拒判闭环 + 两级验收 + 打卡异化监测（自述能量占比、明显拒判率、人工改判率三项，取近 7 日——阈值见 Verification Plan）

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

### 2026-12-06 实施就绪裁决新增的取舍

来源：实施者视角走查（54 条问题、24 项裁决）与 Q1–Q6、A4 裁决，全部经用户确认；裁决原文存于票据 Answer（本地 `.scratch/lifeplay-arch-review/issues/`，不入库）。

| 裁决 | 落选方案 | 理由 |
|---|---|---|
| 提交成为一等实体（submissions 表、行动级接口、提交状态机） | 结果文本挂在工单上、没有提交 ID | 多日计划无法表达"提交的是哪一条"；冲正、对账真重放、连续拒判计数都需要稳定的提交身份 |
| 行动身份 = 计划 JSON 内的 task_id | 独立 actions 表 | 计划内容写入后不可改，行动没有独立生命周期 |
| 行动按顺序推进、每计划每日最多完成 1 个 | 行动绑定日历日期 | 不绑定日期就不需要"漏做如何处理"与日界规则；日历语义属已后移的阶段 2 机制 |
| 计分规则书 v1：通过 +10、拒判 0 分、证据等级不做倍率 | 证据等级倍率；拒判扣分 | 文件真伪到凭证档 2 才可判，倍率缺乏依据；不惩罚失败闭环 |
| 余额不存字段、分两档显示 | 余额字段 | 余额 = 聚合导出，避免双写 |
| 对账为真重放 | 余额快照比对；加总两次 | 余额无快照可比；加总两次恒成立，查不出问题 |
| schema 版本库级（PRAGMA user_version） | 列级 schema_version | 禁 UPDATE 的表无法升行版本；此项修订了"八项锁定"之一 |
| 1a 教练不执行资料整理（三职能 + 战报叙事） | 教练执行资料整理，带研究职能与会话上下文 | 1a 无模块执行、无表无接口承接；交付物改由用户用已有 AI 工具完成 |
| 现实层数据源 = reality_entries | 1a 去掉叙事位并声明规则待启用（备选） | 叙事位若只由积分流水拼出，等于在展示层把游戏分说成真实成长 |
| 三级拒判操作化：宽松验收替代"降难度" | 修正任务与降难度 | 两者都会改动已确认内容；宽松验收只改验收提示词 |
| 裁决统一记录，AC 自带 judge | 只有 LLM 路径留裁决 | 规则与人工结论同样需要可追溯；确定性通过路径不产生裁决会使 verdict_ref 可空 |
| 取消 confirm_hash 与 confirmed_at | 库内 confirm_hash | content_hash 已覆盖 AC，且内容列写入后不可改 |
| P7 拆为 P7a 功能验收与 P7b 假设验证 | P7 一次性验收 | G2 受日历约束（连续 14 天），不应阻塞"实施完成"的判定 |
| 前端 Vue 3 + Vite | React + Vite（等价备选）；零构建 SSR 模板 | 表单/列表/时间线型界面下两栈都够用，Vue 单文件组件更亲和增量演进与中文文档；SSR 模板与"静态产物同源托管"冲突且语料薄弱 |
| N_days = 14、严格连续、观察期 60 天 | 少于 7 天；多于 30 天 | 7 天分不清工作日与周末且落在新鲜感窗口；30 天以上验证周期翻倍。依据是研究文档两条数据（AI 应用年流失 79%；Duolingo streak 把次日留存从 12% 提到 55%）所做的判断，不是有出处的研究结论 |
| 1b 密钥：服务器托管统一密钥 + 按用户限额 | 全员 BYOK | 非开发者家人的持续运营负担；行业网关的事实模式；per-user 凭证引用接口保留 BYOK 演进路径 |
| 1b 认证：实例内邀请码 + 会话，局域网一人一端口、无反代 | 反代统一认证；JWT | 每用户独立实例下认证可极简；1b 暂只在局域网；Lax 兼顾深链与防跨站提交 |
| 1b 免费开源 | 订阅 | 不超过 20 人且中转为发起人自建，支付与合规工程远超可回收金额 |
| LLM provider：OpenAI 兼容中转 + json_schema strict | 自由文本输出自行解析 | 实测 json_schema strict 可用；本地 schema 门二次校验 |

### 2026-12-27 案例对照新增的取舍

来源：[案例对照研究笔记](01-research/02-research-case-review-for-design.md)（依据 14 篇案例拆解）。以下修订不改动 2026-12-06 的裁决，于 2026-12-27 写入，尚未经用户逐条复核；C1 到 C4 四项取舍已由用户按推荐裁决，一并列在表末，说明见 Open Questions。

| 修订 | 落选方案 | 理由 |
|---|---|---|
| G1 终点 = 首个行动通过验收并看到能量到账；首日行动的 AC 全部为 rule 判定 | 维持"提交并收到验收结论"；再加上可导出的周成长报告 | 首日需要一次即时、确定的奖励（Levla 的首次会话走完整奖励闭环）；走 LLM 的首次验收要等待，还可能是拒判。周报告对单机自用价值有限，列为 G2 未通过后的候选 |
| 修正建议与战报叙事的措辞加语气约束（Prompted） | 不约束措辞 | 不催促、不责备、不做情绪陪伴，与"不惩罚"和"不做 AI 情感依附"两条既有裁决同向 |
| 计分规则逐条配变异测试；enforcement.md 头部声明优先级 | 只做对账重放 | 对账重放跑的是同一份代码，查不出"规则没有参与判定"；变异测试能检出 |
| 行动数不少于 14 的预置目标由发起人本人选定 | 只看数量与形状 | G2 检验的是持续使用；目标不是本人想做的事，结果说明不了机制问题 |
| C1 不做可导出的周成长报告 | 1a 加周成长报告 | 单机自用没有"晒"的对象；列为 G2 未通过后的第一候选 |
| C2 心愿单维持阶段 2 | 提前到 1a | 不扩 1a 范围，给 G2 留一个干净的读法；列为第二候选 |
| C3 预置目标加 `daily_load`，只用于展示和筛选 | 不加；按档位自动排行动数量 | 时间成本可见，行动数量有排布依据；自动排期会改动计划生成，超出 1a |
| C4 连续记录不在 1a 露面 | 显示"本周提交点阵" | 自述证据下连续记录只会奖励表演，与后移阶段 2 的裁决一致 |

**修订遗留（按读法落笔，须在重跑放行门时复核）**：

1. 预置目标的发放不调 LLM——按票据 01 的 Q8 落笔；同票 R3 把"预置目标：目标模板"列为发放这个 LLM 调用点的输入，票据 04 给"预置目标的计划排期"设了推理开关，两处与此冲突，本版按无对象处理。
2. 自建目标发放的推理开关——票据 04 未列，本版按地图摘要写"关"。
3. 异化监测阈值——裁决只定指标与窗口，未给数值；本版把原 70%/50% 作为初值参考。
4. 票据未裁决的实施细节：多条 AC 如何汇成一次提交的单个裁决；"连续 3 次明显拒判"的计数范围；tickets/plans 的其余迁移触发时机（除 INVALID 重试与 done 条件外，如 draft→active、open→in_progress、active→archived）；llm.ts 传输级重试（≤2 次）与管线校验失败重试（1 次）如何叠加。
5. 随裁决改述的旧表述：G1 的"零自由输入"限定为提交之前（终点已含提交）；"1a 以人工验收兜底注入风险"改述为 schema 门 + 申诉；新增界面用词（行动、提交、收件箱、缺口，以及 2026-12-27 的"每日投入"档位）未纳入"自造名词 ≤5"的复核。

--------------------------------------------------------------------------------

## Non-Functional Requirements

* **Security & Privacy**：阶段 1a 单机无外部敏感操作、无认证，但服务校验 Host 头并拒绝非 JSON 请求体（防恶意网页跨站 POST 消耗 LLM 额度）。LLM 配置存于仓库外 `~/.config/lifeplay/llm.env`（目录 700、文件 600，可用环境变量覆盖路径），三行 `LLM_BASE_URL` / `LLM_MODEL` / `LLM_API_KEY`；项目目录内不放 .env，仓库内只留 `llm.env.example`；密钥永不入日志与代码库。数据本地 SQLite 文件；LLM 调用内容发往所选服务商（中转 magpie.oc.i68.ltd，当前为 HTTP 明文），1a 自用接受。证据只接受收件箱内的真实路径，校验后复制入库，不提供任意路径读取。第三方网页内容仅作数据处理、永不进指令通道：1a 交付物摘录作为数据进入验收输入，输出经 schema 门约束，用户可申诉人工改判；系统化防线随阶段 3 数据档 3。阶段 1b 的认证、隔离与明文边界见下条。
* **阶段 1b 安全形态（已裁决）**：
  * 认证由每个实例自己做（可开关的会话中间件，1a 默认关闭）；邀请码不少于 12 位、去除易混字符（0、O、1、l 等），存入实例配置（权限 600），首次输入正确即建立会话，不另设密码，不自动过期；收回时重新生成邀请码并轮换该实例的会话签名密钥，旧邀请码与所有已登录会话一并失效；同一实例连续输错 5 次锁定 15 分钟。
  * 会话：HttpOnly + SameSite=Lax 的 cookie，30 天滑动有效；值为带签名的"用户 ID 加到期时间"，签名密钥每实例独立；Secure 标记仅在 HTTPS 下启用（HTTP 下浏览器会丢弃带 Secure 的 cookie）；不用 JWT，不在浏览器本地存储里放 token。用 Lax 而非 Strict，是因为从微信、邮件点开深链属于跨站顶层导航。
  * 密钥：服务器托管一把中转 key，放实例之外，systemd 不低于 250 时用 systemd-creds 加密存放，否则退回权限 600 的 env 文件；按用户限额（软限 80% 提醒本人，硬限 100% 拒单，计量来自 llm_usage）；轮换 = 在中转处重置 key、更新凭证文件、逐实例重启。
  * 隔离四条检查点（均由代码或配置强制）：① 实例启动时从配置读入唯一用户 ID，所有写入的用户 ID 恒取自配置，lint 禁止"从请求取用户 ID"；② 会话中的用户 ID 必须等于实例配置的用户 ID，否则拒绝并计数；③ 每个实例只认配置里绑定的端口、用户 ID 与数据目录；④ 自动化测试同时起两个实例交叉请求，验证读不到对方数据，列入 1b 验收。
  * 明文边界：局域网内流量（会话 cookie、训练内容）为明文，予以接受，前提是仅限家庭局域网；硬规则为不得把该 HTTP 服务直接暴露到公网，要外网访问必须先上 HTTPS（Tailscale，或域名加证书），届时 cookie 自动带 Secure 并引入反代。LLM 地址指向中转的本机或内网地址，不走公网域名。
* **Performance & Latency**：验收 LLM 判定秒~分钟级——提交后界面即时确认态（"教练正在检查，约需 1 分钟"）；验收与发放均异步，接口立即返回；LLM 基础设施失败（超时/限流）时提交滞留 queued、重启后由下一次请求补处理，重试后仍失败记 failed 并保留手动重试路径，不产生计分（错误路径见 Risks 表）；证据存储 = 结构化元数据 SQLite + 大文件本地目录（分层留待真实容量信号）
* **Rollout & Rollback**：阶段 1a 数据 = append-only 账本 + 可修正冲正（第一档语义）；导出迁移包为验收条件，迁移包 = sqlite.backup() 导出的库文件 + 证据目录 + 清单；每日备份用 sqlite.backup()（非文件复制），由对账 job 顺带写入 backups/（保留 7 份滚动）
* **可观测性**：不设内存计数器，指标全部由表 SQL 聚合（计划确认→验收→修正漏斗、验收队列积压、按证据等级动作与拒判数、每职能 LLM 用量、对账成败）；对账结果写 reconcile_runs；结构化 JSON 日志经 logger.ts（trace_id/user_id/段名/风险级）

## Risks & Mitigations（一行一险）

| 风险 | 缓解 | 归属 |
|---|---|---|
| 验收 LLM 误判（冤枉/放水） | 三级拒判 + 申诉转人工（计入人工改判率）+ 异化监测（明显拒判率、人工改判率） | Verification 异化监测 |
| LLM 基础设施失败（超时/限流） | 提交滞留 queued、重试退避、重试后仍失败记 failed 可手动重试；不产生计分；连续失败显式报错 | pipeline/acceptance.ts |
| LLM 中转为单点、HTTP 明文、单价未知 | 战报叙事失败回落模板；1a 自用接受；1b 部署时地址指向中转的本机或内网地址；成本先以 token 计量 | agent/llm.ts · cost.ts |
| SQLite 文件级损坏（append-only 不防此） | 每日对账 job 顺带 sqlite.backup() 备份（7 份滚动）+ 迁移包导出 | reconciler.ts |
| 打卡异化（自述刷分） | 异化监测三指标（自述能量占比、明显拒判率、人工改判率，取近 7 日）；阈值触发界面横幅 | Verification Plan |
| 预置模板库质量不足致 G1 失败 | 模板 ≥10 条验收前人工过一遍；模板编写规则（首日行动 3 分钟内可完成且 AC 全部为 rule 判定；至少 2 个目标行动数不少于 14；冷启动直达）；冷启动验收即模板质量的回归测试 | schema/templates/goals.json |
| 单用户成本失控 | 三层预算硬顶（llm_usage 聚合）+ 逐调用记账 + 沉睡账号零调度 | agent/cost.ts |
| 局域网明文（阶段 1b） | 仅限家庭局域网；不得直接暴露公网；外网访问先上 HTTPS | 部署（阶段 1b） |

--------------------------------------------------------------------------------

## Additional Resources

* [案例对照研究笔记](01-research/02-research-case-review-for-design.md) — 14 个案例对阶段 1a 设计的取舍与修订依据（2026-12-27）
* [concepts_brief.md](../00-idea/00-research/concepts_brief.md) — 构想简报 v2（含 Goldfish 评审 57 条发现 + 2026-11-30 D1/B2 再裁决）
* [01-research-life-play.md](../00-idea/00-research/01-research-life-play.md) — 构想研究（8 条批评 + 延迟反馈三场景）
* [02-research-platform-choice.md](../00-idea/00-research/02-research-platform-choice.md) — 平台选型评估
* [00-comparison.md](../ref-projs/00-comparison.md) — 参考项目对比
* opengame 源码：仓库根 `ref-projs/opengame/`（阶段 2 接入时的 vendored fork 来源）；Studios：`ref-projs/claude-code-game-studios/`（方法论参考）

## Future Improvements

* **阶段 1b**：实例管理脚本（开通、吊销、停用、端口分配）；会话中间件启用与双实例交叉请求验收；推送通道是否做届时再定
* **阶段 2**：对冲包四要素（streak/里程碑/成就面板/独立奖励通道）随凭证档 2 引入；opengame 接入（adapter/防腐层/commit pin）；教练的研究/执行职能与会话上下文（接入外部 agent 工具协议时设计）；约 30 个养成壳模板 Remix 改造；logic.js 六导出契约（tick=天 映射）用于训练规则验证；用户上传凭证（数据档 2）+ 四段安全管线前置评审
* **阶段 3**：第三方数据源 MCP 接入（每源独立 adapter）；WeChat 小游戏交付；多租户深化；商业路线评估
* **后续阶段的设计约束（2026-12-27 案例对照，依据见案例对照研究笔记）**：
  * 连续记录（阶段 2）：与休息日、跳过、延后同时引入；断签只清该记录，不产生任何损失；不绑定任务完成
  * 社交功能：不连坐，他人的漏做不造成我的损失
  * 商业化（阶段 3）：卖增值、不卖解脱；不收紧早期用户的免费权益；不以使用时长为优化目标
  * 提醒（阶段 1b 的推送通道）：优先做成常驻可见，不用制造内疚的措辞
  * 措辞：不做疗效和情绪支持类宣称
  * 阶段 1b 开通：地址与邀请码做成一张卡片或二维码，开通流程按产品的一部分验收
  * 阶段 2 引入游戏壳时做五问评审（见综述"要点 2"）；可晒物优先做成一眼看懂、不泄露内容的成长报告
* **G2 未通过后的候选加项（2026-12-27 裁决，按顺序）**：① 可导出的周成长报告；② 用户自定奖励的心愿单（不需要证据等级）；③ 带休息日与保护手段的连续记录

--------------------------------------------------------------------------------

## Detailed Implementation Plan

### 实施前置决策（评审 Blocker 落地，均已写死）

- **B3 LLM 接入**：新增 `server/agent/llm.ts` 模块——provider 为 OpenAI 兼容中转 `http://magpie.oc.i68.ltd/v1`（当前为 HTTP 明文），模型 `teleai/xing4.1-preview`；配置从仓库外 `~/.config/lifeplay/llm.env` 读取（600；可用环境变量覆盖路径），项目目录内不放 .env，仓库内只留 `llm.env.example`（base_url 与 model 为具体值，key 留空）；结构化输出以 `response_format` 的 json_schema（strict）为主，本地 schema 门二次校验（词表外按管线错误处理）；超时 30s、指数退避重试 ≤2 次；token 计量从响应 usage 字段采集并逐次写 llm_usage（含 reasoning 明细）；输出上限须为推理 token 留余量
- **B4 数据库**：**node:sqlite**（零原生编译依赖，Node ≥22.18 内置；类型剥离与 node:sqlite 在该版本已无需 experimental flag，本机 Node v22.23.3 实测通过）
- **opengame**：1a 不接入（决策记录见 Alternatives C）；`server/adapter/` 目录不建，决策记录注释置于 index.ts 头部

### 目标目录与项目结构（阶段 1a；lifeplay/ 建于仓库根 `/data/home/projs/ai-life-play/lifeplay/`）

```text
lifeplay/
├── package.json                 # 依赖与 scripts（dev/test；Node ≥22.18 无需 experimental flag）
├── tsconfig.json                # tsc --noEmit 检查配置
├── llm.env.example              # LLM_BASE_URL / LLM_MODEL / LLM_API_KEY 字段模板（key 留空；真实文件在 ~/.config/lifeplay/llm.env）
├── eslint.config.mjs            # 管线专属调用限定、语义隔离、append-only 规则；不预留 opengame 规则
├── shared/
│   └── types.ts                 # 前后端共用类型：计划 schema、提交、裁决、状态枚举（前端仅 import type）
├── server/
│   ├── index.ts                 # HTTP 入口、REST 端点表挂载、静态资源同源托管、Host 头校验、决策记录头注释
│   ├── db.ts                    # node:sqlite 连接、12 张表初始 schema、库级 schema 版本迁移、append-only 触发器
│   ├── logger.ts                # 结构化 JSON 日志（trace_id/user_id/段名/风险级）
│   ├── ledger.ts                # append-only 账本（只插入与去重；event_id 由 settler 派生；冲正 API 仅维护用）
│   ├── settler.ts               # 纯函数结算器（计分规则书 v1；派生 event_id）
│   ├── reconciler.ts            # 对账 = 真重放（结果写 reconcile_runs；顺带 sqlite.backup() 备份）
│   ├── pipeline/
│   │   ├── tickets.ts           # 工单：预置目标实例化、自建目标发放（后台生成）、工单状态
│   │   ├── plans.ts             # 计划：plans.schema.json 校验门、INVALID 重试、轻确认激活
│   │   └── acceptance.ts        # 验收：提交登记 → AC 判定 → 裁决落盘 → 拒判闭环 → 结算触发
│   ├── agent/
│   │   ├── coach.ts             # 教练三职能 prompt 装配（发放/验收/诊断）+ 战报叙事；验收无状态
│   │   ├── llm.ts               # LLM 接入层（B3）：OpenAI 兼容 client、json_schema strict、重试、usage 计量与 llm_usage 落库
│   │   ├── verdict.ts           # 裁决校验与落盘（approve/reject/pending；P3 建，LLM 打桩）
│   │   └── cost.ts              # 三层预算硬顶（llm_usage 聚合）与超限降级
│   └── reports.ts               # 每日战报（当日 = 纯代码聚合；昨日叙事由次日首次用户动作触发）
├── web/                         # 指挥室前端：Vue 3（组合式 API）+ TypeScript + Vite；无组件库/状态库/路由库
├── schema/
│   ├── plans.schema.json        # 计划 JSON Schema（管线校验门依据）
│   ├── migrations/              # PRAGMA user_version 递增迁移脚本
│   └── templates/goals.json     # 预置目标模板库（≥10 条；条目含行动与 AC，编写规则见 Verification Plan）
├── tests/
│   ├── ledger.test.ts           # 幂等重放、冲正、append-only 触发器
│   ├── settler.test.ts          # 纯函数性（同输入同输出）、计分规则书 v1
│   ├── reconciler.test.ts       # 真重放、对账失败注入 → 告警三件套
│   ├── acceptance.test.ts       # AC 判定分流、提交状态机、三级拒判、证据打标、失败路径
│   ├── verdict.test.ts          # 词表外拒绝、裁决落盘
│   ├── cost.test.ts             # 三层硬顶与降级、重试计入
│   └── migration.test.ts        # 迁移包导出/导入校验（G6 验收）
└── docs/
    └── enforcement.md           # 强制力分级表（含计分规则书 v1 与版本常量、event_id 派生规则、语义隔离禁令）
```

### 分阶段实施序（每阶段结束处于可构建可测试状态）

| 阶段 | 内容 | 稳定状态验收 |
|---|---|---|
| P1 数据层 | package.json/tsconfig/db.ts/ledger.ts/logger.ts + ledger.test | 建库（12 张表、库级 schema 版本、append-only 触发器）、幂等重放、冲正测试通过；`tsc --noEmit` 通过 |
| P2 结算 | settler.ts/reconciler.ts + 两测试 | 纯函数性、计分规则书 v1、对账真重放注入测试通过 |
| P3 管线 | pipeline/ 三文件 + verdict.ts + plans.schema.json + goals.json + acceptance.test/verdict.test | 三段管线可跑通（LLM 打桩），提交状态机、schema 门与拒判闭环测试通过 |
| P4 agent | coach.ts/llm.ts/cost.ts + cost.test | 接真实 LLM，三职能与战报叙事可用，三层硬顶测试通过 |
| P5 服务面 | index.ts/reports.ts + 端点联调 | REST 端点全通，异步补处理与静态托管 |
| P6 前端 | web/（Vue 3 + Vite） | CUJ1 ≤10 分钟冷启动验收（终点 = 首个行动通过验收并看到能量到账） |
| P7a 功能验收 | migration.test + Verification Plan 的功能项与自动化测试 | G1、G3、G4、G6 通过——即"实施完成" |
| P7b 假设验证 | G2、G5 校准（受日历约束，不阻塞实施完成） | 观察期 60 天内出现连续 14 天；预算、推理开关与阈值校准后冻结 |

### 关键文件说明（全部 19 个）

1. **index.ts**：挂载端点表、同源静态托管（前端只用相对地址）、校验 Host 头并拒绝非 JSON 请求体、启动时校验 llm.env 完整性；头部注释保留 opengame 延迟接入决策记录
2. **db.ts**：node:sqlite 初始化、12 张表初始 schema（见数据模型节）、库级 schema 版本迁移框架（PRAGMA user_version + schema/migrations/）、五张 append-only 表的禁 UPDATE/DELETE 触发器
3. **logger.ts**：结构化 JSON 日志，统一携带 trace_id/user_id/段名/风险级
4. **ledger.ts**：append-only 写入（只插入与去重；event_id 由 settler 派生，重复=返回原事件）、冲正 API（reversal_of + delta 取反 + 原因码；仅维护场景使用）
5. **settler.ts**：纯函数——输入 `{rules_version, submission: {submission_id, ticket_id, task_id, evidence_level}, verdict: {verdict_id, verdict, severity, judge}}`，输出 `{event_id, delta, evidence_level, source}`；按计分规则书 v1 结算并派生 event_id；禁 LLM/网络调用（测试强制）
6. **reconciler.ts**：当日首次用户动作触发；真重放——对每个已落库计分事件用其裁决、提交与事件自带规则版本重跑 settler，比对 event_id 与 delta；结果写 reconcile_runs；不一致→界面横幅+结构化日志+失败记录；顺带 sqlite.backup() 备份（7 份滚动）
7. **pipeline/tickets.ts**：goals.json 读取与校验（含 `daily_load` 枚举）、工单创建（接口立即返回）、发放（预置目标由模板实例化，自建目标经 LLM 产出）、工单状态机
8. **pipeline/plans.ts**：计划过 plans.schema.json 校验门（失败重试 1 次，仍失败=INVALID、工单留 open 可重试一次）、轻确认激活（draft → active）
9. **pipeline/acceptance.ts**：提交登记（行动级、同行动仅一条 queued）、AC 判定（rule/llm）、裁决落盘、提交状态机、三级拒判（轻微=记 reject 但按通过结算 / 明显=修正建议、同行动重交 / 争议=申诉自裁）、连续 3 次明显拒判转宽松验收、证据打标、失败路径、异化监测指标 SQL
10. **agent/coach.ts**：三职能 system prompt 装配（发放/验收/诊断）加战报叙事；**验收职能无状态调用**（固定 prompt 版本+存储事实输入）；诊断由已确认缺口生成训练目标草案（每日不超过 3 次）
11. **agent/llm.ts**：OpenAI 兼容 client（llm.env 配置）、json_schema strict + 本地 schema 门、30s 超时、指数退避 ≤2 次、usage 采集并逐次写 llm_usage
12. **agent/verdict.ts**：裁决校验与落盘（词表 approve/reject/pending，词表外=管线错误；judge/user_id/severity/next_step）；P3 建、LLM 打桩
13. **agent/cost.ts**：三层硬顶（单次/每职能每日/每日总，llm_usage 聚合）、超限降级（发放提示明日、验收排队、战报模板版、诊断跳过）、3 日逾期标记
14. **reports.ts**：当日战报 = 纯代码实时聚合；昨日叙事由次日首次用户动作触发，LLM 仅叙事（不超过 200 字、≤1.5K tokens），失败回落模板
15. **web/**：Vue 3 冷启动（≤10 分钟验收；模板库可按每日投入档位筛选）、任务地图（工单列表与行动）、计划确认面板、提交与验收面板（拒判必配下一步）、收件箱选文件、缺口清单、战报时间线、能量余额（聚合只读、分两档）、现实记录与叙事位（展示 reality_entries 时间线）、系统状态
16. **shared/types.ts**：前后端共用类型（计划 schema、提交、裁决、状态枚举）；前端只做 `import type` 引入
17. **tests/**（7 文件）：见目录树注记；`node --test 'tests/**/*.test.ts'`
18. **schema/**：plans.schema.json（计划校验门）、migrations/（PRAGMA user_version 递增）、goals.json（预置目标模板库，条目含行动与 AC）
19. **docs/enforcement.md**：强制力分级表——计分规则书 v1 与版本常量、event_id 派生规则、结算幂等、verdict 校验门、append-only 触发器、语义隔离禁令、提交状态机、确认版本绑定 = Structured；prompt 语气 = Prompted；文件头部声明优先级——与设计文档或 prompt 冲突时以本文件为准（2026-12-27 案例对照）

### Verification Plan

* **Build**：`tsc --noEmit` 通过；eslint 规则就位（settler 与 ledger.append 仅管线可调、语义隔离、lint 禁止从请求取用户 ID）；阶段 2 接入 opengame 时再加 import 禁令
* **Unit**：`node --test 'tests/**/*.test.ts'`（或 `node --test`；Node ≥22.18 无需 experimental flag；`node --test tests/` 写法不可用）——ledger 幂等重放/冲正/append-only 触发器、settler 纯函数性与计分规则书 v1、verdict 词表外拒绝、AC 判定分流与提交状态机与三级拒判、cost 三层硬顶、对账真重放失败注入→告警三件套；规则变异测试（2026-12-27 案例对照）——计分规则书 v1 的每一条规则各配一个用例，改写该规则后用例必须变红，用来检出"规则没有参与判定、分数只是在表演"的实现（对账重放跑的是同一份代码，查不出这种实现）
* **CUJ 手工验收**：CUJ1 ≤10 分钟（终点 = 首个行动通过验收并看到能量到账）；CUJ2 连续 3 日循环
* **G2 验证（P7b）**：观察期 60 天内出现连续 14 天"当日至少 1 次提交"（被拒、待补充、验收失败的提交都算，仅跳过不算），且 ≥1 个交付物被 AC 验收核对。计算是一条按日聚合 submissions 的 SQL（日子按 users.timezone），P7b 执行，不做界面、不做连续天数展示。示意（`:tz` 为该时区的 UTC 偏移）：

  ```sql
  SELECT date(s.created_at, :tz) AS day, COUNT(*) AS submissions
  FROM submissions s JOIN users u ON u.user_id = s.user_id
  WHERE s.status <> 'skipped'
  GROUP BY day;
  ```

* **模板规则（goals.json 编写，自动校验）**：不少于 10 条；首日行动 3 分钟内可完成，且其 AC 全部为 rule 判定（保证 G1 终点是一次即时、确定的能量到账）；至少 2 个预置目标的行动数不少于 14，这部分目标由发起人本人选定并确认愿意连续做 14 天后再录入（G2 检验的是持续使用，目标不是本人真心想做的事，结果说明不了机制问题）；每条模板标注每日投入档位（`daily_load`：low / mid / high，按单个行动的预计耗时划分——5 分钟内 / 约 15 分钟 / 30 分钟以上，初值），只用于展示和筛选，不参与排期、计分与验收；冷启动首屏直达
* **异化监测验收**：三指标（自述能量占比、明显拒判率、人工改判率，取近 7 日）可由 SQL 聚合导出，不建计数器表；阈值触发横幅流程演练一次（初值参考：自述能量占比 >70%、明显拒判率 >50%；P7b 校准）
* **成本验收（P7b）**：LLM 接入后一周日均用量 ≤ 预算表（校准冻结后）；沉睡账号零调用验证（llm_usage 无记录）
* **迁移验收（G6）**：导出迁移包（sqlite.backup() 库文件 + 证据目录 + 清单）→ 新空库导入 → 计数与哈希一致
* **对账验收（G3）**：注入不一致 → reconcile_runs 记失败 + 界面横幅 + 结构化日志

--------------------------------------------------------------------------------

*Drafted with EGM*
