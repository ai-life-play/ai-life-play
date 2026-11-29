# Claude-Code-Game-Studios：业务流程设计分析

## 1. 双轨制总览

v1.3.0 的核心转向：**"Make me a game"（/prototype）是主路，7 阶段 studio 模式是重轨**（CHANGELOG.md v1.3.0；README.md:316-324）。`modes.rigor` 是分轨器：

- `minimal`（默认）：1 份 brief 即可写代码
- `standard` 起进入 studio 模式：约 8 份设计文档后才写代码
- 分轨依据是作者公开的文档重量实验：minimal 1 份文档 0 分钟 vs standard 30 份文档 58 分钟，盲评中 standard 排最后（README.md:420-434）——**用实验数据决定默认轻量化**

```mermaid
graph LR
    U[用户 brief] --> P{modes.rigor?}
    P -->|minimal| ONE[主路 /prototype<br/>One-shot 0-5]
    P -->|standard+| STU[重轨 7阶段 studio 模式]
    ONE -->|grow| GROWN[Vite+TS 项目<br/>same-seed 回放]
    STU --> REL[Release]
```

## 2. 主路（one-shot）端到端流程

```
用户 brief（一句话）
→ /start 或 /prototype
→ One-shot 1: 读类型芯片表（genres/chipsets.yaml）≤8 个问题
    → design/game-brief.md（保留用户原话：In your words / Look / First minute / Challenge / Keep / Avoid）
→ 用户说 "Build it"
→ One-shot 2: 会话内直接构建 prototypes/<name>/
    （config.js 承载全部可调值；grep 判据：无 emoji 美术、非换皮、非 trivially easy）
→ One-shot 3: 无头浏览器脚本按键（page-shot.sh / one-shot-run.sh）
    → 4 行检查（boot/文本/绘图/冻结）
    → brief 逐行标注 built/missing/broken/not assessed
    → 交接卡 "Not yet played by a person"
→ One-shot 4: 按需追加 tweak panel（one-shot-tune.sh）→ 每次修改 = git tag 检查点
→ One-shot 5: "Keep going" → one-shot-grow.sh grow 成 Vite+TS web 项目
    （vendor-three.sh 备 three.js；git tag grown/<name>）
→ 长期迭代: 一问一 feature，每 feature 后 same-seed replay 比对
    （one-shot-grow.sh replay --as story → story.png vs accepted.png）
```

证据链：prototype/SKILL.md:39-45 路由表 → :60-91 One-shot 1-5 委托 references/one-shot-*.md（19 个文件实存）→ dev-story/SKILL.md:271-295 same-seed 协议。

内置防跑偏规则：同一概念 3 次 PIVOT 必须问沉没成本问题（prototype/SKILL.md:146-149）；prototypes/ 与生产代码双向隔离，PROCEED 后生产代码从零写（:143-144, 161-162）。

## 3. 重轨（studio 7 阶段）端到端流程

| 阶段 | 关键 skill 序列 | 产出工件 |
|---|---|---|
| 1 Concept | /brainstorm（MDA/SDT/Flow/Bartle）→ /setup-engine（钉版本+写 engine-reference）→ /art-bible → /map-systems → gate | design/gdd/game-concept.md 等 |
| 2 Systems Design | /design-system×N → /design-review×N → /review-all-gdds → /consistency-check → gate | 8 节 GDD + entities.yaml |
| 3 Technical Setup | /create-architecture → /architecture-decision×3+（ADR 写入 architecture.yaml）→ /architecture-review（bootstrap tr-registry）→ /create-control-manifest → /ux-design → /test-setup（CI）→ gate | architecture.md + ADR + tr-registry.yaml |
| 4 Pre-Production | /asset-spec → /ux-design×3+ → /ux-review → [/prototype 玩法原型] → /create-epics → /create-stories → /sprint-plan → [/vertical-slice] → gate | EPIC + story 文件 |
| 5 Production | 循环：/sprint-plan → /story-readiness → /dev-story → /code-review（standard+）→ /story-done；辅以 /qa-plan /bug-report /retrospective /scope-check | 代码 + 证据 + 冲刺状态 |
| 6 Polish | /perf-profile → /balance-check → /asset-audit → /playtest-report×3 → /team-polish → /security-audit → /localize → /release-checklist → /write-changelog → gate | 报告类工件 |
| 7 Release | /launch-checklist → [/team-release GO/NO-GO] | 发布判定 |

**阶段推进唯一入口 /gate-check**（gate-check/SKILL.md）：

1. 注入 resolve_config（:10）→ 2. 无参时探测当前阶段并必须确认（:83-93）→ 3. 只读目标门一个 references/gate-*.md（:99-113 "never load the others"）→ 4. artifact-check.sh 按 workflow-catalog 的 glob/pattern 判定（yaml:4-11 定义 glob/pattern/min_count/any_of 语义）→ 5. review_mode 决定导演面板宽度：solo 不 spawn、lean 仅 PHASE-GATE、full 四导演并行 → 6. 导演读 gate 定义返回首行 verdict token（producer.md:108-129，各门词表互不通用）→ 7. **PASS（或用户显式接受 CONCERNS 风险）才 set-stage.sh 双写 project.stage 与 stage.txt**（gate-check/SKILL.md:35）；FAIL/NOT ASSESSED 永不推进（workflow-catalog.yaml:17-18）；**门不代写**："Never auto-fix… Creating files to manufacture a PASS defeats the gate's purpose"（gate-check/SKILL.md:149-152）

## 4. 核心工作流细读：Story 生产闭环

`/create-stories → /dev-story → /story-done`，**story 文件是三阶段间唯一契约**。

### 4.1 /create-stories

读 EPIC + GDD + ADR（ADR 状态由 adr-status.sh 判定，Proposed/Deprecated/Superseded 即停）→ 按 `story_granularity` 切 AC → 产出 `production/epics/<slug>/story-NNN-<slug>.md`。story 模板 schema（templates/story.md:1-70）：Epic/Status/Layer/Type/Estimate/Manifest Version/Last Updated 头 + GDD/TR-ID 引用 + **ADR Decision Summary 内联**（"This is what the programmer reads instead of the ADR"）+ Acceptance Criteria + Out of Scope + Files + QA Test Cases。

### 4.2 /dev-story（7 Phase，365 行）

1. **Phase 1 状态恢复**：从 active.md CHECKPOINT 恢复，或 story-facts.sh 列 TODO（:49-57）——状态文件驱动续作
2. **Phase 2 可启动检查**：full 档 TR registry 缺失即停（:71-74）、ADR 版本戳比对（:87-95）、依赖 story 非 COMPLETE 三选项（:101-109）
3. **Phase 3 置态**：征询后 md-section.sh set-field `Status: In Progress` + 同步 sprint-status.yaml（:114-127）
4. **Phase 4 路由**：按 Type/Layer 路由程序员 agent（:135-142）+ 按 project.yaml specialists 路由引擎专家（:144-153）
5. **Phase 5 发简报**：六个 Source（story/TR registry 现查/ADR 内联摘要/manifest 本层规则/naming/perf_budgets/测试路径）+"Say what the brief leaves out"（:197-200）——被省略的输入必须向双方声明，防 agent 脑补
6. **Phase 6 结果核验**：agent 未完成=INCOMPLETE；**报告声称的文件必须实存**（"a file the agent's report names that is not on disk is a failed step"，:215-218）；引擎 parse check（Godot headless / npm run smoke，:228-250）；**运行并看**（Run result: OBSERVED + 截图哈希留证，:252-269）；grown 游戏 same-seed replay（:271-295）
7. **Phase 7 关闭**：`Run result:` / `Same-seed run:` 单行协议 + session-state.sh checkpoint 写 active.md（:302-365）

### 4.3 /story-done

逐 AC 对证据（测试存在性/截图/哈希）→ 偏差报告（GDD/ADR/Own calls 三类，AI 自行决定项由用户逐条 keep/change）→ 询问后置 Complete + Completion Notes + EPIC.md 行更新。

## 5. 交接机制总结

**文件即接口**是整个流程设计的主旋律：

| 交接边界 | 机制 |
|---|---|
| skill → skill | `Run result:` / `Same-seed run:` / verdict token（输出首行）等单行机器可读协议 |
| 阶段 → 阶段 | gate-check PASS 才双写 stage；artifact glob 判完成 |
| 会话 → 会话 | active.md CHECKPOINT 区（≤25 行，覆盖不追加）+ story 文件 Status 行 |
| 主会话 → 子代理 | Brief 压缩 + 返回契约（路径 + ≤5 要点 + BLOCKED/CONCERNS） |
| 设计 → 实现 | TR-ID 链：GDD → tr-registry.yaml → story → 代码（"Its requirement text is the source of truth, not text quoted in the story"，dev-story:163-166） |
| ADR 变更 → 在制 story | ADR 版本戳比对（dev-story:87-95） |

> 完整证据清单见分析底稿：`.agents-temp/ref-analysis/claude-code-game-studios.md`
