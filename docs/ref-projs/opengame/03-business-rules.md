# OpenGame：业务规则设计分析

## 1. validate 规则全集（game-projects.ts:1331-1399）

### diagnostics（硬失败，阻塞 publish）

| # | 规则 | 证据 |
|---|---|---|
| 1 | 入口依赖（index.html/client.js）：非法 URL、外部脚本/样式策略违规——普通游戏仅允许 `cdnjs.cloudflare.com / cdn.jsdelivr.net / unpkg.com` 的 https 脚本；**playableAd 禁一切 CDN，仅放行 apps.apple.com / itunes.apple.com / play.google.com 应用商店 CTA** | :33-34, 109-112, 35, 1334-1335 |
| 2 | 外部主机正则扫描：index.html、client.js 及模块图中非 vendor 代码的任何协议 URL/协议相对 URL，主机不在白名单即报（XML 命名空间豁免） | `findDisallowedHostDiagnostics` :167-178 |
| 3 | 模块图：语法错误（acorn vendored）、缺失相对导入、非 js/css 类型、遍历上限 200 模块 | `inspectLocalModuleGraph` :180-256 |
| 4 | 多人游戏：**房间码输入框禁止**（label/id/name/placeholder/aria 命中 room/房间 :600-610）、**"Join room/加入房间"按钮禁止**（:611）；client 必须读取 `?room=`（`readsRoomQuery` :614，缺失为 warning :1358-1361）——阻断把公共部署当私有房间入口的误用 | :1362-1364 |
| 5 | logic.js 自适应要求：多人、或入口/模块图 imports logic.js、或有 kit 基线且无自定义入口 → 必须存在且通过校验；solo 纯 ESM 自定义入口可无 logic.js | :1365-1375 |
| 6 | 50-tick 冒烟：2 人（多人）或 minPlayers 人（单机）跑 setup + 50 tick（noop action + view），任何抛错即 diagnostic | :1388-1393 |

### warnings（非阻塞）

| # | 规则 | 证据 |
|---|---|---|
| 7 | design/plan.md、design/assets.csv、design/verification.md 缺失提醒（每个一条） | :1336 |
| 8 | 无封面 | :1337 |
| 9 | kit 逻辑改动量 `gameChangedLines`（集合差分行数 :569-574）<20 → "Gameplay still equals the starter kit"；**kit 基线完全未改且使用自定义入口 → 判定 starter logic.js 未使用，跳过冒烟**（isUnusedStarterLogic :1380-1382） | :1377-1387 |
| 10 | 3D 风格/导入 three → 四类运动学建议（手工 IK 无动画剪辑、quaternion.copy 无 slerp、固定 tick 下帧位移步态抖动、DIY skinIndex/skinWeight） | `inspect3dKinematicsWarnings` :263-319 |
| 11 | publish 时标题 == 原始 prompt（提示性标题缺失） | :1413 |

### 输入侧校验（schema + 服务层双重）

playtest 动作脚本 ≤100 条、≤8 截图、等待合计 ≤60s、键名白名单、鼠标坐标 ∈1280×720（:461-496）；模拟路由 ≤1000 步、每 tick 并发 ≤16（区间差分 :585-586）、总应用 ≤100000（:1436-1437）。

## 2. 模板所有权规则

- 模板根与 workspace 根双根查找（:945-954）；**一切写路径**（write/updateMeta/status/delete/captureCover 落盘/trailer）都 `locate(id, mineOnly=true)`（:1219, 1291, 1403, 1091）→ 模板天然不可编辑，必须 Remix 得到 mine 副本
- 模板元数据永不被写：`save()` 仅写 workspace 根的 game.json（:1018-1022）；schema 层 update_meta 描述 "Never edits template metadata"（game-tools.ts:29）
- 下架模板：`withdrawnGameTemplates`（game-contract.ts:15-16）同时挡住目录与直连 play 路由
- remix 副本保留 kit 与封面，重置社交计数与 tags；标题对"完整内置模板"保持原名（零改动交付像成品），否则加 " remix" 后缀（:1051-1054）

## 3. 更新检查窗口与回滚

- 默认检查间隔 **24h**（source-update.ts:16；setup 文档"25 小时"为笔误），失败退避 1h（:17）；状态持久化 `MOTION_DATA_DIR/.update-check.json`（:20）；环境变量 OPENMOTION_AUTO_UPDATE=0 可关（:221-229）
- 触发面：仅"新建/生成"类工具（`shouldAutoUpdateForToolCall` :279-298：game_create、create_project、design_project create、capability_run 非干跑、assets/media generate）
- 安全约束：dirty worktree 直接拒绝并报告脏文件清单（:1080-1094）；git 层非 fast-forward 校验（isAncestor）；构建产物先移入 `.artifacts/install/update-rollback-*` 备份，失败 `restoreBuildOutputs` 回滚，状态记 `failed_rolled_back`（:960-1010, :300）；本地修改或非 main 分支永不自动覆盖

## 4. 路径与权限安全规则

| 层面 | 规则 | 证据 |
|---|---|---|
| 路径名 | ≤240 字符、禁反斜杠/控制字符/`:`、逐段禁空段与 `.` 开头段 | `cleanGamePath` :47-50 |
| 符号链接 | 逐级 lstat 检查（含根自身与父目录 realpath）；写模式允许 ENOENT；存储根 games/ 与 .state.json 不得是符号链接（:939-944）；WeChat 工程遍历连隐藏目录与 node_modules 内的链接也查（:290-314） | `safeFile` :62-73 |
| 读取面 | read() 仅文本扩展名且禁 game.json/trailer/（:1201-1206）；staticFile() 禁 game.json、trailer/job.json、publish/（"Private game metadata" 404，:1812） | — |
| 房间 WS | Host 与 Origin 必须 loopback（:2153-2157）；自实现 RFC6455 含掩码强制、64KiB/分片上限、10s 分片超时（:2100-2142，测试覆盖洪水/超大/慢速） | — |
| 浏览器 CSP | 游戏运行 CSP 沙箱（allow-scripts + connect-src 白名单 + form-action 'none' :2075-2079）；隔离预览再加 object-src/base-uri none 与 Origin-Agent-Cluster（:2076-2079） | — |
| 逻辑沙箱 | vm context `codeGeneration:{strings:false,wasm:false}`、删除 Math.random/Date、`"use strict"`（:1874-1876）；每次调用 50ms 超时（:1882） | — |
| 进程锁 | `withProcessLock`（process-lock.ts:31-57）硬链接原子发布 owner 记录（pid+token）、死进程检测回收、30s 超时；workspace 级 workspace.lock（workspace.ts:400-402）；trailer 启动走跨进程锁（game-projects.ts:1484） | — |
| 凭据 | WeChat 密钥 0600、wx 临时文件、`scrub()` 从错误消息中抹除密钥路径（wechat-minigame.ts:70-78, 242）；agent 永不接触密钥文本 | — |

## 5. 规则强度分层评价

OpenGame 的规则体系与 Claude-Code-Game-Studios 形成鲜明对照——**它是"结构性强制"为主**：

- **结构性强制**（代码/进程层面无法绕过）：路径与 symlink 校验、CSP/vm 沙箱、WS loopback、409 校验门禁、事务回滚、模板写路径硬拒绝
- **显式边界声明**（fail-loud）：validate diagnostics vs warnings 分级、simulate/playtest 返回 scope 字段声明证据边界
- **弱纪律区**（依赖约定）：控制台/网络错误不阻断、playableAd 之外的内容质量无规则

规则强度分层评价：**安全边界全部落在代码层，质量边界落在警告层**——把"必须不可违反的"与"应该做好的"分得清楚，这是与提示词工程型项目最本质的差异。

> 完整证据清单见分析底稿：`.agents-temp/ref-analysis/opengame.md`
