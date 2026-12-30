# PROJECT_STATE.md — 项目当前状态

> 每次代码改动推送时更新本文件。最后更新：2026-12-30 21:40 (UTC+8)

## 运行环境

- NAS Docker 容器 `iptv-sniffer`（端口 9833），镜像 `iptv-sniff:custom`（含 34e786f TXT 导出，镜像 sha256 0ebf6ac0f50f…）。
- 上一版容器保留：`iptv-sniffer-prev-20261230-2139`（镜像 `3f0ae2773516`，含 0e42ac1 重试修复）；更早：`-1850`（`221bb52b2077`）、`-1611`（`c816378a76d8`）。回滚：stop+rm 新容器 → rename prev 回 `iptv-sniffer` → start。
- 本地仓库 `E:\Github\iptv-sniff` main 与 fork `389377616/iptv-sniff` main 保持一致（当前：文档提交，见下）。

## 数据状态（截至 2026-12-30 18:50 部署后快照）

- 频道库：113 个频道，connectivity 全部 online（online 113 / offline 0 / failed 0）；用户已手动清理过频道库与分组，数量以 `/api/channels` 实时为准。
- 分组：4 个（此前 5 个，用户删了一个）。
- 配置：`timeout=30`、`queue_size=2`、`metadata_source_url=''`（基线，勿改）。
- 测试历史：3 条记录均 completed，无 failed/running。

## 已上线功能（按提交时间倒序）

| 提交 | 内容 |
|---|---|
| `34e786f` | TXT 直播源导出：`/api/channels/export?format=txt[&grouped=1]`（下载 .txt）、直链 `/txt` 与 `/net/txt`（外部 URL 模板）、分组写法 `分组名,#genre#`；前端导出格式下拉（M3U / TXT / TXT 带分组）+ 头部 TXT 直链；与 M3U 共用频道集合/筛选/排序 |
| `0e42ac1` | 通断性测试对原本在线频道失败后重试一次（1.5s 延迟），消除并发误报离线；定时 ffprobe 同样处理 |
| `50c8f56` | 频道列表勾选批量删除：操作列头全选、行内复选框、顶部「删除选中」按钮；后端 `/api/channels/delete-batch` |
| `cc01760` | 通断性测试（批量/单测/定时）复用流测试优化：去前置 4K 探测、首包快速失败、4K 原生重拍；批量按 queue_size 并发 |
| `896aa92` | 端口段流测试提速：死端口 1 次 ffmpeg ~5-6s（原 3 次 ~16s）；udp/rtp 首包 6s 快速失败；1000 端口 ~45 分钟 |
| `5d0bed9` | 测试失败结果不记录、不入频道库，历史清理 |
| `a0f28b7` | `{port}` 占位符与起止端口范围测试 |
| `30c1e60`/`d4a435f` | 分组内频道拖拽排序（NAS 定制部署） |

## 测试与质量

- Python 离线测试：`E:\Github\meta_work\test_port_range.py`，177/177 通过（覆盖占位符/端口段/失败丢弃/首包超时/4K 重拍/通断性三条路径/批量删除/在线重试/TXT 导出格式与分组/响应头与文件名）。
- JS 回归：`batch-delete-test.cjs`（46 项）、`port-range-test.cjs`、`add-channels-test.cjs`、`dnd-test.cjs` 全过；`node --check` 通过。
- 部署后验证项：HTTP 200、docker logs 无 traceback/error、容器内 main.py md5 与本地一致、`/api/results` 无 failed/running、分组前后一致、config 基线不变。

## 本机工具链（详见面板 AGENTS.md）

- Python：`E:\Github\.venv-iptv\Scripts\python.exe`（设 `PYTHONIOENCODING=utf-8`、`PYTHONPYCACHEPREFIX`）。
- Node：`C:\Users\admin\.dsh\dsh-runtimes\dsh-primary-runtime\dependencies\node\bin\node.exe`。
- 推送：GitHub Git Data API（模板 `E:\Github\meta_work\push_iptv_*.py`，PAT 在 `E:\Github\dsh\github-token`）。
- 部署：paramiko 脚本（模板 `E:\Github\meta_work\deploy_*.py`），构建目录 `E:\Github\.deploy\build`。

## 已知事项

- 测试结果页 UI 保留但 failed 不再出现（后端丢弃）；历史记录上限 10 条。
- 4K 频道：截图成功后重拍原生分辨率，重拍失败保留 1080p 截图（best-effort）。
- 中继源（`iptv.weiconghu.com:1443`）偶发限流已由在线重试兜底；若仍出现大面积误报，优先检查中继服务端而非客户端。
- TXT 直链：直播壳可直接填 `http://<NAS>:9833/txt`（扁平）或 `/txt?grouped=1`（带分组）；外网地址用 `/net/txt`（按 `external_base_url` 模板替换）。
