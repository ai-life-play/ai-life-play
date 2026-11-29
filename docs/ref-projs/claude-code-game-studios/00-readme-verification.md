# Claude-Code-Game-Studios：README 功能宣称真实性验证

- 分析对象：`Donchitos/Claude-Code-Game-Studios` v1.3.0（本地：`ref-projs/claude-code-game-studios`）
- 性质：纯提示词工程型项目（Claude Code 模板仓库），无传统应用代码；"程序"由 49 个 agent markdown、78 个 skill SKILL.md（75 真 + 3 旧名重定向）、18 个 bash hook、52 个 helper 脚本与 YAML/TSV 配置构成
- 分析日期：2026-11-29；方法：逐条宣称对照仓库实存文件，全部结论附 `file:line` 证据

## 实测基线

| 组件 | README 宣称 | 实测 | 判定 |
|---|---|---|---|
| agents | 49 个协调 subagent（README.md:220,330） | `.claude/agents/` 恰好 49 个 md；model 分配 3 opus + 16 sonnet + 30 inherit，与 README.md:361-364 逐字吻合 | ✅ |
| skills | 75 个 + 3 旧名（README.md:222,331,378） | 78 个 SKILL.md，其中 changelog/help/settings 各 9 行仅重定向（如 skills/changelog/SKILL.md:1-9）→ 75 个真 skill | ✅ |
| hooks | 15 个事件 hook（README.md:270-286） | settings.json:178-321 精确接线 15 个（SessionStart×2、PreToolUse×4、PostToolUse×2、Notification、PreCompact、Stop、SubagentStart、SubagentStop×2）+ 2 helper + 1 opt-in | ✅ |
| rules | 14 条路径作用域规范（README.md:294-314） | rules/ 14 个 md，全部带 `paths:` frontmatter | ✅ |
| templates | 62 个文档模板（README.md:234） | 实测顶层 63 个文件 + guidance/ 8 个 + one-shot-lean/ 3 个 | ⚠️ 差 1 |
| director gates | 阶段门（README.md:233） | `.claude/docs/director-gates/` 28 个 gate 文件与索引表 28 行一一对应 | ✅ |
| 引擎参考 | 4 引擎防幻觉文档（README.md:152-153） | docs/engine-reference/ godot/unity/unreal/web 共 48 个 md 实存 | ✅ |

## 逐条判定（21 条宣称）

统计：**✅ 真实实现 17 条 / ⚠️ 部分实现或需限定 4 条 / ❌ 仅文档宣称 0 条**

| # | 宣称 | 判定 | 关键证据 |
|---|---|---|---|
| A1 | 49 个协调 subagent | ✅/⚠️ | 数量实存（producer.md:1-9 frontmatter 含 skills 委派）；"协调"仅为提示词约定 + 单会话 Agent tool spawn（coordination-rules.md:38-49），无运行时协调引擎 |
| A2 | 75 skills | ✅ | 78 − 3 重定向 |
| A3 | 15 hooks | ✅ | settings.json:178-321 |
| A4 | 14 rules | ✅ | gameplay-code.md:1-6 带 paths 正反例 |
| A5 | 62 templates | ⚠️ | 63 vs 62，计数未随 v1.3 新增更新 |
| A6 | 7 阶段流水线 + 门 | ✅ | workflow-catalog.yaml:78-513；gate-check/SKILL.md:23-35，每阶段 artifact glob 完成判定（:95-97） |
| A7 | 三层层级 + 引擎专家 | ✅ | README.md:341-358；godot×5/unity×5/unreal×5 实存 |
| A8 | /prototype 主路 | ✅ | prototype/SKILL.md:39-45 路由表；19 个 references 文件 + 8 个 one-shot-*.sh 全部实存 |
| A9 | grow + same-seed 回放 | ✅ | one-shot-grow.sh 支持 grow/replay/accept（dev-story/SKILL.md:274-289 定义 `Same-seed run: SAME/CHANGED` 协议） |
| A10 | project.yaml + rigor 单旋钮 | ✅ | project.yaml:1-27（six knobs 禁入模板态）；effects-map.md 2579 行权威 schema |
| A11 | 协作协议 | ✅ | CLAUDE.md:36-56 五步协议 + 三个写豁免 |
| A12 | 协调 5 原则 | ✅/⚠️ | coordination-rules.md:1-21 七条；强制力依赖 warn-only hook（README.md:275 "Warns, never blocks"） |
| A13 | 三档自动化 | ✅ | automation-modes.md:8-50；skill 内嵌 resolve_config --keys automation（write-changelog/SKILL.md:11-13） |
| A14 | 引擎参考防幻觉 | ✅ | 48 个 md 实存；src/CLAUDE.md:3-6 强制先查 |
| A15 | studio-tests 自测框架 | ✅/⚠️ | 结构完整（catalog.yaml 1232 行 + 124 份 spec）；但自白 "Every mode reads files; none runs the skill"（skill-test/SKILL.md:24-28）——LLM 判读式，非行为测试；catalog.yaml:3-9 所有 last_* 字段为空，发布态零测试记录 |
| A16 | 运行游戏并截图留证 | ✅ | dev-story/SKILL.md:252-269：`Run result: OBSERVED/...` 强制，截图+stamp.txt 哈希入 `production/qa/evidence/`，"Not waived at qa.level: minimal"（:258） |
| A17 | 盲测验证声明 | ⚠️ | README.md:66-78 叙述性声明，无可复现数据/脚本入库；但主动区分"已展示/未展示"边界 |
| A18 | active.md 记忆 | ✅ | context-management.md:5-71 STATUS/CHECKPOINT 双区；session-state.sh / session-start.sh / rotate-session-state.sh 实现链完整 |
| A19 | 状态栏 | ✅ | statusline.sh（13.7KB）+ settings.json:4-7 |
| A20 | 跨平台 fail-gracefully | ✅ | validate-commit.sh:27-35 "FAILS OPEN, ON PURPOSE" 显式注释；设计自洽 |
| A21 | 升级指南 | ✅ | UPGRADING.md 1871 行、11 个迁移段、4 种策略（:43-60） |

## 结论

- **宣称与实现对齐度罕见地高：0 条纯虚假宣称**。README 甚至主动声明"未验证"边界（README.md:76-78 引擎路线未展示、:80-83 游戏成品不随仓库发布）。
- 需要注意的限定：①"工作室协调"实为单会话 subagent 编排提示词，无运行时引擎；②studio-tests 是"LLM 读文件判读"而非行为测试且零运行记录；③63 vs 62 模板计数微差；④盲测声明不可复现。
- 小瑕疵：README.md:216-247 结构图中的 `prototypes/`、`references/`、`assets/`、`tests/`、`tools/` 为运行时按需创建目录，模板中不存在，未显式区分"目标结构"与"模板现状"。
