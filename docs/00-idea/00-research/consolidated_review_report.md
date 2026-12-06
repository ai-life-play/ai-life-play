# LifePlay 设计文档评审汇总报告（consolidated_review_report.md）

> **✅ 修订状态（2026-11-30）**：用户已裁决 B1（对冲包显式 descope 后移阶段 2，brief D1 已修订）与 B2（1a 不接入 opengame）。四 Blocker 与全部 Major/Nit 已按本报告完成修订：brief 与 lifeplay-design.md 已更新（含术语分级、event_id 派生规则、LLM 接入层 llm.ts、node:sqlite 写死、REST 端点表、分阶段实施序、Risks 章节、验收无状态化、G2/异化监测操作化、全 17 文件说明）。
>
> **✅ Stage 9 放行门复审（2026-11-30）：PASS**——12 项核销全部通过，无新增 Blocker/Major/Nit，残余仅剩文档显式跟踪的 Open Questions（Q1/Q2/Q3/Q4/Q6）。设计文档放行，可进入实施（起点 P1 数据层）。复审报告见 `.agents-temp/egm/review-lifepay/implementation_readiness_rereport.md`。



- **评审对象**：[docs/01-scheme/lifeplay-design.md](../01-scheme/lifeplay-design.md)（313 行）
- **评审模式**：全量五阶段（EGM Goldfish，Stage 5→6→7→8→9）
- **日期**：2026-11-30
- **阶段报告底稿**：`.agents-temp/egm/review-lifepay/`（zoom_out / comprehension / critic / intermediate_zoom_out / implementation_readiness 五份）
- **统计**：原始发现 62 条 → 去重合并 **4 Blocker / 15 Major（8 主题组）/ 14 Nit（3 主题组）**
- **方法披露**：部分阶段因环境无嵌套子代理由 synthesizer 以顺序独立视角替代（已在各报告中显式声明）；Stage 9 为真正 fresh-context 并行执行

---

## 一、 🔴 Blocker（4 条——修复前不得进入实施）

### B1. 场景 A 对冲包"宣称已强制"但设计无落点（streak 缺席） ⚠️ 需用户再裁决
- **来源**：Stage 5 Blocker-1 + Stage 6 M10 + Stage 7 Major-6 + Stage 9 Major-11（**四阶段独立命中，最强信号**）
- **问题**：设计文档 L176 声称"强制对冲包（证据等级计分/拒判闭环/streak 绑定低门槛行为/两级验收）"，但 streak/断签保护、里程碑事件、成就面板、叙事型用户独立奖励通道四要素在数据模型（八表）、CUJ、管线、文件清单、测试计划中**零落点**；成就表述还在 L111（在范围内）与 L166（暗示后置）间自相矛盾。对冲包是用户裁决双场景进 MVP 的交换条件——缺失即违反裁决契约。
- **附带张力**：streak 锚点="查看战报"，但战报为定时调用且 1a 无推送通道，"查看战报"行为无法独立于"提交任务"发生，锚点落空。
- **修复路径（二选一，需裁决）**：
  - ① 补最小设计：users 表加 streak/宽限字段 + 里程碑=结算器硬编码事件类型 + 成就面板=列表只读端点 + 低价值通道=none 档独立小上限奖励规则 + 查看战报触发零 LLM 模板渲染
  - ② 显式 descope：Non-Goals 增"对冲包四要素后移至阶段 2"条目 + 同步修订 brief D1 范围声明（ZoomOut 告诫：优先此路径，避免在密集 MVP 上再扩四项功能）

### B2. opengame 在 1a 零调用方，防腐基础设施属预付成本 ⚠️ 需用户再裁决
- **来源**：Stage 6 B1 + Stage 8 新增-5（YAGNI 深化）
- **问题**：工单/计划/验收/结算/战报/诊断全部由 coach agent 与服务层完成，**没有任何功能调用 opengame**——但文档为它建了全套结构：adapter 模块、vendored fork、commit pin、stdio MCP spawn、schema 快照校验、自定义 lint 规则（在强制一个不存在的边界）。且"opengame 是什么"全文无一句定义，零背景读者无法理解架构图。
- **修复路径（二选一，需裁决）**：
  - ① **1a 显式降级为"不接入 opengame"**（推荐）：删除 adapter/lint/fork 相关条目，留一页决策记录说明阶段 2 引入游戏壳时再建——这是全文最大的一块可删减量
  - ② 保留但必须回答"1a 哪个功能调用它"（候选答案：无）

### B3. LLM 接入层完全未定义
- **来源**：Stage 9 Blocker 1 + Stage 6 M6
- **问题**：全文无 provider/SDK/模型名/密钥来源/重试策略；文件树无 LLM client 模块、无配置文件；成本验收要求"接入真实 LLM 后一周"但接入方案无处可读。
- **修复**：新增 `server/agent/llm.ts` 文件条目（provider 与模型名写死、密钥读取 env/config、超时/重试、token 计量接口）；或在 adapter/opengame.ts 声明走 model-gateway 并给出证据。

### B4. 数据库依赖二选一留给实施者
- **来源**：Stage 9 Blocker 2
- **问题**："node:sqlite 或 better-sqlite3"留白。node:sqlite 在 Node 22 需 `--experimental-sqlite` flag；better-sqlite3 是原生编译依赖。API 差异影响整个数据层。
- **修复**：择一写死（零原生依赖路线→node:sqlite+flag；否则 better-sqlite3 进 package.json），删除"或"。

---

## 二、 🟡 Major（15 条，按主题组归并）

### 主题组 M-A：1a 边界自洽性（4 条，一次修订可全清）
| # | 问题 | 来源 | 修复 |
|---|---|---|---|
| A1 | "数据档/凭证档/证据档"三术语混用且均未定义；"数据档 2 立项前置评审条件"挂在未定义分级上 | S6-M1+S7-M2 | 术语定义段：数据档（外部操作风险分级）与凭证档/证据等级（计分证据强度）为正交概念，各给 1/2/3 档定义 |
| A2 | Overview"真实生活事务经审批管线执行" vs Non-Goals"1a 无外部操作"；CUJ4/架构图"审批面板"对象不明 | S6-M2 | Overview 措辞改为终局描述或删；明确 1a/1b 审批对象=计划轻确认 |
| A3 | plans.approval 绑定"预演轨迹哈希"，但预演在 1a 不存在 | S5-M2+S6-M3+S7-M4（三阶段命中） | 1a 绑定收窄为 content_hash（+AC checklist 哈希），注明预演哈希随数据档 2 扩展 |
| A4 | 证据等级在"数据档 1=纯自述"下矛盾（file 档、evidence_files 表、"上传了文件"检查示例、"大文件冷存"） | S6-M4 + S8 收窄修正 | **注意 S8 修正**：agent 交付物的 file 档在 1a 可达（CUJ3 文件即凭证），不可误删；矛盾仅限"用户上传"维度——措辞改为"1a 证据来源=自述+agent 交付物存档，用户上传留阶段 2" |

### 主题组 M-B：结算与账本确定性（3 条，G3 根基）
| # | 问题 | 来源 | 修复 |
|---|---|---|---|
| B-1 | event_id 生成规则未定义（确定性哈希/UUID/客户端提交，三种语义完全不同） | S6-M9+S7-M7+S9-M7（三阶段命中） | 写死：event_id = hash(ticket_id, 任务标识, verdict_ref, 结算规则版本)；重复到达=吞掉并返回原事件 |
| B-2 | append-only 账本面未定义（plans.approval、gap_list.status 显然可变；CUJ2"所有状态变更"措辞更绝对） | S5-M5 + S8 补充 | 一句话定界："append-only 面 = score_events + verdicts（+冲正事件）；plans/gap_list/daily_reports 为工作态表"；CUJ2 措辞收口 |
| B-3 | 幂等依赖、语义隔离不变量、强制力分级三处未结构化 | S5-M3 | 语义隔离加入 enforcement.md 强制清单 + 显式记录"1a 无互写对象，隔离平凡满足，现实字段位阶段 2 预留" |

### 主题组 M-C：接口与计划完备性（5 条，Stage 9 零决策规则失败主因）
| # | 问题 | 来源 |
|---|---|---|
| C1 | 核心接口签名未定义（settler 输入输出/冲正事件结构/verdict 词表值集/AC 条目类型枚举） | S9-M1 |
| C2 | REST API 面未定义（端点表/静态资源服务方式） | S9-M2 |
| C3 | plans JSON schema 与 goals.json 格式未定义且不在文件清单 | S9-M3 |
| C4 | 关键文件说明仅 7/17；无实施阶段划分与检查点 | S9-M4/M5 |
| C5 | 工具链文件缺失（package.json/tsconfig/lint 配置/lint 规则实现/lifepay 仓库位置） | S9-M9 |

### 主题组 M-D：验收与目标可执行性（3 条，各一句话可修）
| # | 问题 | 来源 | 修复 |
|---|---|---|---|
| D1 | G2"日常使用"无操作化定义；"真实交付物"归属不明 | S8 新增-3 | "当日 ≥1 个 score_events 记录视为使用" |
| D2 | "打卡异化监测"被承诺纳入 1a 验收但 Verification Plan 无条款无阈值 | S8 新增-2 | 增一条验收 + 一行阈值（如自述占比>70% 或连续拒判率>50% 人工复核） |
| D3 | 对账告警无接收通道、调度时点未定义 | S8 新增-4 | "对账在当日首次用户动作时执行；不一致=界面横幅+结构化日志+失败计数器" |

### 主题组 M-E：结构与流程缺口（3 条）
| # | 问题 | 来源 | 修复 |
|---|---|---|---|
| E1 | 缺 Risks & Mitigations 章节（须一行一险，勿孵化新机制） | S7-M1 + S8 补充（LLM 基础设施失败路径） | 新章节汇总：验收 LLM 误判/基础设施失败、SQLite 损坏（缓解=定期文件复制+迁移包导出）、模板库质量、G1 失败风险 |
| E2 | 验收职能"共享会话上下文"与 verdict 五元组自足性冲突（发放者自验自证偏差） | S8 新增-1 | 验收职能改无状态调用（固定 prompt 版本+存储事实输入）；会话上下文仅留发放/研究职能 |
| E3 | agent 失败路径未定义（brief Key Decision 7 缺席）；1b 认证/授权论述缺失；CUJ3 外部搜集 vs 注入防线阶段 3 矛盾 | S5-M4 / S7-M8 / S6-M11 | 失败→复用拒判闭环状态机+注明 1a 无真实损害子边界；1b 认证进 Open Questions；CUJ3 加"第三方内容仅作数据不进指令通道+人工验收兜底"一句 |

---

## 三、 🟢 Nit（14 条，3 主题组，随 Major 修订顺手清）

**符号与术语组**：N 一符两义（N_days/K_rejects）｜四职能两套枚举统一｜工单=任务内外名映射｜"断签"定义｜source [auto|manual] 语义（事实层/陈述层）｜"Blocker 告警"改名"严重告警（CRITICAL）"｜LifePlay/lifepay 命名说明｜"人话状态文案"改书面语｜中英文标题统一

**数据模型组**：plans 缺 status 列（INVALID 落点）｜schema_version 表级 vs 列级双机制矛盾｜evidence_ref 承载映射注明｜证据等级枚举↔文案词映射声明｜对账快照对象说明

**实现细节组**：node --test 补 --experimental-strip-types、Node ≥22.18｜settler/reconciler 测试归属｜成本基准"校准后冻结"｜"占视觉主导"可判定化｜"注册检查函数"改"检查函数映射"｜现实层叙事位成本归属｜"待明日"队列排空边界（>3 日逾期标记）｜vendored fork 落点（复用 ref-projs/opengame 锁 commit 或内嵌副本）与 docs/ref-projs 路径歧义统一｜Problem 承诺与 1a 可检验范围错位声明｜EGM 评审黑话注解｜evidence_files 表注明为交付物存档｜"大文件冷存"降格｜跨文档引用锚点｜"Rejected by author"措辞精简

---

## 四、追溯矩阵（原始发现 → 行动项）

| 行动项 | Stage 5 | Stage 6 | Stage 7 | Stage 8 | Stage 9 |
|---|---|---|---|---|---|
| **B1 对冲包落点** | Blocker-1, Major-6 | M10 | Major-6 | （确认） | Major-11 |
| **B2 opengame 角色** | — | B1 | — | 新增-5 | Major-10（部分） |
| **B3 LLM 接入** | — | M6 | — | — | Blocker 1 |
| **B4 数据库依赖** | — | — | — | — | Blocker 2 |
| **M-A1 术语体系** | — | M1 | Major-2 | — | — |
| **M-A2 1a 审批边界** | — | M2 | — | （确认） | — |
| **M-A3 预演哈希** | Major-2 | M3 | Major-4 | — | — |
| **M-A4 证据等级矛盾** | — | M4 | — | 收窄修正 | — |
| **M-B1 event_id 规则** | Major-5（部分） | M9 | Major-7 | — | Major 7 |
| **M-B2 账本面定界** | Major-5 | N8 | — | （CUJ2 补充） | — |
| **M-C 组** | Nit-3 | — | — | — | Major 1/2/3/4/5/9/10 |
| **M-D 组** | — | — | — | 新增-2/3/4 | Nit-3 |
| **M-E 组** | Major-3/4 | M11 | Major-1/8 | 新增-1 | — |

## 五、建议修复顺序

1. **用户裁决 B1/B2**（对冲包四要素进 1a 还是 descope；opengame 1a 接入还是降级）——两个都是范围裁决，其余修订依赖它们
2. **同批自洽性修订**：B3/B4 写死 + M-A 组（一次编辑清四条）+ M-B 组（G3 根基）+ M-D 组（各一句话）
3. **结构补齐**：M-C 组（接口签名/端点表/schema 文件/阶段划分/工具链）+ M-E 组
4. **Nit 随前三批顺手清**
5. 修订完成后**重跑 Stage 9**（实施就绪度检验，当前判定"未通过零决策规则"）作为放行门
