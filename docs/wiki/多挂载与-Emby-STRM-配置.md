# 多挂载与 Emby STRM 配置

## 卷与端口

标准 Compose 使用以下容器路径：

| 容器路径 | 用途 |
| --- | --- |
| `/config` | 配置、升级快照和 `/config/v4` 数据 |
| `/cache` | 缓存 |
| `/output` | 输出 |
| `/mnt/media` | 默认媒体目录 |

定稿模板默认挂载 `/config` 与 `/cache`，`/mnt/media`、`/output`、`/strm` 按需启用。多个自定义顶层媒体挂载可继续使用，例如 `/mnt/115` 与 `/strm`：

```yaml
volumes:
  - ./media:/mnt/media
  - ./media-115:/mnt/115
  - ./strm:/strm
  - ./output:/output
  - ./cache:/cache
  - ./config:/config
```

主机目录按实际部署设置；容器内路径必须与原 3.x 一致。不要将真实生产路径、域名、媒体名称或字幕内容提交到公开仓库。

`/config` 所在卷必须支持 `0600` 与 `0700` 权限，不支持纯 SMB 或 FAT 挂载。

## Emby STRM HTTP/HTTPS 直链

4.0 支持 Emby STRM 通用 HTTP/HTTPS 直链，但必须显式配置安全白名单。白名单环境变量可按需自行加入 Compose 的 `environment` 列表，未加入时保持定稿模板不变：

```yaml
environment:
  - TZ=Asia/Shanghai
  - SUBTITLE_V4_STRM_ORIGINS=https://your-media.example.com
  - SUBTITLE_V4_STRM_REDIRECT_ORIGINS=https://your-cdn.example.com
```

- `SUBTITLE_V4_STRM_ORIGINS`：允许读取的源站。
- `SUBTITLE_V4_STRM_REDIRECT_ORIGINS`：允许重定向到的源站。
- 只添加实际使用且信任的源站，不要在公开配置中写入令牌或个人媒体地址。
- HTTPS 反向代理下，管理员登录自动使用 `Secure` Cookie。

## Emby 后台任务默认策略

Emby 插件后台任务默认仅走自有设备，不隐式触发付费云端 Modal。原有 Emby 插件令牌会在升级中保留，公开排障时不要泄露令牌。
