# IPTV Stream Sniffer

IPTV 流嗅探工具，用于批量测试 IPTV 流地址的可用性，支持自动截图、频道管理和 AI 识别。

> **本仓库是 [thsrite/iptv-sniff](https://github.com/thsrite/iptv-sniff) 的定制维护版**（fork：`389377616/iptv-sniff`），在一台 NAS 的 Docker 上长期运行，主要在原版基础上做了速度优化、误报防护、批量删除等增强。仓库内 `AGENTS.md` / `DECISIONS.md` / `PROJECT_STATE.md` / `TASKS.md` 记录了 AI 助手维护本仓库的工作手册、决策与状态。

<div align="center">
    <img src="iptv_sniff.png" alt="IPTV Stream Sniffer" width="100">
</div>

## 功能特性

<table>
  <tr>
    <td><img src="image/IMG_4838.JPG" width="200"/></td>
    <td><img src="image/IMG_4839.JPG" width="200"/></td>
    <td><img src="image/IMG_4840.JPG" width="200"/></td>
  </tr>
</table>

### 核心功能
- 🔍 **批量测试**：自动遍历 IP 范围，批量测试 IPTV 流的可用性；基础 URL 支持 `{ip}` 与 `{port}` 占位符，可按「起始端口 ~ 结束端口」逐端口扫描
- 📸 **自动截图**：对可用的流截图保存，分辨率从截图输出解析；4K 流截图成功后再以原生分辨率重拍（best-effort，失败保留 1080p）
- ⚡ **快速失败**：死端口只跑 1 次 ffmpeg（约 5-6 秒）；原始 `udp://`/`rtp://` 无源时 6 秒内判定失败；HTTPS 中继保留完整超时
- 🤖 **AI 识别**：使用 AI 模型自动识别频道名称和台标
- 📺 **频道管理**：完整频道库管理；失败的测试结果不记录、不入库
- 🗑️ **批量删除**：频道列表操作列支持勾选（列头全选），顶部按钮一次性删除选中频道
- 📑 **分组管理**：频道分组，分组与分组内频道均可拖拽排序
- 🔄 **连通性测试**：批量/单频道连通性测试，按并发队列执行；对原本在线的频道失败后自动重试一次，避免并发下误报离线
- 📥 **M3U 导入/导出**：支持标准 M3U 播放列表格式，可配置外部 URL 模板
- 📤 **TXT 直播源导出**：`频道名,url` 一行一条，支持 `分组名,#genre#` 分组写法，可直接填入直播壳
- 🌐 **多语言支持**：中英文界面切换
- ⚙️ **自定义配置**：支持自定义 FFmpeg 参数（包括硬件加速）
- 🐳 **Docker 支持**：提供完整的 Docker 镜像

### 筛选功能
- 按分组筛选
- 按分辨率筛选（4K/1080p/720p/待检测）
- 按连通性筛选（在线/离线/失败/测试中/未测试）
- 按 IP 或频道名搜索

## 快速开始

### 使用 Docker 运行（本定制版，与 NAS 部署一致）

```bash
docker build -f Dockerfile.overlay -t iptv-sniff:custom .
docker run -d \
  --name iptv-sniffer \
  --restart always \
  -p 9833:9833 \
  -e TZ=Asia/Shanghai \
  --device /dev/dri:/dev/dri \
  -v $(pwd)/screenshots:/app/screenshots \
  -v $(pwd)/config:/app/config \
  iptv-sniff:custom
```

访问 `http://localhost:9833` 即可使用。

> 也可以直接使用上游镜像：`docker run ... thsrite/iptv-sniff:latest`（不含本 fork 的优化）。

### 本地开发

1. 安装依赖：
```bash
pip install -r requirements.txt
```

2. 确保已安装 FFmpeg：
```bash
# Ubuntu/Debian
apt-get install ffmpeg

# macOS
brew install ffmpeg
```

3. 运行应用：
```bash
python main.py
```

访问 `http://localhost:9833` 即可使用。

## 使用说明

### 1. 流测试

在「流测试」标签页中：
1. 输入基础 URL，使用 `{ip}` 作为 IP 占位符；需要扫端口时再加 `{port}` 占位符
   - 例如：`http://192.168.2.2:7788/rtp/{ip}:8000`（每 IP 测一个端口）
   - 例如：`http://192.168.2.2:7788/rtp/{ip}:{port}`（每 IP 扫描起止端口范围内的所有端口）
2. 输入起始/结束 IP；使用 `{port}` 时还需输入起始端口和结束端口
3. 点击「开始测试」

测试结果会显示：
- 实时测试进度
- 自动截图与分辨率
- 4K 流额外保存原生分辨率截图
- 失败的端口不计入结果（避免噪音），成功的自动进入频道库

### 2. 频道管理

在「电视频道」标签页中可以：
- **导入 M3U**：从现有 M3U 文件导入频道列表
- **AI 识别**：使用 AI 模型自动识别频道名称
- **测试连通性**：批量测试所有频道的连通性（按并发队列执行，原本在线的频道失败会自动重试一次）
- **批量删除**：勾选行（操作列复选框，列头可全选）后点击「删除选中」一次性删除
- **编辑频道信息**：频道名称、Logo、TVG ID、回放地址、分组
- **筛选和搜索**：按分组/分辨率/连通性筛选，按 IP 或频道名搜索
- **导出 M3U**：导出完整的 M3U 播放列表（可用外部 URL 模板替换内网地址）
- **导出 TXT**：导出格式下拉选 TXT（`频道名,url` 逐行）或 TXT（带分组，`分组名,#genre#` 头行），下载 .txt 文件；与 M3U 导出使用相同的频道集合、筛选与排序

### 3. 分组管理

在「电视分组」标签页中可以：
- 创建/重命名/删除分组
- 拖拽调整分组顺序
- 拖拽调整分组内频道顺序（顺序会同步到频道列表与 M3U 导出）
- 向分组添加/移除频道（添加弹窗只显示尚未加入任何分组的频道）

### 4. 高级设置

在「高级设置」标签页中可以配置：

**FFmpeg 设置**
- 超时时间（默认 30 秒；原始 udp/rtp 流的首包超时自动取 min(超时, 6) 秒）
- 并发队列大小（同时影响流测试与批量连通性测试的并发数）
- 自定义 FFmpeg 参数（如硬件加速）

**AI 模型配置**
- 启用/禁用 AI 识别
- AI API URL、API 密钥、模型名称（支持 GPT-4 Vision、Claude 3 等）

常用硬件加速配置：
- Intel Quick Sync (VAAPI): `-hwaccel vaapi -hwaccel_device /dev/dri/renderD128 -hwaccel_output_format vaapi`
- NVIDIA GPU: `-hwaccel cuda -hwaccel_output_format cuda`

## API 接口

### 测试相关
```http
# 开始测试（含 {port} 时需带 start_port/end_port）
POST /api/test/start
Content-Type: application/json

{
  "base_url": "http://192.168.3.2:7788/rtp/{ip}:{port}",
  "start_ip": "239.49.8.51",
  "end_ip": "239.49.8.51",
  "start_port": 9000,
  "end_port": 9999
}

# 获取测试状态
GET /api/test/status/{test_id}

# 重试测试
POST /api/test/retry
```

### 频道管理
```http
# 获取所有频道
GET /api/channels

# 更新频道信息
POST /api/channels/update

# 批量删除频道
POST /api/channels/delete-batch
Content-Type: application/json

{ "ips": ["239.49.8.51:9001", "239.49.8.51:9002"] }

# 批量测试连通性（后台任务）
POST /api/channels/test-connectivity

# 单频道连通性测试（同步返回）
POST /api/channels/test-connectivity-sync

# 导入/导出 M3U（?format=txt 输出 TXT，&grouped=1 带分组头）
POST /api/channels/import-m3u
GET /api/channels/export
```

### 直播源直链（直接填入播放器/直播壳）
```http
GET /m3u            # M3U 播放列表
GET /net            # M3U（外部 URL 模板替换内网地址）
GET /txt            # TXT 直播源（频道名,url 逐行）
GET /txt?grouped=1  # TXT（带 分组名,#genre# 分组头）
GET /net/txt        # TXT（外部 URL 模板替换内网地址）
```

### 分组管理
```http
GET    /api/groups
POST   /api/groups/create
POST   /api/groups/update
POST   /api/groups/delete
```

### 配置管理
```http
GET /api/config
POST /api/config
```

## 技术栈

- **后端**：Python + Flask
- **前端**：HTML + CSS + JavaScript（无构建步骤）
- **视频处理**：FFmpeg（截图、探测，支持硬件加速）
- **AI 识别**：OpenAI/Anthropic 等多模态模型
- **数据存储**：JSON 文件（本地）；容器内 SQLite
- **容器化**：Docker

## 项目结构

```
iptv-sniff/
├── main.py                 # Flask 后端主程序（流测试、连通性测试、频道/分组管理）
├── db.py                   # 存储层（本地 JSON / 容器内 SQLite）
├── index.html              # 前端页面
├── static/
│   ├── style.css           # 样式
│   ├── script.js           # 前端逻辑
│   └── languages.js        # 中英文文案
├── Dockerfile              # 上游镜像构建
├── Dockerfile.overlay      # 定制版镜像构建（覆盖上游文件）
├── meta.m3u                # 内置频道元数据源（tvg-id/tvg-logo）
├── AGENTS.md               # AI 助手维护手册
├── DECISIONS.md            # 关键决策记录
├── PROJECT_STATE.md        # 项目当前状态
├── TASKS.md                # 任务清单
└── screenshots/ config/    # 运行时数据目录
```

## 注意事项

1. 硬件加速需要容器能访问对应设备（如 `/dev/dri`）
2. AI 识别需要配置有效的 API 密钥
3. 并发数由「并发队列大小」控制（默认 2）；流测试与批量连通性测试共用该配置
4. 失败的流测试结果不会写入结果与频道库（避免历史堆积）
5. 筛选条件与标签页状态自动保存到 localStorage
6. 原始 `udp://`/`rtp://` 流无源时会在 6 秒内快速判定失败；HTTPS 中继保留完整超时（上游启动可能较慢）

## 常见问题

**Q: 如何使用 AI 识别频道？**
A: 在高级设置中配置 AI API URL 和密钥，然后在频道页面点击「AI 识别频道」按钮。

**Q: 支持哪些 AI 模型？**
A: 支持所有兼容 OpenAI Vision API 格式的模型，包括 GPT-4 Vision、Claude 3 等。

**Q: 如何批量删除频道？**
A: 在频道列表勾选要删除的行（操作列复选框，列头可全选），点击顶部「删除选中」按钮并确认。

**Q: 批量连通性测试出现误报离线怎么办？**
A: 本版本对原本在线的频道失败后会自动重试一次才降级；若仍出现，多为中继服务端限流，可降低并发队列大小或检查中继服务。

**Q: 如何导入现有的 M3U 文件？**
A: 在频道页面点击「导入 M3U」按钮，选择 M3U 文件即可自动导入所有频道信息。

**Q: 频道连通性测试失败怎么办？**
A: 检查网络连接和 URL 是否正确，可以在高级设置中增加超时时间。

## License

MIT License
