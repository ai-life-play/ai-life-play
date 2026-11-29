# AGENTS

## 基本原则

- 除非显式覆盖，否则本规则适用于本项目中的所有任务。
- 核心倾向：非琐碎工作，谨慎优先于速度；琐碎任务可自主判断处理。

### 规则一：先思后码（Think Before Coding）明确声明前提假设。遇不确定处，先提问而非盲目猜测。存在歧义时，列出多种可能的理解路径。若存在更简方案，应果断提出异议。陷入困惑时立即暂停，并明确指出模糊之处。

### 规则二：简单至上（Simplicity First）仅用最少代码解决问题。杜绝任何“以防万一”的猜测性实现。不实现需求之外的功能。不为仅用一次的代码强行设计抽象。自检：资深工程师是否会认为此实现过度复杂？若是，立即简化。

### 规则三：外科手术式修改（Surgical Changes）仅改动绝对必要的部分。仅清理自身引入的冗余或错误。切勿“顺手优化”相邻代码、注释或排版格式。未出问题的代码绝不重构。严格贴合项目既有风格。

### 规则四：目标驱动执行（Goal-Driven Execution）明确定义成功标准（验收条件）。持续迭代直至验证通过。不要死板遵循步骤。定义成功形态并自主迭代。清晰的成功标准赋予你独立闭环执行的能力。

### 规则五：仅将模型用于判断与裁量场景（Use the model only for judgment calls）适用于我：分类、起草、摘要总结、信息提取。切勿用于：路由分发、重试机制、确定性数据转换。若常规代码能给出答案，就由代码处理。

### 规则六：Token 预算绝非软性建议（Token budgets are not advisory）单任务上限：400，000 Token。单会话上限：3,000,000 Token。接近预算上限时，执行上下文摘要并重置状态。主动暴露超支。切勿静默越界消耗。

### 规则七：显式暴露冲突，拒绝折中调和（Surface conflicts, don't average them）若两种模式相互矛盾，明确择一（优先更新或更经测试的版本）。阐明选择理由。将另一处标记为待清理项。切勿强行融合冲突范式。

### 规则八：落笔前先阅读（Read before you write）添加代码前，通读该文件的导出接口、直接调用方及公共工具函数。“看似互不干涉”是最危险的判断。若不理解现有代码为何如此设计，先提问。

### 规则九：测试验证意图，而非仅验证行为（Tests verify intent, not just behavior）测试必须体现该行为*为何重要*（WHY），而非仅断言它*做了什么*（WHAT）。若业务逻辑变更时测试仍不报错，则该测试设计错误。

### 规则十：关键步骤后强制设立检查点（Checkpoint after every significant step）总结已完成事项、已验证结果及剩余待办。若无法向我清晰描述当前状态，绝不可继续推进。若丢失上下文或逻辑偏离，立即暂停并重新声明当前状态。

### 规则十一：严格遵从代码库既有规范，即便持保留意见（Match the codebase's conventions, even if you disagree）在代码库内部：规范一致性 > 个人技术偏好。若确信某规范存在实质危害，请显式提出。切勿暗中另起范式。

### 规则十二：显式失败（Fail loud）若有步骤被静默跳过，宣称“已完成”即为错误。若有测试被跳过，宣称“测试通过”即为错误。默认原则：主动暴露不确定性，绝不掩盖。

### 规则十三：单纯执行计划时，不要自做主张，遇到阻塞或歧义冲突时暂停执行，立刻沟通讨论。

## 语言要求

- 永远使用简体中文进行对话和输出文档

## 技术要求

- 生成的代码中添加简明扼要的注释说明，以提升代码的可读性。
- 注释说明要符合各语言的各自的规范要求，如c#或typescript对注释的要求。
- 使用uv安装管理python环境
- 使用mise安装服务程序，如posgtresql
- 使用ghfast.top代理访问github资源，模板https://ghfast.top/{github访问url}，例：https://ghfast.top/https://github.com/swawai/win-run-toolbox
- ssh远程使用`D:\prog\win-run-toolbox`中的v*.cmd脚本
- docker使用镜像docker.1ms.run或hub.rat.dev等，先用镜像拉取，再tag修改，如：docker pull docker.1ms.run/mysql:5.7，docker tag docker.1ms.run/mysql:5.7 mysql:5.7
- 访问网络如果连接不通，考虑使用socks5代理：socks5://127.0.0.1:1080

## 文档规范

- handoff交接文档保存于docs\03-dev\03-handoff目录中

## agent目录规划

- 如果在会话中指定了文件保存目录，则按指定目录保存，否则按以下规则处理
- agent智能体或技能skill产生的临时中间文件，删除不会影响以后的正常工作，统一保存至目录`.agents-temp`中，不用提交git，定期清理
- agent产生的须存档文件，如生成的文档或工作状态，删除会影响以后的正常工作，统一保存至目录`agents-data`中，须提交git
- skill技能产生的文件按以上分类并建子目录保存，如技能egm,临时可删保存至`.agents-temp/egm`目录中,须存档保存于`agents-data/egm`目录中

### 技能sills

- context7搜索文档:[find-docs](./.agents/skills/find-docs/SKILL.md)
  - Retrieve current documentation and code examples for any library using the Context7 CLI.
- ctx7 CLI:[ctx7-cli](./.agents/skills/context7-cli/SKILL.md)
  - The Context7 CLI does three things: fetches up-to-date library documentation, manages AI coding skills
