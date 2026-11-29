# OpenGame 安装构建问题与处理措施

- 日期：2026-11-29
- 环境：Linux 6.18 / Node v22.23.3 / 8G 内存无 swap / ZCode 桌面 4.0.0
- 依据：[nexu-io/opengame 安装文档](https://github.com/nexu-io/opengame/blob/main/docs/opengame-setup.md)

## 问题与处理

| # | 问题 | 根因 | 处理措施 |
|---|---|---|---|
| 1 | GitHub 直连失败（页面 503、API 403） | 网络受限 | git clone 与资源下载统一走 `ghfast.top` 镜像 |
| 2 | `git lfs` 不可用 | 系统未装 git-lfs 且无 sudo | 下载官方二进制装入 `~/.local/bin`（仅按需拉取 LFS 资产时使用） |
| 3 | **ZCode 桌面界面崩溃**（核心问题） | 内核 OOM 日志实锤：`vite build` 渲染阶段内存峰值 ~3G（RSS 2.8G），系统 8G 内存已常驻 5.3G 且 **swap=0**，触发全局 OOM；zcode 进程 `oom_score_adj=300` 被内核优先杀死。另有 Node 默认堆 ~2G 上限导致构建自身 abort | 见下方"构建内存优化" |
| 4 | 后台构建任务静默失败（日志 0 字节） | 进程被 OOM 杀死前无输出管道落地 | 改前台重跑 + 落盘日志，捕获到 `FATAL ERROR: ... heap out of memory` 定位根因 |
| 5 | npm 预构建包路线不通 | `@openmotion/app@0.6.7` 仅含 OpenMotion 视频功能，无任何 `openmotion_game_*` 游戏工具；官方 Releases 页为空 | 放弃预构建包，按文档走源码 checkout（游戏工作流仅源码支持） |
| 6 | 源码后端拒绝启动：`编辑器尚未构建，请先运行 npm run build:studio` | `server.ts` 无条件检查 `studio/build/index.html` 存在 | 放置占位 index.html 通过启动闸门；真实 UI 由 vite dev 模式提供（`OPENMOTION_STUDIO_BACKEND=http://127.0.0.1:4173 npm run studio:dev`，API 经代理转发），正式 dist 构建完成后自动覆盖占位页 |

### 构建内存优化（针对问题 3/4）

- `NODE_OPTIONS=--max-old-space-size=2048`：显式堆上限，避免 Node 静默吃爆内存
- `vite build --sourcemap false`（CLI 覆盖，不改项目文件）：关闭 sourcemap 大幅降低渲染阶段内存
- 构建期间监控 `free -m` available，跌破 600MB 自动 kill 构建进程保护宿主（宁可构建重来，不崩 ZCode）
- 正式构建仍需内存余量，当前以 vite dev 模式（按需编译、无 sourcemap/minify，内存占用约为 build 的零头）替代运行

## 交付状态

| 组件 | 位置 |
|---|---|
| 主 opengame Skill | `~/.agents/skills/opengame`（Skills CLI universal 目标） |
| 源码 checkout | `/data/home/projs/opengame`（main，浅克隆） |
| stdio MCP | `~/.zcode/cli/config.json` → `mcp.servers.opengame`，指向源码 `mcp.ts`，`MOTION_DATA_DIR=/data/home/.opengame/workspace` |
| 后端 API | `http://localhost:4173`（0.0.1，`openmotion_game_*` 工具集已确认） |
| Game Studio UI | vite dev `http://127.0.0.1:5173/game`（291 个模板已验收渲染） |
| npm 预构建包（备用） | `/data/home/projs/opengame-prebuilt`（OpenMotion 视频应用，与游戏无关，可删） |

MCP env 特意设置 `OPENMOTION_AUTO_UPDATE=0`：自动更新会 git pull，在本机网络受限 + 低内存环境下风险不可控。

## 遗留事项

1. **正式 dist 构建未完成**，待有内存余量（加 swap 需 root，或临时暂停 openmausbot/composer 等常驻服务约腾 550MB）后执行：
   ```sh
   cd /data/home/projs/opengame && NODE_OPTIONS="--max-old-space-size=2048" sh -c \
     'npm run build:inline && npm run build:template-cards \
      && npx vite build --config studio/vite.config.ts --sourcemap false \
      && node scripts/build-template-guide.mjs'
   ```
2. ffmpeg 未安装：仅影响 gameplay trailer 视频导出，核心功能不受影响
3. vite dev 模式内存随浏览增长（曾从 2.4G 降至 ~400MB 可用），低内存时段避免并行重型任务；正式构建完成后可退役 dev server
