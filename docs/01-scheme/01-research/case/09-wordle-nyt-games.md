# 案例拆解：Wordle 与纽约时报 Games

> 上游：[以游戏为切入点与手段的业务场景研究](../01-research-game-as-means-scenarios.md) §三 S4
> 拆解日期：2026-12-26
> 标注：【一手】本次直接核对原始来源｜【二手】媒体或第三方｜【未证实】仅见于转述｜【推断】本文的分析判断
>
> **证据提示：年度局数和订阅数字现已核对到纽约时报公司的公告与财报原件；Wordle 单款游戏的日活官方从未公布，2023 到 2025 年的分项年局数仍是媒体转述。**
>
> 补充的官方原件见第 9 节。

## 一句话

Wordle 用"一天一题、全员同题、结果可以晒而不剧透"三个设计，在几个月里长成全球现象，纽约时报以"低七位数美元"买下它，当作订阅套餐的每日入口。它说明日更玩法最值钱的是回访习惯，而不是玩法本身；也说明这种爆发不可复制，连 Wordle 自己的游玩量也在回落。

## 1. 案例概览

| 项 | 内容 |
|---|---|
| Wordle | 每天一个单词、六次机会猜中的网页小游戏，2021 年 10 月上线，创造者 Josh Wardle【一手，收购公告存档，2026-12-26 核对】 |
| 被收购 | 纽约时报 2022 年 1 月 31 日公告收购，价格表述为 "low seven figures"，具体金额未披露；承诺对新老玩家免费、玩法不变【一手，公告存档经 Wayback 核对】 |
| NYT Games | 纽约时报的拼图与游戏板块：Wordle、Connections、Spelling Bee、Strands、填字等；2026 年内玩家合计完成超过 100 亿道谜题【一手，2026-12-26 核对】 |
| 订阅体量 | 2025 年第四季度末订户约 1278 万，其中捆绑与多产品订户 648 万；官方 10-K 把 Wordle 和 Connections 定位为最终转化为订户的免费游戏【一手】 |
| 年度总局数 | 2023 年约 80 亿；2024 年约 110 亿；2025 年 112 亿【二手】 |
| Wordle 年局数 | 2023 年 48 亿；2024 年 53 亿；2025 年 42 亿【二手】 |
| 单款日活 | 官方不公布。第三方估计 NYT Games 应用合计约 850 万日活【二手】 |

## 2. 要解决的痛点

### 2.1 两类用户，两种痛点

| 用户 | 要什么 | 痛点 |
|---|---|---|
| 玩家 | 每天几分钟的小挑战，做完有成就感，还能和朋友比 | 填字等传统谜语门槛高、耗时长；手机上的休闲游戏要么太长，要么没有"今天做完"的边界 |
| 纽约时报 | 让读者每天都来，而不只是有新闻时才来 | 新闻驱动的访问没有节律；填字受众在变老；需要新的每日习惯来支撑订阅 |

### 2.2 玩家侧：想要一个有头有尾的每日仪式

Wordle 的约束本身就是产品：一天只有一题，人人同一题，几分钟做完。它给的不是"无限内容"，而是"今天的这一件事做完了"【推断】。

### 2.3 平台侧：订阅需要每日理由

新闻可以随时看，也可以不看。拼图不同，错过一天就错过了。对一家卖订阅的媒体，每日谜题是比新闻更稳定的访问节律【推断】。

## 3. 如何解决痛点

### 3.1 核心循环

打开 → 猜今天的词 → 得到结果 → 把彩色方格发到社交圈 → 朋友看到后也来玩 → 明天再来【推断，基于公开机制】。

### 3.2 痛点与机制对照

| 痛点 | 机制 | 为什么对得上 |
|---|---|---|
| 想要短而有头有尾的挑战 | 一天一题，六次机会 | 有明确的开始和结束 |
| 休闲游戏让人一玩就停不下来，最后厌烦 | 每天只有一题，做完即止 | 稀缺让人期待，而不是消耗 |
| 想和朋友比，又怕剧透 | 分享的是由色块组成的战绩图，不含答案 | 每一次分享都是一条不剧透的邀请 |
| 一个人玩没意思 | 全员同题 | 结果可以直接比较，有共同话题 |
| 平台需要每日访问节律 | 一组每日谜题，各有固定时刻 | 让读者每天有理由打开 |

### 3.3 分享机制就是获客机制

结果是一排色块，看不出答案，只看得出用了几次。玩家晒的是自己的成绩，朋友收到的是一个可以马上参与的邀请。获客成本为零【推断】。

### 3.4 纽约时报的做法：买爆款，自己做爆款

Wordle 是买来的。Connections 是自己做的，被 Games 负责人称为 Spelling Bee 之后最成功的内部首发，现在是最热门游戏里的第二名，仅次于 Wordle【二手】。

## 4. 商业模式与增长

- **Wordle 本身不直接挣钱。** 收购后仍然免费游玩。它的价值在于把人带进 NYT Games，再由 Games 支撑订阅套餐【推断】。
- **收购价与回报。** "低七位数美元"买来的是每天数以千万计的回访入口【二手】。
- **增长靠产品组合，不靠单品。** Wordle 之外还有填字、Spelling Bee、Connections 等，彼此导流【二手】。

## 5. 成功经验

1. **把分享设计成不剧透的邀请。** 这一条决定了它能不能在社交圈里滚起来。可迁移的条件是：结果可以用一个图案表达，并且图案本身不泄露内容。
2. **稀缺制造习惯。** 一天一题，既让人期待，也防止一次玩腻。
3. **把门槛降到几分钟。** 不需要教程，不需要账号，打开就能玩。
4. **全员同题制造共同话题。** 它让比较变得自然，也让"今天的题"成为一个事件。
5. **平台把每日游戏当作订阅的入口。** 单个游戏不挣钱没关系，它带来的是每日访问，访问再被转化为订阅。
6. **爆款可以买，能力要自建。** 买了 Wordle，也做出了 Connections。

## 6. 失败教训与代价

1. **爆发不可复制。** Wordle 是一次性的现象，之后出现了大量同类产品，没有一个达到同样的高度。它的成功不能作为规划依据【推断】。
2. **就算是 Wordle 也会回落。** 年局数从 2024 年的 53 亿降到 2025 年的 42 亿【二手】。日更玩法的新鲜感会消退。
3. **迁移会伤害用户。** 被收购后搬到纽约时报平台时，一部分玩家丢失了历史战绩，引发抱怨。纽约时报游戏团队原本预计收购后日活会立刻下滑，结果留存比担心的好【二手】。
4. **游戏不透明。** 官方不公布单款日活，外界只能用年度局数估算。
5. **玩法本身没有壁垒。** 猜单词游戏在 Wordle 之前就存在，之后更是无数。壁垒是人群和习惯，而这两样已被占据。

## 7. 对 LifePlay 的启示

1. **每日战报可以做成可晒的东西。** 前提和 Wordle 一样：能一眼看懂，又不泄露内容。它是阶段 3 最自然的传播载体【推断】。
2. **一天一份，不要多。** 稀缺是日更钩子成立的前提。
3. **不要押注在单一玩法上。** Wordle 的回落说明，即使是定义了品类的产品也会降温。LifePlay 的"始于游戏"需要不止一个让人回来的理由。
4. **入口游戏和真正生意要分开看。** Wordle 不挣钱，NYT 的订阅才挣钱。对应到 LifePlay：让人回来的那个东西，和最终承载价值的东西，可以不是同一个。
5. **合并或迁移时保住用户的历史。** 现行设计把导出迁移包列为验收条件，方向正确。

## 8. 证据与来源

二手（均未逐页核对原件）：

- Britannica 词条 Wordle：https://www.britannica.com/topic/Wordle
- Ars Technica 对收购后留存的报道（2023 年 3 月）
- TechCrunch《Connections is The New York Times' most played game after Wordle》（2023 年 8 月）
- Fast Company 对 NYT Games 负责人 Jonathan Knight 的报道
- Northeastern News 引用纽约时报的年度局数（2023 年）
- 维基百科词条 The New York Times Games：https://en.wikipedia.org/wiki/The_New_York_Times_Games

未核实项：Wordle 单款游戏的日活（官方不公布）；2023 到 2025 年各款游戏的分项年局数（仍是媒体转述）；收购后分享方格的调整细节。

## 9. 补证记录（2026-12-26）

> 下列事实由取证子任务直接核对纽约时报公司的公告、财报与 SEC 文件。标 ✔ 的条目主会话已对照原文复核；未标 ✔ 的条目主会话没有逐条复核，引用前请自行确认。与本节冲突的正文表述，以本节为准。

| 事实 | 取值 | 来源 | 证据 |
|---|---|---|---|
| 收购公告 | 2022-01-31，标题 "Wordle Is Joining The New York Times Games"；"Wordle was acquired for an undisclosed price in the low-seven figures." | https://www.nytco.com/press/wordle-new-york-times-games/（现行站点原链接已失效，经 Wayback 快照 20220131213435 核对） | 一手（存档） |
| 收购时的承诺 | 对新老玩家保持免费，玩法不变："free to play for new and existing players, and no changes will be made to its gameplay" | 同上 | 一手（存档） |
| 起源 | 2021 年 10 月公开发布；11 月 1 日只有 90 人玩，近两个月后有 30 万人玩 | 同上 | 一手（存档） |
| NYT Games 的体量 | 2021 年被玩超过 5 亿次；2021 年 12 月 Games 订阅达到 100 万 | 同上 | 一手（存档） |
| 2026 年 ✔ | "players…together completed more than 10 billion puzzles"（2026-12-10 的新闻稿）；覆盖 Wordle、Connections、Spelling Bee、Strands，当年新增 Crossword、Mini、Midi | https://www.nytco.com/press/celebrate-your-2026-year-in-games/ | 一手 |
| 年度回顾 ✔ | 新闻稿 2026-12-10，标题 "Celebrate Your 2026 Year in Games With New York Times Games"；"New York Times Games is bringing back Year in Games, a data-driven, personalized experience for game players to celebrate achievements, review solving stats and learn more about their daily rituals throughout 2026."；"A personalized Year in Games is available for registered users and subscribers beginning Dec. 10."；个人统计来自 Wordle、Connections、Spelling Bee、Strands，当年新增 Crossword、Mini、Midi；统计足够的玩家可以选择分享一份总结 | 同上 | 一手 |
| 分享机制仍在 | 现行页面脚本里仍有生成色块表情与 "Wordle N/6" 文本的逻辑 | https://www.nytimes.com/games/wordle/index.html | 一手 |
| 订户规模 | 2025 年第四季度末：订户约 1278 万，其中数字版 1221 万，捆绑与多产品订户 648 万 | https://nytco-assets.nytimes.com/2026/02/Q4-2025-Earnings-Release.pdf | 一手 |
| 捆绑订阅的价值 | 捆绑与多产品订户的每用户平均收入为 12.92 美元，数字版整体为 9.72 美元 | 同上 | 一手 |
| 官方定位 | 10-K："Central to our strategy is our offering of a high-value subscription package — or 'bundle'"；Wordle 和 Connections 这类免费游戏的作用是把玩家"by eventually converting them into subscribers" | https://www.sec.gov/Archives/edgar/data/71691/000007169126000011/nyt-20251231.htm | 一手 |
