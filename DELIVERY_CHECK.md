# 本地交付验收

## 2026-12-21 AI 记忆系统卸载 `dsh-mneme` 重构为 Markdown 笔记体系验收

- **`csbot`（`d37e57528c13f97e3df632d693fd13485f6a3862`）**：
  - 卸载 `@modusensus/dsh-mneme` 并清理 `mneme.mjs`、`layered-memory.mjs`、`memory-policy.mjs`、`scripts/check_layered_memory.mjs` 及 `profile.json`/`daemon-launch.mjs` 中的 Mneme 挂点；
  - 新增 `ai_runtime/dsh/markdown-memory.mjs`（稳定注入 `INDEX.md` 与文件清单 + `memory_list`/`memory_read`/`memory_search`/`memory_write`/`memory_edit`/`memory_delete` 6 个极薄纯文件工具，仅保留 scope 隔离、原子写入、单文件 `64 KiB` / 总计 `512 KiB` / `64` 篇底线）并接入 `bridge.mjs`、`daemon-bridge.mjs`、`runner.py`、`service.py`、`store.py`；
  - 瘦身 `ai_runtime/persona.py`（保留 `_DRAGON_CORE_UNLOCKS` 全部解锁片段），更新 `plugins/birthday/logic.py` 与只读 `notes/` 零拷贝挂载；
  - 重写 `ai_runtime/memory_browser.py` 与 `plugins/cs_server/__init__.py` `/api/ai/memory/{scopes,list,detail,save,delete,learn}`（任意登录成员可提交非空学习记忆请求，走正常 AI 对话并携带是否管理员身份，群笔记 `channel="memory"` 不推进 QQ `scopes.cursor`，个人会话 `channel="web"` 保持私密隔离；超管与个人本人保留直编）；
  - 新增 `scripts/migrate_mneme_to_markdown.py`（默认 `--dry-run`，`--apply --backup-dir` 强制 SQLite Online Backup API 全库热备与 `integrity_check`，1A 精华拆分 + 超长自动分卷无损归档、幂等且零改动原 `memory.db`）；新增 `checks/markdown_memory_test.py`（13 项覆盖 Node 6 工具、Python 浏览/权限/容量/路径安全、迁移幂等与 API 路由）。保留 `assets/edge/homepage.conf`、`data/`、`dist/` 未触碰。
- **`csbot-front`（源码 `aefef988549f88bc0a54a2baee65c72478b6be62` -> `build-output` `53b9fbcc3060059b4965267c7e91062d2776a850`）**：
  - 更新 `src/api/schemas.ts`、`src/api/index.ts`、`src/utils/aiTrace.ts`、`src/views/AIChat.vue`；新增零依赖 XSS 安全预览 `src/utils/markdownPreview.ts` 与 `checks/markdownPreview.test.mjs`；重构 `src/views/AIMemory.vue` 为左右分栏 Markdown 笔记面板 + 实时 SSE「提交给 AI 学习」卡片（超管/个人可见直编/新建/删除）。保留 `.delivery-frontend.*`/`.frontend.*`/`.watchstage-*` 未触碰。
- **本机全套回归与构建实测**：
  - 后端：`checks/markdown_memory_test.py` 13/13、`checks/birthday_runtime_test.py` 26/26、`checks/ai_base_persona_test.py` 32/32、`checks/openai_runtime_test.py` 30/30、`checks/openai_fallback_test.py` 41/41、`checks/ai_usage_test.py` 30/30、`checks/gcp_migrate_test.py` 49/50（1 skipped POSIX fcntl）、`checks/local_windows_mig_test.py` 44/45（1 skipped POSIX）、`scripts/check_ai_boundaries.py` 4/4、`scripts/check_ai_memory_browser.py` 3/4（1 skipped POSIX）、`scripts/check_ai_source.py` 3/3、`scripts/check_dsh_runtime.py` 12/12（真 DSH 协议含写入/读取/注入/零后台提炼验证）及 `node --check` 全部通过；
  - 前端：`node --test checks/*.test.mjs` 34/34、`npx tsc --noEmit`、`npm run build` 全绿。
- **冷备、迁移与生产线上验活（零 QQ 测试消息）**：
  - 停服冷备至 `C:\Users\cjlqwq\Documents\csbot-local\backups\mdmem-20261221-2140`（92 个 SQLite 文件 `integrity_check=ok`），1A 无损迁移 8 个 scope / 322 条记忆（主群 289 条生成 6 个 `.md` 合计 `87,951` B，个人 7 个 scope 全数无损导出）；
  - 本机 `CSBot-Backend` 重启就绪（`PID 42820`，OneBot `669299191` 在线，零报错），`local_health.py` `issues=[]`，严格 `ai_preflight.py` 6/6 READY；
  - 公网 `https://cs.ave-mujica.top/ai-memory`、`index-OyireO_0.js`、`index-DQdRsody.css` 均 `200`，匿名受保护接口 `401`，公网 `/api/internal/ai-usage` `403`（回环 `200`）；既有普通成员会话令牌实测 `/api/ai/memory/{scopes,list,detail}` 全 `200`、`/learn` 空内容 `400`，详见 [SERVER_SERVICES.md](SERVER_SERVICES.md)。

## 2026-12-10 CSBot 后端迁至本机 Windows 平滑切换验收

- **`csbot`（`343a7c4b2174860f80a3901d0edc0169810ad596`，含基础改造 `9f68d91` 及预演真机修复 `f6d6d37`~`343a7c4`）**：
  - Windows 兼容：`ai_runtime/store.py` 跨平台非阻塞独占文件锁（Windows `msvcrt.locking` / POSIX `fcntl.flock`）、`ai_runtime/runner.py` 直调 `node + bin.js` 防闪窗 + 最小 Windows 环境变量白名单 + 自动检测 `.zstd` 会话启用 `sessions.compression=zstd`、`ai_runtime/dsh/bridge.mjs` win32 路径大小写归一化、`plugins/utils/__init__.py` `Path.as_uri()` 修复 `file:///C:/...` 卡片截图及可选 DB 连接池参数；
  - 低内存截图与内置托管：`ai_runtime/screenshot_browser.py` 新增可选 `CS_SCREENSHOT_CDP_URL`（不杀宿主浏览器）与 `CS_SCREENSHOT_IDLE_TTL_SECONDS` 空闲自动回收，生产启用 `CS_SCREENSHOT_REUSE_BROWSER=0` + 系统原生 Edge（空闲 `0 MB`）；新增 `ai_runtime/local_static.py` 挂载 `/imgs/` 与 `dist/` SPA 替代 `csbot-nginx`；
  - 远端 Linux Docker 沙箱：新增 `scripts/sandbox_proxy.py` + `assets/edge/csbot-sandbox-proxy.service`（部署于 `cgserver` `100.101.30.74:18012`，仅 Tailnet + Bearer Token，无网络/只读根/`--cap-drop ALL` 容器并同连接双向回调本机 `csdata`），同步改造 `ai_runtime/sandbox.py` 与 `scripts/ai_preflight.py`；
  - 无损逆向迁移与本机守护：新增 `scripts/migrate_daemon_to_subprocess.py`（无损回拆 326 条记忆与 19 个 `.zstd` 会话，按源 project 目录保留 DSH `header.cwd` 不变式并清理单库 `workspace_scope` 防 `strictScope` 误隐藏）与 `scripts/windows/` 零闪窗启停/计划任务/体检脚本；新增 `checks/local_windows_mig_test.py`（45 项离线单测）。
- **本机回归与阶段 1 预演实测**：
  - 全套离线回归 283/283 通过（`local_windows_mig_test.py` 45/45、`screenshot_browser_reuse_test.py`、`source_snapshot_test.py`、`forward_and_group_media_test.py`、`inbound_media_test.py`、`browser_fetch_test.py`、`ai_usage_test.py`、`openai_fallback_test.py`、`check_ai_boundaries.py`、`check_ai_source.py`），`steam_monitor_js` `node --test` 21/21，4 个 `.ps1` 零语法错误，`bridge.mjs` `node --check` 通过；
  - 阶段 1 `:8889` 零停机预演全通（现役 `gcp` 全程在线）：本机 PG 15.17 恢复 60.8 万群消息、内置静态页 HTTP 200、匿名受保护 API HTTP 401、真实无头 Edge 截网页 `35 KB` PNG 与 HTML 卡片 `5.8 KB` PNG（残留进程 0）、真实 Windows DSH `subprocess` 加载主群 6.4 MB `.zstd` 会话并 `memory_search` 命中返回 `completed`、Windows 跨 Tailnet 调 `cgserver` 沙箱 `EXIT=0`。
- **阶段 2 受控切流与生产验收（离线窗口 `294.3s`，零 QQ 测试消息、零重启 QQ）**：
  - 严格生产 `ai_preflight.py` 6/6 READY、`scripts/windows/local_health.py` `issues=[]`；5 项本机计划任务全部 `Ready`；
  - OneBot V11 `669299191` 经本机回环 `ws://127.0.0.1:8888/onebot/v11/` 在线，Steam `:5555/api/health` 三项 `true`（`friendCount=36`）；
  - 公网 `https://cs.ave-mujica.top/`、`/major-homework`、`/ai-chat` 均 `200`，匿名 `/api/admin/runtime-config` `401`，公网 `/api/internal/ai-usage` `403`（本机回环 `200`）；`cgserver` `csbot-health-alert --profile edge --dry-run` `issues={}`；
  - 本机内存实测：迁移前后可用物理内存 `6.83 GB -> 6.52 GB`（净减少约 `0.31 GB`，热态 WorkingSet 合计 `606.2 MB`，其中 PG 15 Private `46.5 MB`、空闲 Edge/DSH/Docker 均 `0 MB`）；`gcp` 原业务已停用保留原数据备秒级回滚，仅留 `csbot-matrix-push-proxy.service` 保 Matrix 推送，详见 [SERVER_SERVICES.md](SERVER_SERVICES.md)。

## 2026-12-02 统一长文合并转发与 AI 群文件下载 / 合并转发阅读上线验收

- **`csbot`（`2133c548034c4f8860cb4c00c110fd82310676b2`，含功能提交 `9c8ed1c` 与真库列名修复 `2133c54`）**：
  - **统一长文排版与合并转发（1A）**：新增 `plugins/utils/forward.py`（`DEFAULT_FORWARD_MIN_CHARS=350`、`DEFAULT_FORWARD_MIN_LINES=6`、按空行与 `= 榜单 =` 结构分段目标 400 字 / 上限 600 字 / 最多 25 节点、NapCat `source`/`prompt`/`summary`/`news` 外显卡片、转发失败自动回退常规发送），接入 `plugins/cs_ai/__init__.py`（解除带图跳过转发限制，支持图文同发与 `_format_ai_message` 携带文件/转发 `record_id`）、`plugins/cs_ai/output_guard.py`（安全剥离 `**`/`__`/`~~` 保留标识符与算式）、`plugins/cs_report/__init__.py`（日报/周报榜及 AI 锐评）、`plugins/fudu/__init__.py`（竞选得分榜、`/点数排行` 保留自动撤回、`/复读帮助` 兼容私聊）、`plugins/small_funcs/__init__.py`（`/帮助` 保留自动撤回）、`plugins/major_hw/__init__.py`（`/作业`、`/作业排名` 纯文字兜底、`/赛事作业结果`）、`plugins/allmsg/__init__.py`（`/统计` 长表）与 `plugins/allmsg/outgoing.py`（修复归档节点 `nickname` 显示名）。
  - **消息归档零迁移升级**：`plugins/allmsg/__init__.py` 新增 `["forwardv2", forward_id]` 与 `["filev2", {file_id, file_name, file_size, busid}]`（不落短期签名 URL）；`plugins/chat_history/__init__.py` 兼容解析 `forwardv2`/`filev2` 并将文件名纳入 BM25 索引。
  - **AI 群文件下载与合并转发阅读（T1 + 2A）**：新增 `ai_runtime/group_media.py`，经现有 `csdata.call(...)` 暴露 `group_files`、`download_group_file`、`read_forward`（零新增 DSH 原生工具、零前端改动）；强群隔离校验（`record_id` 查库验群、`file_id` 须属本群白名单、`forward_ref` 限本轮内存表）、严格 QQ/腾讯域名白名单与公网 IP/防 Tailnet/防元数据/多跳重定向 SSRF 护栏、配额限制（单文件 ≤20 MiB、每轮 ≤4 个且累计 ≤32 MiB、转发最多 3 层 100 节点与 180 KiB 截断）；`ai_runtime/service.py`/`runner.py`/`sandbox.py` 按轮临时创建 `turn_files` 目录以 `readonly`/`0444` 挂载至沙箱 `/files`（并同步授权 `read`/`read_image`/异后缀图片视图），轮次结束自动清理；升级 `ai_runtime/sandbox.Dockerfile` 加入固定版本 `pypdf==5.4.0`、`openpyxl==3.1.5`、`python-docx==1.1.2`（及 `et-xmlfile`/`lxml`/`typing-extensions`）；同步更新 `ai_runtime/DATA.md`、`SYSTEM_PROMPT` 与 `ai_runtime/source-manifest.json`（14 文件 LF SHA256）。新增 `checks/forward_and_group_media_test.py`（54 项离线单测），扩充 `checks/output_guard_logic_test.py` 与 `scripts/check_ai_sandbox.py`。保留 `assets/edge/homepage.conf` 未触碰；`csbot-front` 与 `steam_monitor_js` 无需改动。
- **本机与线上全套回归**：
  - 本机 Windows：**240 项**通过（`forward_and_group_media_test.py` 54/54、`output_guard_logic_test.py` 9/9、`check_group_knowledge.py` 7/7、`gcp_migrate_test.py` 49/50 1 skipped、`openai_runtime_test.py` 30/30、`openai_fallback_test.py` 38/38、`birthday_runtime_test.py` 27/28 1 skipped、`major_hw_stars_test.py` 24/24、`ai_source_manifest.py` 14/14）；
  - 线上 `gcp` Linux：**226/226** 零跳过零失败（`forward_and_group_media_test.py` 54/54、`output_guard_logic_test.py` 9/9、`check_group_knowledge.py` 7/7、`check_ai_boundaries.py` 4/4、`check_ai_source.py` 2/2、`check_ai_sandbox.py` 4/4 真容器校验 `/files` 只读与三文档库、`gcp_migrate_test.py` 50/50、`openai_runtime_test.py` 30/30、`openai_fallback_test.py` 38/38、`birthday_runtime_test.py` 28/28）+ 严格 `ai_preflight.py` 5/5 READY + 真容器合成 PDF/XLSX/DOCX 解析实测通过。
- **线上生产发布与真库只读验收（零 QQ 测试消息）**：
  - `gcp` 私有目录 `/home/dev/backups/forward-file-20261202/`（`0700`）保存 `prev_head`、`prev_sandbox_image_id` 与 SQLite Online Backup API 一致性快照 `state-before.sqlite3`（`integrity=ok, runs=1102`），旧镜像留标签 `csbot-ai-python:rollback-20261202`，重建 `csbot-ai-python:1`（`sha256:7d00ffac83e1ef3673a44baf9b63e59bcd321f959e7bfb83ca29caa3abd2aa65`）；
  - 真 PostgreSQL 只读验证 `GroupMedia._record` 读取真实历史 `[forward]`（`597086`）与 `[file]`（`595210`）并拦截跨群查询；期间捕获并立即提交修复 `RECORD_SQL` 列名大小写问题（`g.timestamp -> m.timestamp`，提交 `2133c54`）；
  - 重启 `csbot.service`（`MainPID=1531271`, `NRestarts=0`, `active`, OneBot V11 `669299191` 在线，全部插件加载零报错），`csbot-dsh.service` 与 `csbot-health-alert.timer` 均 `active`，双机体检均 `issues={}`，公网 `/ai-chat` HTTP `200`、匿名 `/api/admin/runtime-config` HTTP `401`，详见 [SERVER_SERVICES.md](SERVER_SERVICES.md)。

## 2026-11-25 Major 瑞士轮盘中对阵 Buchholz 修复、对数走势图归零复活修复与快照重算验收

- **`csbot`（`6c3c7b27e21b6432a385fb36af1e9065adf4a92b`）**：
  - `plugins/major_hw/simulate.py` 与 `tools/major_simulator.cpp` 同构扩展每队按轮次记录的比赛历史（Python `Record.match_history` / C++ 栈数组 `opp_history[8]`），盘中执行 `round_matches(round_num)` 时先基于第 `round_num - 1` 轮末精确快照锁定整轮真实对阵（覆盖全 5 轮及第 4/5 轮 6 队 `priority_patterns` 与回避逻辑），再剔除本轮已完赛场次；轮次边界走零开销快速路径；
  - `plugins/major_hw/chart.py` 重写 `_plot_series` 对数分支，按连续正区间分段绘制主线（不跨 `0` 桥接），跌零/多场归零/复活均严格按时间正向绘制短虚线 `(0, (3, 2))` 与底部 `×`，保持单一图例、`STARRED_LINESTYLE` 与线性模式全量跌零标注；
  - `scripts/recalculate_major_stage_results.py` 扩展 `--match-counts`、`--engine auto|python|cpp` 与 `--preserve-existing-snapshots`，重算历史场次使用临时输出文件绝不覆写根目录 `result.txt` 与 `major_hw` 当前表；
  - 新增 `checks/major_hw_swiss_fix_test.py`（23 项离线单测，覆盖新加坡 Stage 1 21 场回归、第 20 场精确概率、第 2/4/5 轮盘中回避冲突、C++ 与 Python 逐场一致性、对数/线性归零复活绘图与重算脚本纯函数）。保留 `assets/edge/homepage.conf` 未触碰。
- **本机与线上测试**：
  - 本机 Windows：5 套全绿 **141/141**（`major_hw_swiss_fix_test.py` 23/23 含 `g++` 临时编译与 Python 逐场一致性、`major_hw_chart_test.py` 54/54、`major_hw_stars_test.py` 24/24、`major_hw_singapore_test.py` 13/13、`major_virtual_users_test.py` 27/27）；
  - 线上 `gcp` Linux：`major_hw_swiss_fix_test.py` 20 passed + 3 skipped（无 `g++`）、`major_hw_chart_test.py` 54/54、`major_hw_stars_test.py` 24/24、`major_hw_singapore_test.py` 13/13、`scripts/check_ai_source.py` 2/2、`scripts/check_ai_boundaries.py` 4/4（合计 117 passed / 0 failed）。
- **线上备份、重算与生产验收（零 QQ 测试消息）**：
  - `gcp` 停服备份至 `/home/dev/backups/swiss-fix-20261125/`（`pg_dump -Fc` `pg_restore --list` 24 行通过 + `result.txt` / `win_matrix.csv` / 全部 `*.txt.gz` SHA256 留痕），重算受影响的第 `17, 18, 19, 20` 场精确遍历快照（各 `total_weight=1.0`, `15` 人）；马嘉豪（`3442127040`）第 17~20 场分别由 `2.1549% / 2.5297% / 0.3415% / 0.0000%` 修正为 `0.5759% / 0.6796% / 0.7129% / 0.1222%`，15 人第 17~20 场最大单人概率修正幅度 `5.38%`，第 16、21 场及 `result.txt` SHA256 完全不变；
  - 重启 `csbot.service`（`MainPID=278940`, `NRestarts=0`, `active`, OneBot `669299191` 在线）与 `csbot-health-alert.timer`（`active`），双机巡检 `issues={}`，生产快照渲染线性（`476,702` 字节 `3571×1090`）与对数（`513,750` 字节 `3591×1090`）走势图校验 `series=15, legend=15, dashed=3, solid=12, non_monotonic=0, star_in_legend=False` 且 `0..21` 场全员无归零异常，详见 [SERVER_SERVICES.md](SERVER_SERVICES.md)。

## 2026-11-25 Major 作业赛事级打🌟（无通行证排名打星 + 走势图虚线）三端上线验收

- **`csbot`（`4fdef1ecd49854ce9cd2fae95689ce014dba39e7`，含 `3d37e2d` 与 `4fdef1e`）**：
  - 新增 `plugins/major_hw/stars.py`（纯逻辑 `parse_stars_payload` / `serialize_stars_payload` / `assign_homework_ranks` 与异步 TTL 缓存读写，按 `config.major_name` 持久化至 `local_storage["major_hw_stars"]`，零数据库迁移）；
  - 更新 `plugins/major_hw/chart.py`（`HomeworkSeries.starred`、`build_series(..., starred_uids=...)`、`STARRED_LINESTYLE=(0, (6, 3))`、线性与对数主折线打🌟渲染虚线且图例不加 🌟/★、`handlelength=2.6`）；
  - 更新 `plugins/major_hw/__init__.py`（SUPERUSER `/作业打星` 列表/添加/取消命令、帮助文案、`/作业排名` 文字兜底、`/赛事作业结果` 标注、`/作业走势` 透传打🌟名单，并将 `_get_major_rank_screenshot` 视口宽度由 `760` 调至 `820` 消除 8px 横向溢出）；
  - 更新 `plugins/cs_server/__init__.py`（`MajorHomeworkRankItem` 扩展 `rank`/`isStarred`，`MajorHomeworkHistoryItem` 与 `MajorHomeworkPersonalResponse` 扩展 `isStarred`，覆盖瑞士轮与淘汰赛）；新增 `checks/major_hw_stars_test.py`（24 项离线用例）。保留 `assets/edge/homepage.conf` 未触碰。
- **`csbot-front`（源码 `182efb6242b9c82303132466aea9c2ccb9e6de42` -> `build-output` `9ceb9f94f043aae2df7daa77d696f5c7ac537cf1`）**：
  - 扩展 `src/api/schemas.ts` 可选字段 `rank`/`isStarred`，新增 `src/utils/majorHomeworkRank.ts` 与 `checks/majorHomeworkRank.test.mjs`；更新 `src/views/MajorHomeworkRank.vue` 左侧新增「排名」列（普通 `1,2,3...`，打🌟显示 `🌟` 不占名次、原地混排）及 `src/views/MajorHomeworkPersonal.vue` 打星标签。保留 `.delivery-frontend.*`/`.frontend.*`/`.watchstage-*` 未触碰。
- **本机与线上测试**：
  - 本机 Windows：后端 `checks/major_hw_stars_test.py` 24/24、`checks/major_hw_chart_test.py` 54/54、`checks/major_virtual_users_test.py` 27/27、`checks/major_hw_singapore_test.py` 13/13（合计 118/118）；前端 `node --test checks/eloRank.test.mjs checks/majorHomeworkRank.test.mjs` 10/10、`npx tsc --noEmit` 与 `npm run build` 全绿；
  - 线上 `gcp` Linux：`major_hw_stars_test.py` 24/24、`major_hw_chart_test.py` 54/54、`major_hw_singapore_test.py` 13/13、`scripts/check_ai_source.py` 2/2、`scripts/check_ai_boundaries.py` 4/4 全绿（`major_virtual_users_test.py` 26/27，仅依赖本地兄弟源码仓 `../csbot-front/public` 的 1 项环境用例跳过/失败，本机已 27/27 通过）。
- **线上生产全链路实测（零 QQ 测试消息）**：
  - `gcp` 写入 `local_storage["major_hw_stars"] = {"2026-singapore": ["2078553406", "3345039979", "3442127040"]}`，重启 `csbot.service`（`MainPID=264343`, `NRestarts=0`, `active`, OneBot `669299191` 已连接）；
  - 既有已验证令牌实测 `/api/major/homework/rank`（15 人中 3 位打🌟 `rank=None, isStarred=True` 原地混排于第 8/12/15 行，其余 12 人连续编号 `1..12`）、`/history` 与 `/personal` 均准确；匿名请求返回 `401`；
  - 真机 Chromium 820px 截图实测 `992,921` 字节（`1640×1800`，`shellClientW=700, shellScrollW=700` 零溢出，排名列渲染 `['1'..'7','🌟','8'..'10','🌟','11','12','🌟']`）；
  - 生产快照走势图实测 `linear`（`436,089` 字节）与 `log`（`478,063` 字节）均 `dashed=3, solid=12` 且图例零 `🌟`/`★`；公网 `https://cs.ave-mujica.top/major-homework` 及新产物 `index-DipyKGLa.js`/`index-DxX9SCi2.css` HTTP `200`，双机健康体检均 `issues={}`，详见 [SERVER_SERVICES.md](SERVER_SERVICES.md)。

## 2026-11-24 `cgserver` ↔ `gcp` 拆分迁移与常驻 DSH Full Web 验收

- **`csbot`（`6cad5eadc972c3b50a63959b37e8805338683959`，含 `1eb9d57` 与 `6cad5ea`）**：
  - 新增常驻 DSH Full Web 架构：`ai_runtime/dsh/daemon-launch.mjs`（导出纯函数 `resolveDaemonConfig`，同源派生 `CS_AI_*`、`CSBOT_DIRECT_EGRESS=1` 默认直连出站、禁用会话自动标题、`isMain` 守卫）与 `ai_runtime/dsh/daemon-bridge.mjs`（回环 `:32151` Bearer HTTP 控制面、按会话隔离 `TurnState`、WebUI 默认只读网关守卫、保留无网 Docker 沙箱 / `output_guard` / OpenAI→DeepSeek 轮内兜底 / `ai_usage` 计费），配合 `ai_runtime/dsh/layered-memory.mjs`（`ownWorkspace`/`sessionWorkspace` 拆分支持只读 `birthday` 轮次不破坏 `SOURCE.md`）、`ai_runtime/runner.py`（daemon RPC 客户端与 `subprocess` 双模并修复 `rpc_slots` 重入死锁）、`ai_runtime/service.py`、`ai_runtime/memory_browser.py`、`scripts/migrate_mneme_to_daemon.py` 及 `scripts/ai_preflight.py`；
  - 新增跨洋拆分运维组件：`plugins/allmsg/outgoing.py`（`CS_NAPCAT_LOCAL_IMGS_ROOT` 将静态 `imgs/pic`/`imgs/mgz` 转 NapCat 本地 `file:///app/imgs/...` 免跨洋 base64）、`plugins/allmsg/__init__.py`（`CS_ONEBOT_LOOKUP_TIMEOUT` 并按 LF 更新 `ai_runtime/source-manifest.json`）、`scripts/matrix_push_proxy.py`（最小白名单 HTTP/CONNECT 代理仅绑 Tailnet `:18080`）、`scripts/health_alert.py`（`--profile full|edge|gcp`、支持 Tailnet/HTTPS homeserver 与 `vnstat` 月出站流量分级告警）、`deploy/gcp-direct.env` 及 `deploy/systemd/*` 模板；
  - 新增 `checks/gcp_migrate_test.py`（50 项离线单测）与 `scripts/check_dsh_daemon.py`（14 项真 DSH 常驻 Web 宿主端到端测试）。`csbot-front` 与 `steam_monitor_js` 无需改码。
- **GCP 真 Linux 全套回归与隔离验收（`244/244` 全绿）**：
  - 单元测试与边界校验：`checks/gcp_migrate_test.py` 50/50、`checks/openai_fallback_test.py` 38/38、`checks/openai_runtime_test.py` 30/30、`checks/ai_usage_test.py` 30/30、`checks/birthday_runtime_test.py` 28/28、`checks/health_alert_test.py` 13/13、`checks/output_guard_logic_test.py` 7/7、`scripts/check_ai_source.py` 2/2、`scripts/check_ai_boundaries.py` 4/4、`scripts/check_ai_sandbox.py` 3/3；
  - 真 DSH 端到端：`scripts/check_dsh_runtime.py` 14/14、`scripts/check_openai_fallback_dsh.py` 11/11、`scripts/check_dsh_daemon.py` 14/14；服务身份严格 `scripts/ai_preflight.py` 6/6 通过。
- **双机生产切流与端到端实测**：
  - 数据迁移完整一致：PostgreSQL 576,866 条 `groupmsg` / 52,853 条 `matches` / `alembic_version=20261102_add_schedule`、`state.sqlite3` / `media-cache.sqlite3` / `friend_game_history.db` / `nonebot_plugin_orm/db.sqlite3` 全量校验通过，统一 Mneme 迁移 77 scope / 317 记忆（主群 284 条零丢失）；
  - 双机健康与网络隔离实测：`gcp` `health_alert --profile gcp --dry-run` 返回 `issues={}`（可用磁盘 `34.3 GiB`、可用内存 `6.1 GiB`、`vnstat` TX `24.07 MiB`），Steam Monitor 纯直连三项就绪 `true`，Chromium 真实截图 `/major-homework` `51,458` 字节，TeamSpeak `100.101.30.74:10011` 连通；`cgserver` 可用内存由 `~0.6 GiB` 升至 `2.2 GiB`，公网 `https://cs.ave-mujica.top/` 与 `matrix.ave-mujica.top` HTTP `200`、匿名 `/api/admin/runtime-config` `401`、公网 `/api/internal/ai-usage` `403`，Tailnet `http://100.91.58.65:8888/api/internal/ai-usage` `200`、Tailnet `http://100.91.58.65:32150/` `401`（鉴权拦截），公网探测 `34.82.49.6:{8888,32150,18080}` 全部阻断；未向主 QQ 群发送任何测试消息。`csbot-napcat` 重建容器挂载只读图库后待 `cjl` 在 `http://cgserver:6099/webui/` 扫码恢复 QQ 在线，详见 [SERVER_SERVICES.md](SERVER_SERVICES.md)。

## 2026-11-23 OpenAI 主链路国内直连 `deepseek-flash` 自动兜底与短时熔断上线验收

- **`csbot`（`498766d4dacb7f1f268cd9feecfdc7d40244eb33`）**：
  - `ai_runtime/openai_support.py` 新增 `resolve_openai_fallback`（与 `CS_AI_AUX_ENABLE` 正交、严守同源凭据隔离，自动复用官方 `api.deepseek.com` 搜索密钥）、`is_openai_fallback_eligible`（放行 `TRANSPORT`/`TIMEOUT`/`SERVER`/`RATE_LIMIT`/`QUOTA`/`AUTH`/`EMPTY_RESPONSE`/`STREAM_CLOSED` 及代理/网络类未知错，明确拒绝 `INVALID_REQUEST`/`CONTEXT_WINDOW_EXCEEDED`/`ABORTED` 等业务与本地配置错）与线程安全 `OpenAICircuitBreaker`（`CLOSED -> OPEN -> HALF_OPEN`，默认阈值 `1`、冷却 `240s`、单探针租约防惊群、`release_probe` 防取消/异常死锁、`reason` 自动脱敏）；
  - `ai_runtime/runner.py` 接入宿主级熔断路由（`OPEN` 态零等待直走 `deepseek-official/deepseek-flash` 纯文本降级模式；`HALF_OPEN` 态单探针 `maxRetries=0` 且外层 `try/finally` 覆盖整个 `run_dsh` 生命周期释放探针租约；`CLOSED` 态 OpenAI `retryPolicy` 收紧为 `maxRetries=1` 仅重试 `EMPTY_RESPONSE`/`SERVER`，并注入 `CSBOT_OPENAI_CONNECT_TIMEOUT_MS` 默认 `10000`ms）；
  - `ai_runtime/dsh/bridge.mjs` 新增 `agent/request` + `agent/request-error` 轮内步骤级无缝切换（不重复写 `user/message`、不重跑前序已完成工具副作用、不中断实时 `steer`，立即上报 `fallback` 跳闸宿主熔断器）、`compaction` 失败兜底、`verifyMemory` 兜底及 `generate_image`/`read_image` 防死循环诚实降级拦截（保持 `tapUsage(next())` 计数严格为 3）；
  - 新增 `checks/openai_fallback_test.py`（38 项纯离线单测）与 `scripts/check_openai_fallback_dsh.py`（11 项真 DSH `0.1.5-rc.3` 回环双 Mock 端到端集成验收）；保留 `assets/edge/homepage.conf` 既有改动未触碰。`csbot-front` 与 `steam_monitor_js` 无需改动。
- **本机与线上全套单测/集成验收**：
  - 本机 Windows 通过 `checks/openai_fallback_test.py` 38/38、`checks/openai_runtime_test.py` 30/30、`checks/ai_usage_test.py` 30/30、`checks/birthday_runtime_test.py` 27/28（1 skipped symlink）、`checks/output_guard_logic_test.py` 7/7 与 `node --check ai_runtime/dsh/bridge.mjs`；
  - 线上 Linux 全部 **164/164** 通过：`checks/openai_fallback_test.py` 38/38、`checks/openai_runtime_test.py` 30/30、`checks/ai_usage_test.py` 30/30、`checks/birthday_runtime_test.py` 28/28、`checks/output_guard_logic_test.py` 7/7、`scripts/check_ai_boundaries.py` 4/4、`scripts/check_ai_source.py` 2/2、`scripts/check_dsh_runtime.py` 14/14、`scripts/check_openai_fallback_dsh.py` 11/11（覆盖 503 轮内切换、熔断直降、半开恢复、429 探测续熔断、工具副作用仅执行 1 次、画图/读图降级防死循环、跨 Provider 历史图片与 reasoning 块互转、400 拒绝兜底、`birthday_wish` 与 `compaction` 计费归因及跨源凭据隔离），以及服务身份严格 `scripts/ai_preflight.py` 5/5 通过。
- **线上生产发布与验活**：`csbot.service`（`MainPID=2792255`, `NRestarts=0`, `active`）、两项守护 timer、OneBot `669299191` 在线、`csbot-health-alert.py --dry-run` `issues={}`、Steam Monitor 三项就绪 `true`、公网 `/ai-chat` `200`、匿名 `/api/admin/runtime-config` `401`、Windows 直连 Tailnet `/api/internal/ai-usage` `200` 及公网反代 `403` 全部通过，详见 [SERVER_SERVICES.md](SERVER_SERVICES.md)。

## 2026-11-22 自动生日祝福（DSH 全量检索 + 0 点群公告）上线验收

- **`csbot`（`35f4d76319dec48cc491a3ff2eca857fe7df4022`，含 `1c3ae77` 与 `35f4d76`）**：
  - `plugins/runtime_config/logic.py` 新增 `birthday_overrides`（`string_map`，严格校验 QQ 号及 `"MM-DD"` / `"none"`，前端 `/admin/config` 零改动自动热编辑）；
  - `ai_runtime/store.py` 新增 `birthday_cooldowns` 与 `birthday_wishes` 表（`PRIMARY KEY(group_id, user_id, year)` 年度幂等，零 PG 迁移）并开放同群 `/ai-chat` 读取 `channel="birthday"`；
  - `ai_runtime/runner.py`、`ai_runtime/service.py`、`ai_runtime/dsh/bridge.mjs` 与 `plugins/cs_ai/__init__.py` 支持 `channel="birthday"`、SQLite Online Backup API 只读挂载本群 `qq:{gid}` Mneme 记忆快照（禁用 `memory_save`/`memory_forget`/`generate_image`）、`scene="birthday_wish"` 计费归因，并修复 `bridge.mjs` 在 >64 KiB 管道输出时未等 `stdout` 刷盘即 `process.exit` 导致末帧 JSON 截断的潜伏隐患；
  - 新增 `plugins/birthday/{__init__.py,config.py,logic.py}` 并在 `bot.py` 注册，覆盖资料+覆盖解析（含 `02-29` 平年 `02-28` 触发）、24h 自助冷却与群命令、北京时间 `23:50` 预生成 + `00:00` 准点 `_send_group_notice` 发公告（`pinned=0, confirm_required=0`，权限不足降级群 `@` 消息，`00:00–00:15` 重启补偿），同步更新 `plugins/small_funcs/__init__.py` `/帮助` 与 `ai_runtime/source-manifest.json`（LF SHA256），保留 `assets/edge/homepage.conf` 未触碰。`csbot-front` 与 `steam_monitor_js` 无需改动。
- **本机与线上全套单测**：本机 Windows 通过 `checks/birthday_logic_test.py` 23/23、`checks/birthday_runtime_test.py` 19/20（1 skipped symlink）、`checks/runtime_config_logic_test.py` 17/17、`checks/ai_usage_test.py` 30/30、`checks/openai_runtime_test.py` 30/30、`checks/output_guard_logic_test.py` 7/7 与 `node --check ai_runtime/dsh/bridge.mjs`；线上 Linux 全部 147/147 通过（含 `birthday_runtime_test.py` 20/20 全绿、`check_ai_source.py` 2/2、`check_ai_boundaries.py` 4/4、`check_dsh_runtime.py` 14/14）及服务身份 `ai_preflight.py` 通过。
- **线上生产与端到端实测验收**：① 隔离沙盒实测主群 `832126798` 只读 Mneme 快照全量检索写作（零发主群、主群 284 条记忆零修改），实证 AI 自动检索记忆、聊天与 CS 战绩写出个性化祝福，`output_guard` `allow` 且 `ai_usage` 准确落库 `birthday_wish` 与 `output_guard`；② 获授权测试群 `1058060222` 端到端生成并调用 `_send_group_notice` 实发 1 条群公告，`_get_group_notice` 复验公告数 `0 -> 1`；③ `csbot.service`（`MainPID=2152379`, `NRestarts=0`）、两项守护 timer、`csbot-health-alert.py --dry-run`（`issues={}`）、Steam Monitor、公网 `/admin/config` 与 Tailnet/公网 `/api/internal/ai-usage` 隔离校验全部通过，详见 [SERVER_SERVICES.md](SERVER_SERVICES.md)。

## 2026-11-21 S 段位等效分数（ELO 排名与 `/分数变化` 折线图）三端上线验收

- **`csbot`（`9f650eaeafaba280238d47232306093fa4e6a487`）**：新增零外部依赖纯逻辑模块 `plugins/cs_db_val/elo_logic.py`（`pvpScore >= 2401` 时按 `pvpScore + 25 * max(pvpStars, 0)` 计算等效分，不改库表与原始值；标准 S 段位即 `pvpScore == 2401` 或 `pvpScore > 2401 and pvpStars > 0` 生成 `S ★N` 标注，保留 `PVP周末联赛` `>2401` 且 0 星原值不误标）。更新 `plugins/cs_db_val/__init__.py`（`DataManager.get_elo_detail`、`get_elo`、`get_pvp_score_history`）、`plugins/cs_server/__init__.py`（`RankItem` 向后兼容新增可选 `rawPvpScore` / `pvpStars` / `badgeText`，`POST /api/rank` 对 `ELO` 榜直调 `get_elo_detail` 避免二次查库）、`plugins/cs/__init__.py`（`/分数变化` Y 轴标签更新为“天梯等效分数（S 每星 +25）”）及 `ai_runtime/source-manifest.json`（按 LF 字节同步更新 `cs_db_val` 与 `cs` 两项 SHA256），保留 `assets/edge/homepage.conf` 既有改动未触碰。
- **`csbot-front`（源码 `92c337980448ef4384e587f7a025c7505e159b60` -> [Actions 44903960987](https://github.com/juruocjl/csbot-front/actions/runs/44903960987) -> `build-output` `c3709821151fe79feeae8f1e72bfdda5fedda6bd`）**：扩展 `RankItemSchema` 可选字段、新增 `src/utils/eloRank.ts`，更新 `src/views/Rank.vue` 在 `ELO` 榜展示“S 段位按 2401 + 25×★ 折算等效分”说明与数值旁 `S ★N` 金色胶囊（非 ELO 榜及其他页面展示不变）。
- **本机与线上全套单测与构建**：本机 Windows 与线上 Linux 均通过 `checks/elo_equivalent_test.py` 10/10、`checks/runtime_config_logic_test.py` 15/15、`checks/season_runtime_integration_test.py` 9/9、`scripts/check_image_identity.py` 7/7（合计 41/41）；线上 Linux 另通过 `scripts/check_ai_source.py` 2/2（LF 清单校验）与 `scripts/check_ai_boundaries.py` 4/4；前端 `node --test checks/*.test.mjs` 23/23 与 `npm run build` 均通过。
- **线上生产功能验收**：使用既有已验证会话令牌（无凭据回显、未新建令牌、未发 QQ 测试消息）实测 `POST /api/rank`：① `ELO / 本赛季` HTTP 200（27 人，`max=2451.0`，榜首 `rawPvpScore=2401, pvpStars=2, value=2451.0, badgeText="S ★2"`）；② `ELO / 上赛季` HTTP 200（30 人，`max=2502.0`，周末联赛原值保留且 `badgeText=None`）；③ `rt / 本赛季` HTTP 200（31 人，新字段全为 `None` 向后兼容）；匿名 `POST /api/rank` 返回 HTTP `401`，公网 HTTPS `/rank` 与新产物 `/assets/index-C0E76J6w.js`、`/assets/index-DReCIn0M.css` 均返回 HTTP `200`，详见 [SERVER_SERVICES.md](SERVER_SERVICES.md)。

## 2026-11-18 副链路（`output_guard` / `memory_extract` / `memory_verify`）切换国内直连 `deepseek-flash` 双引擎混跑上线验收

- **`csbot`（`96f768358868022c7550edfc7cc3e377b53e9df8`）**：在保持主对话（`chat` / `compaction`）与生图/改图（`image_gen` / `image_edit`）走 OpenAI `gpt-6.2-sol` / `gpt-image-2.6-sunburst`（经 `:7890` 回环代理）的前提下，扩充 `ai_runtime/openai_support.py`（`resolve_deepseek_aux`、`resolve_guard_route`、同源凭据安全边界与 URL 校验）、`ai_runtime/runner.py`（DSH 双 Provider 并存启用 `llm-deepseek` + `mneme` `summarizeProvider="deepseek-official"` / `summarizeModel="deepseek-flash"` / `summarizeReasoningEffort="off"` + 诊断日志双源脱敏）、`ai_runtime/dsh/bridge.mjs`（`verifyMemory` 路由副模型、`undici` 仅 `api.openai.com` 走 `:7890` 而 `api.deepseek.com` 原生 `Pool` 直连、`deepseek-official` -> `deepseek` 计费归一）、`ai_runtime/usage.py`（`_canonical_provider` 与 DeepSeek `prompt_cache_hit_tokens` / `prompt_cache_miss_tokens` 兼容）及 `plugins/cs_ai`（`_open_guard_client` `trust_env=False` 直连 `/chat/completions`、`thinking={"type":"disabled"}`；无 DeepSeek 凭据时三处副链路 100% 平滑回退主通道）。`csbot-front` 与 `steam_monitor_js` 无需改动（保持 `b3cf6dbb` / `0fd1b019` 与 `4c29ee42`）。
- **本机与线上全套单测**：本机 Windows 与线上 Linux 执行 `checks/openai_runtime_test.py` 30/30、`checks/ai_usage_test.py` 30/30、`checks/output_guard_logic_test.py` 7/7、`checks/health_alert_test.py` 13/13、`checks/runtime_config_logic_test.py` 15/15（合计 95/95），线上 Linux 另执行 `check_ai_boundaries.py` 4/4、`check_ai_source.py` 2/2、`check_dsh_runtime.py` 14/14、`check_ai_web.py` 与服务身份 `check_ai_sandbox.py` 3/3、`ai_preflight.py` 全部通过。
- **线上双引擎混跑与实测延迟/计费验证**：① 同草稿受控 A/B 实测 `output_guard` 国内直连 `deepseek-flash` 耗时 **`1208.1 ms`**（简单短句 `673.4 ms`），对比跨境 `:7890` `gpt-6.2-sol` `/v1/responses` **`2859.9 ms`** 降延迟 **`57.8%`**（快 `1.65s`），单笔审查费用从均值 `$0.001721` 降至 **`$0.000081`**（省 `95.3%`）；② 服务身份临时隔离目录真实端到端运行（`0fa51a18-fd4e-45ee-9c23-65fdc68bffac`，零打扰真实 QQ 群、生产库零污染）同一轮完整触发并落库 `['chat'(openai/gpt-6.2-sol), 'memory_verify'(deepseek/deepseek-flash), 'chat'(openai/gpt-6.2-sol), 'output_guard'(deepseek/deepseek-flash), 'memory_extract'(deepseek/deepseek-flash)]` 共 5 笔明细，基础层记忆核验入库成功；③ 上线后自然群聊轮次（`2d6b19a2-e114-45e0-a3f2-fabefaf03204`）实测同轮完成 `gpt-6.2-sol` 对话 + `gpt-image-2.6-sunburst` 生图 + `deepseek-flash` `output_guard`（`cached_tokens=640`, `$0.000080`）+ `deepseek-flash` `memory_extract`（仅距 `output_guard` `429 ms`, `cached_tokens=256`, `$0.000200`），Windows 直连 Tailnet `http://100.101.30.74:8888/api/internal/ai-usage` HTTP `200` 准确分列返回两类供应商记录，公网反代 `/api/internal/ai-usage` 保持 `403`，详见 [SERVER_SERVICES.md](SERVER_SERVICES.md)。

## 2026-11-18 OpenAI 全链路 `usage` 计费账本与 Tailnet 只读增量接口上线验收

- **`csbot`（`b85387a6f96522bfb7292085c7e4d1eece11cbb5`）**：新增无非标库依赖的 `ai_runtime/usage.py` 与 `checks/ai_usage_test.py`，并在 `store.py`（`ai_usage` 只追加表与 `list_usage_after` / `run_usage_summary`）、`dsh/bridge.mjs`（`tapUsage` 覆盖 `chat` / `memory_extract` / `memory_verify` / `compaction`）、`openai_support.py` & `runner.py`（`image_gen` / `image_edit`）、`plugins/cs_ai/__init__.py`（`output_guard` `/v1/responses` & `/v1/chat/completions`）及 `plugins/cs_server/__init__.py`（`GET /api/internal/ai-usage` 双层内网守卫与 `/api/ai/events` 单轮汇总）打通全链路计费。本机 Windows 与线上 Linux 执行 `checks/ai_usage_test.py` 27/27、`checks/openai_runtime_test.py` 20/20、`checks/health_alert_test.py` 13/13、`checks/output_guard_logic_test.py` 7/7、`checks/runtime_config_logic_test.py` 15/15，线上 Linux 另执行 `check_ai_boundaries.py` 4/4、`check_ai_source.py` 2/2、`check_dsh_runtime.py` 14/14、`check_ai_web.py` 与服务身份 `check_ai_sandbox.py`、`ai_preflight.py` 全部通过。
- **`csbot-front`（源码 `b3cf6dbb38759698506e3c1ee3bc32965d7076b3` -> [Actions 44294314265](https://github.com/juruocjl/csbot-front/actions/runs/44294314265) -> `build-output` `0fd1b019ba3e6bccc56a504a21bca6b6b27c1943`）**：`aiTrace.ts` 与 `AIChat.vue` 新增单轮 Token、缓存命中率与折算美元展示，`node --test checks/*.test.mjs` 18/18 与 `npm run build` 通过。
- **跨网隔离与端到端实测**：Windows 本机直连 Tailnet `http://100.101.30.74:8888/api/internal/ai-usage` 实测 HTTP `200` 拉取真实计费记录与游标翻页；公网 `https://cs.ave-mujica.top/api/internal/ai-usage` 实测拦截返回 HTTP `403`、公网 `:8888` 被防火墙丢弃超时；线上隔离状态目录真实 OpenAI 端到端运行（`06588af2-0878-4537-af38-25c3971f88b2`）完整落库 `chat`、`image_gen`、`output_guard`、`memory_extract` 全部场景，详见 [SERVER_SERVICES.md](SERVER_SERVICES.md)。

## 2026-11-18 `gpt-image-2.6-sunburst` 图生图（`/v1/images/edits`）与跨轮连续改图上线验收

- **前置接口拨测**：经服务端 `http://127.0.0.1:7890` 对 `POST https://api.openai.com/v1/images/edits`（`model="gpt-image-2.6-sunburst"`）做无密钥回显最小实测，确认单图 `image` 与多图 `image[]` 均返回 HTTP `200` 及 `b64_json` PNG，且确认该模型不支持 `input_fidelity` 参数（返回 `invalid_input_fidelity_model`），实现中已明确排除该字段。
- **`csbot`（`02260dc7422aef160bc4ce5812d1bc37ec82758c`）**：扩充 `ai_runtime/openai_support.py`、`runner.py`、`service.py`、`dsh/bridge.mjs` 与 `DATA.md`，为原生 `generate_image` 新增可选 `image_paths`（1–8 张参考图走 `/v1/images/edits`，未传或空数组走 `/v1/images/generations`）；支持 `PNG`/`JPEG`/`WEBP` 真实魔数 MIME 直传、QQ 群聊 `GIF` 动图自动取首帧转 `RGBA` PNG 及超 `2048px`/`8 MiB` 大图缩放重编码；建立独立于业务源码快照的 `authorized_image_paths` 双层白名单（Node `bridge.mjs` 守卫 + 宿主 Python `resolve_authorized_image_paths` 默认拒绝空集、拦截工作区符号链接、拒绝 URL 并引导 `member_avatar`/`csdata.image`、Pillow 二次图像校验），并通过 `recent_scope_image_paths` 按 `scope` 严格隔离预授权同会话最近 8 张生成图支持跨轮“把刚画的图再改一下”。本机 Windows 与线上 Linux 执行 `checks/openai_runtime_test.py` 20/20、`checks/health_alert_test.py` 13/13、`checks/runtime_config_logic_test.py` 15/15，线上 Linux 另执行 `check_ai_boundaries.py` 4/4、`check_ai_source.py` 2/2、`check_dsh_runtime.py` 14/14、`check_ai_web.py` 与服务身份 `check_ai_sandbox.py`、`ai_preflight.py` 全部通过。
- **`csbot-front`（源码 `b57e461a67a61a8008b4c67bed18521b6988395a` -> [Actions 44286722292](https://github.com/juruocjl/csbot-front/actions/runs/44286722292) -> `build-output` `28014edbbe3b73c89dc2fe08bb5868784eb67e28`）**：`toolDisplayLabel` 在 `generate_image` 携带非空 `image_paths` 时展示“生成图片（参考改图）”，纯文生图保持“生成图片”；`node --test checks/*.test.mjs` 16/16 与 `npm run build` 通过。线上服务身份临时隔离目录两轮真实端到端验收（群友头像 + 历史 `.png` 名存 JPEG 聊天图双图融合 -> 第二轮跨轮复用生成图加金星，零骚扰真实 QQ 群）全部通过，详见 [SERVER_SERVICES.md](SERVER_SERVICES.md)。

## 2026-11-18 OpenAI `gpt-6.2-sol`、`gpt-image-2.6-sunburst` 画图与稳定节点拨测验收

- **`steam_monitor_js`（`4c29ee42b4e63f52768e400fc2060b580c0de162`）**：新增香港节点正则排除（`CLASH_EXCLUDE_NODE_PATTERN`，不误伤非香港节点）、节点倍率解析与低倍率优先排序（`1x` -> 未标注倍率 -> `2.5x`），以及 `openai`（`expected=401` 连测 2 次）+ `matrix`（`expected=200-299`）附加出口探活（全部候选未过附加探针时安全降级回退至 Steam 可达节点池防失联），启动若当前节点命排除规则自动迁移至稳定节点。本机 Windows（Node `v24.12.0`）与线上 Linux（Node `v22.23.4`）执行 `node --test` 均通过 `21/21` 单测。
- **`csbot`（`a1232b5464a67c65649afcdbd9b41a682259bac5`）**：`scripts/health_alert.py` 新增 `openai_egress`（`:7890 -> https://api.openai.com/v1/models` 匿名校验 TLS 与 `401` OpenAI JSON，`CRITICAL` 连续 2 次触发，Python 3.10 兼容）；`ai_runtime` 新增 `openai_support.py` 并扩展 `runner.py` / `dsh/bridge.mjs` / `service.py` / `plugins/cs_ai` 支持 OpenAI `gpt-6.2-sol`（`openai-responses`、`off -> low` 推理档位映射、按 `CSBOT_LLM_PROXY_HOST` 精准局部代理 `:7890`、独立 `CS_AI_SEARCH_URL` / `CS_AI_SEARCH_API_KEY` 保活联网搜索、OpenAI `/v1/responses` QQ 输出审查）与原生 `generate_image` 工具（`gpt-image-2.6-sunburst`，PNG 解码校验、瞬断退避重试、每轮 4 张上限）。本机与线上 Linux 执行 `checks/health_alert_test.py` 13/13、`checks/runtime_config_logic_test.py` 15/15、`checks/openai_runtime_test.py` 9/9，线上 Linux 另执行 `check_ai_boundaries.py` 4/4、`check_ai_source.py` 2/2、`check_dsh_runtime.py` 全量 14 项协议/记忆/审查/压缩回归、`check_ai_web.py` 与服务身份 `check_ai_sandbox.py`、`ai_preflight.py` 全部通过。
- **`csbot-front`（`9cf7a3740fd9e50aba217700a624b7bc293c1768` -> `build-output` `f3b7bebc27f4dc57a9b082f2e5c706962e1352bc`）**：`toolDisplayLabel('generate_image')` 映射为“生成图片”并同步后台模型说明，`node --test checks/*.test.mjs` 15/15 与 `npm run build` 通过。线上公网 HTTPS、受保护配置接口及临时隔离目录真实 `gpt-6.2-sol` 对话 + `gpt-image-2.6-sunburst` 生图 + `/v1/responses` QQ 风控审查 + Mneme 提炼端到端验收全部通过，详见 [SERVER_SERVICES.md](SERVER_SERVICES.md)。

## 2026-11-18 PGL 新加坡 Major 2026 Stage 1 作业与全赛事队标上线验收

- 依据 `https://majors.im/2026/singapore`、Valve 官方 2026-11-02 Major 截止 VRS 积分、HLTV 2026-11-16 世界排名积分与 5E 赛事 `9303`/`9304`/`8302` 实测队名，新增 `assets/2026-singapore-stage1.json`（16 队）及 `stage2.invites.json`、`stage3.invites.json`（全 BO3）；统一 `major_hw`、`gen_win_matrix`、`simulate` 与 `recalculate_major_stage_results` 的四级队名解析（精确 -> 大小写无关 -> 去标点紧凑短码 -> 模糊兜底，兼容 `PVISION`/`GOSH`/`THE ONE`/`BB Team` 等合规替用名与 `ef`/`cw`/`pv` 等短码）；新增跨阶段陈旧 `result.txt` 队伍集合校验防 `KeyError`；`cs_server` 按 `major_name` 动态映射 `/team-icons/2026-singapore/*.png` 并保留 `2026-cologne` 兼容。
- 本机与线上 Linux 执行 `checks/major_hw_singapore_test.py` 13/13、`checks/hltv_watcher_logic_test.py` 17/17、`checks/runtime_config_logic_test.py` 15/15、线上 LF 检出 `scripts/check_ai_source.py` 2/2 全部通过；测试库 `csbot_backup` 独立回滚事务验证 `major_hw`、`major_hw_snapshots`、`major_simulation_snapshots` 读写与回滚零残留；前端 `node --test checks/*.test.mjs` 14/14 与 `npm run build` 构建通过。
- 后端提交 `9c85eb7d242873e00b065d358dd5af67477b78cf`、前端源码 `db235aaf6e1934be937c5234a0fce83848daab3b`（[Actions 44232034763](https://github.com/juruocjl/csbot-front/actions/runs/44232034763) -> 产物 `5a16916efea9ac493bda3f1bbc9c3272459e104f`）已按 Git 快进发布生产并完成 API、HTTPS 静态资源、Pyppeteer 截图与健康监控验收，详情见 [SERVER_SERVICES.md](SERVER_SERVICES.md)。

## 2026-11-15 Steam Monitor 故障转移与恢复探测根治

- 修复 `steam_monitor_js` 三项缺陷：跨恢复轮记录真实 Steam 登录失败节点（冷却期跳过且在全部候选耗尽时保留跳过刚失败的当前节点轮换其它候选，消除“Web API 通但 CM TLS/WS 断连”死锁）；动态候选 `*` 基于 `/proxies` 元信息排除 `Selector`/`URLTest`/`Fallback`/`Relay`/`Direct`/`Reject` 等嵌套或虚拟节点并迁移离开非叶 `current`；探测/启动时自动对齐上游 `Selector` 策略组（默认 `Steam` -> `E-IX`），且支持 WebSocket CM `/cmsocket/` 探测与 `login-error` TLS/SOCKS/EPIPE 异常归类。
- 本地 Windows（`npm test`）与线上 `cgserver` Linux（`node --test`）均实测 14/14 单元测试全绿，线上容器重建后 `/api/health` 实测 `ok: true`、`loggedOn: true`、`friendStatusReady: true`。

## 2026-11-02 赛程截图定时撤回

- `/赛程`、`/我的赛程` 发图成功并取得有效回执后启动 90 秒计时，只撤回该回执的消息 ID。启动配置 `CS_SCHEDULE_AUTO_DELETE_SECONDS=0` 可关闭；错误/用法提示、用户指令和正常开赛/赛果通知保留。任务到期释放引用，撤回失败记录日志，后端重启不恢复尚未到期的任务。
- `checks/message_recall_test.py` 8 项通过，覆盖确认发送后才计时、图片归档 metadata 保留、关闭配置、异常回执、发送失败、撤回失败释放任务、两条实际命令的截图与发送路径，以及错误提示不计时。既有调度回归 9 项与源码边界 2 项通过。真实 NoneBot 插件加载与带 Bot 参数的命令注册通过，帮助文字变更经审查后同步源码 manifest。
- 使用合成图片和 mock OneBot，不连接生产库、不发 QQ 验收消息；不能把该结果表述为真实 QQ 的 90 秒撤回已经实测。生产版本和发布验收见 SERVER_SERVICES.md 同日记录。



## 2026-11-02 队标双主题合图显示修复

- 根因已对照 5E 网页 DOM 与实际图片：FaZe、Vitality 的 `merge_*` PNG 为 600×300 双主题合图，5E 深色网页裁取第 1 块后显示。赛程浅色卡片改为统一裁取第 0 块并缩放至 150×150，浏览器显示 28×28；赛程双方队标和关注搜索结果共用同一处理函数。接口及 metadata 保留原始 URL，普通队标与其他来源地址不改。
- 前端 14 项检查通过（含新增的 FaZe/Vitality 合图、重复处理、普通图片、其他主机和既有 query 保留检查），定向 TypeScript 与 Vite 构建通过。实际浏览器确认 FaZe、Vitality 均加载为单个 150×150 资源，FURIA、MOUZ、TYLOO、Falcons 保留原始普通图片，卡片高度不变。
- 前端源码 `af2074b319af1cbe9b4d4e525968b5a9e67c28a1` 已推送；[Actions 41446818457](https://github.com/juruocjl/csbot-front/actions/runs/41446818457) success，产物 `38f434ed773ae75d7f09d30c454f0c9e8b7a6509` 于 20:45:33（Asia/Shanghai）经服务器 `pull --ff-only` 发布。后端仍为 `5348641`、MainPID `847273`、NRestarts=0，没有迁移数据库或重启后端。健康监控 dry-run `issues={}`。
- 生产实际 `get_screenshot` 已验证个人赛程 PNG（90,735 字节）和 4 场完整 metadata，FaZe/Vitality 原始 URL 仍保留，令牌未进入归档；未发送 QQ 验收消息。


## 2026-11-02 生产发布及开赛提醒验收

- 用户追加“关注队伍开打也通知”后，后端 `5348641` 新增状态转 live 的群内 @提醒；使用保留版本 0 与从 1 开始的赛果版本分别去重，无需第二次生产迁移。默认关注队伍/个人关注生效，Major 身份单独不触发开赛广播，`/关闭比赛提醒` 兼容关闭当前群的两类提醒。
- 赛程 SQL/API 合成检查增至 16 项，加原有调度 9、赛事解析 17、热配置 15、图片归档 6、源码边界 2，后端共 65 项通过；前端 12 项、定向 TS 和构建保持通过。新增覆盖：重复 live 只提醒一次、双方关注合并 @、开赛/完赛互不冲突、已开始后关注不补发、结束后取消滞留开赛通知、非关注 Major 比赛不广播开赛。
- 更新后的实际 PostgreSQL 检查在服务器 `csbot_backup` 独立临时 schema 事务中通过，包含开赛与赛果各一次、同群合并 @及重复抓取去重；结束回滚并确认 schema 已删除，不修改 public 表、不发 QQ。
- 已完成生产备份、明确 Alembic 迁移、Git 快进更新、服务身份严格 preflight、后端重启和前端产物切换。最终后端 `5348641714fefeed6f8e0bb07026b29f2907bb26`，前端源码 `be8e07e19fe7d2cca295cb2d35e998429ee7e5aa`、产物 `1e50792546782d4de3e99b88e4f7a5631dd24543`；具体时间、恢复材料和服务状态见 SERVER_SERVICES.md 同日赛程发布记录。
- 真实生产只读 API 验证：认证成功，匿名拒绝，指定 QQ 的公开赛程可读，无效 QQ 拒绝，TYLOO 查到固定外部 ID `csgo_tm_4863`。自然抓取返回进行中与未来比赛、固定内部队伍 ID、星级；HTTPS 页面及 JS/CSS 均正常。实际通用截图函数生成 PNG 并保留 10 场 metadata，令牌不进入归档。
- 生产未创建测试订阅、未模拟完赛/开赛事件、未新建令牌、未发 QQ 验收消息。开赛与赛果投递逻辑以 mock OneBot 和隔离测试库验证；自然未来事件由正常调度发送，不能把本次截图验收当作已收到每种真实 QQ 通知的证据。


## 2026-11-02 赛程页面与个人队伍关注（代码交付，未发布生产）

- GitHub 同步已核对：后端 `094635790a27c203cd169d5e7e9fc1afa66f1396`，前端源码 `be8e07e19fe7d2cca295cb2d35e998429ee7e5aa`；前端 [Actions 41424648976](https://github.com/juruocjl/csbot-front/actions/runs/41424648976) success，对应 build-output `1e50792546782d4de3e99b88e4f7a5631dd24543`。

- 新增 `/schedule`、`/schedule/user/:uid` 网页及 `/赛程 [页码]`、`/我的赛程 [页码]` 通用截图入口。页面支持进行中置顶、系列赛/地图比分、5E 比赛星级、北京时间、未来对阵、赛事筛选、翻页和关注管理；截图隐藏操作区并等待数据/字体/队标就绪。
- 卡片按用户反馈收紧：桌面 74px，窄屏未来比赛 82px、进行中 100px；队名与赛事单行省略，地图比分单行横向排列，优先展示正在打的地图。星级更改不触发赛果更正。
- 个人关注以内部固定队伍 UUID 保存，映射完整 5E ID；不同 ID 前缀、同名/青训、改名均不靠名称包含关系合并。自动收录使用默认队伍与所有用户关注队伍的并集，并按队伍 ID 单独发现赛事。个人通知保存订阅所在群，合并同群同场 @名单；保留默认推送与 Major 作业旧结果格式。
- 后端合成回归 61 项通过：赛程 SQL/API/迁移 12、调度/通知/旧结果顺序 9、原赛事解析 17、热配置 15、图片归档 6、源码边界 2。真实 NoneBot 插件加载和命令注册通过。显式迁移与模型比较一致，降级清理通过；测试不连接生产库、不启动业务后台抓取、不发送 QQ 消息。
- 使用既有测试配置，经 SSH 回环隧道连接 `csbot_backup` PostgreSQL，在独立临时 schema 的事务中执行实际迁移和实际 ORM 流程：验证完整 ID 前缀隔离、所有用户关注驱动赛事发现、个人过滤、同群 @合并及重复结果去重。结束后事务回滚，并确认临时 schema 不存在；未更改 public 表、未新建测试令牌。
- 前端 12 项回归、赛程 API/metadata 的定向 TypeScript 检查及 `npm run build` 通过。完整 `vue-tsc --noEmit` 仍被仓库既有 vue-tsc/TypeScript 兼容问题阻断（`supportedTSExtensions` 查找失败），不报告完整 Vue 类型检查通过。
- 实际浏览器使用已获取的公开 5E 比赛样本、合成 QQ 和本地模拟 API 验证：全部赛程、翻页、个人 QQ 路径过滤、搜索固定队伍 ID、取消关注空状态、重新关注恢复，以及隐藏控件的截图模式。此浏览器验收不代表真实 QQ 发送已验收，也不代表生产已安装迁移。
- 首次生产发布前须按 DEPLOY.md“赛程与个人队伍关注”准备可恢复备份、核实 Alembic 基线并应用 `20261102_add_schedule`；本次仅同步源码和发布说明，未执行服务器 pull、迁移、构建或重启。

## 2026-10-25 NapCat Tailscale 6099

- `scripts/enable_napcat_tailnet.sh` 的 Bash 语法和 Git 差异检查通过；生产 Tailscale 1.104.2 实际执行成功，状态仅新增 TCP 6099 到 `127.0.0.1:6099`，`AllowFunnel={}`。配置语义及持久化依据见 DEPLOY.md 中的官方文档；本次未重启服务器验证启动恢复。
- Mac 直接访问 `http://cgserver:6099/webui/` HTTP 200，解析为实际 Tailnet 地址；匿名管理 API 返回 NapCat `code=-1`，认证仍生效。服务器监听限定 Tailnet IPv4/IPv6 接口和既有回环，公网两类管理过滤均保留，公网 HTTP 探测无页面响应；没有把受 TUN 影响的 socket 建连成功误认为公网 WebUI 开放。
- 后端 PID/NRestarts、七容器 ID 保持；本次临时 SSH 隧道已关闭，随后继续用 Tailnet 地址验收。没有重启业务服务、改令牌或数据；QQ 已失效的登录仍需用户扫码，管理页可用不能代替登录成功或真实群收发验收。

## 2026-10-24 赛事自动监视与结果提醒

- 后端 `2fc2655d5a7e36a8e9ac71237d0f3135331a6475`：`hltv_event_id_list` 改为自动维护；每 30 分钟用 5E 赛事列表重建列表，保留进行中/即将开始且满足“关注队伍参赛”或“Major/S/S+ 级”的赛事，结束后移除。新增 `hltv_followed_teams`，默认 `TYLOO`、`LVG`、`FaZe`、`BC.Game`，匹配忽略大小写和标点，`bcg` 可匹配 `BC.Game`。
- 通知规则：Major/S/S+ 级赛事的全部新结果推送；其他被监视赛事只推送涉及关注队伍的结果，未推送的结果仍写入 `hltvresult{event}` 并调用 `event_update`。`hltv_event_list_v1` 的 `teams`/`grade` 用于自动筛选，`event_session_list` 按 `tt_info.id` 再过滤一次，避免 5E 在无赛程时返回其他赛事的热门比赛而被记到错误赛事下。
- 频控：发现请求每 30 分钟 2 次（两个窗口，各最多 2 页）；结果抓取只针对进行中赛事，调度每分钟检查一次，每个赛事约每 5 分钟抓取 1 次，首次/重启后按赛事顺序错峰到 30–290 秒，单分钟最多抓取 2 个赛事、请求间隔 2 秒；即将开始的赛事不抓取。403/429 触发 30 分钟冷却，发现失败按 5/10/20/40/60 分钟退避。8 个进行中赛事时平均约 96 次/小时，加发现请求约 104 次/小时，单分钟最多 2 个结果请求，不再在 5 分钟边界一次性抓取 8 个；不抓完整历史页。
- 验收：`checks/hltv_watcher_logic_test.py` 17 项、`checks/hltv_watcher_runtime_test.py` 7 项、`checks/runtime_config_logic_test.py` 15 项、`checks/live_watcher_test.py` 14 项回归通过（合计 53 项）；`nonebot.load_plugin` 实际加载 `hltv_watcher` 成功。实际只读探测两个发现窗口并合并后，按默认关注队伍选中 7 个赛事；`event_session_list` 的跨赛事兜底行已被 `tt_info.id` 过滤。未连接生产库、未写数据库、未发送 QQ 测试消息。
- 生产发布：16:13 服务器 `pull --ff-only` 从 `3e04365` 更新到 `2fc2655` 并重启 `csbot.service`，MainPID `595779`、`NRestarts=0`、active。16:15:00 自然调度触发首次自动发现，日志列出 `PGL 布加勒斯特大师赛 2026(8050)`、`MESA Pro 2026 万圣节杯(9462)`、`RLG特斯拉杯 2026(9434)`、`HyperX Retake 第13赛季(9427)`、`IEM 北京 2026(8245)`、`BLAST 对抗赛 2026 S2(8251)`；数据库 `runtime_config` 实测 `hltv_event_id_list=[8050,9462,9434,9427,8245,8251]`、`updated_by=auto`，`hltv_followed_teams=["TYLOO","LVG","FaZe","BC.Game"]`，自动更新链路成立。
- 首次发布后发现 NoneBot 使用 loguru，`logger.info("... %s", value)` 会原样输出 `%s`；功能数据正确但日志占位符未展开。提交 `e8bbf53d1c70670044b4a348476708b2cfd059e8` 改为 f-string，16:17 再次 `pull --ff-only` 并重启，MainPID `597193`、`NRestarts=0`、active，插件加载成功。该修复仅影响日志，不改变筛选、通知或频控逻辑；未新增依赖、未改数据库结构、未发送 QQ 测试消息。
- 用户指出结果抓取仍是“每 5 分钟一次抓完所有进行中赛事”，确认最坏 8 个赛事会在约 16 秒内连续请求。提交 `f523ed487ef8f5aaf3a3de2c1b9f349fdbdfbc50` 改为每分钟调度：每个赛事约 5 分钟一轮，首次/重启后错峰到 30–290 秒，单分钟最多 2 个赛事，2 秒间隔；`checks/hltv_watcher_runtime_test.py` 新增 4 赛事错峰用例，确认各分钟只触发 1 个请求。16:30 生产 `pull --ff-only` 并重启，MainPID `602461`、`NRestarts=0`、active；16:32:00、16:38:00、16:44:00 各抓取一次 8050，按约 5–6 分钟错开，而非整批突发；16:46:00 自然调度再次刷新列表，日志为“6 个赛事，其中 1 个进行中”，自动发现与错峰抓取同时保持正常。

- 19:51 用户反馈 LVG 获胜无提醒。核查：LVG 在 `虚空秋季杯 2026(9435)` 的决赛 `LVG 3:0 CW` 于 **14:40** 结束，早于 16:13 首次部署；同时 9435 从 10 月 20 日开始，而发现窗口原先只回看 1 天，5E 的 `time_value` 按开赛时间过滤，导致该长赛事在 16:15/19:21 刷新中被漏掉。5E 单次赛事列表查询最多约 21 条，直接把回看放宽到 30 天会挤掉 IEM 北京/BLAST 等未来赛事；最终提交 `3517177ee35d3e0c59414f84106852c97240c320` 改为两个窗口取并集：`1 天前~30 天后` 保留未来赛事，`30 天前~当前` 捕获仍在进行的长赛事。
- 为验证修复，临时把 `local_storage.hltv_next_discovery` 置 0 触发一轮发现，随后由刷新写回正常 30 分钟计划。19:54 列表新增 9435，19:55 首次抓取 9435 的 14 场结果并向群推送 4 场 LVG 结果（含 14:40 的决赛补发）；19:58 两窗口并集刷新后列表恢复为 7 个赛事（`9435,8050,9462,9434,9427,8245,8251`），19:59 再次抓取 9435 无重复推送。20:01 生产 MainPID `672801`、`NRestarts=0`、active，后端 404/前端 200，无 error 日志。

## 2026-10-23 安全补丁与入口限制

- 本地固定依赖下 71 项合成测试通过，数据库集成夹具使用内存 SQLite、外部服务与 OneBot 使用 mock。额外用新 FastAPI/Starlette 验证文件返回、单/多 Range、有限畸形 Range、匿名认证拒绝和 SSE；未向生产发送攻击载荷、调用模型或发送测试 QQ 消息。Shell 语法、Git 差异检查通过。
- 主机防火墙脚本在 Linux 隔离网络命名空间内连续运行两次，验证 IPv4/IPv6 规则和幂等性；安装后 systemd 校验通过，仅有既有 tat_agent PIDFile 路径提示。重启后管理链与 Docker 原始目的端口过滤实际存在。
- Steam 镜像实际构建完成，隔离无网络容器中 Node `22.23.4` 与 sqlite3 原生模块加载成功。首次 Debian 编译工具下载缓慢；官方完整 Node 基础镜像已含工具链，最终 Dockerfile 移除重复 apt 安装。最终镜像 `sha256:5be44944abfa4028e5056bc098c89c80406d9758e3793b9da7cd93f567ea9dbc`。
- 生产升级后实际启动到 `5.15.0-198-generic`，包管理 `dpkg --audit` 无异常，系统待更新为 0；自动安全更新 dry-run 确认允许 `jammy-security`。Docker、runc、SSH、OpenSSL、Nginx、PostgreSQL、Node 与 Python 实际版本见 SERVER_SERVICES.md。
- 以 ubuntu、docker 附加组、实际 Node PATH、AI 状态和游戏库路径运行严格 preflight，通过固定 DSH/Mneme、源码清单、真实受限容器、两库只读 schema、Steam 就绪和磁盘检查。首次临时 preflight 漏传游戏库环境变量的失败、维护期间 Steam 未就绪的失败均已在完整环境和恢复后复验通过。
- 公网 HTTPS 主页和 dashboard HTTP 200；既有测试令牌调用只读 `/api/status` HTTP 200，`/api/auth/verify` 返回 `isVerified=true`，匿名状态请求 HTTP 401；旧公网 1234 不再返回页面。没有新建测试令牌、改数据库结构或跑生产数据写入夹具。
- 独立健康监控 11:12 dry-run `issues={}`，QQ 在线、Steam `ok/loggedOn/friendStatusReady=true`，数据库排序规则不匹配数为 0。Steam 在网络超时后自动退避恢复；未把最初 HTTP 503 描述为验收成功。未执行真实模型对话、QQ 测试发送或 TeamSpeak 客户端通话。

## 2026-10-17 归档词表查询参数超限修复

- 后端 `877fb6de2135cf3e164376b6922dad66f7966fd2` 将增量词表的既有词频查询按 1,000 个候选词分批，避免 asyncpg 单条查询 32,767 个参数上限；不截断候选词，保留计分、群过滤、词频累加及最终保留数量。
- 新增 `scripts/check_chat_lexicon.py`，直接执行实际更新方法及 ORM。本地 SQLite 与服务器现有 `csbot_backup` PostgreSQL 均通过 54,843 个候选词、55 批查询的回归；验证首尾批历史词频和时间戳、跨群隔离、空时间窗与全量替换。合成记录自动清理，没有创建额外验收目录或连接生产库运行测试。
- `scripts/check_ai_outgoing.py` 在现有测试库通过：已发送消息的归档失败可持久重试，重试不会第二次调用平台发送；文本、图片、回复、转发、回显去重与 atv2 回归通过。OneBot 为模拟调用，未发真实 QQ 测试消息。源码白名单 2 项及语法、差异检查通过。
- 继续排查发现目标平台消息 ID 与数月前的旧记录碰撞，导致错误地从旧时间起重建 193,928 条消息。后端 `679f80749534b94223de1475d416478603a0da86` 为归档查找和持锁插入同时添加发送者及 ±120 秒时间窗匹配，出站索引完成后也按相同条件关联记录；回复消息查询保留既有的群内最近匹配行为。新增真实测试库回归同时覆盖旧时间同发送者、同时间不同发送者、归档中断重试与回显去重，确认两条历史原始记录保留，新消息独立入库且没有额外发送。已审查并更新 allmsg 源码快照哈希。
- 内存显示核对：主页 `Home.vue` 仅在打开或点击刷新时请求 `/api/status`；后端读取 `psutil.virtual_memory()`，当前生产 psutil 7.1.2 的百分比与 `(MemTotal - MemAvailable) / MemTotal` 一致。独立告警直接读取同机 `/proc/meminfo` 的 `MemAvailable`，正常快照与早前瞬时低内存告警不能按同一时刻比较。
- 最终版本 Linux 测试库回归再次通过。18:18:46 生产目标 outbox 自动完成索引为新记录 `527103`（原旧记录 `333538` 保留），载荷清空、积压为 0，时间及分块引用正确；18:19 独立 dry-run 不再报告归档积压，仅有既有日志大小告警。修复后临时单行恢复材料已从 `/run` 删除，相关服务验收见 SERVER_SERVICES.md。

## 2026-10-17 删除 MC 数据目录

- 按用户授权，在确认无运行依赖及挂载后删除 `/home/ubuntu/mc_server`，包含世界存档及目录内旧备份；删除后路径不存在，实际释放约 1.65 GiB。根分区可用约 15.69 GiB、使用率 59%，后端 PID/NRestarts 与七个生产容器运行状态保持，没有业务重启。

## 2026-10-17 删除历史备份与数据库空间排查

- 按用户明确授权清空服务器 `/home/ubuntu/backups/`，删除额外 22 个旧环境/动态配置快照、旧 Git 备份及四套已验证无运行依赖的闲置验收/旧服务副本。保留当前生产目录、环境、数据与共享硬链接；中央备份目录为空、指定旧副本均不存在。历史备份恢复能力的失效说明和空间记录见 SERVER_SERVICES.md。
- 删除后 PostgreSQL 接收连接、前端 HTTP 200、七容器持续运行，后端 PID/NRestarts 保持，独立健康监控只读检查仅报告已知归档积压。根盘约 14.16 GiB 可用、使用率 63%；没有业务重启。
- 数据库排查使用限时只读事务，输出大小、行数、字段长度和逻辑引用统计，不输出正文或凭据。确认 387,608 条孤儿分块关联、22,831 条失效主分块引用；四大索引页头近似统计约 382 MiB 空闲/删除页，不能等同于已释放空间。未执行数据库清理或安装扩展，未运行生产数据夹具；完整方法与限制见 SERVER_SERVICES.md。

## 2026-10-17 独立管理员 QQ 健康告警

- 后端 `f1000bb9903e85149eb1f278090b45578405adab` 新增标准库监控脚本、独立 systemd service/timer 与 10 项测试。两端测试覆盖磁盘/内存/inode 阈值、连续采样与冷却、严重升级、瞬态抑制、恢复、通道故障期间异常留存、按收件人重试、长通知分批确认、OneBot message_id 确认、dry-run 无发送及私有原子状态保存。本地语法和 Git 差异检查通过。
- 生产经 GitHub 和精确 `pull --ff-only` 发布；Linux 单元测试和 systemd 模板校验通过（仅既有 tat_agent PIDFile 的 /var/run 提示）。root 身份 dry-run 实际检查根盘/内存、systemd、容器、PostgreSQL、后端 HTTP、Steam、QQ 在线和只读 outbox，只报告本次真实的归档积压；不生成测试令牌、不运行生产数据夹具。
- 服务使用 root 私有单一收件配置、现有 NapCat 认证和回环 Debug/call，无新增监听或后端重启。告警状态与锁位于 /run tmpfs；阈值和限制见 DEPLOY.md，磁盘事故及具体运行结果见 SERVER_SERVICES.md。
- 16:16:28 第二次自然定时采样发送当前真实的归档积压通知；脚本验证 OneBot retcode=0、status=ok 及 message_id 后记录 `notification_delivered`。service Result=success、ExecMainStatus=0，timer 已排定下一次执行。此项证明平台确认发送，不代替用户阅读回执；没有发送合成故障测试消息或向其他管理员/群聊发送。

## 2026-10-14 Dashboard 子域 HTTPS 与网址设置

- Python DNS 脚本语法、Compose 配置、Git 差异检查，以及隔离容器和上线容器的 Nginx 配置检查通过。DNS API 先只读确认 cs 无记录，再新增固定 CNAME；两台权威 DNS 均复验通过，www 原记录保持。
- 公网正常 DNS 验证 HTTP cs 308 和 HTTPS 200；路径、查询参数及编码保留。dashboard HTML 与旧入口一致，登录、设置和 AI 路由返回同一 SPA，真实 JS/CSS 类型与响应通过。既有令牌验证成功、匿名 403，历史 AI SSE ready 事件和只读记忆接口正常；不生成令牌、不调用模型或发送 QQ 消息。
- `CS_DOMAIN` 单项替换后，通过生产 dotenv 配置加载验证三个模块的新值；后台 systemd 启动前置检查通过，OneBot、Steam、原容器和共用证书验证通过。环境和状态备份、版本及运行记录见 [服务清单](SERVER_SERVICES.md#2026-10-14-dashboard-子域-https-与网址设置上线)。

## 2026-10-13 www 域名跳转

- Python DNS 辅助脚本语法检查、Nginx 隔离配置校验和上线校验通过。真实阿里云 API 只读确认原记录为空，新增固定 CNAME 后云端复验及再次只读检查通过；两台权威 DNS 均返回正确 CNAME。
- 本机公网使用正常 DNS 解析验证 HTTP www 和 HTTPS www 均返回 308，固定主域、路径、查询参数与 `%2F` 编码保留；HTTPS 验证现有通配符证书，跟随跳转后 200 且主页 HTML 与提交逐字一致。原业务验收与备份见 SERVER_SERVICES.md。

## 2026-10-13 个人主页 HTTP 跳转

- 新 Nginx 配置在无网络临时容器和上线容器中校验通过。公网 IP、主域及自有子域 Host 返回 308，Location 固定为 HTTPS 主域；服务器本地任意 Host 同样跳转。路径、查询参数及 `%2F` 编码保留，curl 跟随跳转后 HTTPS 200，返回 HTML 与提交内容逐字一致。业务服务状态及原版本备份见 SERVER_SERVICES.md。

## 2026-10-13 主域与通配符共享证书流程

- `python3 csbot/checks/shared_cert_deploy_test.py` 本机及独立 Linux 临时目录均通过 4 项离线测试：真实 OpenSSL 校验证书链/主域/通配符及公钥匹配，拒绝不可信证书、缺少通配符和不匹配私钥；原子切换后保留旧材料，私钥权限 0640；重载失败不记录成功版本，随后重试且不重复重启已完成的 DERP。仅使用临时自签测试证书，无 ACME、DNS、数据库或业务服务操作。
- Compose 配置和 Git 差异检查通过。systemd 模板在 Linux 验证通过；预安装验证将新增脚本路径替换为临时检出中的可执行脚本，正式安装后须再验证实际路径。验证日志中的 `tat_agent.service` 旧 `/var/run` 警告属于现有服务。
- 在无网络 Nginx 容器中使用宿主机生成的临时证书，HTTPS 配置 `nginx -t` 通过。镜像没有 OpenSSL 命令行，首次容器内生成测试证书的尝试失败，未计为通过；随后在宿主机生成证书并只读挂载完成验证。
- 真实签发后再次校验可信证书链、两项 SAN、有效期和公钥一致性；候选 Nginx 容器使用真实只读共享目录通过配置验证。公网 HTTPS 200，正文与提交一致、备案链接保留；可信 TLS 实测主页 443 与 DERP 8443 叶证书指纹一致。首次实际续签检查成功，未重新签发或重复重启 DERP；版本、备份及原业务检查见 SERVER_SERVICES.md。

## 2026-10-07 AI管理员仅使用机器人自维护状态（已部署）

- `group_admins` 改为只读本群 `adminqq/adminqqalive`，返回在位者及设置昵称资格；不调用QQ接口。`group_members/member_info` 和图片身份关联使用的成员快照不保存或返回QQ角色。
- 更新工具目录、SQL状态描述、每轮DATA.md和系统提示，移除“active也须QQ角色核验”及“QQ实际角色为准”，明确旧工具结果里的QQ角色不作当前依据。竞选/改名业务逻辑未改变。
- 本地 `check_group_knowledge.py` 7项通过：QQ错误地报告已撤销者为admin时不泄露角色或授予资格；QQ不可用时仍能查询自维护状态；下放、缺失状态返回无在位者，错误或截断状态拒绝确认。头像、分页、群隔离和业务日原有检查通过。
- `check_ai_boundaries.py` 4项、`check_ai_source.py` 2项、`check_image_identity.py` 7项通过；审查并更新14文件源码哈希。上述本地检查未连接生产库或向QQ群发消息。
- 08:56（Asia/Shanghai）按用户授权将生产后端快进至 `5c3c931544641b6d0b881f948a026dca6caa6615`，Linux管理员7项/源码2项及服务身份严格preflight通过。独立网页验收run `19d7f3ef-1ee3-43d7-87d6-f34e21c07101` 的真实模型执行1次隔离Python：管理员结果与授权SQL自维护状态一致、group_members/member_info均无role、规则包含实际改名条件；核验保存的工具结果exit_code=0及成功标记，4项本轮context含新版系统提示。服务、OneBot、Steam和前端HTTP验收通过，版本与备份见SERVER_SERVICES.md。

## 2026-10-05 AI 对话短链接

- QQ 进度和补充回复使用固定短 ID，默认 UUID 末 12 位，碰撞时延长新记录的 ID；前端解析后替换为完整 UUID，再订阅原 SSE。旧长链接兼容，访问权限与对话列表一致。
- 后端 `scripts/check_ai_short_ids.py` 6 项通过：12/16/20 位冲突分配、旧链接不改向、重启稳定、旧 SQLite 补齐、映射失败事务回滚、群/个人权限、大小写兼容，以及实际 FastAPI 路由鉴权先于解析、越权/缺失同为 404。仅临时 SQLite 和模拟登录依赖，不连接业务数据库。现有对话列表 1 项、边界 4 项、QQ 图片/补充通知与源码 2 项回归通过，平台发送仍为模拟 OneBot。
- 前端短 ID 4 项与过程显示 4 项检查、生产构建通过；新解析工具的独立严格 TypeScript 检查通过。现有全量 `vue-tsc` 在执行前因旧版工具与当前 TypeScript 不兼容报 `Search string not found`，不计为通过。
- 本地 Chrome 实际运行构建页面，模拟 API 验证：未登录保留短链接到登录回跳、规范化保留其他 query/hash、解析后只打开一次完整 UUID SSE、长链接跳过解析、404 不开 SSE、解析期间返回列表后迟到响应不跳回。无真实模型调用、业务库访问或 QQ 测试消息。
- 后端 `f4a27c329a06ad8ad27a0631d0c372f2cc578bfb`、前端源码 `82000a3f7efbe27ca8fd29f3af33e32013f6f567` 已推送并核对 GitHub main 一致；对应 [Actions 构建](https://github.com/juruocjl/csbot-front/actions/runs/37304939856) 成功，产物 `a24f8dd83982a96f0ff30c4683d9a0f8c4ec3c99` 的提交信息确认来源为该源码版本。新增运维 SQLite `run_aliases` 表的备份与发布顺序见 [AI_RUNTIME.md](AI_RUNTIME.md#对话短链接)。
- 用户随后授权部署。独立 Linux 验收目录经 GitHub `pull --ff-only` 更新到 `f4a27c3`，上述后端检查和代理抓取 9 项通过；21:57 生产完成后端及前端产物快进更新。现有令牌通过真实生产 API 验证长短 ID/大小写解析、未登录拒绝、缺失/无效 ID 返回 404；全部 267 条旧记录已有固定映射，静态 JS HTTP 200、类型为 JavaScript 且包含解析接口。线上没有其他群或其他用户的记录可作越权样本，跨群/个人权限依靠独立 Linux 夹具验证；未新建令牌、生产测试记录或 QQ 消息。生产代理工具通过本机 7890 读取 example.com，HTTP 200、未截断，正文含 Example Domain。服务、版本及备份见 [服务清单](SERVER_SERVICES.md#2026-10-05-ai-短链接与代理抓取发布)。

## 2026-10-05 AI 可选择代理抓取

- 新增 `web_fetch_proxy(url)`，通过预设回环 HTTP 代理抓取匿名公网页面，保留直接 `web_fetch`。默认端口按服务器只读配置核实为 Mihomo HTTP 7890；模型不接收代理地址或认证参数，`CS_AI_FETCH_PROXY_URL` 空值可关闭代理工具。配置与访问边界见 [AI_RUNTIME.md](AI_RUNTIME.md)。
- `node --test scripts/check_ai_proxy_fetch.mjs` 本地9项通过：固定代理配置、CONNECT目标为校验后的公网IP、原Host和TLS SNI/证书校验保留、私网IP/localhost/认证URL拒绝、同源与跨域重定向、响应限额、超时/取消和代理故障不自动直连。TLS使用临时自签测试证书和模拟代理，密钥已随临时目录清理。
- `scripts/check_ai_web.py` 使用模拟模型/搜索和回环代理完成真实DSH工具协议验收：模型schema含新工具、代理HTML正常解析、内网/认证URL拒绝、只发生一次预期CONNECT，直连/代理/搜索共用预算，搜索凭据不进入模型请求。`check_dsh_runtime.py` 现有会话/记忆/文件/图片/输出审查回归、源码白名单和语法/差异检查通过；不连接业务库或发送QQ测试消息。
- 独立 Linux 验收工作区经 GitHub `pull --ff-only` 更新到后端 `4409b60eb2db17a13f81581f7c014eb11b67df63`，Node 24.14.0 下代理9项、DSH网页工具集成与源码2项检查通过。新 provider 从该工作区实际通过 `http://127.0.0.1:7890` 读取 `https://example.com/`，HTTP 200、HTML正文含 Example Domain、未截断，单次约1.04秒；未调用真实模型、业务库或QQ。生产后端仍为 `e1af04a`，本轮实现已推送，尚未生产发布。

## 2026-10-03 斗鱼开播与回放监控修复

- 后端修复提交 `e1af04ad26e129bfa397a462acfa7eacd6287d70` 已推送 GitHub。移除已停服的“在看直播”（`doseeing.com`）第三方 HTML 抓取，改读斗鱼官方 `betard` 房间信息；靓号失败后只从官方移动页面解析真实 ID，再读取带回放字段的房间接口。未采用会将 `6657` 返回成另一房间的旧 `open.douyucdn.cn` 接口。
- `checks/live_watcher_test.py` 在本地 Python 3.12 和服务器独立临时 Git 工作区均通过 14 项合成测试：开播/下播/平台回放、标题重播、缺失或未知字段、房间身份匹配、靓号解析、超时、移动 `isLive` 不充当备用状态、回放不通知、重复直播不重复提醒、查询失败保持上次状态并继续其他房间、取消保留状态快照。无数据库访问，OneBot 与状态写入均为模拟。
- 本地 `checks/runtime_config_logic_test.py` 13 项通过，修改文件语法及差异检查通过。未新增依赖、修改数据库配置或运行迁移。
- 在生产服务器的独立验收工作区运行 `checks/douyu_live_probe.py`，通过实际公开网络读取 5 个房间：`dy_6979222` / `dy_6657` 均为玩机器、offline；`dy_2267291`（17shou丷）为 replay、`islive=0`；`dy_9999`（yyfyyf）为 live、`islive=1`；`dy_100`（斗鱼吃鸡赛事）标题为“【PUBG鱼乐赏金赛】DAY3重播”，判为 replay、`islive=0`。当次预期均通过 `--expect` 断言；房间状态可能随后变化。
- 回放样本 `2267291` 实际字段为 `show_status=1, videoLoop=1`，移动页面却为 `isLive=1`；赛事房间 `100` 实际字段为 `show_status=1, videoLoop=0`，需由明确重播标题过滤。未仅靠合成回放宣称通过真实回放验收。
- 标题过滤是保守策略，任何标题包含“回放/重播/录播/轮播”均不提醒；手工播旧视频若既无标志也无标题说明，无法从这两个字段可靠辨认。用户明确授权后已上线，15:11 再次只读实测上述 5 个房间的当次预期仍全部通过。未向真实 QQ 群发送测试消息，版本、备份与依赖检查见 [SERVER_SERVICES.md](SERVER_SERVICES.md#2026-10-03-斗鱼监控修复上线)。
- 15:12 首轮生产自然调度实际读取现有四个房间，日志含“玩机器丶Machine 0”，无抓取错误；对应数据库状态为 0，后端稳定且无自动重启。未调用调度函数制造测试通知，也未修改名单加入回放验收房间；回放通知抑制由真实接口探测与模拟 OneBot 的实际监控函数测试共同验证。

## 2026-10-01 @ 对象历史显示名（atv2）

- 新归档片段为 `['atv2', QQ号, 记录时群内显示名或null]`，只涉及被 @ 对象，不保存发言者昵称；旧 `at` 原样可读。显示文本同时保留 QQ 身份标记，取名失败不借当前昵称补历史。
- `scripts/check_ai_outgoing.py` 仅使用 `csbot_backup`、合成群号与模拟 OneBot：验证发送前快照经延迟发件箱索引仍为旧名，接收消息在记录时捕获名片，改名后原记录与 AI 提问格式仍显示旧名，@ 元数据不进入发给 OneBot 的载荷；旧格式和 `@全体` 可读。测试合成行已清理，未发真实 QQ 消息。
- `scripts/check_ai_image_reply.py`、`scripts/check_ai_source.py` 和语法/差异检查通过；源码白名单按审查后哈希扩为 14 个文件。AI 对话列表和详情使用已持久化的请求文本，因此无需前端改动即可显示新记录里的名字。旧记录没有该快照，不能通过重建索引恢复。
- 生产发布后在实际后端工作区运行 `scripts/check_ai_source.py` 通过（2 项）；服务、容器、HTTP 和 Steam 就绪检查见 [SERVER_SERVICES.md](SERVER_SERVICES.md)。生产未注入合成 @ 记录或给 QQ 群发送测试消息，因此真实 OneBot 群名片查询的端到端结果仍待新消息自然出现后观察。

## 2026-09-29 群成员头像查询纠错

- 生产历史会话`1a11308d-9ad3-4186-a607-5e645d771cfe`只调用了`execute_python`探查SDK和`read_image(https://q1.qlogo.cn/...)`，未调用已存在的`member_avatar`；文件工具拒绝URL后模型误称无法读取头像。没有据此断定该成员头像可用或不可用。
- 新系统提示与DATA.md给出`member_avatar → full_path → read_image`的明确顺序；DSH对URL误用给具体修复提示。`check_dsh_runtime.py`协议回归及`check_group_knowledge.py`五项群查询/头像边界测试通过。
- `check_ai_avatar_route.py`在独立Linux验收副本以服务身份、现有DeepSeek测试配置、合成群成员和合成头像运行，不访问生产QQ或业务库。最终回放实际调用`member_avatar`和`read_image`，读图工具无错误，回答正确描述白底蓝圆且未输出内部状态字段。初版回放虽然成功读图但泄露`full_status`字段，收紧日常回复规则后重新验收才计通过。该合成案例不能证明所有真实QQ头像/CDN时刻都可达，也不能保证模型永不选错工具。

## 2026-09-29 自我话题的轻微傲娇语气

- 系统提示将轻微傲娇限定在聊AI自己、收到夸奖或调侃时；模型和能力等事实问题仍直接回答，普通数据查询不套该语气。第一次真实模型回放把虚拟尾巴说成能“掀翻”对方，超出预期，因此增加不以虚拟身体威胁/吓唬的边界后重新回放；第二次回答简短接下夸奖，未作暴力夸张。另一次直接询问模型时准确答出DeepSeek及`deepseek-flash`。
- `check_dsh_runtime.py`完整通过，覆盖真实DSH系统消息、续接会话、Mneme提炼、工具权限等协议；真实回放使用临时隔离会话，不查业务库、不写群记忆、不发QQ。语气有生成波动，单次回放不能保证每次都一样。

## 2026-09-29 DeepSeek 身份与虚拟形象

- `check_dsh_runtime.py` 本地模拟提供方完整通过；实际首次请求包含 DeepSeek 群友身份、蓝色长发/蓝白女仆装/鲸鱼尾巴形象和本轮模型标识，续接会话仍保留完整系统提示。没有改 DSH/Mneme 依赖或上游代码。
- 临时独立会话调用现有 DeepSeek 测试配置和 `deepseek-flash`，提问模型与形象；回答确认当前标识为 `deepseek-flash`，并准确描述蓝色长发、蓝白女仆装、鲸鱼尾巴。未连接业务数据库、保存群记忆或发送 QQ 消息。单次回答验证这一配置可生效，不保证每次措辞相同。

## 2026-09-27 统一图片语义归档验收

- `scripts/check_image_archive.py` 本地/Linux四项通过：描述符校验与128KiB超限回退、图库文件更改/删除/符号链接拒绝、页面参数白名单、截图期间内容变化回退原图。
- `scripts/check_image_capture.py` 在独立Linux验收目录运行实际网页和HTML截图函数，使用合成HTTP页面，验证发图PNG、文字/图片标签快照和cookie不进入metadata；不访问业务数据库或发送QQ消息。
- `scripts/check_ai_outgoing.py` 在本地和Linux使用 `csbot_backup`、模拟OneBot验证：普通图片仍归档；快照可检索和按群读取；QQ线上载荷保留真实像素且无内部描述符；快照原图/缩略图未创建；回流不下载；合并转发和索引故障后metadata仍在outbox，补索引不重发。合成记录已清理。
- 现有QQ AI图片/补充回复、本地DSH原生协议、文件/SQL边界、源码映射和测试配置插件加载验收通过。图库只是引用，缺失/被替换后不会拿新文件冒充旧图；独有图与未知图保留原有LRU。
- 生产发布完成后，源码映射13文件校验、现有令牌只读受保护API及越权拒绝通过，服务状态记录见SERVER_SERVICES.md。未向真实QQ群发送验收图片；真实OneBot群发仍由正常使用验证。

以下 PowerShell 命令从部署仓库根目录开始；后端和前端分别在独立终端运行。
先阅读 [执行约束](AGENTS.md)；真实测试令牌由现有安全渠道提供，不写入文档。


Use the remote test database `csbot_backup` and the existing test token supplied securely as `CS_TEST_TOKEN`.
Do not create a new token for local delivery checks. Provide the real remote database URL through
`CS_DATABASE`; it should point at `csbot_backup`.
If the remote PostgreSQL is reached through SSH, forward it locally first and rewrite the host/port
in `CS_DATABASE` to the forwarded address.

Backend:

```powershell
cd ./csbot
# Example shape only; use the real testing credential.
$env:CS_DATABASE="postgresql+asyncpg://<user>:<password>@<host>:5432/csbot_backup"
$env:CS_SERVER_SKIP_STARTUP_CACHE="1"
$env:CS_SKIP_SCHEMA_CHECK="1"
$env:CS_DISABLE_BACKGROUND_JOBS="1"
$env:CS_WATCH_STAGE_ENABLE_PROFILE_REFRESH="0"
uv run python bot_minimal.py
```

Remote watch-stage test instances should keep background crawling disabled. Only set
`CS_WATCH_STAGE_ENABLE_PROFILE_REFRESH=1` for a run where the explicit purpose is to verify
watch-stage-triggered player profile crawling.

Frontend:

```powershell
cd ./csbot-front
$env:VITE_API_BASE_URL="http://127.0.0.1:1234"
cmd /c npm run dev -- --host 127.0.0.1 --port 5173
```

Smoke-test a protected API with:

```powershell
curl.exe -H "Authorization: Bearer $env:CS_TEST_TOKEN" -H "Content-Type: application/json" `
  -d "{\"steamId\":\"76561199388088405\"}" `
  http://127.0.0.1:1234/api/watch-stage/snapshot
```

For watch-stage delivery, verify that the response is not `401`, contains a `status`, and returns
running match data when the tested Steam ID is currently in a watch-stage match. The profile fields
such as `legacyScore` may be `null` on the first response because player base data is crawled
asynchronously and rate-limited.

## AI 改造专项

架构、查询文档入口、凭据边界与发布/回退步骤见 [AI_RUNTIME.md](AI_RUNTIME.md)。以下从后端仓库执行；所有数据库验收只用 `csbot_backup`，平台发送使用模拟 OneBot，不向真实群发测试消息。

```bash
uv run --frozen python scripts/check_ai_boundaries.py
uv run --frozen python scripts/check_streaming_bm25.py
# 需 Node 和 npm ci，使用本机模拟模型，不使用真实密钥：
uv run --frozen python scripts/check_dsh_runtime.py
# Linux + Docker，纯合成数据：
uv run --frozen python scripts/check_ai_sandbox.py
# 从安全环境提供 CS_DATABASE=.../csbot_backup；测试会清理合成行：
uv run --frozen python scripts/check_ai_outgoing.py
# Linux 端到端：安全配置从 stdin 读入，不放在命令参数中；不得用生产库。
uv run --frozen python scripts/check_ai_live.py < /安全路径/test-config.json
```

最后一项 JSON 仅需 CS_DATABASE、CS_AI_URL、CS_AI_API_KEY、CS_AI_MODEL、CS_TEST_GROUP，另设 CS_AI_GAME_DB 为只读游戏库路径。调用模型只传合成指令与聚合数量；本地 SSH 隧道端口和服务器本地端口不同，运行前必须确认连接仍指向 csbot_backup。

2026-09-27 验收记录：

| 项目 | 已验证的内容 |
| --- | --- |
| SQL / 隔离 | 12 个主库模板对真实测试库成功；游戏库真实 schema/联表只读成功；SQL 拒绝写入、系统函数及越权物理表，游戏查询按绑定成员过滤。 |
| 长聊天 | 24,939 条真实测试库候选完成流式 BM25；大量补入上下文约 10.5 KiB、24 个块；DSH 真正压缩后可跨进程恢复。 |
| 记忆 | 模拟与真实模型均完成 Mneme 写入；旁听 sentinel 不进入提炼输入；旧手工记忆重复导入仅保留一份；最终 QQ 审查先于写入和提炼。 |
| 会话 | 同群稳定恢复，网页独立；真实模型跨进程记住合成测试信息；Node 22.22.0 和开发机 Node 26 均通过协议检查。 |
| 图片 | 原图 LRU、租约、缩略图保留、缺失状态和跨群图片拒绝；真实视觉模型用 read_image 识别合成蓝色图片。 |
| 发出消息 | 文本、图片、引用、合并转发进入检索；自发回流去重；索引故障重试不重发；发送结果不确定时保留 unknown。 |
| 隔离执行 | Linux 实测无网络、只读根、无凭据/Docker socket、cgroup 内存/PID 限制；超量输出拒绝并清理。 |
| 完整链路 | 真实模型 → DSH → Docker 脚本 → 测试主库和实际只读游戏库 → 正确返回 1..100 求和结果。 |
| API | 现有测试令牌完成 ask/recordids/record；跨群、跨用户及无归属旧记录 404，同群授权记录 200；中断状态终止轮询，个人历史不串用户。 |
| 触发 | 普通聊天、@全体与机器人自发消息不触发；明确 @ 与回复机器人触发。此项为实际规则函数测试，真实 QQ 受控群的收发仍属上线验收。 |
| 发布前置 | 独立验收目录中，以 ubuntu 加 Docker 组权限通过 Node/依赖/真实容器/两库 schema/健康状态/磁盘检查。未替换生产后端。 |
| 前端 | npm run build 成功；既有大 bundle 告警仍在，不影响构建。 |

测试库原先缺少 chat_token_lexicon、runtime_config 及 span 的 token_text/token_count；补齐前已保存只含结构的私有备份 `.deploy/csbot_backup-schema-before-ai.sql`，未改生产库。临时日志、测试配置和密钥均在忽略目录，0600，不纳入提交。

上线后仍应按 DEPLOY.md 核对服务及实际 commit、前端构建 commit，并在受控群做人工收发验收。自动化测试通过不表示生产已切换，也不表示历史未归档的机器人消息已被补回。

首次交付版本（已核对 GitHub 远端）：后端 `4a8f1cdb75523b12033b8ebbaa7185a3d5f62f1b`；前端源码 `bbc325cb213975c0e6278104d32cb3c830269d69`；前端产物 `3f39da006f755d516c03d4263782485a159ae41e`，其提交消息明确对应上述源码。[前端 CI](https://github.com/juruocjl/csbot-front/actions/runs/36302978629) 成功。

用户随后授权上线，2026-09-27 15:48 CST 已完成以上版本生产切换。受保护生产 API 用独立个人会话完成真实 DSH → Docker Python → 5050 验收，个人历史可取、未知归属记录拒绝；没有向 QQ 群发送测试消息。备份、服务状态、图片数量、内存及后续版本见 [线上发布记录](SERVER_SERVICES.md#2026-09-27-ai-改造上线记录)。

默认人设调整：真实模型使用合成聊天验证吐槽、观点、比赛记录与追问原始值；日常比赛回答保留比分和击杀/死亡数，省略 mid/record_id/秒级时间，明确追问时给 mid 和精确时间。模拟供应商额外确认 DSH 请求实际包含完整的新系统提示。语气为人工检查，模型仍可能追问或展开，不能把一次样例视为每轮都符合主观交流感的保证。

### 实时过程和图片输出验收

新增可重复检查：

```bash
# 本机模拟慢模型，运行真正的 DSH，无真实密钥：
uv run --frozen python scripts/check_ai_realtime.py
# 实际 QQ 回复函数 + 合成图片，模拟生成，不发送 QQ：
uv run --frozen python scripts/check_ai_image_reply.py
# Linux/Docker 原有检查已增加中文 matplotlib 与 send=True 提交：
uv run --frozen python scripts/check_ai_sandbox.py
```

### 回答依据与系统提示传递（2026-09-27）

- 修复 `system-prompt.config` 补丁覆盖 SDK 默认配置而丢失 `personaPrefix` 的问题。模拟供应商实际请求曾只收到通用 Harness/文件工具提示；修复后，本地及 Linux 原生回归均确认首次请求和恢复会话包含完整 `SYSTEM_PROMPT`，记忆上下文和既有隔离/压缩/审查回归仍通过。
- `scripts/check_ai_answer_evidence.py` 从 stdin 读取既有模型配置，使用临时会话、合成记忆及脚本结果夹具，不连接业务库、不运行容器、不发 QQ。打印真实回答供人工检查，不用简单关键词匹配宣称模型语义正确。
- 最终配置下：未知“致敬”检索后明确回答不知道，没有拼出比分前后关系；已确认“老钟”黑话正确解释；点数查询失败不返回零值或伪造数值；闲聊仍能接话。测试中查询失败仍有重复尝试及多余收尾，这些样例不能证明所有生成都满足语气和效率要求。
- 线上发布完成后，现有令牌只读 API（scopes/list/detail/search/archive/pagination）及未认证/越权拒绝通过。首次探测发生在重启窗口，502 不计为通过；重启完成后重新验证成功。

2026-09-27 本轮本地验收：web/QQ 两条路径均在回复完成前收到 reasoning 和工具开始事件；慢工具期间 steer 及时确认；原问题、补充答案保留；全局执行槽串行；结束后拒绝插入。实际原生事件经过前端投影后，工具调用与结果能正确合并。现有 DSH/Mneme 七项协议回归与图片/权限四项边界检查通过。

使用 csbot_backup 及现有令牌，本地受保护 API 已验证：同群其他成员可看群过程/图片，跨群及他人个人会话不可看；游标续读不重复，失效游标 409；断开 SSE 不取消任务；原图缺失 410、授权缩略图仍可读、未认证拒绝。实际 QQ 回复函数可组装生成图片；模拟 OneBot 验证发送后图片可检索、回流去重及故障只重试索引。未向真实 QQ 群发验收消息。

前端 `npm run build` 通过（原有大 bundle 提示仍存在）。本次 AI 页面及引用文件使用临时兼容 vue-tsc/TypeScript 检查通过；仓库原有 vue-tsc 1.x 与当前 TypeScript 不兼容，全仓检查另外发现既有 MatchGPHistory.vue:388、MatchHistory.vue:404 语法错误，不将全仓类型检查记为通过。本次不修改这些无关页面。

真实模型专项脚本 `scripts/check_ai_live_stream.py` 从 stdin 接收仅 CS_AI_MODEL/CS_AI_URL/CS_AI_API_KEY 的 JSON，使用候选镜像 `csbot-ai-python:realtime-candidate` 和临时 DSH 会话；仅合成数据，无数据库访问能力。验证供应商真实 reasoning 在完成前可见、脚本期间原生 steer 成功、中文图显式提交、两个问题均回答。凭据由忽略目录的安全配置经 SSH stdin 提供，不写命令参数或日志。

服务器真实验收结果：候选隔离镜像通过中文字体绘图、图片显式提交、只读根/无网络/无 Docker socket/cgroup 限额及输出超限清理。真实模型专项脚本通过思考流、工具期间补充、原问题与补充共同回答、PNG 提交。

生产经 Nginx 的受保护验收：首个模型事件约 **0.92 秒**，原问题与排队问题共约 **14.89 秒**；观察到真实 reasoning、工具开始时及时插入补充、普通第二请求为 queued、最终两轮 completed。生成 PNG **25,284 字节**可鉴权读取，个人历史携带图片索引，事件游标续读无重复。只使用独立个人会话和合成数据，没有向 QQ 群发送测试消息。该耗时为一次验收样本，不是延迟保证。

QQ 入口补充回归：插入成功仅链接原任务，不发不存在的新记录链接；错过当前轮先登记新任务再通知；模型启动前故障将记录标为 interrupted。`/ai`、角色命令、@/回复触发共用同一逻辑，实际发送依然由 OneBot 包装器归档。

## 旧记忆导入与接口退役验收（2026-09-27）

新增 `scripts/check_legacy_memory_import.py`，使用真正的 DSH/Mneme 和临时目录，模型地址指向不可用回环端口以验证全程无需模型。已通过：精确原文导入、原生检索、重复执行不新增、私有备份、已归档/忘记内容拒绝复活、未知归属拒绝、群/个人物理隔离、后端持有状态锁时拒绝迁移。服务器独立验收目录同样通过。

现有 DSH/Mneme 七项协议回归、QQ 图片/补充回复回归通过；测试库及既有令牌下的 SSE/图片权限、游标续读和淘汰检查通过。AI、日报、帮助插件在禁用后台运行的测试配置中可成功加载；旧记忆命令与 DataManager 读写接口不再存在。测试不运行日报调度、不发送真实 QQ 消息。

生产原表有手工记忆 554 字、旧问答摘要 2914 字、日报摘要 1792 字。离线预览逐字核对发现手工记忆已由此前首次调用迁移写入 Mneme，因此本次不是新增一份记忆，而是核验原文、原生检索及保存回执；旧问答/日报摘要未提升为长期记忆，原表和私有备份保留全部三行。

上线核验已完成：生产 Mneme 原生检索成功并落回执，原 PostgreSQL 三行与备份相同、手工导入条目仍仅一条。现有令牌经线上 AI API 创建独立个人会话，真实模型调用 memory_search，不能检索群导入记忆；AI/日报/帮助插件在生产启动日志中均确认加载。备份和版本见 SERVER_SERVICES.md 的 17:49 发布记录。

### 群资料与规则查询验收（2026-09-27）

- `scripts/check_group_knowledge.py` 5项本地及Linux验收通过：昵称重名分页、QQ角色与竞选状态分离、群外成员与额外参数拒绝、平台失败不伪造数据、头像固定地址/私有缓存/JPEG转PNG、23:55业务日、SQL状态键白名单。`check_ai_boundaries.py` 4项、`check_dsh_runtime.py` 7项回归通过，AI/report/help插件可加载，旧记忆接口未恢复。
- 只读连接`csbot_backup`验证3个新SQL模板（缓存成员40条、竞选键3条、指定用户点数流水50条）；点数聚合与物理表精确群过滤计数一致，未知群无法读到点数与管理员状态。没有在生产业务库运行该测试，也没有写入测试数据。
- 线上使用已有认证令牌和新的独立个人会话，真实模型→隔离Python查询成员、QQ管理员/竞选记录、规则和点数；头像下载后原生`read_image`实际返回image内容。最终版本只需1次execute_python+1次read_image，均成功；未向QQ群发验收消息。
- 首次线上测试发现QQ返回JPEG而缓存扩展名PNG导致DSH拒读，模型靠缩略图恢复。已修复为下载后规范化最长640像素PNG，并用真实模型复验直接读取成功；不能把首次调用动作当作读取成功。

### 业务源码映射验收（2026-09-27）

- `scripts/check_ai_source.py` 通过：13文件逐字快照、函数索引、只读文件权限、退出清理；哈希变化、符号链接、manifest追加环境文件均拒绝。`check_ai_boundaries.py` 4项通过。
- `check_dsh_runtime.py` 当前8项通过，新增真实原生read先读SOURCE.md，再读授权快照中的calc_roll_point/roll_admin源码；宿主文件拒绝、工具数量、群/个人/Mneme及压缩恢复回归保持通过。
- 服务器独立验收目录使用ubuntu用户与docker组运行`check_ai_sandbox.py`通过：/source可搜索函数，修改现有源码与新建文件均失败，无.env.prod/.git/data；原有无网络、无密钥/宿主Docker socket、cgroup限制、中文绘图、产物导出和输出超限清理检查通过。没有重建镜像。
- 最终线上个人会话使用真实模型与原生read/隔离Python完成验收：VERSION.json与部署commit一致且matches_head=true，实际读取setcard_function，并验证只读挂载拒写。模型根据finish之后的控制流指出“设置昵称实际不会加20点”，没有仅复述帮助。测试未查询业务数据库、未向QQ发送消息。

### AI只读列表页验收（2026-09-27）

- 后端`check_ai_conversations.py`本地及Linux通过：本群QQ/report与本人个人记录可见、跨群/他人个人/未知类型排除；预览300字符封顶、30条分页、翻页无重叠、新记录不干扰已有游标、非法游标拒绝。生产使用已有令牌只读验证接口200、分页无重叠、未认证401/403、非法游标400，未创建问题或调用模型。
- 前端Vite build通过；使用既有临时兼容vue-tsc检查AIChat.vue及依赖通过（未宣称修复历史全仓类型检查问题）。对应GitHub Actions运行`36312797928`成功，构建产物提交对应源码`0bfcc3f64b78cfd04f8e3b618a5637f74662dac6`。
- 真实Chrome已登录页面验收：入口“对话列表”，textbox和“新对话”按钮均0；加载更多由30项增至40项；点击既有个人记录读取最终回答“排队验收完成。”，返回列表正常。原chatId详情仍用既有实时过程链路，无新增提问动作。

## 2026-09-27 执行过程顺序修复

- 前端过程由两个分类循环改为单一事件时间线，按 SSE seq 到达顺序插入思考、模型输出、工具和补充；结果更新原工具卡片，连续同块 delta 合并。原生 block-end 不重复追加，多个完整块不丢失；中断尝试保留标记。
- `node --test csbot-front/checks/aiTrace.test.mjs` 四项通过：多轮实时/回放一致、同尝试跨工具分段与并行结果、完整块与重试、补充/历史孤立结果。AI 页面相关 vue-tsc 检查及生产构建通过（保留既有 bundle 大小提示）。
- 使用现有令牌只读取得一条已完成、有权限的真实事件记录（2286 个事件），回放得到 reasoning/tool/reasoning/tool/reasoning/tool/reasoning/text；线上 Chrome DOM 验证顺序一致，三个工具结果及生成图片保留。未调用模型或发送 QQ 测试消息。
- GitHub Actions `36314402109` success，前端源码 `6b25ed3bc43e05bb22966698443b18477fe02086`，产物 `cb1e193c01c86fac8e2aab6230ab0d0babb82f86`；仅静态前端发布，后端无需重启。

## 2026-09-27 记忆浏览验收

- 新增 `scripts/check_ai_memory_browser.py`：四项合成库测试覆盖群/个人范围授权、字面搜索与游标分页、归档/遗忘过滤、数据库内容不变、缺失库不创建、符号链接拒绝、正文长度与截断标记。本机Python3.12及独立Linux验收目录均通过。
- 前端AI页面相关类型检查、生产构建通过（只有既有bundle大小提示）。新增 `/ai-memory`，侧栏/对话页提供入口，无新增、修改、删除控件。
- 线上使用已有测试令牌，只读验证scope/list/detail/search/archive及分页；群有效记忆190条、本人个人scope7个；未登录401/403，未知scope列表/详情404，坏游标400。未调用模型、未发QQ消息、未新增测试令牌。
- Chrome实际操作验证：群列表20→40条分页、详情正文加载、关键词“旧群记忆迁移”命中1条、切换本人个人会话并清空搜索后显示6条；与API隔离结果一致。
- 前端源码 `e860decf1606537904982cd12aa72a730227b77a`，GitHub Actions `36315452646` success，产物 `628b6fe6b7f34b31232b4cc6b41ce529e89973a7`；后端 `abe04873edaf6a5203176ac3817a9e48f6b223c2`。

## 2026-09-27 群聊记忆对象纠正验收

- 本地及独立Linux `check_dsh_runtime.py` 通过：真实DSH/Mneme对模拟模型请求含群聊身份规则，旁听资料仍排除；原生离线save/forget/search可用且不调用模型；会话恢复、文件权限、源码、输出审查、旧导入幂等、压缩恢复回归均通过。Linux首次因SSH缺少Node PATH失败，补齐生产Node路径后重跑通过。
- `check_ai_memory_repair.py` 合成库验证旧内容哈希、群隔离、唯一标题冲突、重复计划无操作、拒绝复活被遗忘确认条目。
- 使用既有模型配置在临时独立scope做真实模型验收，仅发送合成称呼与QQ：普通“小茶是谁”触发原生memory_search，回答正确目标QQ222、与提问者QQ111分开；原生后台提炼完成。模型另尝试了一个脚本调用，验收dispatch拒绝业务数据访问。无生产群数据外发、无QQ消息。
- 生产纠正采用已审查哈希计划：新增1条用户明确确认映射，原生forget停用2条误归身份/游戏数据的条目；memory_search验证成功。重启后授权网页API能找到正确映射且不再返回两条旧错记；未向QQ发送修正或测试消息。

## 2026-09-27 分层记忆验收

- 本地和独立Linux：DSH原生回归通过，覆盖进程重启、上下文压缩、旁听排除、主体分离、自动提升、旧手工记忆原文真正进入模型输入、离线维护不调用模型、权限及输出审查。升级了证据索引后再次检查。
- `node scripts/check_layered_memory.mjs`：超过10000条低层资料不挤占基础层、引用伪造/错主体拒绝、幂等、先保存后纠正旧条目、忘记后缓存失效、低层保留未确认候选、持久化故障不伪装成有效保存、旁听和memory_search结果不能自证。合成库5项测试覆盖tier/category筛选、旧手工确认来源、详情与权限；旧纠正脚本回归通过。
- 真实模型仅使用临时合成scope：明确确认小茶=22222，提问者11111；重启直接召回；44444疑问猜测不提升；明确改为33333后旧映射停用。最终精简证据索引版也通过四项。最初发现主体格式不明确、核验输出预算不足，修复后才判定通过；未向QQ群发验收消息。
- 前端AI页面相关类型检查、构建、4项事件时间线回归通过。GitHub Actions对应最终源码success。线上现有令牌验证层级/分类/详情、主体3024182971、越权及未认证拒绝，并逐字段比对旧手工记忆与发布前备份一致。
- Chrome页面实际显示“基础知识”默认层级、人物称呼与“旧版手工确认”两条；打开手工记忆详情展示完整原文。初始静态资源权限问题已修正，不能只用入口HTML 200判断前端正常。


## 2026-09-27 原生网页查询与语境/记忆修复验收

- DSH 0.1.5-rc.3原生`web_search`和`web_fetch`接入。`check_ai_web.py`本地及Linux通过：真实工具schema、Anthropic结构化来源/引文解析、密钥不进入profile或模型消息、内网/认证URL拒绝、每轮搜索预算、原生过程事件。没有增加联网Python或修改上游依赖。
- `check_layered_memory.mjs`通过低层证据保留、审核拒绝不降层、失败脚本不作证据、存储故障仍报错；原有万条低层不挤占基础、主体纠正等保持通过。`check_dsh_runtime.py`本地和Linux的完整提示传递、恢复/压缩、旧手工原文注入、旁听排除、基础层晋升、输出审查回归通过；边界4项、源码2项、定向记忆维护1项通过。
- 真实模型回放使用临时scope、合成QQ身份、空业务查询夹具及真实公开搜索。夹具会先编译模型脚本，语法错误如实返回非零退出；不连接业务库，不发送QQ。答案由人工审阅，不用词命中宣称语义通过。
- 初版回放未通过：实验flash查到偏题结果仍猜邀请人为群友；线上`deepseek-flash`查到术语后又补成“自行排课蹭课”；`deepseek-v4-pro`也漏掉zdbk，并在另一个Jira/Jenkins隐喻案例补出“包加班餐”。因此没有切换生产模型。删除固定吐槽示例后，明确旅游计划的回复恢复为直接确认，但未知术语的字面误读仍可能出现；提示重写不能被当作通用理解能力已解决。
- 加入有公开来源的基础词义（只定义zdbk/Celechron，不提供本条笑点或私人身份）后，线上模型的回放能把“邀请”关联到课表安排，理解包装成参观/旁听的语气；没有新增真实旅游行程记忆。未知词义回放明确找不到，未新增猜测记忆；明确要求记住的10月3日出发日期仍可保存。存在重复摘要和多余措辞的样本，未声称自然度或去重全面解决。
- 中间无词义回放还出现过把引用行程存为“未证实”资料，因而进一步收紧引用个人资料的提炼：只有本轮当事人确认或明确要求记住该事实才可存为个人行程/经历/偏好，其他引用保留会话原文。既有手工记忆不重新审核或清洗。
- Linux真实搜索与fetch首轮HTTP成功但HTML截断在导航，未按全文成功验收。原生`fetchMaxOutputChars`同时限制转换输入，因此调至300K字符以读到GitHub README正文，保持500KB字节和15秒底层超时。
- 最终无预置词义的负例回放也没有写入被引用人的行程；这次能识别课表邀请的调侃，但把在校身份直接说出，仍有推断过实的边界问题。不能据此宣称模型从此不会误读或臆测。
- 用原生HTTP提供方与原生HTML转换函数定位正文位置：页面约264K字符，200K转换结果只有6999字符导航且无DDL，300K得到10742字符并包含README的DDL功能。未通过改写上游解析器解决。
- 最终Linux真实模型→DSH原生search→fetch复验通过，并断言工具结果实际含README中的DDL功能文本，不只检查HTTP状态。模型根据正文正确列出日程、课表、DDL与成绩查询。最终修复没有重建Docker镜像或改前端。
- 上线后现有令牌只读API通过群/个人scope、列表/详情/搜索/分页以及未认证/越权拒绝；新3条内容和旧条目forgotten状态均与计划一致，旧手工确认原文与备份相同。后端/依赖恢复正常；备份挤压磁盘导致的启动中断和处理记录见SERVER_SERVICES.md。
# 2026-09-30 历史原图读取修复验收

- 生产只读回查会话 `fada27b9-b4b9-4fa1-ac1f-3e840fe4024e`：`csdata.image` 报告 `full_status=available`，原图为 1170×2532 的 JPEG（204901 字节），历史路径却以 `.png` 结尾；缩略图为 118×256 的 PNG。模型先读缩略图，随后读原图时 DSH 报文件扩展名与实际格式不符，于是误称只剩缩略图。原图文件仍在，未被 LRU 淘汰。
- `scripts/check_dsh_runtime.py` 本地 mock 协议回归通过：合成 JPEG 字节保存在 `.png` 路径且无 MIME 元数据时，本轮临时 `.jpg` 视图能被原生 `read_image` 成功读取，归档字节不变；其余 DSH/Mneme 协议检查通过。
- `scripts/check_ai_image_route.py` 在独立 Linux 验收副本用现有模型测试配置、合成图片与模拟图片查询运行。真实模型调用 `catalog → image → read_image`，读图结果 `isError=false`，回答正确描述白底蓝色矩形。没有访问生产 QQ、业务数据库或发送群消息；合成图验收不等于已重新识别该历史真实图片的文字。
- 生产更新至后端 `ba596d7fd4f0df0ce3a9dc757435253b6161cdcc` 后，针对该历史原图验证临时 `.jpg` 视图与归档同 inode，可识别为 JPEG、1170×2532，原归档未改动；服务状态与入口检查见 [SERVER_SERVICES.md](SERVER_SERVICES.md)。

## 2026-10-05 完整图片 metadata 与本轮上下文验收（2026-10-06已部署）

- 后端 `1583edcb9b9f712ed5b2f470f957f3c88f4427b4`、前端源码 `f3e63eb5f7da0187b02a55430495e2541e506dc4` 已推送并核对远端。前端 [Actions 37329704087](https://github.com/juruocjl/csbot-front/actions/runs/37329704087) 为 success，对应 build-output `46631aa299731c0f09c34a83ec0b755f085ddc4e`。该次验收仅更新独立验收目录，没有更新生产代码、重启服务或发送真实 QQ 消息；2026-10-06生产发布见文末。
- 覆盖网页截图、HTML 排行/战绩/比赛记录/队友/报价、词云、既有图表与图库入口。新索引与旁听资料仅带 metadata 短引用，完整生成输入由 `csdata.image` 按群权限读取。网页 API 响应在前端 schema 过滤前收集，比赛与玩家页另附全部原始模型列；完整 metadata 超过128KiB或不可取得时保留原图，不截断后冒充完整数据。没有迁移、索引重建或历史快照改写。
- 本地图片归档6项、上下文4项（含原生嵌套 system/message、同轮匹配、缺失/歧义、展示截断、群与网页发起人鉴权）、查询边界4项、源码2项、短链接6项及 QQ 图片/补充提问回归通过。真实 DSH mock 协议在本地和 Linux 通过，检查系统提示和实际被动上下文均产生 context 事件；既有会话恢复、压缩、工具边界、Mneme 与输出审查保持通过。
- 实际 Chrome/pyppeteer 截图函数在本地和 Linux 使用合成页面，验证真实 PNG、完整响应/原始统计字段、认证值排除、缺失 metadata 保留像素。Linux `check_ai_outgoing.py` 仅连接 `csbot_backup`、模拟 OneBot，验证短索引不展开比分而完整 metadata 仍可授权读取、发件箱/合并转发/延迟索引保留 metadata，合成行已清理。本机15432测试隧道未开放，因此该数据库验收在独立 Linux 目录完成。
- `csbot_backup` 的受群权限限制逻辑查询实际返回完美45列、官匹44列，包含首杀、爆头、残局、KAST、下包等网页外统计。未查询生产业务库验收这些新逻辑。
- 前端11项 metadata/上下文/事件排序/短链接测试、工具模块 strict tsc 和 `npm run build` 通过。实际 Chrome 验证响应中的未渲染字段在 Zod 处理后仍留于 metadata；上下文面板显示两条合成原始资料与归档来源，无伪造工具行，登录/短链接回归通过。完整 vue-tsc 仍受既有 TypeScript 工具兼容问题影响（supportedTSExtensions 搜索失败），不能报告完整 Vue 类型检查通过。
- 用户提供的真实旧记录 `8f51c136-ef0f-4fee-9582-7f4f06d73f44` 使用新恢复函数只读核验，取得系统提示、本轮身份/风格/群资料、运行时资料与记忆三部分；包含被回复消息505332、原比赛ID及21/6/2数据，未截断。没有重放模型或补造当时输入。旧图片未归档的统计字段仍无法恢复；面板展示本轮实际注入，续用会话历史不是完整 provider 请求转储。

## 2026-10-06 图片成员身份关联验收（2026-10-06已部署）

- 后端 `13103fd6dd76cb09d193b153d3ac24d9375cddb1` 补齐图片工具返回的 `identity_context`，只在实际读取 snapshot 时查询当前授权群的 SteamID→QQ 绑定，并取得当前群名片/QQ昵称。保留多重绑定和截断标志；读取失败明确状态，QQ不可用明确缓存来源，当前群外QQ不给当前名字。不修改历史图片 metadata，不把当前绑定伪装成发图时绑定。前端未改，继续在实际工具结果中展示该资料；该次独立验收没有生产更新/重启，后续上线验收见文末。
- 本地及独立 Linux 验收 `check_image_identity.py` 7项通过：游戏重名按SteamID分别对应QQ和群名片、改群名片、多重绑定、截断、当前QQ不在群、QQ/SQL不可用、普通图片不查绑定、群SQL隔离、原metadata不变、实际image工具派发、队友主体ID、实际matplotlib分数图的明确QQ/SteamID字段。首次队友修复的测试发现头像变量提前使用，已修正后全部通过。
- 队友卡来源ID不会再被最后一位队友覆盖；分数趋势metadata直接保存QQ/SteamID/游戏昵称，不再仅用组合标签表达身份。更新已审查CS源码哈希，源码2项、查询边界4项及Linux DSH mock完整回归通过，没有真实模型或QQ发送验收。
- 历史仅归档昵称而没有可靠ID的图片无法凭当前同名可靠反推身份；本次补齐新metadata的身份链与当前身份查询，不能报告旧记录的历史身份已恢复。

- 独立 Linux 的新版本实际连接 `csbot_backup`，受群限制的身份SQL返回37条 SteamID/QQ 绑定，QQ分支为模拟离线，确认缓存来源及无群名片，不调用生产OneBot、不写数据库。仅输出数量与校验状态，未输出凭据或成员身份列表。

## 2026-10-06 metadata与成员身份上线验收

- 后端13103fd、前端产物46631aa已按授权发布；完整版本、备份、preflight与服务状态见 [服务清单](SERVER_SERVICES.md#2026-10-06-完整-metadata成员身份与本轮上下文发布)。不重建索引、迁移数据库或改写历史metadata。
- 新 `/api/ai/context` 用现有令牌验证用户给定旧run能恢复3项实际输入，包含reply记录与match ID，未截断；未认证和不存在记录拒绝。生产暂无跨群或另一网页所有者的现有run，未为此往生产插入夹具，相关权限以此前Linux4项上下文测试为证。新版JS/CSS实际HTTP200、可读且含上下文面板和业务metadata捕获功能。
- 真实Chrome上线验收：旧对话展开3项原始上下文、归档来源可见，没有伪造工具行；截图模式访问实际比赛页取得完整10人SteamID/昵称业务响应，token不在metadata中。没有调用发图接口。
- 线上模型使用独立网页conversation实际执行Python，授权读取旧图片metadata并取得当前群SteamID/QQ/实时群名片映射。脚本验证身份数据可用、来源OneBot、绑定未截断，至少一位当前群成员有可用称呼；事件中真实exit_code=0及实际PASS输出已只读复核，不能仅凭模型回答判定成功。新run保存4项context且API返回origin=captured。没有向QQ发验收消息或请求保存群记忆。
