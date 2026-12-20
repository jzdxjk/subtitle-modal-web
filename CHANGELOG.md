# 更新日志

## v4.0.4 · OTA 更新

- 修复安卓从桌面打开字幕云时报 403 的问题。
- 检查更新时可以先看更新内容；确认后可看到下载、安装和切换进度。
- 配置 GitHub Token 后，不再被之前的匿名限流倒计时挡住。修正手机端按钮错位和版本号多一个 v 的问题。

[查看 v4.0.4 OTA 发布](https://github.com/jzdxjk/subtitle-cloud-ota/releases/tag/v4.0.4)

## v4.0.3 · OTA 更新

- OTA 开始按设备架构选包，支持 AMD64 和 ARM64。
- 调整安卓桌面应用的启动处理；部分设备仍可能遇到 403。

[查看 v4.0.3 OTA 发布](https://github.com/jzdxjk/subtitle-cloud-ota/releases/tag/v4.0.3)

## v4.0.2 · 镜像更新 + OTA 更新

- 发布支持在线更新的镜像。已安装支持 OTA 的版本后，可在「设置 → 关于与更新」检查更新。
- 首个公开 OTA 包仅提供 AMD64 版。

[查看 v4.0.2 OTA 发布](https://github.com/jzdxjk/subtitle-cloud-ota/releases/tag/v4.0.2)

## v4.0.0

字幕云 4.0 将服务端从 Python/FastAPI 重写为原生 Rust，并带来单文件现代化 React Web UI。SQLite schema 升级至 `0076`，继续以单容器多架构镜像交付，支持 `linux/amd64` 与 `linux/arm64`，内置 FFmpeg/ffprobe、Modal/Colab/Local GPU 托管推理运行时与内置加密公共字幕池上传密钥。

### 核心亮点：3.x 无损原地升级

现有标准 Docker Compose 用户保持原端口和卷挂载不变，无需重写 Compose。公开仓 Compose 模板供新部署使用，升级用户应保留自己的原挂载与端口，将镜像设为 `jzdxjk/subtitle-modal-web:v4.0.0` 后执行：

```bash
docker compose pull
docker compose up -d
```

- 升级前确认原来的字幕输出文件夹映射到容器的 `/output`；历史任务的字幕文件如果不在容器内 `/output` 下，升级后这些任务可能只剩元数据。
- 原 `/config` 下 3.x `config.json` 与 `jobs.sqlite3`（含 WAL）严格零写入。
- 自动生成只读配置与数据库快照：`/config/backups/pre-v4-upgrade-*`。
- 不整盘复制 `/cache` 与 `/output`；4.0 数据独立落盘在 `/config/v4`。
- 在途任务、未完成云调用或写入中状态会安全阻止升级（Fail-Closed）。
- 个别历史已完成任务若磁盘字幕缺失或格式异常，自动降级保留元数据，并在 `/config/v4-upgrade-report.json` 记录脱敏告警，不阻断整库升级。

### 完整保留的数据与偏好

保留历史已完成、失败、取消、隐藏任务，字幕文件与归属索引，番号与分集标注，公共池上传去重回执与历史日历统计，本地海报缓存，Modal 多账号与并发偏好，Colab OAuth 授权，翻译 LLM 配置，Emby 插件令牌，音频提取并发，输出与搬运目录，目录监控规则，公共池上传计划，以及浏览器明/暗主题偏好（无闪继承 `subtitle-theme`）。

### 新增管理员认证与安全默认

- 3.x 无登录密码；4.0 新增管理员登录认证。
- 默认监听 `0.0.0.0:8898`。首次打开网页进入 `/setup`，需输入一次性首次设置令牌。
- 令牌自动生成于 `/config/v4/.setup-token`，权限 `0600`；可用环境变量 `SUBTITLE_V4_SETUP_TOKEN` 按需预设，首次设置完成后自动销毁。
- HTTPS 反向代理下自动启用 `Secure` Cookie。
- 目录监控与公共池上传计划的规则保留，但总开关默认暂停；请设好密码并核对挂载和账号后手动开启。
- 开启目录监控时自动先执行只读存量登记，不重扫、重跑历史影片。
- `/config` 所在卷必须支持 POSIX 文件权限（`0600`/`0700`），不支持纯 SMB/FAT。

### 新界面与个性化

- 桌面竖封面亚克力环形精选：100–285% 尺寸记忆、满铺与减白膜质感、隐私模糊遮挡、减少动态效果。
- 手机窄屏与粗指针自动回退原布局。
- 浅白、深蓝、炭黑三套主题。
- 强调色与背景纯色独立两排取色、透明度游标滑块、底部 Dock 流体高亮。

### 推理中心与媒体能力

- 实时阶段计时与 24 小时设备负载趋势。
- Colab 权益与 CU 独立只读查询。
- Modal 实际 GPU 型号与采样。
- 115 目录监控增量断点扫描与分集防漏扫。
- Emby STRM 通用 HTTP/HTTPS 直链，需显式配置 `SUBTITLE_V4_STRM_ORIGINS` 与 `SUBTITLE_V4_STRM_REDIRECT_ORIGINS` 安全白名单。
- 公共字幕池日历与 30 秒冷却手动刷新。
- 全局自动搬运与 C 系列番号支持。
- 挂载目录日文原稿重译。

### 功能退场与安全策略变更

- **移除迅雷上传**；历史去重回执仍保留。
- 海报刮削源由旧 DBO、R18、AVBase、Trawl 统一转向 NGi；本地海报缓存完整保留展示。
- 网络代理仅允许 `http://127.0.0.1:1024-65535`；非回环、SOCKS5、带账密代理自动跳过并告警。
- LLM API 仅允许 HTTPS 或回环 HTTP。
- 任务超时统一默认 7200 秒。
- Emby 插件后台任务默认仅走自有设备，不隐式触发付费云端 Modal。

### 回退与双向分叉

回退时将镜像标签改回 `jzdxjk/subtitle-modal-web:v3.30.16`，然后执行 `docker compose up -d`。

3.x → 4.0 是一次性快照迁移，不是双向同步。若在 4.0 产生新任务后回退 3.x 并写入新记录，重新切回 4.0 时会触发分叉保护并拒绝覆盖，需人工确认导出或合并。

### 发布验证与已知未测项

- `linux/amd64` 与 `linux/arm64` 双架构镜像构建与启动版本检查通过。
- 前端布局回归、内置公共池鉴权、合成 3.x → 4.0 零写入升级、重启幂等、在途任务 Fail-Closed 及灰度全链路验收通过。
- **ARM64 + CUDA 本地 GPU 实机尚未实测。**
