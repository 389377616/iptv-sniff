# TASKS.md — 任务清单

> 每次改动推送时同步更新。✅ 完成 / 🔲 待办 / ⏸ 搁置

## 待办

- 🔲 观察重试机制上线后的误报情况：若批量连通性测试仍有批量误离线，考虑提高 `CONNECTIVITY_RETRY_DELAY` 或在批量任务内做 worker 间错峰启动（当前 1.5s + 2 并发通常足够）。
- 🔲 用户可自行评估：把 `queue_size` 从 2 调到 3-4 进一步提速（有重试兜底后误报风险已可控）；调整后观察中继是否出现限流。
- 🔲 测试历史 UI 目前固定保留最近 10 条，如有需要可做成可配置。
- 🔲 文档长期维护：每次代码改动推送时同步更新 PROJECT_STATE.md / TASKS.md / DECISIONS.md（已在 AGENTS.md 固化为流程）。

## 已完成（2026-12-30）

- ✅ TXT 直播源导出（`34e786f`）：`/api/channels/export?format=txt[&grouped=1]` 下载 .txt、直链 `/txt`、`/txt?grouped=1`、`/net/txt`；`分组名,#genre#` 分组写法；前端导出格式下拉（M3U / TXT / TXT 带分组）+ 头部 TXT 直链；与 M3U 共用频道集合/筛选/排序；测试 177/177。
- ✅ 端口段流测试提速：死端口 3 次 ffmpeg (~16s) → 1 次 (~5-6s)；udp/rtp 首包 6s 快速失败；4K 原生重拍改到成功后 best-effort（`896aa92`）。
- ✅ 测试失败结果不记录、不入频道库，历史清理（`5d0bed9`）。
- ✅ 通断性测试三条路径复用流测试优化，批量连通性按 queue_size 并发（`cc01760`）。
- ✅ 频道列表勾选批量删除（列头全选 + 顶部删除按钮 + `/api/channels/delete-batch`）（`50c8f56`）。
- ✅ 通断性误报修复：原本在线的频道失败后自动重试一次再降级（`0e42ac1`）。
- ✅ README.md 按定制版实际重写（fork 说明、快速失败/重试/批量删除、Dockerfile.overlay 部署、API 更新）（`228cb50` 后续 docs 提交）。
- ✅ 建立仓库文档：AGENTS.md / DECISIONS.md / PROJECT_STATE.md / TASKS.md（`228cb50`）。

## 已完成（更早）

- ✅ `{port}` 占位符与起止端口范围测试（`a0f28b7`）。
- ✅ 分组内频道拖拽排序；NAS 定制部署链路（Dockerfile.overlay，`d4a435f`）。
- ✅ 4K 截图 `-fps_mode passthrough` 修复（`5be7183`）。

## 搁置 / 不做

- ⏸ 更换中继服务端 / 自建中继——用户未提出。
- ⏸ 多用户/鉴权——内网使用，暂无需求。
