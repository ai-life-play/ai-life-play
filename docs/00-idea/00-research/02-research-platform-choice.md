# 平台选型评估：游戏化养成训练任务，opengame vs Claude-Code-Game-Studios

- 研究日期：2026-11-29
- 问题：LifePlay 的本质是通过游戏化方式进行**养成训练**（习惯养成、兴趣培养、知识技能积累、资料整理与方案执行、理财学习）。① opengame 是否有类似游戏模板？② 两平台哪个更适合开发此类任务？
- 数据来源：本地源码检索（`ref-projs/opengame/templates/`、`ref-projs/claude-code-game-studios/.claude/`）+ 已有深度分析（[../ref-projs/00-comparison.md](../../ref-projs/00-comparison.md)）

---

## 一、opengame 模板库中与"养成训练"相关的模板

### 1.1 实测存量

模板库共 250 个可下载模板（`templates/game-downloads.json`，SHA-256 锁定）+ 仓库内 277 个目录（本地浅克隆仅 27 个含完整源码，其余为封面+元数据，源码按需下载）。按 id 与元数据检索，**约 30 个属养成/模拟家族**：

| 类别 | 模板 | 与养成训练的关联度 |
|---|---|---|
| **人生养成** | Life Restart Sim（人生重开：掷天赋+分配核心属性+逐年人生 twists）、Comeback Life Quest（逆袭人生：mini-challenges + side hustles + smart investments）、CEO Comeback Sim（职场爬梯：office choices + business ventures）、Marry a Billionaire、Earn 100 Million（低买高卖+行业投资） | ★★★ 机制形似（属性/成长/人生节点），玩法是文字选择 |
| **经营养成** | Livestream Tycoon、School Tycoon 3D、Supermarket Tycoon、Sheep Farm Tycoon、Monkey Mart Idle、Idle Big Boss、Fruit Gym Tycoon（本地有源码） | ★★ 经营数值成长，但无真实训练内容 |
| **合成/休闲** | Merge 系（Dream Home/Plants Zombies/Tower Defense/Ten/Imperial Palace）、Watermelon Merge 3D、Slacking Evolution（办公室摸鱼习惯合成进化） | ★ 轻量玩法壳 |
| **模拟职业** | Doctor Sim 3D、Save the Pets、Garden Makeover、Farm Match Harvest | ★★ 职业体验壳 |

### 1.2 结论：有"形似"，无"神似"

- **形似**：Life Restart Sim 就是中文互联网爆火的"人生重开模拟器"玩法（天赋抽取 + 属性分配 + 年度事件），Tycoon 系是标准经营养成。这些壳可直接 Remix 改造
- **神似缺口**：所有养成数值都是**游戏内虚构的**——没有真实习惯追踪、没有学习内容接入、没有进度评估、没有用户数据持久化（`games/.state.json` 仅存 plays/likes/reaction/favorite 单机观感数据）。**opengame 没有任何"真实养成训练"模板**

### 1.3 但 opengame 的架构对"改造为训练应用"异常友好

- **Remix 机制**：任何模板一键拷贝为可编辑草稿（game-projects.ts:1033-1061），agentInstruction 自动生成开发工单
- **logic.js 六导出确定性契约**（meta/setup/validateAction/applyAction/isGameOver/viewFor，game-contract.ts:294-303）：训练规则可形式化为 `validateAction`（该行为算不算有效训练）、`isGameOver`（目标达成判定）——**vm 沙箱 + 50-tick 冒烟天然就是"训练规则可验证"的基建**
- **完整交付管线**：create→edit→validate→simulate→playtest→cover→publish→微信小游戏，游戏即产品

---

## 二、Claude-Code-Game-Studios 有什么

- 75 个 skill 全部是**游戏开发工作流**（brainstorm/design-system/create-stories/dev-story/gate-check/playtest-report 等），49 个 agent 全是开发角色——**零养成/习惯/训练类技能**（grep habit/train/coach/mentor 仅命中 skill-improve/skill-test，是"测试框架自身"的技能）
- 它能组织"开发一个养成游戏"的工程过程（7 阶段 + 阶段门），但**产物是游戏项目文件，自身没有游戏运行时**——写完代码后如何运行/验证/发布，不在其能力范围内
- 它的价值在方法论：写授权三级制、story 文件契约、verdict 词表、artifact glob 门禁——这些可移植为"训练计划文档 + 训练质量门"的设计

---

## 三、逐维度适配度评估（任务：开发游戏化养成训练应用）

| 维度 | opengame | Claude-Code-Game-Studios | 权重 |
|---|---|---|---|
| 产出物形态 | ✅ 可玩 HTML5 游戏（Web/微信小游戏）——养成训练游戏即一等公民产物 | ⚠️ 产出游戏项目源码+文档，无运行时 | ★★★ |
| 养成模板存量 | ✅ ~30 个形似模板可 Remix 改造（人生重开→习惯养成壳、Earn 100 Million→理财学习壳、Tycoon→项目经营壳） | ❌ 0 个养成类技能 | ★★ |
| 训练规则可验证性 | ✅ logic.js 契约 + vm 模拟 + validate 门禁——"训练完成判定"可形式化且自动验证 | ⚠️ artifact glob 门禁验证文档存在性，非行为 | ★★★ |
| agent 集成方式 | ✅ 标准 MCP 12 工具（任何 stdio 宿主可接入，含本 ZCode 已接入） | ❌ Claude Code 专属（subagent/hooks 机制深度绑定） | ★★★ |
| 用户进度/积分/反馈系统 | ❌ 无（.state.json 仅单机观感）——需自建积分/分层反馈服务层 | ❌ 无（其状态系统是开发项目态，非用户养成态） | ★★ |
| 真实数据接入（健康/日历/学习记录） | ❌ 超出能力——需外部 MCP 数据源 | ❌ 同 | ★★ |
| 安全审批管线 | ✅ 七段管线（dry-run→409 门禁→留证→回滚）可直接平移为"训练操作审批" | ✅ 写授权三级制 + Boss 战式审批思路同源 | ★★★ |
| 开发过程组织 | ⚠️ 无流程规范（design/plan.md 仅为可选文档） | ✅ 7 阶段 + 阶段门 + story 契约——组织"开发训练应用"的项目纪律 | ★ |
| 上手与运行成本 | ✅ npm start 即用（本机已运行）；Windows/macOS/Linux | ⚠️ 依赖 Claude Code 环境 + Git Bash | ★ |

## 四、结论与推荐组合

### 4.1 选型结论：**opengame 明显更适合**

核心理由三条：

1. **产物形态匹配**：养成训练的交付物就是"可玩游戏"，opengame 的整条管线（创建→编辑→验证→模拟→试玩→发布）就是为此而生；Studios 产出的是"待运行的项目"，运行时还要另找
2. **可改造存量**：约 30 个养成壳模板可直接 Remix——Life Restart Sim 改造成"习惯养成"（属性=真实习惯维度、年度事件=每日任务结算）、Earn 100 Million 改造成"理财学习"（虚拟市场教学）、Tycoon 系改造成"项目经营"
3. **训练规则可验证**：logic.js 六导出契约让"什么算完成训练"成为可自动模拟验证的确定性规则（这正是 LifePlay"质量验收防打卡异化"需要的基建），Studios 无法提供行为级验证

### 4.2 但不要二选一：推荐组合方式

```
Studios（方法论层，借鉴不安装）
  ├─ story 文件契约     → 训练计划文档（AC + 依据 + 复盘条款）
  ├─ gate-check 门禁    → 训练阶段质量门（PASS 才解锁下一阶段）
  ├─ verdict 词表协议   → agent 训练报告的机器可读格式
  └─ active.md 双区模型 → 用户跨会话养成状态恢复
opengame（运行时层，直接使用）
  ├─ Studio + MCP 工具面 → 用户操作界面与 agent 接入
  ├─ 模板 Remix          → 养成游戏壳快速起量
  ├─ logic.js 契约        → 训练规则的确定性实现与验证
  ├─ 七段安全管线         → 真实生活事务的审批执行
  └─ 本地发布/微信发布    → 交付给最终用户
需自建（两者都没有）
  ├─ 用户进度/积分/成就/分层反馈服务层
  ├─ 真实数据 MCP 接入（健康/日历/学习记录，按风险分级）
  └─ 多用户账号体系（opengame 是单机观感语义）
```

### 4.3 风险与注意

1. opengame 的 30 个养成壳是娱乐向内容，Remix 后需重写内容层（游戏机制可复用、文案与数值全换）
2. logic.js 契约是**多人房间权威逻辑**设计（tick 驱动），习惯养成类"事件驱动"玩法要适配 `validateAction/applyAction` 的调用模型——建议以"每日 tick"映射（1 tick = 1 天）
3. 养成训练的真实反馈（健康数据、学习时长）需要新写 MCP 数据源，权限分级与审批管线（本仓库 01-research-life-play.md §4.3）必须先行
4. Studios 若真要用于开发过程组织，注意其 token 成本（standard 档 30 文档 58 分钟，作者自测）——建议只借其**文档模板与门禁思想**，不整套安装

> 检索证据：`ref-projs/opengame/templates/game-downloads.json`（250 条目）、`templates/games/*/game.json`（277 目录元数据，本地 27 个含完整源码）、`ref-projs/claude-code-game-studios/.claude/skills|agents/`（75 skills/49 agents 全量清单）
