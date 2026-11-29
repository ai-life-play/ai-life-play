# OpenGame：业务流程设计分析

## 1. 端到端总览

```mermaid
flowchart LR
    T[模板库 291 个] -->|Remix| D[draft 草稿<br/>+agentInstruction 工单]
    D -->|write_files<br/>100文件/8MiB 事务| B[building]
    B -->|validate<br/>诊断+警告| R[ready]
    R -->|simulate 确定性<br/>playtest headless| R
    R -->|capture_cover| R
    R -->|publish 409门禁| P[published]
    P -->|wechat 七步状态机| W[微信小游戏]
    P -->|web_publish| S[OpenDesign Cloud 静态快照]
```

游戏状态机：`draft → building → ready → published`（+failed；shared/game-contract.ts:32）。

## 2. (a) 模板 Remix 创建草稿

- 入口：MCP `openmotion_game_create`（dispatchGameTool :1922 → `createSinglePlayerGame` :370-373 **强制单机**）或 HTTP `POST /api/games/:id/remix`（gameHttp :2088-2090）
- `remix()` :1033-1061：`locate()`（模板走 `HostedGameTemplates.directory()` 按需水合 :955-958）→ `populate()` 事务外壳（:982-987 失败即删目录防孤儿）→ 拷贝文件（跳过 publish/ :1039）→ 写新 game.json（status=draft、remixOf 回链、pristineTemplateCopy 标记）→ 生成 **agentInstruction**（`instruction()` :394-414：完整内置模板给"零重建直达 ready"快路径 :400-411，其余给标准 build→validate→playtest→cover→publish 指令）
- 状态流转：`(无) → draft`

## 3. (b) Agent 编辑文件

- 入口：`openmotion_game_write_files`（dispatchGameTool :1925-1927，先断言单机）→ `write()` :1217 → `writeSourceFiles()` :1223-1289
- 输入规则：1–100 文件 / 8MiB（:1224, 1244）、仅文本扩展名（:1238）、路径校验 `cleanGamePath` :47-50 + `safeFile` :62-73；已定制标题时向 index.html 注入 `<title>`（:1240-1243）
- **事务**：staging 目录备份 → 逐文件 rename → **game.json 最后写（提交点）** :1274-1277；任一步失败整批回滚并保留恢复备份（:1278-1288）
- 状态流转：ready/published → **building**（:1251-1254）；pristineTemplateCopy 删除（零重建快路径失效）

## 4. (c) validate 校验

`validate()` :1331-1399（只读不落盘），产出 `{ id, passed, diagnostics[], warnings[] }`；publish 时 diagnostics 非空 → **409**（:1409）。规则全集见 03-business-rules。

## 5. (d) simulate / playtest 双层验证

### simulate（无浏览器确定性模拟）

`simulate()` :1420-1453：加载 logic.js → GameRuntime vm 沙箱 → 玩家数对齐 meta（:1431）→ 路由校验 `validateSimulationRoute` :578-588（≤1000 步、每 tick 并发动作 ≤16）+ 总动作 ≤100k（:1436-1437）→ 逐 tick `runtime.tick/apply`，采样 ≤100 快照（里程碑去重 :589, 1445-1446）。`reference` 路由来自 logic.js 可选导出 `referenceRoute(playerIndex)`（:1894-1899），摘要用可选 `summarize(state)`（≤32KiB :1900-1903）。**显式边界**：不证明渲染与人类平衡（返回 scope :1452）。

### playtest（headless Chrome 多客户端）

`playtest()` :1572-1583 → `runBrowser()` :1625-1809：
- 全局 `browserBusy` 互斥（:1629，单实例内一次一个浏览器会话）
- 每次运行自建 `http.createServer` 静态服务 + `attachGameRooms` 房间（:1633-1660），请求拦截白名单本机/data:/blob:（:1679）
- 多人先等 `__openmotionGameProbe.roomJoined`（:1694-1697），`waitForGameReady` :795-810，`startGameBrowserPage` :813-835 统一点击 `#start`
- 断言集 `gamePlaytestAssertions` :735-755：autoJoin≤5s、playerCount==clients、phase 白名单、脚本位移>threshold（默认 0.5）、390×844 无横向溢出、kinematics 指标（:653-733）、selfTests（:616-651）
- 产物：`assets/playtests/<room>-<client>-<label>-*.png` + ≥2 张时 ffmpeg 拼接联系表（:499-538）
- **边界**：控制台/网络错误仅记录不阻断；人类趣味/真机性能验收另行（scope :1805）

## 6. (e) 封面截图

`captureCover()` :1562-1571 → `runBrowser(cover=true)`：DOM 仅保留 canvas/#game 强制定位 1280×720 后元素级截图（:1780-1787）→ 写 `assets/cover.png` → updateMeta 校验 ≥960×540、16:9±5%（:565-567）。

## 7. (f) 本地发布

`publish()` :1407-1419：mutate 串行化（:936-938）→ **重新 validate（409 门禁）** → 标题疑似 prompt 警告（:1413）→ 多人游戏从 logic.js meta 读 maxPlayers（:1414）→ status=published → `nextSteps`（design/plan.md "Follow-up opportunities" 提取 3 条，第 3 条固定替换为 trailer 提示 :1417, 590-597）。

## 8. (g) WeChat 小游戏发布（七步状态机）

入口：dispatchGameTool case 'wechat'（:1952）→ `WechatMinigame.action()` :174-269，按 `openmotion://workflow/game/wechat` 手册一步一消息推进：

1. **set_appid**：校验 `^wx[0-9a-f]{16}$`（:61-64）；换 AppID 清空后续确认步骤（:195-204）
2. **密钥上传**：由 Studio 面板文件控件完成（**agent 永不接触密钥文本**），PEM 校验后 0600 存 `~/.config/opendesign-wechat/private.<appid>.key`（:320-335）
3. **ip_check**：直接问微信（注释：走代理时本地查公网 IP 会得错误答案，:277）
4. **port 就绪检查**：wechat-minigame/ 目录含 game.js + game.json、总字节 ≤4MiB 主包、`port-report.json.smokeTest==='passed'`（:280-319, 131-139）
5. **preview**：miniprogram-ci preview → 二维码 PNG 存 `publish/wechat-preview.png`（:232-238），agent 只拿 URL
6. **upload**：版本自增 `nextVersion`（:161-162）；**结果不确定时置 unknown，要求用户到小程序后台核对后 `confirm_upload(present)`**（:240-258, 209-215）；重试同一不确定版本被拒除非 confirmMissing=true（:241）
7. **confirm**：testers/review/filing/release 分步（上传成功前拒绝 confirm :207）

状态持久化：`games/<id>/publish/wechat.json`（:114-129）；publish/ 目录被 staticFile、exportZip、remix 明确隔离（:1812, 1178-1179, 1039）。运行隔离：每次 CI 调用 spawn 子进程、fd3 单行 JSON 结果协议、180s 超时 kill（:337-385）；进程内 gameBusy 锁（:187-189）。

## 9. 流程设计评价

**优点**：
- **"项目即交接"**：创建/Remix 返回的 agentInstruction 就是给 agent 的完整工单（含零重建快路径），创建动作与 agent 任务无缝衔接
- 验证分层诚实：lint → 确定性模拟 → headless 断言 → 人类验收，每层 scope 显式返回
- 事务与状态机严格：写入 staging+回滚、trailer/导出/微信发布全部显式状态机，非法迁移被拒
- 不确定结果不静默：upload unknown 必须人工 confirm，fail-loud 落到发布链

**弱点**：
- 游戏 write/publish 与 Studio 并发写无跨进程锁（见 01-architecture 风险 1）
- 其他平台发布（Douyin/TikTok/itch）仅为引导式向导，非 API 自动化

> 完整证据清单见分析底稿：`.agents-temp/ref-analysis/opengame.md`
