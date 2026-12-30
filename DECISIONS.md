# DECISIONS.md — 关键决策记录

按时间倒序记录影响行为/架构的决策。约束类决策长期有效，除非用户明确推翻。

## 2026-12-30 TXT 直播源导出（34e786f）

- 复用 `/api/channels/export` 加 `?format=txt`（默认仍是 m3u，旧链接不变）；新增直链 `/txt`（外网 `/net/txt`）供直播壳直接填 URL，对齐现有 `/m3u`、`/net`。
- TXT 与 M3U 共用同一套频道集合/筛选（仅 connectivity=online）/排序（`collect_export_channels` + `_playlist_sort_key`，从 generate_m3u_content 提取共享）。
- 分组写法用 `分组名,#genre#` 头行（`?grouped=1` 开启），组间空行分隔；未分组频道归入「未分组,#genre#」。
- 频道名里的逗号/换行/多余空白会被替换为单个空格（直播壳按第一个逗号切分，名字里带逗号会破坏行结构）；URL 不做转义。
- 下载文件名 `channels_YYYYMMDD.txt`，Content-Type `text/plain; charset=utf-8`。

## 2026-12-30 通断性误报防护：在线频道失败重试一次（0e42ac1）

- 现象：批量连通性测试（queue_size=2 并发）下约 20 个频道被误标离线，单测又正常——并发时中继限流/断连导致单次截图偶发失败，旧逻辑一次失败即降级。
- 决策：三条通断性路径（批量 / 单频道同步 / 定时 ffprobe）对「原本 online」的频道失败后等 1.5s（`CONNECTIVITY_RETRY_DELAY`）重试一次，仍失败才降级 offline；非在线频道失败不重试（失败本来就不改动其状态，保持单次尝试速度）。

## 2026-12-30 频道批量删除（50c8f56）

- 频道表「操作」列头改为全选复选框，行内删除按钮改为勾选框，顶部新增「删除选中」按钮（带数量、未选置灰）；筛选/搜索变化时清空选择防误删。
- 后端新增 `POST /api/channels/delete-batch`：去重、逐个删内存+DB+分组、返回 `deleted`/`not_found`；空列表 400、全部未知 404。原单删接口保留（重复检测弹窗仍用）。

## 2026-12-30 通断性测试复用流测试优化 + 批量并发（cc01760）

- 删除通断性三条路径里的前置 4K 探测，统一走 1080p 截图 → stderr 分辨率 → 4K 原生重拍；提取共享函数 `first_packet_timeout_for` / `is_input_error_output` / `recapture_native_4k`。
- 批量连通性由串行 for 循环改为按 `queue_size` 的 ThreadPoolExecutor 并发。
- 单频道同步接口无 ffprobe 兜底（保持一次性返回）；批量路径保留 ffprobe 兜底（可检测「可访问但截图失败」）。

## 2026-12-30 端口段测试提速（896aa92）

- 实测死端口 16s/个（前置 4K 探测 ~6s + 截图 ~5s + 兜底 probe ~5s）；优化后：
  - 删除前置 4K 探测（分辨率改从截图 stderr 解析；≥3840 时成功后 best-effort 原生 4K 重拍 `.native.jpg` → `os.replace`，失败保留 1080p）；
  - 截图输出含输入错误标记（Error opening input / Connection refused / Server returned 4|5 等）→ 直接判失败并跳过兜底 probe（死端口 1 次 ffmpeg，~5-6s）；
  - `first_packet_timeout`：原始 udp/rtp 取 `min(timeout,6)`，用于截图 `-timeout`/`-rw_timeout` 与兜底 probe；HTTPS 中继保持完整 timeout。
- 效果：1000 端口（queue_size=2）从 ~2.2 小时降至 ~45 分钟。

## 2026-12-30 测试失败结果不记录、不入库（5d0bed9）

- 失败的流测试不写入 results、不调用频道库更新；`update_channel_library` 内部再兜底拒绝 failed；`load_results` 启动时清理历史 failed 并 settle 被中断的 running；前端移除 Failed 筛选按钮。

## 2026-12-30 端口占位符与端口范围（a0f28b7）

- base_url 支持 `{port}`；含 `{port}` 时按 起始端口~结束端口 × IP 段 组合测试，key 为 `ip:port`；不含时保持每 IP 单测（key 为 ip）。端口合法性 1-65535。

## 2026-12-29 分组内频道拖拽排序（30c1e60 / d4a435f）

- 分组内频道支持拖拽排序；NAS 定制部署版保留 ffmpeg 调优参数。

## 长期约束

- **配置基线**：`timeout=30`、`queue_size=2`、`metadata_source_url=''` 不改（用户约定；提速靠优化单端口耗时与并发，不靠改这两个值）。
- **检出率优先**：任何速度优化不得改变成功判定与 Python 总预算，只去掉对失败端口无意义的重复进程。
- **有效组播源判定**：截图成功（returncode==0 + 文件存在 + 解析到分辨率）；失败但「可访问」（probe 看到 Stream#/Video 或 codec_type=video）也算在线（note: Screenshot failed but stream accessible）。
- **失败不入库**：失败测试结果不记录（见上）。
- **推送方式**：一律 GitHub Git Data API + LF 规范化（`core.autocrlf=true`），不用本地 git push。
- **文档同步**：每次代码改动推送时同步更新 PROJECT_STATE.md / TASKS.md / DECISIONS.md（2026-12-30 用户要求）。
- **敏感信息**：NAS 密码、PAT 值不入仓库。
