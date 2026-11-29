# 参考项目对比分析：Claude-Code-Game-Studios vs OpenGame

- 分析日期：2026-11-29
- 数据来源：GitHub REST API 当日实测（star/fork/issue/commit）、Reddit 帖子原文抓取、独立评测（vibegamer.io）、本地源码深读（见各项目 00~04 文档）
- 配套文档：[claude-code-game-studios/](./claude-code-game-studios/) · [opengame/](./opengame/) · 详细调研底稿 `.agents-temp/ref-analysis/comparison-research.md`

## 一、汇总简表

| 维度 | A: [Donchitos/Claude-Code-Game-Studios](https://github.com/Donchitos/Claude-Code-Game-Studios) | B: [nexu-io/opengame](https://github.com/nexu-io/opengame) |
|---|---|---|
| **形态** | Claude Code 提示词模板（Shell/Markdown，49 agents + 75 skills + hooks） | TypeScript 应用（本地 Studio + stdio MCP 12 工具 + 25 可玩模板 + BYOK 网关），Apache-2.0 |
| **Star 数** | **40,971**（fork 5,383；watcher 275） | **3,145**（fork 471；watcher 11）——仓库仅创建 4 天，日均约 +800 |
| **核心优势** | ① 宣称与实现对齐度极高（21 条宣称 0 虚假）② "文件是记忆"的状态持久化设计（active.md 双区）③ 确定性/判断性分离纪律 ④ 完整升级工程（UPGRADING 1871 行）⑤ 7 阶段工作室流程可当方法论教材 | ① 分层验证金字塔（lint→vm 确定性模拟→headless 多客户端→人类验收，scope 显式返回）② 事务性文件写入 + 内容寻址模板缓存 ③ MCP 与 REST 共享领域层，agent 工具链真实完整（含微信小游戏发布全链路）④ 安全细节扎实（symlink/CSP/vm 沙箱/密钥 0600）⑤ 230 个测试文件 |
| **开发活跃度** | 9.5 个月 44 commits（单人）；最近 commit 2026-11-09（**已 3 周无动静**）；10 个 release（v1.3.0 最新），发布间隔 3-6 周，曾 4 个月空窗 | **4 天 145 commits（约 36 次/天）**；最新 commit 2026-11-29 当日；15 名贡献者（含 open-design-crew[bot]）；**无 release/tag** |
| **开发完成度** | README 21 条宣称 **17✅/4⚠️/0❌**；但框架自测是"LLM 读文件判读"，catalog 零测试运行记录 | README 31 条核查 **24✅/5⚠️/2❌**；工具链逐个有代码落地；⚠️ 无版本化发布（0.0.1 序列重启），视频域有版本快照而游戏域无 |
| **功能成熟度** | 流程重、产出轻：r/gamedev 实测 2 小时/50 万 token 只产出 GDD 无代码；token 经济是结构性成本（standard 档 30 文档 58 分钟，作者自测） | 功能可用性高（25 模板可玩、自动 QA 解决"游戏跑不起来"真问题、已有用户成品）；但仅 25 个仓库内含源码（其余需联网下载）、6 个标"3D"模板 5 个实为 2D canvas、抖音/小红书/itch 发布仍是向导 |
| **用户使用反馈** | **口碑承压**：r/gamedev "Zero code was implemented… It was clearly made by a guy who has never shipped a single game"；r/ClaudeAI "took 19 minutes and $5… Plain Claude Code did it in 38 seconds"；Discussions "Any real game output?"(#13) 等长期无回应；**未发现任何独立可查的用户成品游戏**；star 5 天 +1.33 万引发刷星质疑（"Are ppl botting stars?"，未验证） | **正面为主但批"营销跑在代码前"**：独立评测赞模板"整洁可读"、自动 QA"解决真问题"，批 "the launch language is far ahead of the repository"；PEXT："Calling a browser 3JS wrapper an AI Unreal Engine is wild marketing"；**已有真实产出**：Ash House、Lantern Street（4 小时/$0.69）两款用户游戏被收录 |
| **生态绑定** | 深度绑定 Claude Code 单一生态（Discussions 求适配 Codex 未做）；变现仅打赏 | OpenDesign 开源矩阵的"游戏垂直版"（openmotion 17,353 stars 是视频垂直版，open-design 110,098）；代码开源免费 BYOK，付费墙在 OpenDesign Go 模型订阅与 Cloud 分享服务；Discord 109K |
| **最大风险信号** | star 异常增长 + 无用户成品 + 单人维护断档 | 无版本化交付 + 营销夸大损伤信任 + 上线仅 4 天的长期性未知 |

## 二、异同分析

### 相同点（值得注意的共性）

1. **都把"验证/质量门"当核心卖点**：Studios 的 28 个 director gate + artifact glob；opengame 的 validate 规则族 + simulate/playtest。都针对"AI 生成游戏跑不起来/不可赢"这一真实痛点
2. **都强调 fail-loud**：Studios "Say it / NOT ASSESSED / Announce the collapse"；opengame 的 diagnostics vs warnings 分级、scope 字段、upload unknown 强制人工确认
3. **都存在文档与实现的漂移**：Studios 63 vs 62 模板计数；opengame "<5ms/tick"、"<2500 ticks" 等数字措辞

### 本质差异

| 对比轴 | Studios | opengame |
|---|---|---|
| 规则强制力 | 提示词纪律 + warn-only hook（上限=模型遵从度） | 结构性强制（代码/进程层：沙箱、事务、409 门禁） |
| 状态管理 | 文件即数据库 + 提示词协议维护格式 | 文件即数据库 + 代码保证一致性（提交点顺序、内容寻址、事务回滚） |
| Agent 交互 | 主会话编排 49 个 subagent 提示词切面 | 标准 MCP 工具面（12+1 工具），任何 stdio 宿主可接入 |
| 适用用户 | 已有 Claude Code、想学"AI 工作室方法论"的人 | 想直接产出可玩游戏的 agent 用户 + 玩家 |

### 优劣结论

- **A 的价值在"方法论与元设计"而非"使用价值"**：active.md 双区状态模型、注入式配置解析、"observations not verdicts" 纪律值得任何 agent 项目借鉴；但作为工具使用，token 成本高、无用户成品、口碑负面、单人断档
- **B 的价值在"真实可用的工具链"**：游戏创建→验证→发布闭环全链路有代码落地且有用户成品背书；但"Unity & Unreal/GTA 6"级营销严重超前于实际（HTML5/Three.js wrapper），且无版本化发布、上线仅 4 天
- **可信度判断**：A 的 40.9k stars 与其真实使用价值明显背离（社区公开质疑刷星 + zero 成品晒单）；B 的 3.1k stars（4 天）有 trending 与真实评测支撑，但营销话术需要打折
- **对 ai-life-play 的借鉴排序**：opengame 的验证金字塔与 agentInstruction 工单模式 > opengame 的存储一致性机制 > Studios 的状态持久化与配置注入设计 > Studios 的多阶段流程模板（按需裁剪，防 token 失控）

## 三、数据可信度备注

1. GitHub 数字均为 2026-11-29 当日 API 实测（A: stars 40,971/forks 5,383/1 贡献者/44 commits；B: stars 3,145/forks 471/15 贡献者/145 commits/0 release）
2. 未验证项：A 的 star 增长合法性与 #745 全球排名、r/ClaudeAI 帖正文（仅标题经多来源交叉确认）
3. Reddit 引文来自成功抓取的 2 帖原文；vibegamer.io 为声明无关联的独立评测，其 star 时间线（11-28 的 2,615）与 API 一致
4. 注意同名项目：nexu-io/opengame ≠ CUHK MMLab OpenGame ≠ opengame.io 游戏 jam 站

> 来源示例：[r/gamedev 实测帖](https://www.reddit.com/r/gamedev/)（原帖经 web_reader 抓取）、[vibegamer.io 独立评测](https://vibegamer.io/blog/opengame)、[star-history](https://star-history.com/)、GitHub REST API 当日快照；完整来源 URL 见 `.agents-temp/ref-analysis/comparison-research.md`
