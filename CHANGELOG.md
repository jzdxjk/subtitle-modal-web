# 更新日志

## v4.0.52 · 镜像更新

- Colab 授权检查通过字幕云网络代理实际在线验证，区分授权失效、权限不足及网络异常。
- 原 Colab 会话无法核对时显示明确原因，可确认终止后手动重试，不自动重复推理。
- 完善任务诊断包，保留完整脱敏日志、任务状态及实际 HTTP 错误等证据。

## v4.0.51 · OTA 更新

- 字幕复用的两个开关与模型及翻译设置统一使用「保存本组」，支持撤销和未保存离开提示。

## v4.0.50 · 镜像更新

- 设置新增自动复用已有字幕及允许复用不同时长字幕的两级开关，默认关闭；按番号、分段、生成模式和影片时长匹配本地字幕，宽松模式优先匹配相同时长，也支持时长未知的旧记录。
- 相同影片已有运行或排队任务时等待其结果；复用任务跳过抽音、上传、预处理和推理，仍按当前规则保存字幕、移动源文件，不重复上传公共字幕池。
- 任务详情显示复用来源及原生成时间；手动任务可选择强制重新生成，保留原有字幕命名规则。

[Docker Hub](https://hub.docker.com/r/jzdxjk/subtitle-modal-web/tags)

## v4.0.49 · 镜像更新

- 完善文件名番号识别，支持带网站前缀且无连字符的番号；本地识别失败时尝试 Yori，采用其确认的番号。
- 仍无法识别的任务显示原文件名，不上传公共字幕池。
- 每日精选仅展示横图海报，竖图和无海报不参与精选。
- 移除首页按日打包按钮，保留作品打包和字幕下载。

[Docker Hub](https://hub.docker.com/r/jzdxjk/subtitle-modal-web/tags)

## v4.0.48 · OTA 更新

- 手动任务选择媒体来源时新增文件名搜索，可快速定位单个文件。
- 浅白主题每日精选封面使用更窄的浅色渐变，右侧保留原图。

[OTA 下载](https://github.com/jzdxjk/subtitle-cloud-ota/releases/tag/v4.0.48)

## v4.0.47 · 镜像更新

- 局域网 GPU 助手升级至 v0.1.3，修复所有已支持模型版本的运行日志被误判为模型损坏的问题，已下载的模型无需因此重新下载。

[Docker Hub](https://hub.docker.com/r/jzdxjk/subtitle-modal-web/tags)

## v4.0.46 · OTA 更新

- 海报与元数据设置新增请求超时时间和重试次数，可自行调整；Yori 并发满时排队重试不占用重试次数。
- 修复首页实时任务行超出统计卡片的问题。

[OTA 下载](https://github.com/jzdxjk/subtitle-cloud-ota/releases/tag/v4.0.46)

## v4.0.45 · 镜像更新

- 支持为每条监控目录单独指定任务完成后的原文件移动目标，也可跟随全局设置或关闭移动；原有监控规则不变。
- 局域网 GPU 助手更新至 v0.1.2，模型可通过字幕云配置的代理中转下载，也可选择电脑直连下载；支持续传及校验，NAS 自动清理临时分片。
- 优化模型准备状态，区分下载、解压、校验与自检；模型管理和 OTA 下载进度条统一为主题色圆角全宽样式。

[Docker Hub](https://hub.docker.com/r/jzdxjk/subtitle-modal-web/tags)

## v4.0.44 · 镜像更新

- 局域网 GPU 卡片支持拖动排序、暂停或恢复接单、改名及重连，并补齐推理参数、设备优先级、手动默认设备和可用名额显示。
- Windows GPU 助手支持重新配对或更换 NAS，保留已下载的模型，配对失效时可重新输入地址和配对码；推理中心显示助手版本及更新入口。
- 备份不再携带局域网 GPU 的设备绑定设置；任务详情和诊断日志显示实际推理程序版本及助手错误状态。
- 修复局域网 GPU 任务取消后被误判为失败的问题，包括 NAS 重启后核对的取消任务。

[Docker Hub](https://hub.docker.com/r/jzdxjk/subtitle-modal-web/tags)

## v4.0.43 · 镜像更新

- 推理派发前可更换设备：自动监控任务跟随最新首选设备，手动指定任务可单独更换。已派发的任务不会自动改派或重复上传，优先复用已抽取的音频。
- Windows GPU 助手支持局域网私有 IP 的 HTTP 配对地址，公网地址仍使用 HTTPS。
- 新任务创建时优先补齐海报，批量新增不会被历史缺图阻塞；Yori 并发满时保留队列等待重试。
- 任务与系统日志新增海报请求记录，手动同步显示排队、请求及等待重试状态，成功后自动刷新海报。

[Docker Hub](https://hub.docker.com/r/jzdxjk/subtitle-modal-web/tags)

## v4.0.42 · 镜像更新

- 新增局域网 GPU 推理：电脑助手可在推理中心直接下载，支持长期配对、系统托盘、可选开机启动、任务阶段和实时 CPU/GPU 负载。
- 修复本地任务调度、推理结果落盘与音频清理；局域网和本机 GPU 不会自动改派云端，跨平台调度仅在 Modal 与 Colab 之间生效。
- 默认镜像大幅瘦身，本机 NVIDIA GPU 运行环境和模型改为按需安装，支持跨镜像更新保留。
- Colab 授权、兑换凭据及账号权益查询统一使用已保存的网络代理配置，授权失败时提示检查代理或验证码。

[Docker Hub](https://hub.docker.com/r/jzdxjk/subtitle-modal-web/tags)

## v4.0.41 · 镜像更新

- 修复 Colab 内核就绪检查偶发失败：在原连接上补查一次，避免因短暂连接异常直接中断。
- Colab 已接收音频但执行结果待确认时，自动核对一次原任务，不重复上传或推理；任务日志补充可安全显示的失败原因。
- 监控任务完成后，将视频所属的监控目录一级子文件夹完整移动到目标目录（含附属文件、隐藏文件和空目录），同目录关联任务完成后再移动，保持监控逻辑不变。

[Docker Hub](https://hub.docker.com/r/jzdxjk/subtitle-modal-web/tags)

## v4.0.40 · OTA 更新

- 优化海报加载：优先补齐当前可见海报，再补当前页和其他页；Yori 并发已满时自动排队重试，不再丢弃临时失败的请求。
- 恢复 Colab 默认授权入口，官方镜像无需手动配置授权助手。

[v4.0.40 OTA](https://github.com/jzdxjk/subtitle-cloud-ota/releases/tag/v4.0.40)

## v4.0.39 · OTA 更新

- 优化移动端 PWA 重新打开时的空白闪烁：提前显示轻量启动过渡，页面就绪后自然淡出，正常后台恢复不重复播放。

[v4.0.39 OTA](https://github.com/jzdxjk/subtitle-cloud-ota/releases/tag/v4.0.39)

## v4.0.38 · 镜像更新

- 修复 OTA 更新后旧后台推理进程未退出、长期累积内存占用的问题。
- 优化 Modal 音频上传缓冲，降低本地上传过程的内存占用，不改变字幕生成方式。

## v4.0.37 · OTA 更新

- 修复拖动推理中心账户卡片时背景抖动的问题，并统一保护页面边界，避免其他交互撑开壁纸。
- 提前加载已选官方壁纸，减少移动端 PWA 在后台被系统回收后重新打开时的背景黑闪。

[v4.0.37 OTA](https://github.com/jzdxjk/subtitle-cloud-ota/releases/tag/v4.0.37)

## v4.0.36 · OTA 更新

- 优化移动端 PWA 启动及后台恢复时背景的显示，壁纸在登录状态和任务数据读取期间保持显示，减少深色画面闪现。

[v4.0.36 OTA](https://github.com/jzdxjk/subtitle-cloud-ota/releases/tag/v4.0.36)

## v4.0.35 · OTA 更新

- 海报来源状态仅显示「已启用 Yori」，去掉旧名称括号备注。

[v4.0.35 OTA](https://github.com/jzdxjk/subtitle-cloud-ota/releases/tag/v4.0.35)

## v4.0.34 · OTA 更新

- 修复带发行商数字前缀、原视频附加后缀的字幕上传预检失败问题。自动上传、手动上传和查找漏传统一使用生成的字幕文件名识别番号。
- 之前被旧规则跳过的有效字幕可重新预检并选择补传，无须重新生成字幕。
- 海报来源更名为 Yori（原 NGi），取消固定容器名与端口限制，支持局域网 HTTP 地址，按测试连接结果确认；已有配置和缓存保留。

[v4.0.34 OTA](https://github.com/jzdxjk/subtitle-cloud-ota/releases/tag/v4.0.34)

## v4.0.33 · OTA 更新

- 每日精选、字幕画廊详情底部的 SRT、VTT、LRC 下载按钮改为圆形，保留原下载进度和完成动效。
- 新增封面同步按钮与半月蚀加载动效，可重新向 NGi 获取横图和竖图，自动刷新对应封面；缺图时保留已有有效图片。

[v4.0.33 OTA](https://github.com/jzdxjk/subtitle-cloud-ota/releases/tag/v4.0.33)

## v4.0.32 · OTA 更新

- 搜索新增「任务」。点结果会定位到对应任务卡片，不会自动展开。
- 已完成任务的展开栏底部新增「上传字幕」，确认后只上传当前这一条。
- 「查找漏传」会复查以前因预检被跳过的字幕。通过后可勾选补传，仍未通过的会显示原因。

[v4.0.32 OTA](https://github.com/jzdxjk/subtitle-cloud-ota/releases/tag/v4.0.32)

## v4.0.31 · OTA 更新

- 「网络代理」现在直接测试已保存的代理，不需要配置 AI 翻译服务，并区分代理端口连不上、外网转发失败和网页未收到测试结果。
- 没有未完成任务依赖时，可以删除最后一条 AI 翻译服务。海南鸡直译和仅日文转录无需配置 AI 翻译服务。

[v4.0.31 OTA](https://github.com/jzdxjk/subtitle-cloud-ota/releases/tag/v4.0.31)

## v4.0.30 · OTA 更新

- 修复手机上搜索框两端的圆弧和描边被裁切的问题；开关搜索时壁纸仍保持不动。

[v4.0.30 OTA](https://github.com/jzdxjk/subtitle-cloud-ota/releases/tag/v4.0.30)

## v4.0.29 · OTA 更新

- 修复手机和桌面切入设置页时的闪烁，不改组内切换及其他标签。
- 修复手机上开关搜索时页面和壁纸跟着跳动，保留搜索框的伸缩与磨砂效果。

[v4.0.29 OTA](https://github.com/jzdxjk/subtitle-cloud-ota/releases/tag/v4.0.29)

## v4.0.28 · OTA 更新

- 字幕保存后，源文件改用普通移动，避免部分挂载不支持「不覆盖移动」而失败。同名文件会覆盖，目标目录中的其他文件保留。

[v4.0.28 OTA](https://github.com/jzdxjk/subtitle-cloud-ota/releases/tag/v4.0.28)

## v4.0.27 · OTA 更新

- 修复切回推理中心时，已确认的 CPU / GPU 状态短暂闪成横杠的问题。任务发生变化时，仍会刷新并显示最新状态。

[v4.0.27 OTA](https://github.com/jzdxjk/subtitle-cloud-ota/releases/tag/v4.0.27)

## v4.0.26 · 镜像更新

- 修复旧容器模板留下的启动参数导致字幕云反复重启、误显示备份恢复用法的问题。更新镜像时保留原有挂载即可，不用清空配置目录。
- 直接拉取新镜像也包含之前的抽音百分比和推理中心卡片闪烁修复。

[v4.0.26 Docker Hub](https://hub.docker.com/r/jzdxjk/subtitle-modal-web/tags?name=v4.0.26)

## v4.0.25 · OTA 更新

- 修复切回推理中心时设备卡片短暂消失的问题。已加载的卡片会留在原位，新状态返回后再刷新。

[v4.0.25 OTA](https://github.com/jzdxjk/subtitle-cloud-ota/releases/tag/v4.0.25)

## v4.0.24 · OTA 更新

- 修复时长探测超时后，部分抽音任务一直显示斜纹的问题。抽音进程读到媒体时长后，会自动显示百分比；时长始终未知时仍保留斜纹。

[v4.0.24 OTA](https://github.com/jzdxjk/subtitle-cloud-ota/releases/tag/v4.0.24)

## v4.0.23 · OTA 更新

- 页面请求未缓存的海报时，后台补图为前台让路，减少封面排队等待；不增加 NGi 抓取并发。
- 托管 Modal 确认收到音频后，若原执行结果暂时无法确认，先自动核对原调用一次，不重复上传、不重新派单。
- 字幕保存后移动源文件时，复用目标目录，只覆盖同名文件，保留其他文件。

[v4.0.23 OTA](https://github.com/jzdxjk/subtitle-cloud-ota/releases/tag/v4.0.23)

## v4.0.22 · OTA 更新

- 修复 Modal 主账号明明有空位，却因为缺少账单而一直等待的问题。
- 主账号并发已满、系统要改派时，才检查备用账号账单。本地读不到就主动查一次；超过 29 美元才拦截改派，查不到会明确提示账单未核实。

[v4.0.22 OTA](https://github.com/jzdxjk/subtitle-cloud-ota/releases/tag/v4.0.22)

## v4.0.21 · 镜像更新

- 推理中心的「模型管理」恢复 NAS 本机模型安装。海南鸡直译和日文转录可以分别下载，只装需要的一套即可提交对应任务。
- 下载按钮显示圆环进度，支持暂停和继续。未检测到本机 GPU，或 GPU 运行时未就绪时，会说明无法下载的原因。
- 如果仍挂载了原来的缓存，已校验且版本匹配的 3.x 模型可直接复用，不必重新下载。

[Docker Hub](https://hub.docker.com/r/jzdxjk/subtitle-modal-web/tags?name=v4.0.21)

## v4.0.20 · OTA 更新

- 新建任务使用与监控设置相同的挂载列表，可选取不在 /media 下的媒体。只有可写目录可用于字幕输出或移动源文件。
- 新建媒体任务新增「完成后自动移动源文件（可选）」。默认跟随全局，也可以只为本次任务选择不移动或另选目录。目标失效时会保留源文件。

[查看 v4.0.20 OTA 发布](https://github.com/jzdxjk/subtitle-cloud-ota/releases/tag/v4.0.20)

## v4.0.19 · 镜像更新

- 修复更新 Docker 镜像后仍然启动旧版 OTA 的问题。已通过校验、比镜像更新且兼容的 OTA 不受影响。
- 使用原有配置卷重建容器即可，无需删除旧 OTA 或更改媒体目录。

[查看发布镜像](https://hub.docker.com/r/jzdxjk/subtitle-modal-web/tags?name=v4.0.19)

## v4.0.18 · 镜像更新

- 落盘失败、原片待移动的错误监控任务可以确认删除。清除对应的任务和画廊字幕，保留原视频与其他字幕版本。
- 恢复 Modal 任务的上传确认与云端预处理时间点、耗时记录。已经缺失的旧记录不会补造。
- 字幕云管理的 Modal Worker 默认上报实测 GPU。只有收到对应任务的实测结果才显示型号，不用目标型号代替。

[查看发布镜像](https://hub.docker.com/r/jzdxjk/subtitle-modal-web/tags?name=v4.0.18)

## v4.0.17 · OTA 更新

- 任务中心、推理中心和设置切页时，导航栏不再闪一下，保留原有磨砂。
- 检查更新同时识别镜像与 OTA 发布；已是最新版时也显示版本说明。需要换镜像时不会误启用 OTA。
- 修复 Emby 提交共享媒体目录里的 STRM 任务，支持受校验的内网视频直链和媒体跳转，不用更新插件。

[查看 v4.0.17 OTA 发布](https://github.com/jzdxjk/subtitle-cloud-ota/releases/tag/v4.0.17)

## v4.0.16 · 镜像更新

- 修复旧挂载路径失效时容器反复重启。服务仍能打开设置，失效目录不会被自动改指或重新扫描。
- 目录选择器只列实际挂载的媒体目录。监控目录、字幕输出和原片移动目标可分别选择，不再固定使用特定路径。
- ARM64 镜像会自动选择 ARM64 OTA 更新包；旧 v4.0.2 的 ARM64 用户须先换一次镜像。
- 修复任务中心「已完成 → 长条封面」的列对齐，标题长短不再推偏其他列。
- 减少闲置 Modal、Colab 推理进程的常驻内存，保留账号、任务处理和恢复能力。

[查看 Docker Hub 镜像](https://hub.docker.com/r/jzdxjk/subtitle-modal-web/tags?name=v4.0.16)

## v4.0.15 · OTA 更新 + 镜像更新

> 镜像更新：官方镜像内置 v4.0.15，修复 ARM64 v4.0.2 无法选中正确 OTA 包的问题。旧 ARM64 安装保留原数据卷和挂载，更新镜像并重建一次容器即可。已通过 OTA 升到 v4.0.15 的用户不用为此重装。

- 回到首页更流畅，滚动浏览作品时减少封面重复加载。
- 任务中心新增分页，封面背景布局按整行展示；展开任务详情、打开和关闭日志更顺滑。
- 「关于与更新」显示最新版本和更新日志，区分 OTA 与镜像更新，并显示 OTA 安装进度。
- 「外观」新增「官方壁纸」，内置五组高清预设，桌面和手机使用各自适配的原图。
- Colab 已有账号即使未配置网页授权助手，也能查看、排序和设为默认；新增账号和重新授权仍需要助手。
- 测试公共字幕池连通后显示「公共池服务正常」；查找漏传时显示整理后的字幕文件名。

[查看 v4.0.15 OTA 发布](https://github.com/jzdxjk/subtitle-cloud-ota/releases/tag/v4.0.15)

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
