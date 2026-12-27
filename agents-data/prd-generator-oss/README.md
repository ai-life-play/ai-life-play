# 逆向 PRD 索引：14 个案例

> 生成日期：2026-12-26；2026-12-27 为 3 个案例补了原型和页面级设计　　工具：Tencent-PRD-Generator 技能（prd-generator-oss 1.0.0）
> 依据：[案例拆解](../../docs/01-scheme/01-research/case/00-index.md)，一篇拆解对应一份 PRD
> 性质：依据公开资料对已上线产品做的**逆向 PRD**，用来研究其产品方案。不是产品方的内部文档，产品方未曾确认。

## 怎么读

- **一个案例一个项目目录。** PRD 与目录同名，文件名以 `-prd.md` 结尾，每份开头链接到依据的案例拆解。
- **默认只写 PRD，不做页面。** 11 份没有原型、截图、页面流程、埋点和附录 B，每个功能章依次是功能描述、业务规则、数据字段说明、异常处理，有证据时再加状态流转。Levla、Finch、Habitica 3 份补了原型和页面级设计，只覆盖核心循环所在的章，见下文“带原型的 3 份”。
- **业务规则只写产品做了什么。** 经验、教训、实验结果和用户反应留在案例拆解里，不进规则表。
- **公开资料里没有的取值不猜。** 一律写 `[待确认-需PM补充]`，并汇总到每份的附录 C。
- 章节依次是项目背景、产品概述与业务模式、产品功能说明、非功能需求、上线策略（有上线时间线证据的 9 份才有）、附录。

## 证据标注

| 标注 | 含义 |
|---|---|
| 【一手】 | 直接核对过原始来源：仓库文件、官网、公司公告与财报、监管机构页面、平台接口 |
| 【二手】 | 媒体报道、第三方估算、用户评论 |
| 【未证实】 | 只见于转述，没有找到独立来源 |
| 【推断】 | 逆向整理者的分析判断，不是事实 |
| 案例拆解未注明证据层级（…） | 规则出自案例拆解里没有标证据层级的表格，如"关键取舍""痛点与机制对照" |
| 2026-12-26 核对、2026-12-25 核对 | 该取值在案例拆解里有带日期的核对记录。其余【一手】取值沿用案例拆解的标注，整理 PRD 时没有再逐条复核原件 |

## 清单

“正文待确认”是正文里 `[待确认-需PM补充]` 的处数，“附录 C”是附录 C 待补充表的行数。“lint”是技能自带的机器校验分数，满分 100，这 14 份都是 0 个错误。扣分来自两类提醒：附录 C 标题里有“待补充”字样（14 份都有），以及功能章没有“页面交互说明”小节（没做原型的章都有，见下一节）。

| 编号 | 案例 | PRD | 功能章 | 业务规则 | 正文待确认 | 附录 C | lint |
|---|---|---|:-:|:-:|:-:|:-:|:-:|
| 01 | [Game-Anything](case-01-game-anything/game-anything-prd.md) | [拆解](../../docs/01-scheme/01-research/case/01-game-anything.md) | 6 | 26 | 42 | 8 | 84 |
| 02 | [刘晓艳行动](case-02-liuxiaoyan-action/liuxiaoyan-action-prd.md) | [拆解](../../docs/01-scheme/01-research/case/02-liuxiaoyan-action.md) | 5 | 18 | 29 | 10 | 86 |
| 03 | [游戏化小工具](case-03-gamified-planner-tools/gamified-planner-tools-prd.md) | [拆解](../../docs/01-scheme/01-research/case/03-gamified-planner-tools.md) | 6 | 15 | 44 | 9 | 84 |
| 04 | [Levla](case-04-levla/levla-prd.md)（带原型） | [拆解](../../docs/01-scheme/01-research/case/04-levla.md) | 5 | 25 | 71 | 13 | 94 |
| 05 | [Krillion](case-05-krillion/krillion-prd.md) | [拆解](../../docs/01-scheme/01-research/case/05-krillion.md) | 5 | 19 | 43 | 10 | 86 |
| 06 | [Duolingo](case-06-duolingo/duolingo-prd.md) | [拆解](../../docs/01-scheme/01-research/case/06-duolingo.md) | 5 | 18 | 46 | 11 | 86 |
| 07 | [Finch](case-07-finch/finch-prd.md)（带原型） | [拆解](../../docs/01-scheme/01-research/case/07-finch.md) | 5 | 18 | 62 | 9 | 90 |
| 08 | [Habitica](case-08-habitica/habitica-prd.md)（带原型） | [拆解](../../docs/01-scheme/01-research/case/08-habitica.md) | 5 | 21 | 69 | 10 | 92 |
| 09 | [Wordle 与 NYT Games](case-09-wordle-nyt-games/wordle-nyt-games-prd.md) | [拆解](../../docs/01-scheme/01-research/case/09-wordle-nyt-games.md) | 4 | 13 | 32 | 10 | 88 |
| 10 | [芭芭农场与多多果园](case-10-babafarm-duoduo-orchard/babafarm-duoduo-orchard-prd.md) | [拆解](../../docs/01-scheme/01-research/case/10-babafarm-duoduo-orchard.md) | 5 | 17 | 28 | 10 | 86 |
| 11 | [Kahoot!](case-11-kahoot/kahoot-prd.md) | [拆解](../../docs/01-scheme/01-research/case/11-kahoot.md) | 6 | 22 | 33 | 9 | 84 |
| 12 | [EndeavorRx](case-12-endeavorrx/endeavorrx-prd.md) | [拆解](../../docs/01-scheme/01-research/case/12-endeavorrx-akili.md) | 5 | 11 | 27 | 7 | 86 |
| 13 | [Prime Intellect 环境计划](case-13-prime-intellect-environments/prime-intellect-environments-prd.md) | [拆解](../../docs/01-scheme/01-research/case/13-prime-intellect-environments.md) | 5 | 19 | 39 | 11 | 86 |
| 14 | [AI life RPG](case-14-ai-life-rpg/ai-life-rpg-prd.md) | [拆解](../../docs/01-scheme/01-research/case/14-ai-life-rpg.md) | 5 | 20 | 45 | 9 | 86 |

合计 72 个功能章、262 条业务规则、正文待确认 610 处、附录 C 待补充事项 136 项。

## 带原型的 3 份（2026-12-27）

只做了核心循环所在的章；其余章保持纯文字，并在范围里写明“本章未做原型”。

| 案例 | 做原型的章 | 页面、状态和弹窗 | 截图 | 流程图 | 建议埋点 | lint | 单文件演示 |
|---|---|:-:|:-:|:-:|:-:|:-:|---|
| [Levla](case-04-levla/levla-prd.md) | 3.1 到 3.4 | 8 | 8 | 5 | 17 | 94 | [case-04-levla-v1-0-demo.html](case-04-levla/case-04-levla-v1-0-demo.html) |
| [Finch](case-07-finch/finch-prd.md) | 3.1、3.2 | 5 | 5 | 3 | 10 | 90 | [case-07-finch-v1-0-demo.html](case-07-finch/case-07-finch-v1-0-demo.html) |
| [Habitica](case-08-habitica/habitica-prd.md) | 3.1 到 3.3 | 6 | 6 | 4 | 16 | 92 | [case-08-habitica-v1-0-demo.html](case-08-habitica/case-08-habitica-v1-0-demo.html) |

这三份 PRD 的变化：3.0 增加整体页面流程图；有页面的章依次是功能描述、业务规则、页面交互说明、数据字段说明、异常处理、埋点需求，有状态流转证据的章再加状态流转（小节编号顺延）；附录 B 登记原型页面。

需要知道的三点：

- **原型是示意性重画，不是真实界面。** 依据的是公开资料里的机制信息。页面布局、元素、文案和数值都是【推断】，数值只用来示意规则之间的关系；原型里的示意取值已列入各份附录 C。由系统触发、原型里没有对应点击的流转，在页面交互说明里写成文字，不画连线。
- **风格与主色是整理者选的。** 用户没有指定，风格用技能在未指定时的缺省“扁平”；主色取自各产品官方页面声明的主题色（Levla `#304354`、Habitica `#6133B4`、Finch `#72CAFC`，2026-12-27 取得），依据记在各项目 `spec/screens.json` 的 `style.source`。Finch 的主色偏浅，原型里主色底上的文字改用深色以保证可读。换风格或换主色后重出截图和流程图即可。
- **演示还没有发布。** 每个项目目录里的 `<目录名>-v1-0-demo.html` 是单文件演示，用浏览器双击打开就能点；没有发布到在线地址，所以附录 B 里只有一句占位说明。发布方式待定。

## 检查结果（2026-12-27 复核）

| 检查 | 结果 |
|---|---|
| 技能 `lint` | 14 份都是 0 个错误。提醒只有两类：L-105，附录 C 标题里有“待补充”字样，14 份都有；L-411，功能章没有“页面交互说明”小节，出现在没做原型的章。机器分数 84 到 94，每个提醒扣 2 分 |
| 技能 `check prd` | 14 份都是 0 个错误。提醒全部是 PEND-001，即正文里的待确认标记，交付时按“有若干项待补充、见附录 C”处理 |
| 技能原型闸门 | 带原型的 3 份跑 `check all`（页面地图、风格、原型、流程图、PRD），都是 0 个错误。流程图连线自检都是 0 错误 0 提醒；单文件演示的自检通过 |
| Mermaid | 28 个代码块（每份 1 个时序图、1 个流程图）全部可解析 |
| 结构与溯源 | 自写的确定性检查通过：章节与编号、表格列数、业务规则的证据标注、案例文档链接、正文数字能在案例拆解里找到。带原型的 3 份另查了图片存在、页面交互说明的节数与页面登记一致、没页面的章写明未做原型；页面交互说明里的数值已声明为示意，不做数字溯源 |
| 英文引文 | 38 处英文引文全部能在对应的案例拆解里找到 |

## 复检

在仓库根目录运行，把项目目录换成要查的那一份：

```bash
python D:\mydocs\ref-projs\Tencent-PRD-Generator\scripts\prdkit.py --lang zh lint --project agents-data/prd-generator-oss/case-04-levla
python D:\mydocs\ref-projs\Tencent-PRD-Generator\scripts\prdkit.py --lang zh check prd --project agents-data/prd-generator-oss/case-04-levla
python D:\mydocs\ref-projs\Tencent-PRD-Generator\scripts\prdkit.py --lang zh check all --project agents-data/prd-generator-oss/case-04-levla
python D:\mydocs\ref-projs\Tencent-PRD-Generator\scripts\prdkit.py --lang zh bundle --project agents-data/prd-generator-oss/case-04-levla
```

后两条只适用于带原型的 3 个目录。

## 目录里的其他内容

Levla、Finch、Habitica 三个目录带原型：`prototype/pages/` 是原型页面，`prototype/assets/` 是生成的样式和交互脚本，`prototype/index.html` 是原型导航页，`images/` 是截图和流程图，`spec/screens.json` 是页面登记，`spec/flows/` 是流程图定义，`<目录名>-v1-0-demo.html` 是单文件演示。

其余 11 个项目目录下只有技能初始化生成的骨架，本轮没有用到：`images/`、`prototype/` 是空目录，`spec/screens.json` 是空的页面清单，`.prdkit/check-state.json` 是 `lint` 的提醒计数。
