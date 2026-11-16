# 字幕云与字幕助手

字幕云为 NAS 提供视频字幕任务管理、音频提取、字幕生成与翻译。Docker 镜像支持
`linux/amd64` 和 `linux/arm64`，可按配置使用 Modal、Colab 或兼容的本地 GPU。

本仓库提供项目介绍、Docker Compose 配置和字幕助手插件发布包。

## Docker 部署

镜像：`jzdxjk/subtitle-modal-web:latest`

调整 `docker-compose.yml` 中的目录挂载，确保媒体、字幕输出、缓存和配置目录
指向 NAS 上合适的位置。配置需要的服务凭据后启动：

```bash
docker compose pull
docker compose up -d
```

默认访问 `http://NAS_IP:8898`，在设置中选择后端、模型和输出格式。
`./config` 保存持久化配置，`./cache` 建议使用 NAS 本地存储。

更新镜像时再次运行上面的两个命令。

## 字幕助手插件

在 [Releases](https://github.com/jzdxjk/subtitle-modal-web/releases) 下载
`Emby.SubtitleAssistant.dll`，按对应版本的发布说明安装。
每个版本同时提供 `SHA256SUMS.txt` 和 `update.json`。

插件稳定版更新清单：
[update.json](https://github.com/jzdxjk/subtitle-modal-web/releases/download/emby-subtitle-assistant-update/update.json)。

## 相关项目

字幕推理基于
[Faster-Whisper-TransWithAI-ChickenRice](https://github.com/TransWithAI/Faster-Whisper-TransWithAI-ChickenRice)。
