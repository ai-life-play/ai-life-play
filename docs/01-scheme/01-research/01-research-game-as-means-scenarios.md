# 以游戏为切入点与手段的业务场景研究

- 研究日期：2026-12-25
- 输入：剪藏目录 `21-ai-play-life/11-ai-play-life-clipping` 下 6 篇文章（编号 11–16）+ 联网核验
- 关联：[构想研究](../../00-idea/00-research/01-research-life-play.md)（机制证据与 8 条批评）· [概念简报](../../00-idea/00-research/concepts_brief.md) · [现行设计](../lifeplay-design.md) · [案例拆解](case/00-index.md)（14 个案例，产品经理视角，逐篇分析痛点、解法、成功经验与失败教训）
- 研究问题：**哪些真实存在的生意把"游戏"当作达成其他目标的手段或入口？它们各自靠什么成立、靠什么收钱、证据有多硬？对 LifePlay 意味着什么？**

**标注约定**

| 标记 | 含义 |
|---|---|
| 【一手】 | 本次直接核对原始来源（GitHub API、仓库文件、官网、SEC 文件、官方公告、平台接口），核对日期均为 2026-12-25 |
| 【二手】 | 媒体报道、第三方估算或搜索摘要，未逐页核对原件 |
| 【未证实】 | 仅见于剪藏原文，本次未能独立核实 |
| 【推断】 | 本文基于上述证据的分析判断，不是事实 |

---

## 一、结论先行

1. **六篇剪藏是四类不同的生意，不能互相套用。** 知识游戏化的生产工具（Game-Anything，开源）、以角色为载体的习惯追踪订阅（Levla）、日更玩法的流量生意（Krillion）、人群皮肤化的低价模板商品（游戏化小工具），外加一个靠梗和平台赛事起量的免费学习游戏（刘晓艳行动）。它们各自的"游戏"承担的功能、付费方和成本结构都不同（见 2.6 对照表）。
2. **证据最硬、确实在收钱的只有一条路：给"坚持做枯燥但有益的事"配上角色成长，再以前置年付或终身买断收钱。** Duolingo 2026 年第三季度收入 3.09 亿美元、付费订阅 1310 万（SEC 文件【一手】）；Levla 官网自报 3 万多用户，定价 5.99 美元/月、49.99 美元/年、99.99 美元终身【一手】；其月收入近 2 万美元为创始人播客自述【未证实】。
3. **"真游戏"和"积分外壳"之间有可执行的界线。** Game-Anything 的产品规则写明 "A real game, never a learning game"，把"一轮只是从两三个文字按钮里挑一个"直接判为菜单而非游戏（U28），再用"删掉一条决定性规则后结果是否改变"检验知识是否真的进了规则【一手】。**按这条标准，LifePlay 阶段 1a 的交互（选模板 → 确认计划 → 提交结果 → 看验收）属于菜单**【推断】；1a 能提供的游戏化只有"能量余额 + 每日战报"这一层反馈。
4. **留存取决于三件事，而不是游戏系统多完整：首次会话跑通一次完整奖励闭环、不因中断而惩罚、有值得晒的成果物。** Levla 引导改版后次日留存 33%→57%（自述【未证实】），官网明写 "Missed habits never cost health, gold or gear"【一手】；许辉案例中"打开就能开始"的备考版评分 4.6，高于需要自己填内容的 4.3【未证实】。
5. **变现结构高度一致：免费层 + 年付或终身为主 + 无广告 + 不卖数值。** Levla 会员 "never boosts XP"【一手】，剪藏称其约九成收入来自年付与终身【未证实】。国内对应形态是 15–30 元一次性买断的网页小工具【未证实】。
6. **"切入点"从来不是游戏系统，而是某个人群一眼认出的文化钩子**：考公对应科举、RuneScape 怀旧、刘晓艳的梗、Krillion 的"冷门答案"规则。Game-Anything 把这一点写成规则："A hook... one surprising rule a player can say in a sentence"【一手】。LifePlay 现行的"教练指挥室"没有这样的钩子【推断】。
7. **AI 压低的是代码成本，压不掉玩法判断、情感载体和人群洞察。** Levla 约八成代码由 AI 写、角色由人手绘【未证实】；Game-Anything 九步里最难的第 1、5 步仍要人判断【未证实】。同赛道已出现 RPGLife.ai、Vibelitia 等"AI life RPG"产品，但**没有任何一家说明任务完成如何被核验**【一手】——这是 LifePlay"证据等级"可以站住的位置【推断】。

---

## 二、六篇剪藏逐篇拆解

### 2.1 Game-Anything：把知识做成"真游戏"的生产工具（剪藏 11）

**原文讲了什么。** 港大数据智能实验室（HKUDS）2026-12-06 建仓，四天 5216 星。它是一套给 AI 编程助手用的工作台：九步流水线加可执行的验收。核心主张是知识游戏不能做成答题，并用 28 个自动化套件检验"好不好玩"。同一套规则，人玩是游戏，智能体跑是训练环境。作者实测了安装，指出 npm 无包、官网打不开等落差。

**核验结果**

| 剪藏声明 | 核验 | 实测（2026-12-25） |
|---|---|---|
| 12 月 6 日建仓 | 【一手】一致 | GitHub API `created_at` 2026-12-06T05:12:35Z |
| 4 天 5216 星、481 fork | 【一手】历史值无法回溯 | 当前 9,383 星、919 fork，最近推送 2026-12-24 |
| 副标题 "Play Games. Learn Anything" | 【一手】一致 | 仓库描述与 README 标题 |
| MIT 许可 | 【一手】 | `license.spdx_id = MIT`，仓库约 420 MB |
| `product-rules.md` 首条 "A real game, never a learning game" | 【一手】一致 | 路径 `integrations/skills/game-anything/references/product-rules.md` |
| U28：多数决策只是从两三个文字按钮里选则判失败 | 【一手】规则一致 | 规则 5 原文："A turn that is only a pick from two or three worded buttons is a menu, not play; `ga verify` fails it (U28)."。"75%"阈值未在文档中定位到 |
| 变异检查：删掉一条决定性规则看结果是否变化 | 【一手】一致 | README 六项检查第 5 项；产品规则第 2 条 |
| `ga env`、`ga arena`、heldout 关卡 | 【一手】一致 | README："`ga arena <dir>` \| Results from policy runs on fixed and held-out tasks." |
| 16 款游戏、覆盖 10 个领域 | 【一手】首发一致 | README："Initial release — the `ga` harness, agent API and 16 launch games"；现为 22 款（README 口径），仓库有 24 个游戏目录 |
| 九步流程 | 【一手】一致 | Clarify → Approve the style → Start from a template → Play the first two minutes → Finish a playable slice → Revise with people → Verify → Pack → Publish |
| 六项对外检查 | 【一手】一致 | Opens and plays / A newcomer knows what to do / Looks good in the chosen style / Fun and fair / The domain's rules decide outcomes / Replays reliably and agents can train |
| npm 上没有这个包 | 已过时 | npm `game-anything` 首版发布于 2026-12-14，最新 0.1.4（2026-12-21） |
| 官网 agx.cool 打不开 | 因网络而异 | 本次探测返回 200 |
| 31 个玩法模板、13 套美术风格、7 个引擎模板 | 未核实 | 未逐项清点。README 2026-12-24 更新提到可编辑 Godot 4、Unity 6、Unreal Engine 5 工程 |
| `ga verify` 28 个套件、426 秒、23 过 4 跳 1 败 | 未核实 | 作者实测数据，本次未复跑；`harness/evaluation/suites.mjs` 存在 |

**这门生意的结构**

- 游戏承担的功能：**内容即玩法**（知识写进规则，玩就是练）加**训练环境**（同一模拟器，人玩叫游戏，智能体跑叫环境）。
- 付费方：没有。MIT 开源，实验室出品，回报是影响力。
- 用户：做知识游戏的人、要给智能体找训练环境的人、想给产品配小游戏的人。
- 分发：GitHub，19 天 9,383 星。同组织的 Vibe-Trading 43,668 星、OpenHarness 16,351 星。
- 真正交付的不是某款游戏，而是**"怎样判断一款知识游戏成立"**。

**三条值得记住的原文**（均【一手】）

- 规则 1："No lesson screens, glossary pop-ups, quizzes or edu-app UI inside the game. Teaching through play, coach hints and rulings is fine."
- 规则 3："**Activity first.** Find what people already enjoy doing with the domain and make that the game: fish → a fishing game."
- 规则 12："A claim that players learn a decision also needs measured play from the same player on their first and fifth runs, knowledge ablation by randomizing a deciding rule input, and a short transfer assessment after play." 即**学习效果默认不成立，除非被测量**。

**可迁移**

- "非答题"的可执行判据：U28、groundTruth 变异检查、activity first、hook。
- 把"决定性规则及其出处"做成一等公民：第 1 步就要求写进 `requirements.json` 与 `design/knowledge.json`。
- 确定性：规则 9 "The same seed and actions give the same outcome in browser and runner."

**不可迁移**

- 它是面向开发者的工作台，没有留存、付费、分发问题要解。
- 明确不追求商业级画面与手感。
- 接口仍在变动：README 列出的环境命令比文章提到的多出 `ga window`、`ga runcard`、`ga wrap`、`ga evolve`，2026-12-24 又加入三大引擎的工程编辑。

### 2.2 Levla：以角色为载体的习惯追踪订阅（剪藏 12）

**原文讲了什么。** 开发者 Edwin 用近一年打磨习惯追踪应用 Levla：勾掉待办获得经验、金币和体力，角色继续冒险，定位是"Finch 式习惯追踪 + RuneScape 式角色成长"。近 28 天收入 19,455 美元，约九成来自年付和终身买断。每月 8000 美元 Meta 广告，首日归因收入为支出的 1.6–1.7 倍。新手引导改版后次日留存 33%→57%。约八成代码由 AI 写，角色由担任游戏工作室美术总监的表亲手绘。

**核验结果**

| 剪藏声明 | 核验 | 实测或出处 |
|---|---|---|
| 定价每月 6 / 每年 50 / 终身 100 美元 | 【一手】一致 | 官网：$5.99/月、$49.99/年、$99.99 终身 |
| 无广告、不卖数值 | 【一手】一致 | 官网："Levla has no ads."；会员 "never boosts XP" |
| 有免费层 | 【一手】 | 官网："habits, to-dos and reflections are unlimited on the free plan." |
| 出处是 Starter Story 采访 | 【二手】一致 | 节目 "How I Built It: $20K/Month Mobile App"，12 月 6 日发布，创始人 Edwin Flataunet；未找到文字稿页 |
| 用户规模 | 【一手】官网自报 | "30,000+ adventurers & counting"；"4.8+ App Store & Google Play" |
| 28 天收入 19,455 美元；约九成来自年付与终身 | 【未证实】 | 仅播客自述 |
| 次日留存 33%→57%；试用比例 6.4%→约 13% | 【未证实】 | 同上 |
| Meta 月预算 8000 美元；首日归因收入为支出的 1.6–1.7 倍 | 【未证实】 | 同上 |
| Discord 2200 多人；约八成代码由 AI 写；iOS 审核等了 57 天 | 【未证实】 | 同上 |

**剪藏没提、但官网写明的一条**【一手】："**Missed habits never cost health, gold or gear.**"漏做可能重置该习惯的连续记录，休息日可以跳过或延后。这直接回应了既有研究里记下的 Habitica 教训（"daily 惩罚堆积"）。

**这门生意的结构**

- 游戏承担的功能：**反馈外壳**（XP、金币、体力）加**情感载体**（可换装、可带宠物的角色）。
- 玩法是放置式：官网 "Spend stamina to send your hero fishing, exploring, or fighting while you get on with your day."，冒险最长 12 小时。用户不必守着屏幕。
- 付费方：终端用户。免费层服务口碑传播，会员卖年付和终身。
- 获客：Reddit 的 Finch、Habitica 社区起步，之后是 Meta 广告；素材每两周新增 10–20 张，表现好的往往是不那么精致的【未证实】。
- 成本大头：美术。角色系统的耗时据称与整个应用相当【未证实】。

**可迁移**：首次会话的完整奖励闭环；不惩罚；年付与终身前置；用可展示物（装备、连续 7 天的鸭子宠物）代替"邀请好友"按钮。

**不可迁移**：付费投流（首日回本 1.6–1.7 倍是自述且不含续费）；手绘美术产能。

### 2.3 Krillion：日更玩法的流量生意（剪藏 13、14）

**原文讲了什么。** 在线答题游戏 krillion.io 每天给出不同题目，限时作答，答案越冷门得分越高。月访问量从 2026 年 9 月的 300 万涨到 10 月的 1.5 亿、11 月的 4.3 亿，直接访问占 59%–61%，平均停留约 5 分钟。只有一名开发者，22 岁，美国计算机专业应届。

**核验结果**

| 剪藏声明 | 核验 | 实测或出处 |
|---|---|---|
| 玩法：每日题目、答案越冷门分越高 | 【一手】一致 | 站点自述："Seven prompts a day, same for everyone. Rare answers sink you deeper. Obvious ones barely count."；站名 "Krillion · the daily dive" |
| 月访问 300 万 → 1.5 亿 → 4.3 亿 | 【二手】未取得原始数值 | 剪藏配图为第三方估算工具截图；月访问 1.5 亿到 4.3 亿的增速需要谨慎看待 |
| 停留约 5 分钟；直接访问 59%–61%；自然搜索 36% | 【二手】 | 同上 |
| 单人开发、22 岁、美国 CS 应届 | 【未证实】 | 站点未披露开发者或公司信息 |
| 变现方式 | 未知 | 首页为 Next.js 应用，静态 HTML 中未见广告或支付特征，不排除客户端加载 |

**日更品类的规模化样本**（均【二手】）

- 纽约时报 2022-01-31 公告收购 Wordle，价格表述为 "low seven figures"，多家媒体转述一致，未取得公告原件。
- 纽约时报官方社媒账号称 2026 年玩家完成了超过 100 亿局。
- 维基百科称 2024 年 NYT Games 日玩家超过 1000 万。

**这门生意的结构**

- 游戏承担的功能：**日更钩子**。全员同题带来可分享、可讨论；冷门答案计分奖励的是知识面而不是努力量。
- 付费方：对玩家免费，靠注意力变现；具体方式不透明。
- 作者给出的机会都在游戏之外：做新词、做周边、做攻略、做变种。

**可迁移**：计分规则奖励"难以表演的东西"；每日固定动作形成回访。

**不可迁移**：爆发不可控，赢家通吃；变现路径不明。两个月的访问量数字无法作为规划依据。

### 2.4 刘晓艳行动：梗驱动的免费学习游戏（剪藏 15）

**原文讲了什么。** 几个粉丝用考研英语老师刘晓艳的梗做的开源项目，B 站热门。答对开一枪、答错掉血，错词下一轮再现。五本词书，可导入自己的词书，有抽干员和排行榜。"词库、界面脚本、Godot 工程全在 GitHub 仓库里"，网页版免注册，Releases 有 Windows、Mac、安卓安装包。

**核验结果**

| 剪藏声明 | 核验 | 实测（2026-12-25） |
|---|---|---|
| GitHub 仓库存在 | 【一手】 | `gityuanbao/liuxiaoyan-action`，2026-12-10 创建，150 星、16 fork |
| "完全免费开源" | 【一手】不符 | 仓库描述："工程源码不公开"。README："本仓库仅提供游戏说明、实机截图和官方成品下载，工程源码与开发历史不再公开。"根目录只有说明文档和截图 |
| "Godot 工程全在仓库里" | 【一手】不符 | README："此公开仓库用于发布游戏介绍、使用说明和成品下载，不接受工程源码提交。" |
| Releases 有 Windows、Mac、安卓包 | 【一手】不符 | 只有一个 Release（v58，2026-12-10），只有安卓 APK（132.7 MB）。README："Windows 旧版安装包暂停下载""macOS 旧版安装包暂停下载" |
| 网页版免注册可玩 | 【一手】已收缩 | README："原工程包、Toy 更新包和 GitHub Pages 试玩已停止公开提供。"B 站 Toy 入口本次探测返回 200 |
| 五本词书 | 【一手】一致 | 中考 1,597 / 高考 3,674 / 四级 3,836 / 六级 5,390 / 考研 4,793 |
| 自定义词书，TXT/CSV/TSV/JSON，上限 12,000 条 | 【一手】一致 | README："单个文件最多 2 MB，每本最多 12,000 条。" |
| 抽干员：5% 返 300、40 抽保底 | 【一手】一致 | README："每抽 30 哈弗币。常规返还 3、6 或 9 币，有 5% 概率返还 300 币。40 抽保底解锁一名尚未获得的干员。" |
| B 站 Toy 排行榜 | 【一手】一致 | 按累计学习 XP 排名，每天可膜拜一名玩家领 10 哈弗币 |
| "B 站爆火" | 【一手】成立 | B 站发布视频（2026-11-19，UP 主"Git源宝"）播放 1,541,727，点赞 55,224，收藏 33,695 |
| "几个粉丝做的" | 【一手】不符 | README："由 **Git源宝团队** 制作"；视频标题带"【B站AI创造公开赛】"，是参赛作品 |
| 授权 | 未见声明 | `COPYRIGHT.md` 只有版权声明，没有开源许可条款；README 未说明与刘晓艳本人或机构的关系 |

**时间线值得注意**【一手】：B 站视频 11 月 19 日发布，GitHub 仓库 12 月 10 日才创建，剪藏文章 12 月 23 日发布；仓库自 12 月 10 日后没有新推送。也就是说，剪藏描述的"开源可改"状态，在文章发布时与仓库公开内容并不一致；到 12 月 25 日，项目已收缩为"只发一个安卓安装包"。

**这门生意的结构**

- 游戏承担的功能：**内容即玩法**（拼写或选义直接决定开枪与否）加**梗**（刘晓艳、《明日方舟》的抽卡语汇）。
- 付费方：没有。游戏免费。
- 分发：B 站。视频 154 万播放是全部热度的来源。
- 留存外挂：抽卡、保底、排行榜、每日膜拜。

**可迁移**：学习内容与玩法动作直接耦合；错词强制再现就是间隔重复；梗带来零成本的辨识度。

**不可迁移**：借用他人姓名与作品元素，有授权风险且未见声明；免费项目随时可能收缩，不能作为依赖。

### 2.5 游戏化小工具：人群皮肤化的低价数字商品（剪藏 16）

**原文讲了什么。** 有人开店卖两个网页小工具：面向考公人群的备考系统（14.9 元）和通用的"人生冒险之旅"（29.9 元）。里面就是待办、计划、番茄钟，外面套上经验、金币、等级、称号。两个产品新旧版本合计 4200 多份，流水 10 万出头。先用通用版试人群，哪群人反应大就给谁做专属版。同一个需求，同行用飞书表格和真人监督群也在卖。

**核验结果**

| 剪藏声明 | 核验 | 说明 |
|---|---|---|
| 14.9 元、29.9 元；1034 份、1002 份、1690 份、500 多份；全店 8470 份；流水 10 万出头 | 【未证实】 | 原文只有店铺截图，没有店铺名和链接；以"人生冒险之旅 小红书 游戏化 主线 副本 营地币 心愿商店 待办"做公开搜索，无相关命中 |
| 备考版评分 4.6、通用版 4.3 | 【未证实】 | 同上 |
| 飞书表格 2447 份、真人监督群 2701 份 | 【未证实】 | 同上 |
| 笔记点赞 22 对 250，五天后出考公版 | 【未证实】 | 同上 |

**这门生意的结构**（按原文描述，全部【未证实】）

- 游戏承担的功能：**反馈外壳**加**身份叙事**。骨架是五件套：每日任务、加经验、升级、金币换奖励、连续完成给称号；换的只是故事。
- 付费方：终端用户，一次性买断，没有边际成本。
- 分发：小红书笔记，一条只讲一个小麻烦；封面是手机对着屏幕拍照。
- 多产品对冲季节性：通用版 12 月转淡，考公版因备考旺季接上。

**可迁移**：同一骨架换人群皮肤；先用内容测人群再做产品；"打开就知道今天学什么"胜过让用户自己填。

**不可迁移**：规模是副业级（两个产品约 10 万元流水）；全部数字无法核实，只能当作方向性线索。

### 2.6 五个案例对照

| 维度 | Game-Anything | Levla | Krillion | 刘晓艳行动 | 游戏化小工具 |
|---|---|---|---|---|---|
| 游戏承担的功能 | 内容即玩法 + 训练环境 | 反馈外壳 + 情感载体 | 日更钩子 | 内容即玩法 + 梗 | 反馈外壳 + 身份叙事 |
| 付费方 | 无（开源） | 终端用户订阅与买断 | 未知（注意力） | 无（免费） | 终端用户一次性买断 |
| 规模 | 9,383 星【一手】 | 月收入近 2 万美元【未证实】 | 月访问 4.3 亿【二手】 | 视频播放 154 万【一手】 | 4200 多份、10 万元【未证实】 |
| 分发 | GitHub | Reddit、Meta、Discord | 自然搜索与直接访问 | B 站 | 小红书 |
| 稀缺资源 | 玩法判断与验收设计 | 角色美术 | 新鲜的规则 | 梗 | 人群洞察 |
| 证据强度 | 高 | 中 | 低 | 高，但无商业数据 | 低 |

---

## 三、剪藏之外：以游戏为手段的七类场景

剪藏只覆盖了其中一部分。下表把联网核验到的其他场景一并列入，按"游戏承担的功能"分类。

| # | 场景 | 真实目标 | 游戏机制的功能 | 付费方 | 代表案例与规模 | 证据 |
|---|---|---|---|---|---|---|
| S1 | 知识学习 | 学会知识和技能 | 内容即玩法 | 终端用户订阅；或免费 | Duolingo：2026 年第三季度日活 6490 万、月活 1.531 亿、付费订阅 1310 万、收入 3.09 亿美元；Game-Anything；刘晓艳行动 | 强 |
| S2 | 习惯与自律 | 坚持枯燥的事 | 反馈外壳 + 情感载体 | 终端用户，免费层加年付或终身 | Levla；Finch：月活约 1000 万、次日与七日留存 54% / 37%（Sensor Tower 口径）；Habitica | 强（Finch 数字为二手估算） |
| S3 | 人群皮肤化模板 | 执行计划 | 反馈外壳 + 身份叙事 | 终端用户一次性买断 | 小红书游戏化小工具 | 弱 |
| S4 | 日更玩法 | 娱乐与回访 | 日更钩子 + 社交分享 | 广告主或订阅；以被收购退出 | Krillion；Wordle 被 NYT 以 "low seven figures" 收购 | 中低 |
| S5 | 平台留存与转化 | 日活与下单 | 养成 + 实物奖励 | 平台自己的营销预算 | 芭芭农场：每天数千万活跃用户，券和红包兑换率 60%–70% | 中 |
| S6 | 机构培训与治疗 | 培训效果、疗效 | 内容即玩法 | 企业、学校、保险 | Kahoot!：2024 年被高盛资管牵头的财团以每股 35 挪威克朗私有化；EndeavorRx | 中 |
| S7 | 智能体训练与评测环境 | 训练 AI | 同一模拟器兼作环境 | AI 实验室、环境平台悬赏 | Game-Anything 的 `ga env`；Prime Intellect 环境计划 | 中 |

**S1 的补充。** Duolingo 股东信原话："We ran hundreds of experiments across various parts of the product, like notifications and streaks, aimed at increasing user retention and DAUs."日活同比增速 29%，连续第二个季度加速。按一手数字推算，付费订阅约为月活的 8.6%【推断】。

**S2 的补充。** 第三方对 Finch 收入的估算差异极大：移动端约 70 万至 110 万美元/月，含网页口径有 300 万至 800 万美元/月的说法，均无官方数字【二手】。一篇题为 "Why do I continue to use an app daily if I don't need it: Living with A Gamified Self-Care App through Seasonal Depression" 的论文发表于 NordiCHI 2026（Wendy Zhou、Jichen Zhu），本次只取得元数据，未取得摘要，不引用其结论。

**S5 的补充。** 数据来自 2020 年媒体对平台工作人员和供应商的访谈：天猫芭芭农场小二称"每天数千万的活跃用户进来"，代金券和红包"兑换率就高达 60-70%"，每月投入"上千万"；拼多多水果供应商称"每天也有至少超 10 万单的水果从果园产生"，"月投入在 4000 万以上"【二手】。它与既有研究里崩盘的 Axie、StepN 的区别在于：积分和奖励都由发行方控制，支出记作营销预算，没有二级市场。

**S6 的补充。** EndeavorRx 是全球首个获 FDA 授权的处方游戏，此后仍连续收缩：2023 年 1 月裁员约 30%，同年 9 月再裁 40% 并转向非处方，2024 年 5 月再裁 46%，2024 年 7 月以约 3400 万美元并入 Virtual Therapeutics【二手】。监管背书不等于商业成立。

**S7 的补充。** Prime Intellect 环境计划页（2025-10-27）写明已众包 "400+ frontier RL environments & evals"，开放任务悬赏 "$100-500"，申请制任务 "$1000 to $5000+"【一手】。但页面列出的需求领域是浏览器自动化、定理证明、法律金融任务等，**没有游戏**。换言之，环境市场付钱买的是智能体任务，游戏形态的环境目前没有显示出独立需求。

**剪藏之外还有一个正在成形的品类：AI life RPG。** RPGLife.ai 官网称 "Your AI coach analyzes your ideal life vision and creates personalized skill trees tailored just for you."；Vibelitia 的定义是 "An AI life RPG turns goals, habits, and routines into adaptive quests, progression, and feedback that help real-world momentum feel visible."，并称 "Good gamification should not pressure people into impossible streaks."（均【一手】，取自官网）。两者的后半句都与 LifePlay 的"反馈前置"洞察同构。但两家都没有披露用户规模，也**都没有说明完成的任务如何被核验**。另有搜索层面的弱证据显示：把"会替用户办事的智能体"和"经验任务界面"结合起来的产品，目前还没有出现【二手】。

---

## 四、跨案例核心要点

### 要点 1：先分清游戏在替你做什么

| 功能 | 含义 | 最强证据 | 最弱环节 |
|---|---|---|---|
| 内容即玩法 | 知识写进规则，玩就是练 | Duolingo 的收入规模 | 学习效果默认不成立，除非测量（Game-Anything 规则 12） |
| 反馈外壳 | XP、金币、等级贴在原有行为上 | Levla 的定价结构 | 最容易被做成"菜单" |
| 情感载体 | 角色或宠物承载依恋 | Finch 的留存数字 | 美术成本不可压缩 |
| 日更钩子 | 全员同题，每天回来 | Krillion 的访问量 | 变现不透明，爆发不可控 |
| 训练环境 | 人机共用一套规则 | Game-Anything 的设计 | 市场需求不在游戏域 |

同一个方向可以对比两支：既有研究记下 Habitica（RPG 系统支）年收入约 500 万美元量级；Finch（情感载体支）的第三方估算下限约为每月 70 万美元、月活约 1000 万【二手】。差别更像在载体，而不在系统有多完整【推断】。

### 要点 2："像游戏"有可执行的验收标准

把 Game-Anything 的规则转成一组自检问句（均【一手】，应用为【推断】）：

1. 玩家一轮的动作是"在东西上操作"（瞄准、放置、拖动、计时），还是从几个文字按钮里挑一个？
2. 删掉一条决定性规则，这一局的结果会不会变？
3. 这个领域里人们本来就爱做的事是什么，游戏是不是那件事？
4. 能不能用一句话说出一条让人意外的规则？
5. 旁边围观的人能不能看懂、跟着猜？

### 要点 3：留存的三个杠杆

- **首次会话跑通完整奖励闭环。** Levla 把"设习惯、经历战斗、拿到奖励、烟花音效"整体前移；Game-Anything 第 4 步要求让真人玩头两分钟，看能否自己找到目标和第一个动作。
- **不惩罚。** Levla 不因漏做扣血扣装备；Vibelitia 明确反对"不可能的连续记录"。
- **可展示的成果物。** Levla 的装备和宠物截图被用户主动发到 Reddit 和 Discord，而不是靠邀请按钮。

### 要点 4：变现结构的共性

免费层服务传播，会员以前置的年付和终身为主，不放广告，不出售数值优势。国内的对应形态是 15–30 元的一次性买断。

### 要点 5：切入点是人群的文化钩子

考公与科举、RuneScape、刘晓艳、冷门答案，都是让人"还能这么玩"的第一反应。钩子决定第一眼，系统决定留不留。

### 要点 6：计分规则要奖励难以表演的东西

Krillion 按答案冷门程度计分，刷努力量没有用；Game-Anything 规则 11 要求 "informed play beats random"；Levla 会员不加速。三者都在让分数与真实能力或真实贡献绑定。

### 要点 7：AI 改变成本结构，不改变稀缺项

Levla 约八成代码由 AI 写，角色仍靠手绘；许辉总结的做法是"一个人加一个 AI"；刘晓艳行动是 B 站 AI 创作赛的参赛作品。代码不再是瓶颈，玩法判断、情感载体、人群洞察仍是。

### 要点 8：积分换实物有可行的形态

芭芭农场和许辉案例里的"心愿商店"是同一个结构：奖励由发行方或用户自己定义，不可转让，没有二级市场。这与既有设计里"积分永不变现"的红线相容，区别在于奖励是不是钱、能不能流通【推断】。

### 要点 9：失败与收缩的模式

处方游戏获监管背书后仍商业失败；刘晓艳行动从"开源可改"收缩为"只发安卓包"；Game-Anything 的文档与现状存在时差；许辉案例里需要用户自己填内容的版本评分更低。

---

## 五、与既有研究的对照

**被印证的**

- "游戏化的本质是反馈前置"：Vibelitia 的品类定义几乎逐字同构。
- "积分不挂真钱"：Levla 的金币不可变现；平台模式补充了一个相容的形态（要点 8）。
- "社区互动是最强留存杠杆"：Levla 的增长靠相邻社区和用户自发的成果分享。

**需要修正的**

- "生活事务 RPG 化十余年未长成大产品"应拆成两支：RPG 系统支增长有限，情感载体支的规模明显更大。差别在载体，不在系统【推断】。
- "惩罚要温和"可以更强地说：Levla 这类新产品已经取消惩罚，并允许请假。

**新增的张力**

- 既有设计为了避开"又慢又花哨的效率工具"，把界面定为"指挥室"而非"游戏世界"。Game-Anything 的判据说明，这不是画面预算的问题，而是**交互里有没有"由规则决定结果的动作"**的问题。按该判据，阶段 1a 是菜单。
- 因此 G2 要检验的"反馈前置能否驱动持续使用"，在 1a 里只能检验最弱的那一层（能量余额加每日战报）。Levla 的留存改善来自首次闭环、不惩罚和可展示物，这三样 1a 都没有。**G2 通过或失败，都不能直接读成"游戏化有效或无效"**【推断】。

---

## 六、对 LifePlay 的启示

以下是供决策的选项，不是结论。

### 6.1 候选场景评估

| 候选 | 对应场景 | 证据 | 进入成本 | 与现行设计的关系 | 建议 |
|---|---|---|---|---|---|
| 习惯与技能养成，AI 教练发任务并验收 | S2 加 AI life RPG | 强 | 中 | 即场景 A | 保持主线；借 Levla 三杠杆（首次闭环、不惩罚、可展示物） |
| 知识资料整理，智能体交付 | 无直接商业样本 | 弱 | 中 | 即场景 B | 作为差异化保留，但不要把它当"游戏"来预期留存 |
| 把某类知识做成真游戏 | S1 | 中 | 高 | 未覆盖 | 阶段 2 之后用要点 2 的五问做小实验 |
| 人群皮肤化模板 | S3 | 弱 | 低 | 目标模板库的组织方式 | 低成本可试：模板按"人群 × 故事"组织 |
| 日更钩子 | S4 | 中低 | 低 | 阶段 2 的连续记录 | 只用作"每日战报"的回访钩子，不追流量生意 |
| 智能体训练环境 | S7 | 中 | 高 | 未覆盖 | 阶段 3 以后再评估；市场需求不在游戏域 |
| 平台留存引擎、处方数字疗法 | S5、S6 | 中 | 很高 | 不适用 | 不进入：前者需要平台，后者需要监管与支付方 |

### 6.2 对现行设计的具体启示

1. **给 G2 的结论加限定。** 阶段 1a 验证的是"能量与战报这层反馈是否足以让发起人持续使用"，不是"游戏化是否成立"。建议在验收口径里写明，避免通过被误读【推断】。
2. **把要点 2 的五问纳入设计评审。** 阶段 2 引入游戏壳时逐条回答；尤其是"删掉一条计分规则，验收结论会不会变"，它和项目规则九"测试验证意图"是同一件事【推断】。
3. **G1 应包含一次完整的奖励时刻。** 现行标准是"10 分钟内到达第一个被验收的任务"；Levla 的证据指向"到达并拿到一次奖励"【推断】。
4. **不惩罚已经在设计里，可以明确说出来。** 连续拒判自动降难度与 Levla 的做法同向。阶段 2 引入连续记录时，同步引入请假和跳过【推断】。
5. **模板库按人群组织。** 现行是 10 条以上的目标模板；许辉案例提示，同一个骨架配上人群专属的叙事，辨识度和转化都不同。可以按"人群 × 故事皮肤"组织，并把"打开就知道今天做什么"作为模板质量的硬标准【推断】。
6. **为变现和分发预留。** 问题 Q3（开源免费还是订阅）可以参考：这一品类的惯例是免费层加年付或终身，国内是低价买断。"始于游戏"意味着入口是一个能被晒出去的东西；现行设计里的"模板化成长报告"天然适合做这个载体【推断】。
7. **情感载体可以不是 AI。** Finch 的宠物和 Levla 的角色都不与用户对话。现行设计排除了"用户与 AI 的情感依附"，但一个不对话的形象同样可以承载依恋，前提是它和"教练"这个智能体明确分开【推断】。
8. **阶段 3 以后的选项：人机同规则。** Game-Anything 的包描述是 "Players and AI agents share the same rules, seeds and rewards."。LifePlay 的纯函数结算器、验收留证和对账已经是可重放的；在此基础上可以把"教练"在留出目标上的表现做成评测，这是 RPGLife.ai 等同类产品没有的东西【推断】。

---

## 七、证据缺口与待复核项

| 项 | 现状 | 建议的核实方式 |
|---|---|---|
| Krillion 的流量、开发者身份、变现 | 只有剪藏截图 | 查 Similarweb 或 Semrush 公开页；找开发者本人账号 |
| Levla 的收入、留存、广告数据 | 仅播客自述 | 看 Starter Story 文字稿或创始人公开账号 |
| 小红书案例的全部数字 | 一次公开搜索无相关命中 | 在小红书站内搜索；或请提供店铺链接 |
| Game-Anything 的套件数、75% 阈值、模板数 | 未逐项核对 | 本地跑 `ga verify`；清点 `harness/reuse` |
| 刘晓艳行动与刘晓艳本人的关系 | 未见声明 | 查看 B 站 UP 主说明或向团队确认 |
| Habitica、Finch 的官方收入 | 无官方数字 | 暂以第三方区间表述 |
| Akili 在 2025–2026 年的现状 | 未查到 | 查 Virtual Therapeutics 公告 |
| 未覆盖的场景 | 微信小游戏平台数据、Zombies, Run!、Fortune City | 需要时另开一轮 |

---

## 八、来源清单

**剪藏原文**（用户本地目录 `21-ai-play-life/11-ai-play-life-clipping`）

1. 机器虾《4 天 5200 星：这个项目把知识做成了能玩的游戏》，2026-12-10，https://mp.weixin.qq.com/s/LH0iPEXGHPp0rgymJ-ROUg
2. 晚点再听LaterCast《一款习惯追踪应用怎样做到月收入近两万美元丨Starter Story》，2026-12-20，https://mp.weixin.qq.com/s/3Xc5ACEuqde8bahxVxi2oQ
3. stackzeng《恐怖如斯，krillion 答题小游戏，10 月访问量 1.5 亿》，2026-11-11，https://mp.weixin.qq.com/s/nn2CUDwBUDHhKFl4clwuYA
4. stackzeng《目瞪口呆，krillion 每日答题站月访问突破 4.3 亿》，2026-12-14，https://mp.weixin.qq.com/s/RBcq-Ln3wl6AA8e9mUa7MA
5. 随风《B站爆火的刘晓艳行动，把背单词做成了射击游戏》，2026-12-23，https://mp.weixin.qq.com/s/zo6-WmqVgKi5NhCPs9RlPQ
6. 许辉本辉《卖游戏化小工具，一份14块9，挣了10W+》，2026-12-23，https://mp.weixin.qq.com/s/USx2AL9XuoaPco8OhnYUEg

**一手来源**（2026-12-25 核对）

7. Game-Anything 仓库接口：https://api.github.com/repos/HKUDS/Game-Anything
8. Game-Anything README：https://github.com/HKUDS/Game-Anything/blob/main/README.md
9. Game-Anything 产品规则：https://github.com/HKUDS/Game-Anything/blob/main/integrations/skills/game-anything/references/product-rules.md
10. npm 包信息：https://registry.npmjs.org/game-anything
11. 刘晓艳行动仓库接口：https://api.github.com/repos/gityuanbao/liuxiaoyan-action
12. 刘晓艳行动 README 与版权声明：https://github.com/gityuanbao/liuxiaoyan-action
13. 刘晓艳行动 B 站视频数据：https://api.bilibili.com/x/web-interface/view?bvid=BV1bNsb6fENp
14. Krillion 站点：https://krillion.io
15. Levla 官网：https://levla.app
16. RPGLife.ai：https://rpglife.ai
17. Vibelitia 博客：https://vibelitia.com/blog/ai-life-rpg
18. MainQuest 对比页（厂商自发布，2026-01-22）：https://www.mainquest.net/best-life-gamification-apps
19. Duolingo 2026 年第三季度股东信（SEC 8-K 附件，2026-11-03 提交）：https://www.sec.gov/Archives/edgar/data/1562088/000162828026069474/q3fy26duolingo9-30x26share.htm
20. Kahoot! 退市公告（2024-01-23）：https://am.gs.com/en-int/advisors/news/press-release/2024/kahoot-delisted-from-oslo-bors-following-successful-acquisition-led-by-goldman-sachs-asset-management
21. Prime Intellect 环境计划（2025-10-27）：https://www.primeintellect.ai/blog/scaling-environments-program
22. NordiCHI 2026 论文元数据：https://api.crossref.org/works/10.1145/3821402.3830132

**二手来源**（未逐页核对原件）

23. CBNData《生鲜电商，为什么都在做小游戏？》，2020-07-28：https://www.cbndata.com/information/79278
24. Deconstructor of Fun《How Wellness App Finch Uses Gamified Widgets to Drive Retention》：https://www.deconstructoroffun.com/blog/x0hd2ssr80y5n7gv0w967pg7hwd7tl
25. Starter Story 节目页：https://podcasts.apple.com/us/podcast/starter-story/id1856101070
26. Starter Story 关于 Levla 的帖文：https://www.instagram.com/p/DhOZK4UGMKu
27. Britannica 词条 Wordle：https://www.britannica.com/topic/Wordle
28. NYT 社媒账号（2026 年 100 亿局）：https://x.com/NYTimesPR/status/2136103715363008612
29. Scopely 收购 Niantic 游戏业务公告：https://www.scopely.com/en/news/scopely-to-acquire-niantic-games-business-which-includes-pokemon-go-one-of-the-most-successful-mobile-games-of-all-time
30. Forest 官网：https://forestapp.cc
31. Kahoot! 2023 年第二季度报告：https://kahoot.com/files/2023/08/2Q23_Kahoot_quarterly-report.pdf
32. Akili 并入 Virtual Therapeutics：https://www.mobihealthnews.com/news/akili-merge-virtual-therapeutics-34m-deal
33. a16z《Investing in Preference Model》：https://a16z.com/announcement/investing-in-preference-model
34. Epoch AI《An FAQ on reinforcement learning environments》：https://epoch.ai/gradient-updates/state-of-rl-envs

---

## 附：取证说明

- 原定由 7 路并行取证 agent 分别核验，因其模型通道不可用全部失败，另做 1 次探针重试仍失败。所有核验改由主会话直接完成，范围相应收窄：Game-Anything、刘晓艳行动、Krillion、Levla、Duolingo、Prime Intellect、RPGLife.ai、Vibelitia 为一手核对，其余为二手。
- 知识库（gbrain）中没有本项目相关的历史结论，项目上下文以仓库文档为准。
- 仓库文件快照与取证脚本保存在 `.agents-temp/research-20261225/`，属临时文件，可清理。
