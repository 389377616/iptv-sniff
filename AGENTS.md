# AGENTS.md — AI 助手工作手册

本仓库是 [thsrite/iptv-sniff](https://github.com/thsrite/iptv-sniff) 的定制版（fork：`389377616/iptv-sniff`，分支 `main`），部署在 NAS Docker 上长期运行。AI 助手（DSH 会话）按本手册维护。

## 项目概况

- 单文件 Flask 应用 `main.py`（约 3400 行）+ `db.py`（SQLite 持久化，容器内使用；本地为 JSON）。
- 核心功能：组播/中继 IPTV 流测试（ffmpeg 截图 + 分辨率解析）、频道库管理、分组管理与拖拽排序、M3U 导入导出、连通性定时检测、元数据同步、重复检测。
- 前端：`index.html` + `static/script.js` / `static/languages.js` / `static/style.css`（无构建步骤，直接修改）。
- 端口 9833；NAS 上挂载 `/dev/dri`（硬件加速）。

## 环境与路径（本机）

| 项 | 值 |
|---|---|
| 仓库 | `E:\Github\iptv-sniff`（本地 main；远端 fork `389377616/iptv-sniff`） |
| Python | `E:\Github\.venv-iptv\Scripts\python.exe`，运行前设 `$env:PYTHONIOENCODING='utf-8'` |
| pycache | 仓库目录可能只读，编译/测试前设 `$env:PYTHONPYCACHEPREFIX='E:\Github\meta_work\pycache_tmp'` |
| Node | `C:\Users\admin\.dsh\dsh-runtimes\dsh-primary-runtime\dependencies\node\bin\node.exe` |
| Python 测试 | `E:\Github\meta_work\test_port_range.py`（约 146 项，离线无 ffmpeg） |
| JS 测试 | `E:\Github\.iptv-js-test\`：`batch-delete-test.cjs`、`port-range-test.cjs`、`add-channels-test.cjs`、`dnd-test.cjs`（JSDOM） |
| PAT | `E:\Github\dsh\github-token`（classic PAT，contents 写权限） |
| 部署脚本模板 | `E:\Github\meta_work\deploy_*.py`（paramiko；NAS 密码经环境变量 `DEPLOY_PASS` 传入，不落盘、不写入任何会推送的文件） |
| 部署构建目录 | `E:\Github\.deploy\build`（上传前必须与仓库文件 md5 一致） |

## 推送规则（不要用本地 git push）

仓库 `core.autocrlf=true`，本机 `git push` 会产生 CRLF 噪音。**统一用 GitHub Git Data API**：

1. 本地 `git commit`。
2. 复制 `E:\Github\meta_work\push_iptv_retry.py` 等模板，改 `FILES` 与 `MSG`，传本地 `HEAD^{tree}` 作参数校验 `LOCAL_TREE_MATCH`。
3. 脚本做 LF 规范化上传 blob → 建 tree/commit → PATCH ref，并校验 `meta.m3u`/`.github`/`image`/`tests` 未丢失。

## 部署规则（NAS）

- NAS 地址、SSH 端口、用户名与密码均不入仓库，只在会话环境/交接记录中传递。
- 流程：复制改动文件到 `E:\Github\.deploy\build`（比 md5）→ sftp 上传到远端 build-overlay 目录 → `docker tag iptv-sniff:custom iptv-sniff:custom-prev` → `docker build --network=none -f Dockerfile.overlay -t iptv-sniff:custom .` → `docker stop iptv-sniffer && docker rename iptv-sniffer iptv-sniffer-prev-<YYYYMMDD-HHMM>` → `docker run -d --name iptv-sniffer --restart always -p 9833:9833 -e TZ=Asia/Shanghai -v /vol1/1000/docker/iptv-sniff/screenshots:/app/screenshots -v /vol1/1000/docker/iptv-sniff/config:/app/config --device /dev/dri:/dev/dri iptv-sniff:custom`。
- 部署会中断正在运行的测试——部署前后检查 `/api/results` 是否有 running，有则告知用户需重新发起。
- 回滚：stop+rm 新容器 → rename `iptv-sniffer-prev-<ts>` 回 `iptv-sniffer` → start。
- 纯文档改动不需要部署 NAS。

## 必须遵守的约定

1. **文档同步（用户 2026-12-30 要求）**：每次修改代码/前端并推送时，同步更新 `PROJECT_STATE.md`、`TASKS.md`、`DECISIONS.md`（新决策才动）并一起推送。
2. **不降低检出率**：速度优化只允许去掉对失败端口无意义的重复探测；成功判定（截图 returncode==0+文件存在+分辨率，或兜底 probe 内容判定）与 Python `communicate(timeout)` 总预算不变。
3. **配置基线**：`timeout=30`、`queue_size=2`、`metadata_source_url=''` 为用户约定基线，不要改。
4. **失败结果不记录**：失败的流测试不写入 results、不入频道库；`update_channel_library` 拒绝 failed 结果。
5. **首包快速失败**：仅原始 `udp://`/`rtp://` 用 `min(timeout,6)`；HTTP(S) 中继保持完整 timeout（上游启动可能慢）。
6. **误报防护**：通断性测试对「原本在线」的频道，失败后自动重试一次（`CONNECTIVITY_RETRY_DELAY=1.5s`）才允许降级为离线；非在线频道失败不重试。
7. **敏感信息**：NAS 地址/端口/用户名/密码、PAT 值、内网 IP 均不得出现在本仓库任何文件里（部署目标只在会话环境中传递）。

## 变更后标准流程

```
改代码 → py_compile → python test_port_range.py（须全过）
      → node --check static\script.js static\languages.js
      → node .iptv-js-test\*.cjs（相关回归须全过）
      → git commit → Data API 推送（LOCAL_TREE_MATCH）
      → 同步 build 目录（比 md5）→ 按需部署 NAS → 验证（HTTP 200 / logs 无 error / API 状态）
      → 更新 PROJECT_STATE.md / TASKS.md / DECISIONS.md → 再次 commit + 推送（或与下次改动合并）
```
