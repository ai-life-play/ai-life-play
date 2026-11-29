---
title: "Claude-Code-Game-Studios 这个 34k Star 的开源项目，把整个工作室搬进了终端"
source: "https://mp.weixin.qq.com/s/WnmI9HxsAXHU3CZ5SQy1XA"
author:
  - "[[青鱼学AI]]"
published:
created: 2026-11-29
description: "Claude-Code-Game-Studios 用 49 个智能体、74 条命令、15 个钩子复刻了一家游戏公司：总监守护愿景、主管镇守领域、专家执行落地。作者实测重流程档盲评垫底，故默认极简；铁律是解析通过不等于跑过。适合独立开发者把越写越乱的 AI 项目拉回正轨。"
tags:
  - "clippings"
---
青鱼学AI 青鱼学AI *2026年11月9日 18:00*

## 它在解决什么问题

GitHub 上最近有个很火的项目：Claude-Code-Game-Studios，一个模板仓库，34.2k Star、4.6k Fork，MIT 协议。它做的事一句话能说清：把一个 Claude Code 会话，变成一家游戏开发工作室。

为什么需要成体系的组织架构来写游戏？因为一个人用 AI 做游戏，很快就会发现：AI 什么都能写，但同时也什么都不拦。硬编码的魔法数字它随便写，还经常无视设计文档。

这个项目的做法是把一家游戏公司的组织架构，整个装进了你的 Agent 会话。从创意总监到 QA 测试员，49 个“AI 员工”各司其职，设计、开发、测试、发布各有各的规矩。

---

## 它到底是什么

项目的口号很直白： **“Turn a single Claude Code session into a full game development studio”**——把一个 Claude Code 会话，变成一个完整的游戏开发工作室。

形态出乎意料地朴素：一个 GitHub 模板仓库，没有安装包，没有图形界面，`git clone` 下来就是你的游戏项目起点。

里面装的东西，可以浓缩成五个数字：

- • **49 个 AI 智能体** ：模拟一家游戏公司的全员编制；
- • **74 个斜杠命令** ：从头脑风暴到上线热修的完整“生产线”；
- • **15 个自动化钩子** ：后台的“质检员”；
- • **14 条按路径生效的编码规则** ：各部门做事的规则“红线”；
- • **62 个文档模板** ：GDD、架构决策记录、冲刺计划……都是现成的骨架。

它不绑定引擎：Godot 4、Unity、Unreal 5 各配了一整套。

![图片](https://mmbiz.qpic.cn/sz_mmbiz_png/5o3ZMFY5Xrgqz5KvicKK5kHWMNAtjiccicQciblT8ibia9NBXiccic9pIlJxAcrfLPL20VgW2XTsbOeK72MOJSNjWf2tb8qWlicO117W5h9z2ibia0u4Vk/640?wx_fmt=png&from=appmsg&watermark=1#imgIndex=0)

---

## 核心设计一：49 个“AI 员工”

49 个智能体分成三层：

**第一层：总监层（3 个）**——创意总监、技术总监、制作人。分别守护游戏愿景、技术方向和进度范围。

**第二层：部门主管层（8 个）**——主策划、主程序、美术总监、音频总监、叙事总监、QA 负责人、发布经理、本地化负责人。

**第三层：专家层（38 个）**——玩法/引擎/AI/网络/工具/UI 程序员，系统/关卡/经济设计师，技术美术、音效设计师、写手、性能分析师、DevOps、安全工程师、QA 测试员、无障碍专家、直播运营、社区经理……

重点在协作规则上。这 49 个角色仿照了真人公司的运转方式：

- • **纵向委派** ：总监→主管→专家，逐级下达任务；
- • **横向咨询** ：同级可以互相请教，但不能越界替别人做决定，更不能改别人领域的文件；
- • **冲突上报** ：设计冲突找创意总监，技术冲突找技术总监，跨部门变更由制作人协调。

三个引擎各有一套专家班组：Godot 组熟悉 GDScript、Shader、GDExtension；Unity 组掌握 DOTS/ECS、Addressables、UI Toolkit；Unreal 组能聊 GAS、蓝图和 CommonUI。

![图片](https://mmbiz.qpic.cn/sz_mmbiz_png/5o3ZMFY5XrjzxwujxO0bYkUibJozuyXlHLRFmgFia29bicKic8hAdse6ZRFtaB98pj3RQGOSZBZzN1MbkwQ2XMhT9XS6iciaChFvS9XZyYQAKWQdE/640?wx_fmt=png&from=appmsg&watermark=1#imgIndex=1)

---

## 核心设计二：74 条斜杠命令，串起一条完整的生产线

49 个员工有了，怎么指挥？答案是靠 74 个斜杠命令，覆盖一款游戏从“一个模糊的念头”到“上线修补丁”的完整生命周期。

挑几个关键节点感受一下：

**创意阶段** ：`/brainstorm` 头脑风暴，`/design-system` 设计核心系统，`/art-bible` 建立美术圣经——把风格钉死，防止 AI 每次生成的美术都对不上调。

**拆解阶段** ：`/create-epics` 把大目标拆成史诗，`/create-stories` 再拆成一个个可验收的用户故事。

**开发阶段** ：`/dev-story` 领取一个故事开工，`/story-done` 走完验收流程才能关闭。

**质量关卡** ：`/code-review` 代码评审、`/design-review` 设计评审、`/balance-check` 数值平衡检查、`/smoke-check` 冒烟测试、`/security-audit` 安全审计。

**生产管理** ：`/sprint-plan` 排冲刺计划，`/milestone-review` 里程碑评审，`/bug-triage` 缺陷分诊。

**发布运营** ：`/release-checklist` 发布清单、`/launch-checklist` 上线清单、`/hotfix` 热修、`/day-one-patch` 首日补丁、`/localize` 本地化。

还有一个很有意思的设计： **团队编排命令** 。敲一个 `/team-combat`，系统直接拉起一个跨部门的战斗系统“作战小组”，支持策划、程序、数值、QA 同时上岗协同攻坚。`/team-narrative`、`/team-ui`、`/team-release` 同理。

从灵感到上线，每个环节都有对应的命令。

![图片](https://mmbiz.qpic.cn/sz_mmbiz_png/5o3ZMFY5Xrj9vichvOXdjRAlBDLWmcpTkjHnzVUT1gA0sfSWbFdEeUjbSrXq2gVn0ic8hCpJDJeclXiaiaY6Ao4MVYEjic0Man7X1MXWib2ks68sM/640?wx_fmt=png&from=appmsg&watermark=1#imgIndex=2)

---

## 核心设计三：后台的“质检员”和“红线”

提示词和钩子的差别在强制性。

> **提示词是“口头嘱咐”，Hooks 是“写进制度的门禁”。前者靠 AI 自觉，后者直接拒收。**

举三个钩子的例子：

**提交校验** ：每次 `git commit`，钩子自动检查有没有硬编码的魔法数字、TODO 格式对不对、JSON 是否有效。开篇说的“魔法数字”问题，在源头就会被拦下。

**设计文档读取保护** ：AI 试图一次读取超过 40KB 的设计文档时，会被直接拒绝，强制它按章节索引分段读取。这一手很妙，既防止上下文窗口被撑爆，又逼着 AI“翻目录找重点”，而不是囫囵吞枣。

**子智能体审计** ：每个子智能体的调用都有日志；如果子智能体领了任务简报却没交出简报规定的文件会直接触发告警。

再看 14 条按路径生效的规则。所谓的按路径生效，就是 **你改哪个目录的代码，哪条红线自动进行识别** ：

- • 改 `src/gameplay/**`（玩法代码），强制要求数据驱动取值、必须用 delta time、禁止混入 UI 引用；
- • 改 `src/networking/**`（网络代码），强制服务器权威、消息版本化；
- • 而 `prototypes/**`（原型目录），标准大幅放宽，但必须留下 README 和假设记录。

最后是 62 个文档模板：GDD（游戏设计文档）、UX 规范、ADR（架构决策记录）、冲刺计划、无障碍检查表……AI 写文档不用从零编格式，直接套成熟骨架。

---

## 严谨程度设计

这套系统有个“严谨度（rigor）”设置，分三档，写在 `project.yaml` 里：

- • **minimal（极简）** ：Game Jam 节奏。不强制写 GDD，文档极简，最少 QA 证据，单人评审；
- • **standard（标准）** ：5 个必需的 GDD 章节，标准 QA 证据，精简评审；
- • **full（完整）** ：8 章全量 GDD，每一类故事都要完整 QA 证据，全部总监评审。

作者拿 **同一份游戏简报** ，用不同严谨度各构建了一款游戏。结果：

标准档在写出第一行游戏代码之前，先生成了 **30 份文档，耗时 58 分钟** ；极简档只需要 1 份简报就开工。

最后请两名盲评者外加一次人工试玩给游戏排名： **标准版本，垫底。**

作者的结论很坦诚：多出来的那 29 份文档，得来的是“可追溯性”，但买不来“更好的游戏”。所以这个项目的默认值是极简模式。

但极简不等于完全放手，它留了两个口子。

一是 **按系统加严** ：可以只把战斗系统单独调到完整档（毕竟战斗系统值得认真对待），其他系统维持极简档。这就是所谓的好钢用在刀刃上。

二是一条 **所有档位通用的铁律** ：

> **“A parse check is not a run”——解析通过，不等于跑过。**

任何改变玩家所见内容的故事，必须真的启动游戏、实际观察、把截图存进 `production/qa/evidence/`，才算完成。极简档可以豁免自动测试，但永远不能豁免实际观察的过程。

![图片](https://mmbiz.qpic.cn/mmbiz_png/5o3ZMFY5XriaAfX3MX3Evz6EWKZXKAwEYdNQXpZUXAODqicLYib6WES03EkEiaQmCiaVeiaPA9piaG88ibgmdh72RgskVGhJqIc4KiaTibkeJpicrGSvmA/640?wx_fmt=png&from=appmsg&watermark=1#imgIndex=3)

---

## 协作，而非自动驾驶

这个项目在 README 里明确声明： **它不是自动驾驶系统。** 它定义的标准协作协议是：

**先提问 → 给出 2-4 个带利弊分析的选项 → 用户拍板 → 展示草稿 → 批准后才写入文件。**

你的角色是这家公司的最终决策者。AI 团队负责提出正确的问题、尽早发现错误、保持项目有序，但方向盘始终会在你手里。

**这套系统给你的不是更多劳动力，而是一套制衡机制。**

---

## 上手指南

前置条件：Git、Claude Code 订阅（Node.js 22+）、Python 3、Bash 环境（Windows 用 Git Bash 自带的即可），推荐再装个 jq。

四步：

1. 1\. 克隆模板：`git clone https://github.com/Donchitos/Claude-Code-Game-Studios.git my-game`
2. 2\. 进入项目 **根目录** （有 `CLAUDE.md` 和 `project.yaml` 的那一层），启动 `claude`。这里藏着新手最容易踩的坑： **一定要在根目录启动。** 在 `src/` 之类的子目录里启动，钩子、规则和 ask-first 权限模式会全部静默失效，你可能毫无察觉。
3. 3\. 运行 `/start`，系统会判断你处于哪个阶段。没有想法、有个模糊概念、已有设计文档、还是已有进行中的项目——然后分别引导。
4. 4\. 按需选路：`/brainstorm` 想点子 → `/setup-engine godot` 配引擎 → `/create-stories` 拆任务 → `/dev-story` 开工。

注意：目前项目主要在 Windows + Git Bash 上开发验证，macOS 和 Linux 能跑，但桌面通知还没接通。

成本：需要 Claude Code 付费订阅，token 消耗跟着严谨度档位浮动；大部分专家默认用便宜模型。

![图片](https://mmbiz.qpic.cn/sz_mmbiz_png/5o3ZMFY5Xrgvvtia4ibibzv1DQbqMiaZlFSLbibjYSia79yCdUWyBBZ13xV5d5hNw2lKVQcgk387ic0FMzwWo0QmiayATqtKWicGAc8hcGq9V8iaoroe0/640?wx_fmt=png&from=appmsg&watermark=1#imgIndex=4)

---

## 横向对比

“用 AI 做游戏”这条路上已经有不少产品了，挑三类有代表性的。

通用多智能体框架里最出名的是 MetaGPT（约 45k+ Star）和 ChatDev（约 27k Star），它们用“虚拟软件公司”的角色分工自动产出软件。虽然概念同源，但不懂游戏开发，也不接引擎。

Godot-MCP、Unreal-MCP、Unity 官方 MCP 这类工具，让 AI 直接操控引擎编辑器：创建场景、写脚本、模拟输入、截图检查。

Rosebud AI 这类 vibe coding 平台走第三条路：浏览器里描述一句想法，直接生成能玩的游戏，零代码零安装。

放一张图对比：

![图片](https://mmbiz.qpic.cn/mmbiz_png/5o3ZMFY5XrjntpCozvx3kKxe3T043wH0DzhUWfQNkeTZDHBqSiaFDNe1CqB4X6Djnjg6V7GMlMibPx9GgalCcuCIZA789LJJqoOHPCP6E3MQ0/640?wx_fmt=png&from=appmsg&watermark=1#imgIndex=5)

三类工具和这个项目互不冲突：你完全可以在这套编排制度下，让 AI 员工拿 MCP 工具去实际操控引擎。

---

## 适合谁？不适合谁？

先交代两句实情：这个项目很年轻——**全仓库到现在只有 43 次提交，还没有正式 release** ，使用上等于直接跟着 main 分支走。要不要现在就用，掂量着来。

**你大概率需要它，如果：**

- • 你是独立游戏开发者，或“一个策划 + AI”、“一个程序 + AI”结构的小团队；
- • 你已经在用 Claude Code，苦于项目越写越乱；
- • 你想用 AI 提效，但不想放弃流程控制权和设计纪律；
- • 你不做游戏，但想学习“多智能体如何组织成一支有纪律的队伍”——这套组织设计本身就值得所有 AI 工程师借鉴。

**你暂时不需要它，如果：**

- • 你期待“一句话生成完整游戏”——那是 Rosebud 的场景；
- • 你没有 Claude Code 订阅——它强绑定 Anthropic 生态；
- • 你做的是普通软件项目——去看 MetaGPT 更合适；
- • 你只是做个一次性小玩具——49 个智能体的设计确实有点杀鸡用牛刀。

---

## 写在最后

回头看，这个项目最打动我的地方，是它用游戏行业最传统的组织架构、职责边界、质量关卡等等成功管住了 AI。

模型能力这块，各家的差距会一直缩小。但还没解决的是怎么把一堆 AI 组织起来、长期做一个正经项目。

感兴趣的现在 clone 下来，跑一下试试。

---

项目地址：https://github.com/Donchitos/Claude-Code-Game-Studios

评论区聊聊：你用 AI 做游戏、做项目时，踩过最大的坑是什么？觉得有用的不妨点个赞吧。

**微信扫一扫赞赏作者**