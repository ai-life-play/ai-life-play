# Claude-Code-Game-Studios：数据结构设计分析

本项目无数据库——**"以文件为数据库"**：YAML registry 做结构化注册表，markdown 文件做文档与状态，命名约定做键。所有"表结构"是文件格式契约。

## 1. project.yaml schema（权威定义在 effects-map.md，2579 行按 key 分节）

```yaml
schema_version: 1
framework: {version: 1.3.0, last_upgraded: date}   # 模板升级戳
project: {stage: Concept..Release, goal: jam|learn|hobby|portfolio|sell|early_access|publisher|mobile|other}
modes:
  rigor: minimal|standard|full      # 旋钮之首，扩展开 6 个下级
  automation: collaborative|guided|autonomous
  automation_always_ask: [...类别]
  review_mode: full|lean|solo       # rigor 扩展项，个人可覆写
  workflow: minimal|standard|full   # GDD 必需节数
  story_granularity: coarse|balanced|fine
docs: {density: terse|standard|thorough}
qa: {level: minimal|standard|full, coverage_minimum: N}
testing: {framework: ..., strict: {logic,integration,visual,ui,config: bool}}
team: {size: individual|small|studio}
engine: {name: Web|Godot|Unity|Unreal, code_root, test_root}
naming: {...}; performance: {...}; perf_budgets: {...}
specialists: {code, shader, ui, primary}
system_overrides: {<system>: {workflow, qa.level...}}   # 单系统拉高门槛
workflow_overrides: {...}
```

关键规则：six knobs（review_mode/workflow/docs.density/qa.level/story_granularity/team.size）禁入模板态 project.yaml（project.yaml:17-22）；枚举校验由 yaml-helper.sh `validate_yaml_enum` / `resolve_setting` 执行（project-settings/SKILL.md:9）。

## 2. 工件文件布局（运行时目录契约）

```
design/
  game-brief.md                          # 主路唯一设计记录
  gdd/<system-slug>.md                   # 8 节 GDD（Overview/Player Fantasy/Detailed Rules/
                                         #   Formulas/Edge Cases/Dependencies/Tuning Knobs/
                                         #   Acceptance Criteria）
  gdd/systems-index.md                   # 系统索引
  art/art-bible.md
  accessibility-requirements.md          # 路径被 4 处检查硬编码，禁移动（design/CLAUDE.md:48-56）
  ux/<screen>.md; ux/interaction-patterns.md
  assets/entity-inventory.md; asset-manifest.md
  registry/entities.yaml                 # 跨 GDD 事实注册表
docs/
  architecture/architecture.md; adr-NNNN-*.md(≥3); control-manifest.md;
    architecture-review-*.md; tr-registry.yaml
  registry/architecture.yaml             # 架构立场注册表
  engine-reference/<engine>/*.md         # 48 个防幻觉参考
production/
  epics/<epic-slug>/EPIC.md; story-NNN-<slug>.md; epics/index.md
  sprints/sprint-*.md; sprint-status.yaml
  qa/evidence/<story-slug>/{*.png, stamp.txt}
  qa/playtests/*.md(≥3); qa/bugs/BUG-NNNN.md
  security/security-audit-*.md; gate-checks/
  session-state/active.md; session-logs/; stage.txt; review-mode.txt(legacy)
src/                                     # 生产代码（重轨，PROCEED 后从零写）
prototypes/<name>/{index.html, config.js, REPORT.md}
  prototypes/<name>-concept/REPORT.md; prototypes/<name>-vertical-slice/REPORT.md
studio-tests/                            # 框架自测（catalog.yaml + rubric + 124 spec）
```

## 3. registry 文件格式（grep 优先的布局契约）

三个 registry（entities.yaml / architecture.yaml / tr-registry.yaml）采用**牺牲 YAML 自由度换 grep 可靠性**的固定布局："列 0 的 section key + 列 2 的块列表项 + 两列缩进字段"，任何其他形状被 registry.sh 报 "unsupported layout"（entities.yaml:44-48）。

entities.yaml 条目结构（sections: entities|items|formulas|constants）：

```yaml
- name: <实体名>
  status: active|deprecated        # 只增不删；弃用改 status 不删行
  source: <GDD 文件名>
  referenced_by: [<story/代码路径>...]
  attributes: {<属性>: <值>}
  added: <date>
  revised: [<date>: <旧值注释>]    # 值变必留痕
```

## 4. story 文件 schema（templates/story.md:1-70）

```markdown
# story-NNN-<slug>.md
Epic: <epic-slug>
Status: Ready|Blocked|In Progress|Complete     ← 首部 Status 行即状态机
Layer: <code|assets|source|...>
Type: <feature|bug|chore|...>
Estimate: ...
Manifest Version: ...
Last Updated: ...

## 引用
- GDD: <文件名>            ← 依赖 GDD 文件名
- TR-ID: <TR-NNN>          ← 可追溯链入口
- ADR Decision Summary: <内联摘要>  ← "programmer reads this instead of the ADR"
- Depends on: <story 路径>
## Acceptance Criteria
- [ ] AC-1 ...
## Out of Scope
## Files
## QA Test Cases
```

## 5. active.md 双区状态模型（跨会话记忆）

```markdown
<!-- production/session-state/active.md -->
## STATUS（机器读，statusline.sh 解析）
context: NN% | model: ... | stage: ... | epic: ...

## CHECKPOINT（模型读，≤25 行，覆盖不追加）
- 当前 story / 下一步 / 阻塞项
```

设计论证（context-management.md:35-39）：CHECKPOINT 覆盖而非追加，解决 append-only 状态文件被多方读取不同切片的经典问题；叙事区超 200 行滚动到 session-logs/（rotate-session-state.sh）。

## 6. 实体关联图

```mermaid
graph LR
    User -->|brief| Proto[prototype one-shot]
    Proto -->|grow| Game[src/ web 项目]
    ConceptDoc[game-concept.md] --> SystemsMap[systems-index.md]
    SystemsMap --> GDD[per-system GDD]
    GDD --> Entities[(entities.yaml)]
    GDD -->|TR-id| TRReg[(tr-registry.yaml)]
    GDD --> ADR[ADR-NNNN]
    ADR --> ArchReg[(architecture.yaml)]
    ADR --> ArchDoc[architecture.md]
    ArchDoc --> ADRs[adr-*.md] --> Manifest[control-manifest.md]
    GDD & ADR & Manifest --> Epic[EPIC.md]
    Epic --> Story[story-NNN.md]
    Story --> Code[src/ Assets/ Source/]
    Story --> Evidence[qa/evidence/ 截图+stamp.txt]
    Story --> Sprint[sprint-status.yaml]
    Story --> Active[active.md CHECKPOINT]
    Active -->|resume| DevStory[/dev-story/]
    GateCheck --> Stage[(project.stage + stage.txt)]
    Stage --> NextStep[/next-step + workflow-catalog/]
```

**story 是汇聚点实体**：引用 GDD 文件名、TR-ID、ADR id + 版本戳、依赖 story 路径、测试路径、代码根。**TR-ID 是可追溯主键链**：GDD → tr-registry.yaml → story → 代码（dev-story:163-166 "Its requirement text is the source of truth, not text quoted in the story"）。**ADR 版本戳**防 ADR 修改后在制 story 失配（dev-story:87-95）。

## 7. 数据层评价

**优点**：
- 文件即数据库 + 命名即键：零基础设施、git 天然版本化、人可读可 diff
- grep-first 布局契约：registry 固定形状换取脚本解析可靠性，"unsupported layout" 显式报错
- 状态源唯一真源 + 双写显式标注优先级（yaml 覆盖 txt）
- 只增不删 + revised 留痕的注册表演进规则，天然审计友好
- 双区 active.md 解决 LLM 会话无常性这一第一性问题

**局限**：
- 无事务/并发控制：多会话并行写同一 registry/active.md 会互踩（项目以"单会话为主"回避）
- 文本协议（`Run result:` 单行、verdict token、Status 行）靠提示词维持格式，无 schema 校验器兜底
- legacy 双写（stage.txt、technical-preferences.md、review-mode.txt）是版本演进的旧账，靠优先级链收敛而非物理删除

> 完整证据清单见分析底稿：`.agents-temp/ref-analysis/claude-code-game-studios.md`
