# Claude-Code-Game-Studios：系统架构设计分析

## 1. 架构一句话

**以 markdown 为字节码、以文件为数据库、以 hook 脚本为约束层的分层"提示词操作系统"**：根 CLAUDE.md 做内核总控，agents 做 AOP 式专家切面，skills 做事务流程，project.yaml + 三个 registry + active.md 做外存状态，hooks 与 52 个 helper 脚本做确定性守卫。

## 2. 分层架构

```
┌─ 内核层 ─────────────────────────────────────────────┐
│ CLAUDE.md（3.4KB 克制总控）                           │
│   ├─ 技术栈占位 [CHOOSE:...]（由 /setup-engine 回填） │
│   ├─ 3 个 @import：directory-structure /             │
│   │   coordination-rules / coding-standards          │
│   └─ 协作协议 + 写前必问 + 3 个写豁免                │
├─ 配置层 ─────────────────────────────────────────────┐
│ project.yaml（团队配置单一真源，模板态无 modes 块）   │
│ project.local.yaml（个人覆写，gitignored）           │
│ effects-map.md（2579 行权威 schema，按节 grep 读取）  │
│ yaml-helper.sh resolve_config（`` !`cmd` `` 注入式解析）│
├─ 流程层 ─────────────────────────────────────────────┐
│ skills/ 78 个（75 真 + 3 旧名重定向）                 │
│   ├─ `` !`cmd` `` 注入 resolve_config 后才被模型读取  │
│   ├─ workflow-catalog.yaml：7 阶段 + minimal 路径     │
│   └─ team-* 编排 skill（9 个）→ Agent tool           │
├─ 专家层 ─────────────────────────────────────────────┐
│ agents/ 49 个（3 opus / 16 sonnet / 30 inherit）     │
│ director-gates/ 28 个（CD/TD/PR/AD/LP/QL/ND 前缀）   │
├─ 约束层 ─────────────────────────────────────────────┐
│ hooks/ 15 事件（settings.json:178-321 接线）          │
│ scripts/ 52 个 helper（纪律：只输出观察，不下结论）   │
│ rules/ 14 个（paths: frontmatter 路径作用域）         │
├─ 状态层（运行时生成）────────────────────────────────┤
│ production/session-state/active.md（STATUS+CHECKPOINT）│
│ project.stage + production/stage.txt（阶段双写）     │
│ design/registry/entities.yaml 等 3 个 registry       │
│ story-*.md（Status 行即状态机）+ sprint-status.yaml  │
└─ 自测层 ─────────────────────────────────────────────┐
  studio-tests/（catalog.yaml 1232 行 + rubric + 124 spec│
  + /skill-test：LLM 判读式，"none runs the skill"）    │
```

## 3. 工作室层级镜像（49 agent 如何"像真实工作室"）

三层组织（README.md:341-358）：

- **Tier 1 Directors（4）**：creative-director、technical-director、producer、art-director（3 opus）
- **Tier 2 Leads（8）**：game-designer、lead-programmer、art-director、audio-director、narrative-director、qa-lead、release-manager、localization-lead（sonnet）
- **Tier 3 Specialists（37）**：6 类程序员 + 系统/关卡/经济设计 + 技术美术/音效/作家/UX + 性能/DevOps/安全/QA/live-ops + 15 引擎专家（godot×5 / unity×5 / unreal×5，inherit）

"层级"由三个机制表达（无运行时引擎）：

1. **Delegation Map 提示词**：如 producer.md:152-165 声明协调范围与上浮目标
2. **Director Gate 机制**：28 个 gate 定义文件（固定四元组 Trigger/Context/Prompt/Verdicts，cd-phase-gate.md:1-40）；调用方 skill 不读 gate 文件、把路径交给 agent 自读（director-gates.md:7-9）
3. **coordination-rules.md**：垂直委派/横向咨询/冲突上浮/变更传播/域边界（:1-21）

## 4. 协调系统运作机制

核心事实：Claude Code 的 subagent 是主会话用 Agent tool 同步 spawn 的，**team-* skill 就是编排提示词**。team-combat/SKILL.md:89-116 展示完整编排语法：

- `subagent_type: game-designer` 逐个 spawn（:91-98）
- **Brief 压缩纪律**："Brief each agent — do not dump context… never a file path for a document you have already read"（:100）
- **返回契约**："Write your full output to `[path]`… Return only (1) the path, (2) ≤5-bullet summary, (3) BLOCKED/CONCERNS"（:102）——防止子代理把读过的文档回流进主会话
- **写授权边界**：子代理只对编排者命名路径有免问写权（bounded exception）
- **team.size 收缩语义**：individual 档下 7 人名单收缩为 1-2 人，且"Announce the active set before Phase 1 — never let the collapse be silent"（:55-78）——被裁剪的流程必须显式声明

多会话协调（Agent Teams）降级为实验性按需文档（agent-teams.md:1-8，需 `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1`）。

## 5. 关键设计机制

### 5.1 大文档按需读取，而非 import

- technical-preferences.md 是 legacy fallback 不导入（CLAUDE.md:26-33）
- 2579 行 effects-map.md 头部第一条即 "READ ONE SECTION, NEVER THIS WHOLE FILE"，连引用格式都规定为 `Grep pattern="^## modes.review_mode" -A 40`（effects-map.md:1-17）
- 目录级 CLAUDE.md（design/、src/、studio-tests/）做局部规范，且显式声明与其他位置的重复规则以保持互认（design/CLAUDE.md:20-25）

### 5.2 注入式配置解析（结构性防错）

每个 skill body 顶部注入 `` !`bash yaml-helper.sh resolve_config --keys ...` ``，配置值在模型读 skill 前已内联（config-resolution.md:9-22）；allowed-tools 必须精确预授权该命令，否则**整个 skill 调用 abort**（:24-40 四种失败形态表）——把"skill 读错配置"变成结构性不可能。

### 5.3 确定性/判断性分离

52 个 helper 脚本统一纪律 "EMITS OBSERVATIONS, NOT A VERDICT"（story-facts.sh:7-9、project-state.sh:11-13、skill-lint.sh:6-9 三处一致引用 CLAUDE.md:64-70）：脚本输出事实观察，模式/档位判断留给掌握上下文的 skill——规避"脚本不知道 per-system override 而误判"。

### 5.4 verdict 词表隔离的机器可读协议

每个 gate 定义文件的 Verdicts 行列举唯一合法词，"word from another gate's list is a wrong answer"（producer.md:118-129）；review 类固定 APPROVED/NEEDS REVISION/MAJOR REVISION NEEDED/NOT ASSESSED（quality-rubric.md R3）；NOT ASSESSED = 输入未给时显式声明而非默默通过（"a missing artifact is a finding, not a missing input"，producer.md:113-117）。

## 6. 架构关系图

```mermaid
graph TD
    subgraph 内核层
        CL[CLAUDE.md 总控] --> CR[coordination-rules 7条]
        CL --> CS[coding-standards]
        CL --> DS[directory-structure]
    end
    subgraph 配置层
        PY[project.yaml 真源] --> PYL[project.local.yaml 覆写]
        PY --> EM[effects-map 2579行 schema]
        YH[yaml-helper.sh resolve_config] --> PY
    end
    subgraph 流程层
        SK[skills 78个] -->|注入| YH
        SK --> WC[workflow-catalog 7阶段]
        SK --> AG[Agent tool]
        TSK[team-* 编排 9个] --> AG
    end
    subgraph 专家层
        AG --> A49[agents 49个 3opus/16sonnet/30inherit]
        AG --> DG[director-gates 28个]
    end
    subgraph 约束层
        HJ[hooks 15事件] --> SET[settings.json]
        SC[scripts 52个 只输出观察] --> SK
        RU[rules 14个 paths作用域] --> HJ
    end
    subgraph 状态层
        AM[active.md 双区]
        STG[stage 双写 project.stage+stage.txt]
        REG[3个 registry]
        SST[story-*.md + sprint-status.yaml]
    end
    SK -->|读写| SST
    SK -->|checkpoint| AM
    GATE[gate-check] -->|PASS才写| STG
    SK -->|grep-first| REG
    STST[studio-tests] -.->|测提示词本身| SK
```

## 7. 架构优点与风险

**优点**（详见业务规则与数据结构篇的引用）：

1. "文件是记忆，不是对话"——LLM 会话无常性被当作第一设计约束
2. 确定性/判断性分离纪律，避免脚本误判
3. 注入即授权的配置解析，结构性防错
4. verdict 词表协议，跨 skill 机器可读
5. 对提示词漂移的自觉防御（"enforced but never surfaced ≈ never enforced"）
6. 诚实的产品边界声明与完整升级工程（UPGRADING.md 1871 行）

**风险**：

1. 一致性靠提示词纪律：validate-write 类 hook 全部 "Warns, never blocks"，模型违规无第二道防线
2. 提示词体积与维护成本高（dev-story 365 行、effects-map 2579 行、UPGRADING 1871 行）；跨 skill 文本协议（`Run result:` 单行）无回归测试兜底
3. 框架自测停留在静态判读层（catalog.yaml last_* 全空），行为正确性依赖"真跑一遍"但框架不提供
4. legacy 双写冗余：stage/stage.txt、project.yaml/technical-preferences.md、review-mode.txt
5. token 经济：standard 档"30 份文档 58 分钟"（作者自测），minimal 成为默认的原因
6. Windows 依赖面：15 个 hook 全 bash，除 staged-JSON commit 外全 fail-open

> 完整证据清单见分析底稿：`.agents-temp/ref-analysis/claude-code-game-studios.md`
