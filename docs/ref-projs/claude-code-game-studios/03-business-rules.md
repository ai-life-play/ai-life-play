# Claude-Code-Game-Studios：业务规则设计分析

## 1. 写授权三级制

| 级别 | 规则 | 出处 |
|---|---|---|
| 默认 | 写前必问 "May I write this to [filepath]?" | CLAUDE.md:36-42 |
| 豁免（免问） | ① active.md 追加 ② agent memory ③ 子代理对编排者命名路径的新文件（仅限 production/、docs/、tests/ 下，禁改现有源码/配置） | producer.md:50；team-combat/SKILL.md:102 |
| 代码/资产写入 | 必须先列出文件集合并获用户一次批准 | CLAUDE.md:36-42 |

## 2. 协调与升级规则

- **域边界**："An agent must never modify files outside its designated directories without explicit delegation"（coordination-rules.md:12-13）
- **冲突上浮**：同层冲突→共同父；无共同父→设计冲突找 creative-director、技术冲突找 technical-director；跨域变更由 producer 协调（coordination-rules.md:7-11）
- **Nothing Goes Upstream**：不得在引擎/插件/供应商仓库开 issue/PR，只产出草稿交用户提交（coordination-rules.md:19-21）
- **决定权归属**：agent 输出"选项 + 推荐 + 代价"，用户拍板（producer.md:41-45 "This is your call — you understand your vision best"）
- **协作协议五步**：Ask → Options → Decide → Draft → Approve（CLAUDE.md:36-56），automation 三档（collaborative/guided/autonomous）改写此协议的松紧

## 3. 状态管理规则（状态源清单）

| 状态 | 状态源（唯一真源） | 写者 | 读者 | 规则细节 |
|---|---|---|---|---|
| 项目阶段 | `project.stage`（project.yaml）+ `production/stage.txt` 双写 | 仅 gate-check（PASS 时）、/start | project-state.sh、statusline、detect-gaps | yaml 覆盖 txt（project-state.sh:29-35 resolve_setting 顺序） |
| 会话记忆 | `production/session-state/active.md` | 各 skill checkpoint（session-state.sh） | session-start.sh、statusline | CHECKPOINT 区覆盖不追加、≤25 行；叙事区 200 行滚动到 session-logs/（context-management.md:23-49） |
| Story 状态 | story 文件首部 `Status:` 行 | create-stories(Ready/Blocked)、dev-story(In Progress)、story-done(Complete) | story-facts.sh / story-status.sh（TSV 观察输出） | "story 文件是 minimal 档唯一进度记录"（dev-story:122）；sprint-status.yaml 并行镜像，缺文件时显式报 "Sprint status not updated"（dev-story:124-126） |
| 需求 | `docs/architecture/tr-registry.yaml` | /architecture-review bootstrap | dev-story / create-stories（grep `id: <TR-ID>`） | full 档缺失即停（dev-story:71-74） |
| 跨 GDD 事实 | `design/registry/entities.yaml` | /design-system Phase 5、/consistency-check | 9 类技能（文件头 WRITTEN BY / READ BY 列明） | 只增不删，status: deprecated；值变必留 revised + 旧值注释 |
| 架构立场 | `docs/registry/architecture.yaml` | /architecture-decision Phase 5 | /architecture-review、create-stories、dev-story | 同上；superseded_by 必须带引号（防 YAML 双冒号断裂） |
| QA 证据 | `production/qa/evidence/<story-slug>/`（截图 + stamp.txt 哈希） | dev-story / story-done | story-done、/test-evidence-review | 哈希留证（review-receipts.sh hash） |

**防漂移三原则**（helper 脚本）：EMITS OBSERVATIONS, NOT A VERDICT（story-facts.sh:7-9 等三处一致）——"A script that scores or judges will eventually contradict a mode or override it cannot see"（CLAUDE.md:64-70）。

## 4. 强制流程约束

1. **先设计后代码**（重轨）：workflow-catalog 各门 artifact REQUIRED 才能推进；dev-story Phase 2 在 full 档要求 TR registry + Accepted ADR 否则 stop（dev-story:71-82）
2. **先测试后实现**（Verification-Driven Development，src/CLAUDE.md）：minimal 档明示豁免但要求"Say it: an omitted line and a forgotten one look the same"（dev-story:174-175）——**跳过的检查必须说出来**
3. **运行并看**：可见 story 无截图不得关闭，"Not waived at qa.level: minimal"（dev-story:258）；"A parse check is not a run"（README.md:438）
4. **门不代写**：FAIL 不得自动补文件（gate-check:149-152）
5. **3 PIVOT 强制 KILL**：同一概念 3 次 PIVOT 必须问沉没成本问题（prototype/SKILL.md:146-149）
6. **原型隔离**：prototypes/ 不 import 生产代码，反向亦然；PROCEED 后生产代码从零写（prototype:143-144, 161-162）
7. **流程收缩必须显式**：team.size 收缩时 "Announce the active set before Phase 1 — never let the collapse be silent"（team-combat:55-78）

## 5. 质量门规则

- **测试证据分级**：`qa.level` minimal（豁免）/ standard（逻辑+集成必须过）/ full（全覆盖+回归）；`testing.strict` 按类型（logic/integration/visual/ui/config）分别设阻断或警告（README.md:184-187；gate-check:59-71）
- **verdict 词汇表隔离**：每个 gate 定义文件 Verdicts 行列举唯一合法词，"word from another gate's list is a wrong answer"（producer.md:118-129）；review 类固定 APPROVED / NEEDS REVISION / MAJOR REVISION NEEDED / NOT ASSESSED（quality-rubric.md R3）
- **NOT ASSESSED 语义**：输入未给/无法检查时显式声明而非默默通过；"a missing artifact is a finding, not a missing input"（producer.md:113-117）
- **9 类 skill 分类 rubric**（studio-tests/quality-rubric.md）：gate 类必须 G1 读 review_mode、G4 solo 不 spawn 导演、G5 不得未确认写 stage；review 类 R1 只读、R5 先表格后 verdict——**把流程约束写成可审计指标**
- **hook fail-open 哲学**：validate-commit.sh:27-35 "FAILS OPEN, ON PURPOSE"——校验 hook 警告不阻断（唯一例外 staged-JSON commit），保证提示词系统在任何环境不因脚本失败而瘫痪

## 6. 配置规则（rigor 单旋钮体系）

- `modes.rigor: minimal|standard|full` 一个旋钮扩展出 6 个下级开关（review_mode / workflow / docs.density / qa.level / story_granularity / team.size）
- **six knobs 禁入模板态 project.yaml**（project.yaml:17-22）——防止预置值把 rigor 扩展"钉死"
- 优先级链：`project.local.yaml → project.yaml → legacy mirror（stage.txt / technical-preferences.md）→ rigor 扩展 → 硬编码默认`（effects-map.md:29-31）
- 本地覆写白名单防"严格审查者审宽松者"的冲突（effects-map.md:102-146）
- `system_overrides`：单系统拉高门槛（如战斗系统 qa.level: full）

## 7. 规则强度评估

规则体系的强制力分层：**结构性强制**（`` !`cmd` `` 注入失败即 abort、story 文件实存校验、artifact glob 判定）> **提示词纪律**（写前必问、域边界、verdict 词表）> **warn-only hook**（validate-write "Warns, never blocks"）。多数规则落在后两层——这是提示词操作系统的天花板：**规则上限由模型遵从度决定**，项目自觉用"漂移必须显式声明"类元规则来补偿（如 "Say it"、"Announce the collapse"、"NOT ASSESSED"）。

> 完整证据清单见分析底稿：`.agents-temp/ref-analysis/claude-code-game-studios.md`
