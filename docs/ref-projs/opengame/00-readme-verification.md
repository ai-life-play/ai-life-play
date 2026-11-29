# OpenGame：README 功能宣称真实性验证

- 分析对象：`nexu-io/opengame` main（本地：`ref-projs/opengame`，package.json 0.0.1，Node ≥22.18）
- 性质：TypeScript 单仓多入口单体（stdio MCP + 本地常驻 HTTP 服务 + React Studio + 模板库 + 游戏运行时）
- 分析日期：2026-11-29；方法：纯静态阅读，逐条宣称对照源码，全部结论附 `file:line`
- 游戏域核心规模：`game-projects.ts` 2238 行、`workspace.ts` 733 行、`mcp.ts` 426 行、`shared/game-tools.ts` 50 行、`shared/game-contract.ts` 316 行；测试 230 个文件（`tests/game-projects.test.ts` 单文件 2047 行）

## 统计结论

**✅ 真实实现 24 条 / ⚠️ 部分实现或表述不精确 5 条 / ❌ 营销修辞 2 条**（共 31 条核查项）

## ✅ 真实实现（24 条，摘要）

| 宣称 | 关键证据 |
|---|---|
| 12 个 game MCP 工具（+wechat 共 13） | `shared/game-tools.ts:24-43` 全部 schema（create:25/get:26/read_file:27/write_files:28/update_meta:29/capture_cover:30/playtest:31/simulate:32/trailer:33/validate:34/set_status:35/publish:36/wechat:37-42）→ `mcp-tools.ts:32-33` 挂载 → `game-projects.ts:1919-1955` dispatchGameTool 逐个映射 |
| 25 个内置可玩模板 | `templates/games/` 277 目录；README 所列 25 个逐一验证均有真实 `index.html`（非 LFS 指针）+ `game.json` + `cover.webp`；`game-contract.ts:15-16` withdrawn 列表挡住 3 个下架模板 |
| 一键 Remix | `game-projects.ts:1033-1061`：拷贝文件（跳过 publish/ :1039）、新 UUID、`remixOf` 回链、`pristineTemplateCopy` 零改动快路径（:1054） |
| 模板只读、须先 Remix | `locateCard(id, mineOnly)` :945-954 模板根被跳过；write :1217-1221 / updateMeta :1291 / status :1403 / delete :1091 全部 `locate(id, true)` |
| write_files 事务回滚 | `writeSourceFiles` :1223-1289：staging 备份 :1255-1262、game.json 最后提交 :1274-1277、失败整批回滚 :1278-1288 |
| validate 规则族 | `validate()` :1331-1399（规则全集见 03-business-rules） |
| simulate vm 确定性模拟 | `GameRuntime` :1845-1910：vm context 禁 eval/wasm :1874、AST 禁 import/Math.random/Date.now :1851-1858、LCG 种子 :1875-1876、6 具名导出强制 :1872、50ms/run 超时 :1882 |
| playtest 1–4 客户端 headless | `runBrowser` :1625-1809：临时 Chrome profile :1663、SwiftShader :1667、请求拦截仅放行本机 :1678-1679、断言 `gamePlaytestAssertions` :735-755（autoJoin≤5s、位移>0.5、390×844 无横向溢出） |
| capture_cover 1280×720 | :1562-1571 canvas/#game 元素级截图；尺寸校验 ≥960×540、16:9±5%（:565-567） |
| trailer 3×5s→约19s MP4 | :1474-1560 状态机 + ownerPid 判活 :785-792；`composeTrailer` :1513-1538；走既有导出管线 + 30 分钟轮询 |
| Playable Ad 模式 | `briefInput` :339-352（playableAd 仅 portrait+单人生效）；validate 放行应用商店 CTA 域名 :1334-1335 |
| 本地市场 publish | :1407-1419：重新校验 409 门禁 :1409、状态 published、`gameNextSteps` :590-597 |
| **WeChat 小游戏发布全链路** | `gateway/wechat-minigame.ts:86-385` + `wechat-ci-worker.ts:45-57` 真实调用 miniprogram-ci preview/upload；密钥 0600 存 `~/.config/opendesign-wechat` :320-335；4MiB 主包实测 :317；不确定上传→unknown→confirm_upload :241-257 |
| 多人房间 WS | `attachGameRooms` :2145-2238：RFC6455 自实现 :2100-2142、仅 loopback :2153-2157、断线 30s 保留席位 :2222、reconnectToken :2183-2191 |
| 模板按需下载 SHA-256 锁定 | `templates/game-downloads.json` 250 条目；`hosted-game-templates.ts:347-350` 下载 URL 即 sha256 对象；`materialize` :420-445 字节+SHA-256 双校验→原子 rename |
| 22 个本地 agent（BYOA） | ✅ 且更多：`shared/local-agents.ts:55-84` 实有 31 个适配器 |
| Skill 体系 + 18 本手册 | `skills/openmotion-game/references/` 恰好 18 个；`workflow.ts:107-131` 注册资源 URI |
| web share / 导出捆绑 | `exportZip` :1159-1167 附离线 serve.mjs；64MiB 上限 :1156, 1170 |
| Top100 赚钱模板 | `game-contract.ts:133-239 CURATED_TOP_EARNING_ORDER` 恰好 100 个唯一 id；前端 TOP赚钱徽章（gameCatalog.ts:255-261） |
| MCP stdio 装配 | `mcp.ts:386-426` readline JSON-RPC、新旧协议双轨 :399-418 |
| deterministic logic.js | `GameRuntime` + 房间 tick 循环 :2203-2210；契约 `game-contract.ts:288-314` |
| 自动更新与回滚 | `source-update.ts:16` 默认 **24h** 检查间隔（文档"25 小时"有误）、dirty worktree 拒绝 :1080-1094、构建产物备份/回滚 :960-1010 |
| Studio 前端 | `GameStudio.tsx`（756 行）、`gameCatalog.ts:233-248` 与后端 REST 面 `gameHttp` :1983-2097 一一对应 |

## ⚠️ 部分实现 / 表述不精确（5 条）

| 宣称 | 偏差 |
|---|---|
| validate "50 tick <5ms/tick" | 50-tick 冒烟存在（:1392）但硬超时是**每次 vm.run 50ms**（:1882），代码无 5ms/tick 度量 |
| simulate "<2500 ticks" | schema 上限 10000（game-tools.ts:32），2500 仅是给 agent 的建议措辞 |
| playtest "零控制台/网络错误" | 错误被记录并返回（:1672-1675, 1803）但**不在硬断言集**中，不构成 pass/fail |
| Douyin/TikTok/小红书/itch.io 发布 | 仅为引导式向导（platforms.ts:65），Douyin 条目自述 "not automated yet" :92 |
| "100+ viral games / 250 模板" | 实数 277 目录/250 可下载 ZIP（大于宣称），但仅 25 个在仓库含完整源码，其余需联网下载；"viral"为编辑性措辞 |

## ❌ 营销修辞（2 条）

| 宣称 | 说明 |
|---|---|
| "AI 的 Unity & Unreal / AAA-grade 3D" | 运行时是纯 HTML5/Canvas/Three.js（vendored `templates/game-kits/vendor/three.module.min.js`），无引擎级能力 |
| "AI Game Arena" 等"全栈工作室"愿景 | README:331 自标 Roadmap，代码无实现；已实现的"多模型"仅指资产生成网关 |

## 结论

游戏工具链（创建→编辑→验证→模拟→试玩→封面→trailer→发布→微信）**逐个工具有真实代码落地，无虚标功能**；不实之处集中在性能数字措辞（<5ms/<2500）与平台愿景修辞。文档数值漂移均为"实现多于宣称"或"措辞领先实现"的轻偏差，集成时应以 schema（game-tools.ts）为准。

> 完整证据清单见分析底稿：`.agents-temp/ref-analysis/opengame.md`
