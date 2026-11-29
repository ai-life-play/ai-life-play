# OpenGame：数据结构设计分析

本项目**纯文件存储、无数据库**：目录即数据库，JSON 文件即实体记录，SHA-256 目录即内容寻址缓存。一致性靠"源文件先写、game.json 最后提交"的写入顺序 + 跨进程文件锁。

## 1. MOTION_DATA_DIR 布局（workspace.ts:28-31 定义根）

```
$MOTION_DATA_DIR/
├── games/                            # GameProjects 根（game-projects.ts:896）
│   ├── <game-uuid>/                  # 每个自有游戏一个目录
│   │   ├── game.json                 # StoredGame 实体（原子写 saveJson :55-60；
│   │   │                             #   含 rawPrompt/kit/pristineTemplateCopy 私有字段）
│   │   ├── index.html / logic.js / client.js / *.css / vendor/…
│   │   ├── assets/cover.png          # capture_cover 产物
│   │   ├── assets/playtests/*.png    # playtest 截图与联系表（:1747, 1799）
│   │   ├── design/{plan.md, style.md, assets.csv, verification.md}
│   │   ├── trailer/job.json          # StoredTrailer（runId/ownerPid/status/progress/clips/videoUrl）
│   │   ├── trailer/clips/<runId>-N.mp4、trailer/trailer.mp4
│   │   ├── wechat-minigame/          # 小游戏移植包（game.js/game.json/project.config.json，≤4MiB）
│   │   └── publish/wechat.json       # 本机发布记录（永不 serve/导出/remix，isPublishRecord :1916-1917）
│   └── .state.json                   # 单机观看者状态 {plays, reaction, favorite}（:963, 1081-1089）
├── game-template-cache/<sha256>/     # 下载模板物化目录（hosted-game-templates.ts:423，内容寻址）
│   └── lfs-source/<id>-<digest16>/   # Git LFS 水合的源码模板缓存（:315）
├── game-trailers/<template-id>/trailer/  # 模板的 trailer 产物（模板目录只读，:1454-1461）
├── projects/<uuid>/                  # Hyperframes 视频工程（index.html/compositions/assets；workspace.ts:110-114）
├── project/                          # 内置示例工程
├── projects.json                     # 工程目录+会话目录（ProjectCatalog，workspace.ts:115-160）
├── sessions/<sessionId>.json         # 会话消息（≤200 条 :254）
├── asset-library/files/<assetId>/<versionId>/<filename>   # 媒体资产库（asset-library.ts:47，immutable 版本）
├── model-gateway/                    # 网关配置与生成作业（gateway/service.ts:149）
├── jobs/<exportJobId>/job.json       # ExportJob（workspace.ts:546-561）；jobs/<id>/project/ 不可变快照
├── exports/<jobId>.mp4               # 渲染产物（exportPath :546-548）
├── runtime/<lockfile-hash>/          # 打包版 npm 运行时（hyperframes.ts:73-108）
├── workspace.lock                    # 跨进程文件锁
└── .update-check.json                # 自动更新状态
```

## 2. 核心实体 schema

### GameCard（shared/game-contract.ts:46-87）——即 game.json 持久化

```
id / title / titleCustomized / description
genre(6枚举) / style(6) / setting(6)
multiplayer / maxPlayers / orientation(landscape|portrait) / playableAd
status: draft|building|ready|published|failed   (:32)
cover / playUrl
plays / likes / reaction / favorite             ← 单机语义（叠加 .state.json）
source: template|mine|community / external / remixOf
controls / i18n / tags / trailer
createdAt / updatedAt
```

StoredGame = GameCard + 私有字段 `rawPrompt`（原始创建 prompt）/ `kit`（coop-3d|arcade-2d|starter）/ `pristineTemplateCopy`（:837）；读取时叠加 .state.json 与 trailer job（get :959-967）。

### GameCreated（:284）——"项目即交接"

```
{ game: GameCard, agentInstruction: string }
```

创建/Remix 返回的指令文本就是给 agent 的完整工单（instruction() :394-414），可经 HTTP `GET /games/:id/handoff` 重取（:1063-1080）。

### GameTrailer（:94-107）

状态机 `recording → composing → rendering → ready|failed`，非法迁移被 `trailerTransition` :790-792 拒绝；ownerPid 存活检测实现中断自愈（:785-792, 1468-1472）。

### GameLogicModule（:294-303）——游戏逻辑契约

6 个具名导出：`meta / setup / validateAction / applyAction / isGameOver / viewFor` + ctx `{random, now, tick}`；房间消息 RoomClient/ServerMessage（:306-314）。simulator 与房间服务共用此契约。

### ExportJob（workspace.ts:43-44）——视频导出作业

状态机 `pending → running → (cancelling → cancelled)|completed|failed` + revision/expected 快照规格/token/workerPid/deadline；中断恢复 `interruptedExport` :61-63（deadline 过期或 worker pid 死亡）。

## 3. 实体关联图

```mermaid
erDiagram
    TEMPLATE ||--o{ GAME : "remixOf 回链"
    GAME ||--|| GAME_JSON : "game.json 即实体"
    GAME ||--o{ SOURCE_FILE : "目录即文件域"
    GAME ||--o| COVER : "assets/cover.png"
    GAME ||--o{ PLAYTEST_EVIDENCE : "assets/playtests/"
    GAME ||--o| TRAILER : "trailer/job.json"
    GAME ||--o| WECHAT_PORT : "wechat-minigame/ ≤4MiB"
    GAME ||--o| PUBLISH_RECORD : "publish/wechat.json 隔离"
    GAME ||--o| VIEWER_STATE : ".state.json 单机"
    ASSET_LIBRARY ||--o{ ASSET_VERSION : "immutable files/<assetId>/<versionId>"
    GAME ||--o{ ASSET_REF : "/motion-api/assets/<assetId>/versions/<versionId>/media 精确钉住"
    WORKSPACE ||--o{ VIDEO_PROJECT : "projects/<uuid>/"
    VIDEO_PROJECT ||--o{ EXPORT_JOB : "jobs/<id>/job.json"
    EXPORT_JOB ||--|| SNAPSHOT : "jobs/<id>/project/ 不可变快照"
    WORKSPACE ||--|| FILE_LOCK : "workspace.lock"
```

## 4. 一致性机制（无数据库如何保证正确）

| 机制 | 实现 | 证据 |
|---|---|---|
| 提交点顺序 | 写批次：源文件先写 → **game.json 最后提交**；读取以 game.json 为准 | :1274-1277 |
| 事务回滚 | staging 备份 old/new，任一步失败整批回滚并保留恢复备份 | :1255-1288 |
| 跨进程互斥 | 仅重操作用文件锁（trailer 启动、视频工程变更、导出认领）；游戏常规写靠实例内 mutate 串行化 + 元数据最后提交 | :936-938, :1484 |
| 内容寻址 | 模板 ZIP 以 SHA-256 为缓存键与下载 URL；materialize 字节长度+SHA-256 双校验 → 临时目录原子 rename | hosted-game-templates.ts:347-350, 420-445 |
| 不可变快照 | 导出先复制 jobs/<id>/project/ 并双重校验指纹；渲染 worker 凭 token 认领（claimExport/finishExport :661-685） | workspace.ts:595-605 |
| 乐观并发（视频域） | 以全文件 SHA-256 清单哈希为 revision，写/导出必须带 expectedRevision 否则 Conflict | workspace.ts:45, 460, 491 |
| 中断自愈 | trailer 读时 ownerPid 判活落 failed；导出读路径 reconcile 补 TaskLedger 终态 | :1468-1472, :632-649 |
| 幂等 | 项目重命名/trash/delete 用 requestId 派生回执文件；trash 有 pending 意图日志 | workspace.ts:271-397, 318-366 |

## 5. 数据层评价

**优点**：
- 零基础设施：文件存储天然可备份/迁移/人肉排查，git 之外的运行时数据与源码 checkout 分离（workspace 在 checkout 外是显式文档约束）
- 内容寻址 + immutable 版本 + 不可变快照三件套，把"引用完整性"从外键降维成哈希钉住
- 提交点顺序 + 最后写元数据，用最朴素的机制实现了无数据库事务语义

**局限**：
- 游戏域与视频域并发策略不一致：视频域有 revision 乐观并发，游戏域只有实例内串行——跨进程并发写同一游戏仍是窗口（01-architecture 风险 1）
- 游戏源码无版本历史：误写覆盖后无法按版本回退（与 Studios 项目"文件即版本"的 git 模型相反，OpenGame 的游戏文件不在 git 下）
- 观感数据（plays/likes）单机语义，无用户实体——多用户场景需重构存储

> 完整证据清单见分析底稿：`.agents-temp/ref-analysis/opengame.md`
