# 案例拆解：Finch

> 上游：[以游戏为切入点与手段的业务场景研究](../01-research-game-as-means-scenarios.md) §三 S2
> 拆解日期：2026-12-26
> 标注：【一手】本次直接核对原始来源｜【二手】媒体或第三方｜【未证实】仅见于转述｜【推断】本文的分析判断

## 一句话

Finch 让人通过照顾一只小鸟来照顾自己：写下心情、完成一个小目标，换来让小鸟出门冒险的能量，它回来时长大了一点，还带着故事。它是这个清单里留存数字最好的习惯类产品，也把这类产品共同的争议摆在了台面上：依附一只虚拟宠物，算不算照顾好了自己。

## 1. 案例概览

| 项 | 内容 |
|---|---|
| 产品 | 自我照顾宠物应用：习惯、心情记录与小目标，换算成虚拟小鸟的能量【二手】 |
| 上线 | 2021 年 5 月【二手】 |
| 规模 | 月活约 1000 万（估算）【二手，Sensor Tower 口径】。Google Play 评分 4.9、65.2 万条评价、1000 万次以上下载；App Store 接口为 4.947 分、78.9 万条评分【一手，2026-12-26 核对】 |
| 留存 | 次日 54%，七日 37%；同期 Duolingo 为 51% 和 35%，Royal Match 为 40% 和 25%【二手，同上】 |
| 定价 | 免费使用，官方承诺核心功能永久免费；Finch Plus 每年 69.99 美元、每月 9.99 美元，家庭版每年 119.99 美元【一手，2026-12-26 核对】 |
| 收入 | 第三方估算差异极大：仅移动端约每月 70 万到 110 万美元；包含网页的口径有每月 300 万到 800 万美元的说法。没有官方数字【二手】 |
| 口碑反差 | 应用商店评分很高；Trustpilot 上 finchcare.com 为 2.4 星【二手】 |

## 2. 要解决的痛点

### 2.1 目标用户

想对自己好一点却做不到的人。应用商店的文案面向的是在情绪记录、习惯和低落情绪上挣扎的人【二手】。一篇研究它的论文标题说得更具体："Why do I continue to use an app daily if I don't need it: Living with A Gamified Self-Care App through Seasonal Depression"【一手，仅取得元数据】。

### 2.2 痛点：为自己做事没有动力

写日记、活动一下、按时睡觉，这些事有三个共同的麻烦：

| 小痛点 | 说明 |
|---|---|
| 没有人要求 | 不做也不会有任何后果 |
| 看不到回报 | 好处要很久以后才出现，甚至感觉不到 |
| 做不动 | 情绪低落的时候，连"为自己"这个理由都不够用 |

普通的习惯应用给出的答案是打卡和连续记录。对一个本来就在勉强支撑的人，断掉的那一天是又一次失败【推断】。

### 2.3 既有方案为什么不够

待办和打卡工具假设用户有内在动机，只是缺一个提醒。Finch 面对的恰恰是内在动机不足的人。它需要给一个"不是我也要做"的理由【推断】。

### 2.4 付费方与付费动机

用户订阅。付费买的是更多装扮和内容，而不是"能不能继续用"。免费版已经足够完整，这也是用户反复讨论"Plus 值不值"的原因【二手】。

## 3. 如何解决痛点

### 3.1 核心循环

完成一件小事或记下心情 → 获得能量 → 小鸟带着能量出门冒险 → 回来时长大一点、带回故事 → 用积累的奖励换装扮和房间布置 → 明天它还需要你【推断，基于公开玩法；官网对各环节的表述见第 9 节】。

### 3.2 痛点与机制对照

| 痛点 | 机制 | 为什么对得上 |
|---|---|---|
| 为自己做没有动力 | 受益者换成小鸟：你做的事让它能出门 | 对自己没耐心的人，往往愿意为另一个对象坚持 |
| 看不到回报 | 小鸟的成长、冒险故事、装扮 | 回报是看得见的，而且每天都有一点 |
| 事情太大做不动 | 把目标拆成很小的动作 | 门槛低到情绪低落时也能完成 |
| 不想被催 | 小鸟以陪伴的姿态出现，而不是责备 | 降低了"又没做到"的挫败感【推断】 |
| 忘了打开 | 桌面小组件：小鸟常驻在手机屏幕上 | 不用打开应用也能看见它 |

### 3.3 小组件：不打扰的提醒

一份行业分析这样描述它的作用："Widgets are a persistent real estate on a user's home screen."用户隔几分钟看一次手机，"widgets are providing passive value without an urgency to jump in"。与推送不同，小组件"do not get pushed down a queue, or go stale from disuse"【二手】。它把提醒变成了陪伴。

### 3.4 游戏在这里承担的功能

- **情感载体**：这是核心。小鸟承担了用户对自己的感情。
- **反馈外壳**：能量、冒险、装扮记录着每一点努力。

### 3.5 关键取舍

| 刻意做的 | 刻意不做的 |
|---|---|
| 把"它需要你"放在中心 | 不把连续记录和排名放在中心【推断】 |
| 小组件常驻，推送克制 | 不靠制造焦虑换打开 |
| 免费版完整 | 不把基本功能锁进订阅 |

## 4. 商业模式与增长

- **免费加订阅**。订阅价不高，卖的是装扮和更多内容【二手】。
- **口碑是主要增长来源**。搜索结果里反复出现"这么多人推荐"的说法【二手】。
- **留存是它最硬的数字**。按同一来源的口径，它的次日和七日留存都高于 Duolingo【二手】。

## 5. 成功经验

1. **把"照顾自己"翻译成"照顾它"。** 这是整个产品的支点。它绕过了自我照顾最大的障碍：觉得自己不值得费这个劲【推断】。
2. **情绪由一个不对话的形象承担。** 小鸟不是 AI，也不会说话。这正好避开了对 AI 产生情感依附的风险【推断】。
3. **提醒做成陪伴，而不是催促。** 小组件是这次研究里最值得记住的留存设计：可见、常驻、不索取。
4. **不惩罚。** 它没有把"没做到"变成损失。对于目标用户，这比任何奖励都重要【推断】。
5. **门槛低到情绪低落时也能跨过。** 一个很小的动作也算数。
6. **留存超过了一款每日语言学习产品。** 说明情感载体的拉力不亚于连胜【推断】。

## 6. 失败教训与代价

1. **付费墙带来困惑。** 新用户以为要付费才能用；老用户反复讨论 Plus 值不值，因为免费版已经够多【二手】。订阅的价值不清晰。
2. **账单与取消环节的口碑很差。** 应用商店评分很高，Trustpilot 只有 2.4 星，这种落差通常出在扣费和客服上【二手】。
3. **依附是不是好事。** 有评论认为它过分甜腻，并写道："forming a dependency on an app didn't feel sustainable or good for me in the long run"【二手】。对情绪脆弱的用户，这类产品的责任边界需要想清楚。
4. **收入是个谜。** 第三方估算相差十倍，说明外界并不真正了解它的生意。
5. **效果证据少。** 关于它的学术研究很少，现有研究的结论本次未能取得。

## 7. 对 LifePlay 的启示

1. **情感载体可以是与 AI 无关的形象。** 现行设计排除"用户与 AI 的情感依附"。Finch 说明依附的对象不必是一个会对话的智能体。LifePlay 可以让"能量"有一个不对话的形象，"教练"仍然只负责职能【推断】。
2. **提醒要可见而不催促。** 阶段 1b 计划的邮件和 IM 深链战报，可以朝"常驻可见"的方向设计，而不是"再不来就断了"【推断】。
3. **不惩罚是目标用户的前提。** 现行设计的拒判闭环给修正任务、连续拒判后降难度，与此一致。
4. **订阅要卖增值，不卖解脱。** 这与 Duolingo 的教训互为反面。
5. **警惕责任边界。** LifePlay 不面向心理健康需求，措辞上不要把自己包装成情绪支持工具。

## 8. 证据与来源

一手（仅元数据）：

- Wendy Zhou、Jichen Zhu，NordiCHI 2026 补充论文集，https://api.crossref.org/works/10.1145/3821402.3830132

二手：

- Deconstructor of Fun《How Wellness App Finch Uses Gamified Widgets to Drive Retention》：https://www.deconstructoroffun.com/blog/x0hd2ssr80y5n7gv0w967pg7hwd7tl
- Finch 官网：https://finchcare.com
- Google Play 页面：https://play.google.com/store/apps/details?id=com.finch.finch
- Trustpilot：https://www.trustpilot.com/review/finchcare.com
- Slate 对 Finch 的评论（2026 年 9 月）：https://www.slate.com/technology/2026/09/finch-app-self-care-wellness-review.html
- r/finch 关于 Plus 是否值得的讨论：https://www.reddit.com/r/finch/comments/1o9vdmv/those_with_finch_plusis_it_worth_it
- Systemaic 的产品拆解（引用 Sensor Tower）：https://www.systemaic.com/teardowns/finch-self-care

未核实项：官方公布过的用户数（只有评分与下载量）；小鸟在漏做一天时的具体处理；Trustpilot 低分的原因。

## 9. 补证记录（2026-12-26）

> 下列事实由取证子任务直接核对官网、帮助中心与应用商店。标 ✔ 的条目主会话已对照原文复核；未标 ✔ 的条目主会话没有逐条复核，引用前请自行确认。与本节冲突的正文表述，以本节为准。

| 事实 | 取值 | 来源 | 证据 |
|---|---|---|---|
| 定位原句 | "Your new self-care best friend."；"Daily self-care is finally fun — take care of your pet by taking care of yourself!" | https://finchcare.com | 一手 |
| 核心循环原句 | "Check off a goal or try a self-care activity. Earn energy to send your birb on an adventure."；"After an adventure, your birb returns with a story to share" | https://finchcare.com/about-finch | 一手 |
| 公司 | Finch Care PBC，一家公众利益公司 | 同上 | 一手 |
| Plus 定价 ✔ | 每年 69.99 美元；每月 9.99 美元；家庭版每年 119.99 美元；没有终身档 | https://help.finchcare.com/hc/en-us/articles/38755205001869-Finch-Plus-Pricing | 一手 |
| 免费与付费的边界 | "All of our core self-care features are (and will always be) free"；Plus 提供额外表情、每日折扣、额外奖励和全部 vibes | https://help.finchcare.com/hc/en-us/articles/37780200600589-Benefits-of-Finch-Plus | 一手 |
| 试用方式 | 使用 3 天后自动获得 Plus 预览，结束时自动关闭、不扣款；没有 7 天试用 | https://help.finchcare.com/hc/en-us/articles/38087066022285-Finch-Plus-Preview-Explained | 一手 |
| 商店数据（2026-12-26） | Google Play：4.9 星、65.2 万条评价、1000 万次以上下载；App Store 接口：4.947 分、788,648 条评分 | https://play.google.com/store/apps/details?id=com.finch.finch ；iTunes lookup 接口 | 一手 |
| 小组件 | "The widget shows you what your Finch is currently up to without opening the app"（2026-11-07 更新） | https://help.finchcare.com/hc/en-us/articles/39758423780621-The-Finch-Widget | 一手 |
| 好友互动 | Good Vibes 是免费的鼓励消息；Goal Buddies 是与好友共同完成同一个每日目标，官方称有伙伴的小鸟坚持目标的可能性是没有伙伴的 2 倍 | https://help.finchcare.com/hc/en-us/articles/37780369483533-Sending-Good-Vibes ；https://help.finchcare.com/hc/en-us/articles/37936388919693-Goal-Buddies | 一手（官方自述） |
| 官方的方法表述 | "We use streaks, gentle reminders, and mini-goals to help you stay motivated" | https://help.finchcare.com/hc/en-us/articles/37935669335309-Our-Approach-to-Self-Care | 一手 |
| 收入估算 | 第三方数据页标注为每月 100 万美元 | https://www.paywallscreens.com/apps/finch-mobile-paywall-c882 | 二手 |
