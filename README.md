# 字幕云与字幕助手

字幕云为 NAS 提供视频字幕任务管理、音频提取、字幕生成与翻译。当前正式版为 **v4.0.0**：服务端以原生 Rust 重写，Web UI 使用现代化 React。Docker 镜像支持 `linux/amd64` 和 `linux/arm64`，可按配置使用 Modal、Colab 或兼容的本地 GPU。

完整变更见 [v4.0.0 更新日志](CHANGELOG.md)。

本仓库提供项目介绍、Docker Compose 配置和字幕助手插件发布包。

## 离线体验字幕云

**[下载 HTML 离线预览](https://github.com/jzdxjk/subtitle-modal-web/releases/download/subtitle-cloud-v4-html-preview/subtitle-cloud-offline-preview.html)**

下载后用浏览器打开，无需部署、登录或连接 NAS。可体验字幕云 v4.0.4 的首页、字幕日历、任务中心、推理中心和外观设置。
预览使用示例数据，不会提交推理任务，也不是安装包或 OTA 更新。

## Docker 部署

镜像：`jzdxjk/subtitle-modal-web:v4.0.0`（`latest` 当前指向同一版本）。

调整 `docker-compose.yml` 中的目录挂载，确保配置和缓存目录指向 NAS 上合适的位置；监控文件夹、字幕输出文件夹和 STRM 文件夹按需启用。API 密钥、模型、GPU 等均在网页中配置，然后启动：

```bash
docker compose pull
docker compose up -d
```

默认访问 `http://NAS_IP:9198`，进入 `/setup` 设置管理员密码。首次设置需输入一次性令牌：默认生成于 `/config/v4/.setup-token`（权限 `0600`），也可通过环境变量 `SUBTITLE_V4_SETUP_TOKEN` 按需预设；设置完成后自动销毁。HTTPS 反向代理下自动启用 `Secure` Cookie。

`./config` 保存持久化配置，其所在卷必须支持 POSIX 文件权限（`0600`/`0700`），不支持纯 SMB 或 FAT 挂载；`./cache` 建议使用 NAS 本地存储。更新镜像时再次运行上面的两个命令。

## 从 3.x 无损原地升级

保持原 Compose 的端口以及 `/config`、`/cache`、`/output`、`/mnt/media` 或其他自定义顶层媒体挂载不变，将镜像改为 `jzdxjk/subtitle-modal-web:v4.0.0`。公开仓模板的 `9198:8898` 端口供新部署使用，升级时不要照搬覆盖原端口。

**升级前请确认原来的字幕输出文件夹映射到容器的 `/output`。** 历史任务的字幕文件如果不在容器内 `/output` 下，升级后这些任务可能只剩元数据。

确认后执行：

```bash
docker compose pull
docker compose up -d
```

- 原 3.x `config.json` 与 `jobs.sqlite3`（含 WAL）严格零写入；只读快照保存在 `/config/backups/pre-v4-upgrade-*`，4.0 数据独立写入 `/config/v4`。
- 检测到在途任务、未完成云调用或写入中状态时安全中止（Fail-Closed），请等待结束后再升级。
- 历史任务、字幕与索引、标注、公共池回执与统计、海报缓存、云端账号偏好、翻译配置、插件令牌、目录监控规则和上传计划等会保留。
- 目录监控和公共池上传计划的规则保留，但总开关默认暂停。设好管理员密码并核对挂载与账号后手动开启；监控启动后先做只读存量登记，不重跑历史影片。
- 个别已完成任务的字幕缺失或格式异常不阻断升级；系统保留任务元数据，并在 `/config/v4-upgrade-report.json` 记录脱敏告警。

### 回退

将镜像改回 `jzdxjk/subtitle-modal-web:v3.30.16`，执行 `docker compose up -d`。

3.x → 4.0 是一次性快照迁移，不是双向同步。若两侧都写入新记录，再切回 4.0 会触发分叉保护并拒绝覆盖，需人工确认导出或合并。

## v4.0.0 主要变化

- 桌面竖封面亚克力环形精选、三套主题、独立取色与透明度调节、底部 Dock 流体高亮。
- 推理中心实时阶段计时、24 小时设备负载趋势、Colab 权益只读查询和 Modal GPU 信息。
- 115 增量断点扫描、Emby STRM 直链安全白名单、公共字幕池日历、全局自动搬运与日文原稿重译。
- **迅雷上传已移除**，历史去重回执保留；海报刮削源由旧 DBO、R18、AVBase、Trawl 统一转向 NGi，本地海报缓存保留。
- 网络代理仅允许 `http://127.0.0.1:1024-65535`；LLM API 仅允许 HTTPS 或回环 HTTP；任务超时默认 7200 秒。
- Emby 插件后台任务默认仅走自有设备，不隐式触发付费云端 Modal。

## 字幕助手插件

在 [Releases](https://github.com/jzdxjk/subtitle-modal-web/releases) 下载
`Emby.SubtitleAssistant.dll`，按对应版本的发布说明安装。
每个版本同时提供 `SHA256SUMS.txt` 和 `update.json`。

插件稳定版更新清单：
[update.json](https://github.com/jzdxjk/subtitle-modal-web/releases/download/emby-subtitle-assistant-update/update.json)。

## 相关项目

字幕推理基于
[Faster-Whisper-TransWithAI-ChickenRice](https://github.com/TransWithAI/Faster-Whisper-TransWithAI-ChickenRice)。
