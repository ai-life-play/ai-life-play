---
title: "OpenGame 是一个开源的「超级游戏 agent」"
source: "https://mp.weixin.qq.com/s/3Dc3Sngq23yA19ZM9wnMsA"
author:
  - "[[布鲁斯AI]]"
published:
created: 2026-11-29
description: "开源的超级游戏 agent：25 个可玩模板、12 个 MCP 工具、18 本手册，改皮比从零写靠谱；五道自动验收后才算 ready。附六条冷水。"
tags:
  - "clippings"
---
布鲁斯AI 布鲁斯AI *2026年11月27日 13:13*

先说结论： **OpenGame 是一个开源的「超级游戏 agent」，Apache 2.0。**

它不去赌模型能不能从一句 prompt 里憋出一个好游戏。它先把骨架搭好——25 个能玩、能改、带完整源码的模板，然后让你的 coding agent 在这上面改。

![竖版贴图](https://mmbiz.qpic.cn/mmbiz_jpg/CdQJh2zs0Yrs2YRrtbU1sz3LzaeXty4nXLxELiaQDh28hChKgib4UmUaunSNxtTAZtEa2XenTZJV10AZGoF0Z0zVia6QqqSXrDpCm4yiaFYXPnY/640?from=appmsg#imgIndex=0)

## 先说它长什么样

![模板封面](https://mmbiz.qpic.cn/mmbiz_jpg/CdQJh2zs0YoCUTicuV325FXersJNQmtxk6PCESxSZps8jeINFb2zNaCBgxibumAETpjq6Gf3eibUgwsYJlZpeMjpgODvd0L0q8KgckCsuz87e4/640?from=appmsg#imgIndex=1)

上面这六张不是概念图，是仓库里 `templates/games/` 目录下的官方封面：赛博屋顶跑酷、霓虹夜路赛车、海上灯塔的七个风暴夜、夜行列车上的三封旧信、吞噬城市变身怪、算术闸门带兵冲锋。

跨度这么大，是因为它的目标不是「做一个游戏」，是「做一类游戏」。

![它是什么](https://mmbiz.qpic.cn/mmbiz_jpg/CdQJh2zs0Yo902KBCQCytOQJ8l1vDGML1NgnOEsgNjlicOXeqd6WF6BrOsoouWF0ib29BjHgCXwT0ibg7npdQ65vTxrx4xjuRRxIMUXotjlVibc/640?from=appmsg#imgIndex=2)

拆开看是三层：一层是本地跑的 Game Studio（React + Node），一层是 MCP 工具面（12 个工具），一层是喂给 agent 的技能与手册（1 个入口技能 + 18 本参考手册）。

agent 用你的，模型 key 也是你的——README 里叫 BYOA + BYOK。

![agent 墙](https://mmbiz.qpic.cn/sz_mmbiz_jpg/CdQJh2zs0YrkgnwkPV5qNCA2DW5gzD4uh2RuCIPtzFiasfiboNl7bq4zhia1gk9eLXwPRdL7LdexTbW8sAaDXKdupeaesl0QSaiboDou70tRuzc/640?from=appmsg#imgIndex=3)

官方那张 agent 墙，22 个本地 agent 都能接：WorkBuddy、Codex CLI、Claude Code、OpenCode、Hermes、Gemini CLI、Cursor Agent、Kimi、Qwen、Copilot、Aider、Devin、Trae……

这条设计挺关键：它没有绑定自家模型，也没要求你去注册一个账号。你本来在用什么 agent，就继续用什么。

## 一句话之后发生什么

![流水线](https://mmbiz.qpic.cn/sz_mmbiz_jpg/CdQJh2zs0YricLsicDoClqB4T6ycqVCro7syPAD0BTxpMtb6ZUdnVt1Pj0u4K9PicnEaCalNV44X3rf5somtYBsPuInC8h568ciaOD6Fyibr0ytw/640?from=appmsg#imgIndex=4)

五步：选骨架或写需求 → 生成工程文件 → 补美术音乐配音 → 跑验证与试玩 → 出封面出预告发布。

每一步都有对应的工具。第 3 步可以走多模态网关，也可以全靠程序化生成——零 API 成本。第 4 步是它和「生成器」最大的分水岭，后面单独说。

## 改，比从零写更靠谱

![Remix](https://mmbiz.qpic.cn/mmbiz_jpg/CdQJh2zs0YpibggOibIDC9nvYSb61W20AXhXnPVmwv7gNZ02vxT9pKKdcicMPYytG1wV1fwE7eM0JiaBricF2f8mrjvSuT192X2hwkibkM0z9c8mU/640?from=appmsg#imgIndex=5)

这是它最核心的判断：把「做游戏」拆成机制和皮。

**Remix** 是一键 fork：点一下得到一份属于你的草稿，操控、调参旋钮、自动化测试钩子全都接好了。

**Re-style** 是换世界、换角色、换画风：物理和胜负规则不动，只换调色板、贴图、精灵、音乐。

为什么这样更靠谱？因为模型不用重新发明双跳手感、连击节奏、难度曲线——这些已经写在模板里，并且被测试过。

![工程结构](https://mmbiz.qpic.cn/mmbiz_jpg/CdQJh2zs0Yoo95AaDmBMTfib72BLBQibhJ2pm7t11ouBX9NpCUjBUwIgPpebees8CGP0JP6vOFjjT0RLAyxkzKNJFVH1qxLpMWo6NxnoWeUWU/640?from=appmsg#imgIndex=6)

一个模板长这样：`index.html` 是入口，`logic.js` 是确定性逻辑（能被模拟器直接跑），3D 的自带 Three.js，再加四份设计文档——玩法计划、美术方向、资源清单、验收记录。

没有一步是黑盒。你要接手改，随时能读。

![三个模板](https://mmbiz.qpic.cn/sz_mmbiz_jpg/CdQJh2zs0YpSLYuQs8vyStvKmeag1ePnwJ0l8Cx0XQWzeOnutOFTqqEOIgVU1I6cbZL9Gz3RQxOp20peQlzMlr1UtOYibydRhUptKkbKSDNA/640?from=appmsg#imgIndex=7)

三个不同品类的例子：屋顶跑酷（3D 平台）、霓虹赛车（3D 竞速）、灯塔守夜（动漫风生存叙事）。

同一个骨架系统能撑住三种玩法，说明它抽象的是「游戏工程」，不是「游戏模板」。

![9:16](https://mmbiz.qpic.cn/sz_mmbiz_jpg/CdQJh2zs0Ypf1FamDjIDI3Y62fQKkRIgS8XBs1dOvuoBBEiaVWh9hSGLf2Dnwt4L8lwoUwdia1Y5DvlkIJcDttb78VnXcB3sJMkNz0lvGmiczQ/640?from=appmsg#imgIndex=8)

官方封面里还有一套竖版的：9:16 不是把横版裁一裁，是单独一条产品线，专门为手机和试玩广告准备。

## 它自己验收，不等你看

![QA](https://mmbiz.qpic.cn/mmbiz_jpg/CdQJh2zs0Yr3TYWGxfBVeBibdAibK8ksiabDJlbrCHlicoOyM9oSkKpiaw5jbsh8dSObgEoqg7b4Z5lLwzofEDgleOjEjicLUa0Hibub9Ea8iaHWQJM/640?from=appmsg#imgIndex=9)

AI 做游戏最大的坑是「写完就跑不起来」。它把验收做成了流水线，一共五道：

**逻辑校验** ：查入口、CDN 白名单、必须导出的确定性接口，再跑 50 tick 冒烟测试，每 tick 少于 5 毫秒。

**三层平衡模拟** ：不开浏览器，直接跑逻辑——强路线要真能赢、弱路线要吃力、挂机要输得干脆，全程 2500 tick 内。

**无头浏览器试玩** ：1 到 4 个客户端真按键，测手感、测 390×844 竖屏布局、测资源加载、测控制台有没有报错。

**截封面** ：直接从游戏画布抓 1280×720 的干净 PNG。

**自动预告片** ：录三段各 5 秒的真实画面，拼一条约 19 秒的「标题 + 集锦 + Play Now」，渲染成 MP4。

三层模拟那一条最有意思：它不只验证「能赢」，还验证「不该赢的时候赢不了」。难度曲线是不是真的存在，机器跑一遍就知道。

## 十二个工具，一条流水线

![MCP](https://mmbiz.qpic.cn/sz_mmbiz_jpg/CdQJh2zs0YqTgwtFv2ZA84Ef9ybwjOg5pYSSDIJxYZQb0SroVUj3ibZvxd8Dl9icY1nAvJlJ76AE9IPYTFg5JjWTFRVPfMib0Uww0w4Tb4xwzU/640?from=appmsg#imgIndex=10)

全部走本地 stdio MCP，命名统一用 `openmotion_game_*` 前缀——为了老宿主和适配器不用改代码。

从建草稿、读文件、批量写文件，到校验、模拟、试玩、截封面、出预告、切换状态、发布到本地货架，一条链都在。

另外两个：`openmotion_media_use` 看有哪些多模态模型可用，`openmotion_assets_use` 真正生成图、乐、配音、视频，还能一键发网页链接。

## 没 key 也能做一个游戏

![BYOK](https://mmbiz.qpic.cn/sz_mmbiz_jpg/CdQJh2zs0Yo4x5sB3U7NasIKuxjI4UwaiacJBGUCtHXkhkpr31yuVlMWvicf12GxiaYDDCQ6wfdwyIasPmfFibia0jhEiaFoAbFia4fkj29PE5GuIg/640?from=appmsg#imgIndex=11)

游戏不只有代码，还要立绘、贴图、背景乐、配音、音效、3D 场景。

它把这些接进了多模态网关：图可以用 GPT Image 2.6、Seedream 5.5、Nano Banana 2、FLUX；音乐 ElevenLabs Music v2 或 Suno v4；配音 ElevenLabs v3、BytePlus TTS 2、Kokoro；短片 Wan 2.7、Seedance 2.5。

但关键在右边那列——**每一项都有零 key 回退** ：程序化 Canvas/SVG 精灵、Web Audio 实时合成、字幕式对白、引擎内动态镜头、代码里直接合成的音效、程序化几何与着色器。

意思是：一分钱不花，也能做出一个完整的游戏，只是美术风格会朴素些。

## 还给 agent 带了 18 本手册

![Skills](https://mmbiz.qpic.cn/mmbiz_jpg/CdQJh2zs0Yr6jQxMyAoJR1oL99IoibfQQXTRkHibdnWYqftG5DNBWSZfricmD2rSz610xwkxCLoZpIhhqox5Haw7IeZbwDERa7eOibQYtibEOctc/640?from=appmsg#imgIndex=12)

工具决定能做什么，手册决定做到什么水平。

18 本按域分类：设计与结构（需求书规范、品类与核心循环、设计系统）、3C 与手感（3C 模块、手感打磨、生产流程）、表现与听觉（风格化、贴图、2D/3D 动画、程序化运动、音频）、试玩广告与验收（9:16 规格、质量闸门、评审量表）。

这也是它和「套壳生成器」最实在的区别：它把「什么叫好」写成了 agent 能读的文档。

## 从能玩，到能发出去

![分发](https://mmbiz.qpic.cn/mmbiz_jpg/CdQJh2zs0YpXhpEb3tD54gSKVdEga7O78VBH2EibMPdicGWQLy0LYtSyZlgQuxl2Aj3XxC64mmRB4uTEoHzVKtGFMaCmWBH1iaoo7VNs0bKszQ/640?from=appmsg#imgIndex=13)

左边是今天能用的：发布到本地货架（带游玩计数、收藏、一键 Remix）、一键打包 + 云端分享链接、9:16 试玩广告、导出干净的自包含 HTML5 工程。

右边是路线图：精选 Top 100 模板、自定义域名、AppLovin / Unity Ads / Meta / TikTok 的打包预设、微信小游戏 / 抖音小游戏 / 小红书 / itch.io / Poki 的引导式发布、多模型实时对战沙盒。

注意右边那句——**小程序平台目前还是「导出工程 + 手工包一层」** ，不是一键。

![试玩广告](https://mmbiz.qpic.cn/mmbiz_jpg/CdQJh2zs0Yru0Imia5K0icapibvVTuTuF57sv3wF3PHTqRDnakozPrI8FSgPY4XDJqGjbLibzCnibd24PQ7vfvOmYMQNk4jMzBLkTgGgIyECemv4/640?from=appmsg#imgIndex=14)

试玩广告这条线单独说，因为它是整个项目里最商业化的一块：首帧就能玩（不做开屏动画）、带手势教学、25 秒的短关卡曲线、末帧带商店跳转、整包一个 HTML 直接投。

这是给做手游投放的人准备的——把素材生产从外包周期里拿出来。

## 它用了什么

![技术栈](https://mmbiz.qpic.cn/sz_mmbiz_jpg/CdQJh2zs0YrONhv63HRflgIbbAMz7IgdnoU3ZNbZAgke6x20zqGIUZdb2bsyXsnnlBQM3kg2bONcUQZnGwaFAr8ict6XmBwwqImwGR9qEogQ/640?from=appmsg#imgIndex=15)

没什么花活：Studio 是 React 19 + TypeScript 5.9 + Vite 6 + Tailwind 4 + Zustand；运行时是 Node 原生 HTTP 加 Puppeteer Core；MCP 走 stdio；预告片用 FFmpeg 合成。

一个细节值得记：3D 模板里的 Three.js 是 **随包自带** 的，不走 CDN。因为模板要能离线跑、能整包发出去——CDN 白名单甚至写进了校验规则。

![本地](https://mmbiz.qpic.cn/sz_mmbiz_jpg/CdQJh2zs0YpOQUBg4YDya2avsjWZ4BibxEAn6aibmfSoXbuNmxaNsXnO6r2Yur1B3UnRpf1EVP5uX67p0AGFN7wfA0QGkZY3WMvicMvXDzfE30/640?from=appmsg#imgIndex=16)

所以它必须在你的机器上跑：Git、Git LFS、npm、Node.js 22.18+，clone 后 `npm ci` 再 `npm run build:studio`。

数据目录用 `MOTION_DATA_DIR` 指到仓库外面，让游戏、素材、key 跟代码分开——这样拉更新不会把你的东西冲掉。

## 先知道的六件事

![限制](https://mmbiz.qpic.cn/mmbiz_jpg/CdQJh2zs0YrSxdNjzyWCr9GqQcSWyomZQBDAlbMMocNOx6PWzf1vqtUd4JHDJSATz9IWiaVHRhibD8DofCnKT6KAhPK1hN5S5GmJr8c0Mrp9o/640?from=appmsg#imgIndex=17)
- **装起来不轻松**

	。四个依赖一个不能少，还得自己 build 一次 Studio
- **强模型才出好货**

	。Remix 用便宜模型够；想冲 3D 和着色器，得换 Claude、Codex、Gemini 这一档
- **一键发布还没到**

	。微信、抖音、小红书小游戏仍是导出工程再手工包一层，官方写在路线图里
- **模板是起点不是终点**

	。25 个模板能玩能改，但离商业级成品还差美术、数值、长线运营
- **素材版权要自己判**

	。AI 生成的图、乐、配音，用于商业投放前该查的还得查
- **生态里有付费入口**

	。开源栈本身不收费，但 README 里在推自家 OpenDesign Go 的模型订阅
![生态](https://mmbiz.qpic.cn/mmbiz_jpg/CdQJh2zs0YqUyEta1JdEapQSaNlhG7l8Lt6uiaUpwpzwZkNuRuCcPMnX2TuIibYoNku8ibibfsN8wYd1ibFuZXndv6Ky8QT0NXu734ia6jiaJ7iaTVE/640?from=appmsg#imgIndex=18)

它也不是一个人的周末项目：built-by-opendesign 的标记、沿用的 openmotion 工具前缀、中英日三语文档、Discord 和飞书群，都说明这是 OpenDesign 产品线里的游戏分支。

许可 Apache 2.0，可商用。

## 所以它值得看什么

![结论](https://mmbiz.qpic.cn/mmbiz_jpg/CdQJh2zs0YqS6fVkjrB1A1de0ibkWatZ9RFwCgLncuM95t8v7wBGL5vYDMFd70SxJfMovToicHC0tqVkbvSBthhp8A5Zgny5AEhL1icJyz6tIk/640?from=appmsg#imgIndex=19)

它真正的判断是： **让模型从零写游戏，是让它做最不擅长的事。**

所以它给一副验证过的骨架，让模型专心换皮、调参、补内容——然后把验收也自动化，跑完五道才允许标 ready。

这也顺手把「AI 做游戏」从演示推进了一步：不是生成一个能跑的 demo，而是产出一个带设计文档、带验收记录、能被人接手继续改的工程。

![图片](https://mmbiz.qpic.cn/mmbiz_jpg/CdQJh2zs0YrEwfdquMfrdkfnklpzc6FPDrXzjhXeWeGYyZL3CKNEA7MvdneWiasYA6gDJxsEY7oll1aUwLhsznYYJZ7MsBw4EKfEzrBfpr5g/640?wx_fmt=jpeg&tp=wxpic&wxfrom=5&wx_lazy=1#imgIndex=20)

尽快转存，以免被删！

https://pan.quark.cn/s/050f381b395b

https://pan.xunlei.com/s/VOrwPKercKjS8cldc\_ol5cI0A1?pwd=724j#

![图片](https://mmbiz.qpic.cn/sz_mmbiz_png/CdQJh2zs0YoZH6yEpcUicTUXxxADrlVFEic14Fpk2pcics7w4mjjjbqYwsjeUKl1Ym12mwsI0D8icUwH9u9zB3gw6sBr6vQyDibRAgGAZHVD2gVg/640?wx_fmt=png&from=appmsg&wxfrom=5&wx_lazy=1&tp=webp#imgIndex=0)

Hermes Desktop 桌面客户端下载

迅雷：https://pan.xunlei.com/s/VOuBmUBxY2oSOuH93xJdKBiaA1?pwd=u2yk#

夸克：https://pan.quark.cn/s/8bf383c9f83b

**微信扫一扫赞赏作者**