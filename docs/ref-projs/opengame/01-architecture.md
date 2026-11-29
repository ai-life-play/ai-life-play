# OpenGame：系统架构设计分析

## 1. 架构一句话

**Node.js/TypeScript 单仓多入口单体**：stdio MCP 进程（mcp.ts）与本地常驻 HTTP 服务（server.ts :4173，托管 React Studio）共享同一 `MOTION_DATA_DIR` 文件存储与同一 `GameProjects` 领域层，**游戏即文件**（game.json + index.html + logic.js），配合短命 headless Chrome / ffmpeg / miniprogram-ci 子进程完成"创建→验证→模拟→试玩→发布"闭环。Node 22+ 以 `--experimental-strip-types` 直接运行 .ts，无编译产物层。

## 2. 进程模型

| 进程 | 角色 | 关键细节 |
|---|---|---|
| `server.ts`（常驻） | HTTP :4173 | `/api` + `/motion-api` 双前缀（game-projects.ts:1984）；Studio UI 静态资源、游戏 REST、房间 WS upgrade（:1853）、导出渲染队列 poller（:1898-1929）；按需拉起 Studio 编辑器子进程（端口=服务端口+1，server.ts:1805,1844）；父进程看门狗（MOTION_PARENT_PID，:2019-2031）；模板单机游戏 302 到隔离预览 origin（:2018-2021） |
| `mcp.ts`（stdio） | 与 agent host 一对一长连 | game_* 工具**进程内直接** `dispatchGameTool`（mcp-tools.ts:99-105）；其余 phase1 工具经 HTTP 回环 `/motion-api/phase1/call`（mcp.ts:316-322）；与 server 共享同一 MOTION_DATA_DIR |
| 短命子进程 | 重 IO 任务 | headless Chrome（playtest/cover/trailer，browser.ts:21-34 puppeteer-core + 本机 Chrome 发现）、ffmpeg（联系表/剪辑）、wechat-ci-worker（fd3 单行 JSON 协议隔离 miniprogram-ci 崩溃与日志 :337-385） |
| 领域单例 | `gameProjectsFor(workspace)` | 按 workspace 绝对路径缓存 GameProjects 实例（:1911-1915）；**MCP 与 server 各持一份实例，跨进程仅靠文件锁协调** |

## 3. 分层与模块关系

```
                 ┌────────────── stdio JSON-RPC ──────────────┐
本地 Agent ────► mcp.ts ─┬─ game_* ──► dispatchGameTool ──┐  │
                         └─ 其余 ─HTTP─► /motion-api/phase1/call
浏览器 Studio ──REST /motion-api/games/*──► server.ts ──────┤
                                                            ▼
MCP 层（schema→分派→JSON-RPC）→ HTTP 层（gameHttp REST 一比一映射）
    → 领域层（两入口共享，无逻辑复制）：
        GameProjects（游戏文件/元数据/验证/浏览器编排）
        GameRuntime（vm 沙箱规则引擎）
        HostedGameTemplates（模板按需下载）
        WechatMinigame（发布状态机）
        WorkspaceStore（视频工程/导出作业/乐观并发）
        gateway/asset-library（媒体资产库，immutable 版本）
    → Skill/工作流层：shared/workflow.ts 把 18 本手册暴露为
      openmotion://workflow/game/<section> 资源
```

**两入口共享同一领域层**是核心设计：MCP 与 REST 的每个动作映射到相同服务函数，无逻辑复制。

## 4. 架构图

```mermaid
flowchart LR
  subgraph 外部
    AG[本地编码 Agent]
    BR[用户浏览器]
    GH[GitHub LFS / releases.open-design.ai]
    WX[微信 miniprogram-ci]
  end
  subgraph MCP进程[mcp.ts stdio]
    MT[工具 schema/分派 mcp-tools.ts]
  end
  subgraph 服务进程[server.ts :4173 常驻]
    HTTP[gameHttp REST + WS rooms]
    GP[GameProjects 验证/模拟/浏览器编排]
    WS[WorkspaceStore 视频工程+导出队列]
    GW[Model Gateway 资产库]
    PL[poller 渲染/生成队列]
    STUDIO[Studio 子进程 :4174]
  end
  subgraph 短命进程
    CHROME[Headless Chrome ×1-4 SwiftShader]
    FF[ffmpeg]
    WCI[wechat-ci-worker]
  end
  AG -->|game_* 直接调用| MT --> GP
  AG -->|motion_* HTTP| MT --> HTTP
  BR --> HTTP
  HTTP --> GP & WS & GW
  GP --> CHROME & FF & WCI
  WCI --> WX
  GP & WS & GW & PL --> DATA[(MOTION_DATA_DIR 文件存储)]
  GP -->|sha256 校验下载| GH
  STUDIO --- HTTP
```

## 5. 架构优点

1. **分层验证金字塔且诚实标注边界**：静态 lint → vm 确定性模拟（显式声明"不证明渲染与人类平衡"，game-tools.ts:32 scope 文案、simulate 返回 scope :1452）→ headless 浏览器断言 → 明示"人类验收另行"（runBrowser scope :1805）。几乎每个返回都带 scope/expected 字段说明证据边界——fail loud 落到 API 层
2. **不可变内容寻址**：模板 ZIP 以 SHA-256 为缓存键与下载 URL（hosted-game-templates.ts:347-350, 423）；导出快照 + 双指纹校验（workspace.ts:598-605）；资产库 immutable 版本
3. **事务性文件写入**：staging + 整批回滚（game-projects.ts:1255-1288）、populate 失败即清理防孤儿（:982-987）、原子临时文件+rename（workspace.ts:83-88）
4. **跨进程协调最小化且正确**：仅 trailer 启动、视频工程变更、导出认领用文件锁；游戏域用实例内 mutate 串行化（:936-938）+ 元数据最后提交
5. **中断自愈**：trailer 读时 ownerPid 判活落 failed（:1468-1472）；导出读路径 reconcile 补 TaskLedger 终态（:632-649）；父进程看门狗
6. **Agent 交接即数据**：agentInstruction 由服务端模板化生成（含零重建快路径分支），同一 handoff 可经 HTTP `GET /games/:id/handoff` 随时重取（:1063-1080）
7. **安全细节扎实**：逐级 symlink 防护、CSP 沙箱、WS 仅 loopback、vm 无 eval/wasm、WeChat 密钥 0600 + 错误消息脱敏 + 子进程隔离
8. **测试密度高**：230 个测试文件，游戏域覆盖 validate 规则、WS 洪水/慢速客户端、路径穿越、kit 行数、断言归一化

## 6. 架构风险

1. **跨进程写竞态**：MCP 与 server 各持 GameProjects 实例；游戏域 mutate 仅单实例内串行、不走 workspace.lock——两个入口并发写同一游戏存在丢更新窗口（仅 trailer 启动用跨进程锁 :1484）
2. **browserBusy 单实例布尔**（:1629）：双入口可并发起两个 Chrome，无全局互斥
3. **普通游戏允许 3 个公共 CDN + unsafe-eval**（:33-34, 2078）：agent 生成的代码可加载第三方脚本
4. **游戏域无版本快照回滚**：视频工程有 immutable 版本历史，游戏文件只有写批失败时的备份
5. **单机观感数据**：.state.json 是全局单观看者语义（plays/likes/reaction 无用户身份）
6. **vm 沙箱 50ms/run**：同步 DoS 有界，但复杂逻辑可能中途被截断产生误导性错误
7. **文档数值漂移**（"<5ms"、"<2500 ticks"、"22 agents"）需以 schema 为准

> 完整证据清单见分析底稿：`.agents-temp/ref-analysis/opengame.md`
