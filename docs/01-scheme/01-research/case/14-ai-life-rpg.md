# 案例拆解：AI life RPG（RPGLife.ai 与 Vibelitia）

> 上游：[以游戏为切入点与手段的业务场景研究](../01-research-game-as-means-scenarios.md) §三末段
> 拆解日期：2026-12-26 ｜ 证据核对：两家官网于 2026-12-25 核对；定价页与应用商店页面于 2026-12-26 补核
> 标注：【一手】本次直接核对原始来源｜【二手】媒体或第三方｜【未证实】仅见于转述｜【推断】本文的分析判断
>
> **证据提示：这是一个正在成形、还没有跑出头部产品的品类。本篇的依据是两家产品的官网、定价页和应用商店页面，以及一篇厂商自发布的对比文；只有下载量级的信号，没有收入数据。它是本清单里与 LifePlay 最直接相关的案例。**

## 一句话

一批新产品正在把"人生 RPG"和 AI 接在一起：AI 读你的目标，生成技能树和每日任务，再以教练的身份催你、夸你。它们对品类的定义与 LifePlay 的"反馈前置"几乎一字不差，但公开页面上没有一家说明两件最要紧的事：生成的任务靠不靠谱，完成的任务算不算数。

## 1. 案例概览

| 项 | RPGLife.ai | Vibelitia |
|---|---|---|
| 口号 | "Turn Your Life Into An Epic RPG" | 把习惯、目标和日常变成 AI 生成的任务 |
| 定位 | "Your life, as an RPG—with AI skill trees and quests that match you." | "An AI life RPG turns goals, habits, and routines into adaptive quests, progression, and feedback that help real-world momentum feel visible." |
| AI 做什么 | 分析理想生活愿景，生成个人化的技能树和任务；教练"nudges you forward and celebrates wins"；日志有 AI 陪伴 | "AI helps generate quests that fit the person, not just the category." |
| 奖励 | 应用描述称可赚 "Explorer Coins"，用于兑换礼品卡等真实奖励【一手，Google Play 应用描述】 | Pro 解锁更多装饰和高阶陪伴者路线【一手】 |
| 定价 | "Free to start • No credit card required"；Google Play 页面未列内购 | "Create free account"；定价页列 Free 每月 0 美元、Pro 每月 12 美元 |
| 平台 | iOS、Android | 网页版先行，未见应用商店上架 |
| 用户规模 | 未披露；Google Play 显示 1,000 次以上下载，无可见评分 | 未披露；全站没有用户数 |
| 任务完成如何核验 | 未说明 | 未说明 |

以上均【一手】，取自官网、定价页和应用商店页面。

## 2. 要解决的痛点

### 2.1 目标用户

想用游戏的方式管理个人成长，却被现有的"人生 RPG"工具门槛挡住的人。他们不想花几个小时自己搭建一套系统，也不想面对一份和自己无关的通用任务清单。

### 2.2 痛点

| 小痛点 | 证据 |
|---|---|
| 现有工具什么都要自己设 | Habitica 一类产品要求用户自己定义任务、难度和奖励（见 Habitica 案例） |
| 通用任务不贴合个人 | "AI helps generate quests that fit the person, not just the category."【一手】 |
| 清单只记事，没有上下文 | "The difference between a simple checklist and an AI life RPG is context."【一手】 |
| 努力看不见 | "help real-world momentum feel visible"【一手】 |

最后一行值得停下来看。这句话和 LifePlay 的核心洞察完全一致：现实里的努力要很久才见效，需要一个东西让它立刻可见【推断】。

### 2.3 既有方案为什么不够

人生 RPG 工具把"设计游戏"的工作留给了用户：你得知道自己的技能树长什么样、今天的任务是什么。AI 能替用户做这一步。这是这个新品类存在的理由【推断】。

### 2.4 付费方

用户。两家都从免费开始。Vibelitia 的定价页公开了两档，Pro 每月 12 美元；RPGLife.ai 的商店页面未列内购，是否有付费档不明【一手】。

## 3. 如何解决痛点

### 3.1 核心循环

说出想要的生活 → AI 生成技能树和任务 → 完成任务获得成长 → AI 教练提醒并庆祝 → 用日志反思 → 生成更多任务【推断，基于官网描述】。

### 3.2 痛点与机制对照

| 痛点 | 机制 | 为什么对得上 |
|---|---|---|
| 不会设计自己的成长系统 | AI 从目标里提取技能，生成技能树 | 把最难的一步交出去 |
| 任务与我不相关 | 任务按地点、角色画像和当前旅程生成 | 每个人的任务不一样 |
| 清单没有上下文 | AI 教练带着目标上下文与用户对话 | 对话里记得"我要成为什么" |
| 努力看不见 | 属性、经验、进度反馈 | 与其他习惯 RPG 相同 |
| 没人鼓励 | 教练催促并庆祝 | 情绪支持由 AI 提供 |

### 3.3 游戏在这里承担的功能

**反馈外壳**，加上 AI 带来的两样新东西：**个性化生成**（任务和技能树不用自己搭）和**AI 情绪陪伴**（教练与日志里的陪伴者）。

### 3.4 关键取舍

| 刻意做的 | 刻意不做的 |
|---|---|
| AI 生成一切结构 | 不让用户手工搭建 |
| 教练主动提醒和庆祝 | 不做任务核验 |
| 对连续记录保持克制："Good gamification should not pressure people into impossible streaks." | 不用连续记录施压【一手】 |

## 4. 商业模式与增长

- **免费起步，按限额收费。** RPGLife.ai 只写了"Free to start"和"No credit card required"【一手】。Vibelitia 的定价页列出 Free 与 Pro 两档，Pro 每月 12 美元【一手，2026-12-26 核对】。免费档的限额是看板上 3 个进行中的任务、每日 1 次任务生成和 3 次重掷、每日 10 条陪伴消息；Pro 相应为 6 个、每日 3 次生成和 9 次重掷、50 条，并解锁高阶任务与装饰【一手】。
- **规模极小或未知。** RPG Life 在 Google Play 是 1,000 次以上下载、无可见评分；Levelium 50 次以上；Life RPG: Habit Tracker 500 次以上【一手，2026-12-26 核对】。只有 MainQuest 自称 9000 多名用户，属厂商自述、未经第三方验证。Vibelitia 未披露。没有一家披露收入。
- **品类拥挤而同质。** 搜索可见的同类还有 MainQuest、GoalOS、Levelium、Life RPG 等，描述高度相似【二手】。收费方式各不相同：MainQuest 卖终身版，89 美元限 200 个席位；Life RPG: Habit Tracker 是应用内购买，每项 0.49 到 9.99 美元；Levelium 是可选订阅，价格只在应用内显示；GoalOS 免费起步【一手，2026-12-26 核对】。

## 5. 成功经验

1. **把"搭建"交给 AI。** 这是对 Habitica 最大的痛点的直接回应，也让产品的第一步从"填表"变成了"说一句话"【推断】。
2. **一句话说清自己。** "Stop scrolling. Start leveling." 和 "help real-world momentum feel visible" 都是可以直接拿来用的表达【一手】。
3. **对压力保持克制。** Vibelitia 明确表示不该用不可能的连续记录逼人【一手】。
4. **教练的角色是催和夸。** 反馈及时，且带有情绪【一手】。

## 6. 失败教训与代价

1. **没有一家说明任务怎么核验。** 用户说自己完成了，系统就记一笔。积分记录的是自述，不是事实。这与 LifePlay 设计里反复提防的"打卡异化"是同一个问题【推断】。
2. **AI 生成的任务没有质量标准。** 生成得贴不贴合、难度合不合适，全凭模型发挥，外界无从判断。
3. **AI 陪伴越过了某条线。** RPGLife.ai 的日志功能写着 "AI companion helps you process wins, fears, and breakthroughs"【一手】。这正是 LifePlay 明确排除的方向：让用户对 AI 产生情感依附。既有研究记录过这条路的风险。
4. **品类还没有跑出来。** 多款功能相似的产品，应用商店里可见的下载量都只是几百到一千多次，只有 MainQuest 自称 9000 多名用户。可能是机会，也可能是需求本身不够强【推断】。
5. **对比信息不可信。** 这个领域里常见的"最佳人生游戏化应用"榜单，多半是厂商自己写的【一手，见 MainQuest 页面】。

## 7. 对 LifePlay 的启示

1. **这就是 LifePlay 的直接竞品。** 它们做的是 LifePlay 场景 A 的一部分：AI 拆解目标、发放任务、给出反馈。LifePlay 不能在"AI 生成任务"上 claim 差异化，因为大家都有【推断】。
2. **差异只能在"验收"上。** 证据等级、纯函数结算、对账，这些是同类产品完全没有的东西。它们解决的是同一个问题：怎么知道用户真的做到了【推断】。
3. **AI 陪伴不能做。** RPGLife.ai 的日志陪伴是一个现成的反例，它把 LifePlay 的排除项变成了卖点。LifePlay 的教练只能执行职能，不承接感情。
4. **借它们的表达。** "让现实里的进展可见"比"指挥室"更容易让人明白这个产品是干什么的【推断】。
5. **它们验证了需求方向，没有验证规模。** 可以据此确认方向，不能据此预期市场。
6. **"让 AI 替用户干活"这一步还没人走。** 搜索范围内没有看到把"替用户执行任务的智能体"和"任务成长界面"结合起来的产品。这是 LifePlay 场景 B 的位置【二手，搜索层面的弱证据】。

## 8. 证据与来源

一手（2026-12-25 核对）：

- RPGLife.ai 官网：https://rpglife.ai
- Vibelitia 博客《What Is an AI Life RPG?》：https://vibelitia.com/blog/ai-life-rpg
- MainQuest《Best Life Gamification Apps》（2026-01-22，厂商自发布）：https://www.mainquest.net/best-life-gamification-apps

一手（2026-12-26 核对）：

- Vibelitia 定价页：https://vibelitia.com/pricing
- Google Play 上的 RPG Life：https://play.google.com/store/apps/details?id=app.rpglife.mobile
- MainQuest 官网：https://mainquest.net
- Levelium 官网：https://www.levelium.app
- GoalOS 官网：https://goalos.io
- Google Play 上的 Life RPG: Habit Tracker：https://play.google.com/store/apps/details?id=com.life.rpg.habit.tracker.app

二手：

- Deedsworn 的人生 RPG 对比指南：https://deedsworn.com/guides/life-rpg-app

未核实项：RPG Life 在 App Store 的评分、评分人数与内购（访问被重定向到中国区，未能取得）；各产品的实际用户数与收入；Levelium 的订阅价格。
