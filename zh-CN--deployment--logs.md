# 查看 AKStream.Next 原始日志及保存路径

本页帮助实施和运维人员在 Linux、Windows、macOS 或 Docker 环境中找到 AKStream.Next 的原始日志，持续查看新日志，并判断应该检查应用文件还是宿主服务日志。

> 本页列出官方安装器的默认路径。x64 与 ARM64 使用相同目录；如果安装时修改了程序目录，或在 `akstream.next.json` 中修改了 Serilog 文件路径，应以当前实例的实际配置为准。
>
> 日志可能包含设备编号、内网地址、请求参数和异常堆栈。发送给第三方前应先脱敏，不要公开数据库连接串、密码、Token、Secret 或客户信息。

```mermaid
flowchart LR
    A[AKStream.Next 主服务] --> B[按日期保存的应用文件]
    A --> C[标准输出与标准错误]
    C --> D[Linux journald]
    C --> E[Windows 事件日志]
    C --> F[macOS launchd 文件]
    C --> G[Docker 容器日志]
```

## 先看结论

AKStream.Next 有两类日志：

1. **应用文件日志**：由 Serilog 写入，文件名通常为 `akstream-next-YYYYMMDD.log`；同一天按大小滚动时还会产生带分卷编号的文件。这类日志适合历史查询和归档。
2. **宿主服务日志**：主服务和 NodeAgent 写到标准输出或操作系统日志。程序尚未完成首次配置、配置文件无效或进程启动早期崩溃时，应优先查看这一类日志。

| 部署方式 | 主服务应用文件日志 | 主服务与 NodeAgent 的宿主日志 |
|---|---|---|
| Linux x64 / ARM64 | `/opt/AKStream.Next/AKStream.Next/logs/akstream-next-YYYYMMDD*.log` | systemd journal，通过 `journalctl` 或 `akn logs` 查看 |
| Windows x64 / ARM64 | `%ProgramFiles%\AKStream.Next\AKStream.Next\logs\akstream-next-YYYYMMDD*.log` | Windows“应用程序”事件日志，通过事件查看器或 `akn logs` 查看 |
| macOS Intel / Apple Silicon | `/Library/Application Support/AKStream.Next/AKStream.Next/logs/akstream-next-YYYYMMDD*.log` | `/Library/Application Support/AKStream.Next/Data/Logs/` 下的 `stdout`、`stderr` 文件 |
| Docker | 容器内 `/app/Data/Logs/akstream-next-YYYYMMDD*.log`；宿主机为 `<部署根目录>/Data/Logs/` | 通过 `docker logs` 查看；底层保存位置由 Docker 日志驱动决定 |

首次配置完成后，系统生成的主配置会同时启用控制台输出和按日期滚动的文件日志。首次配置尚未完成时，按日期文件可能还不存在，此时直接查看宿主服务日志。

## 在 Linux 上查看日志

Linux x64 和 ARM64 的默认路径完全相同。使用官方安装器且没有指定自定义安装目录时，应用文件位于：

```text
/opt/AKStream.Next/AKStream.Next/logs/
```

列出已经生成的日志：

```bash
sudo ls -lh /opt/AKStream.Next/AKStream.Next/logs/
```

通过统一管理命令查看主服务和托管 MediaServer 最近 500 行日志：

```bash
sudo akn logs -n 500 main
```

持续跟踪主服务日志，按 `Ctrl+C` 退出：

```bash
sudo akn logs -f main
```

只查看 NodeAgent：

```bash
sudo akn logs -f agent
```

也可以直接查询 systemd journal：

```bash
sudo journalctl -u akstream-next.service -n 500 --no-pager
sudo journalctl -u akstream-next-agent.service -n 500 --no-pager
sudo journalctl -u akstream-next.service -f
```

systemd journal 不是普通文本日志。启用持久化时，底层数据通常位于 `/var/log/journal/`；使用易失存储时通常位于 `/run/log/journal/`，重启后可能丢失。不要直接编辑这些二进制文件，应使用 `journalctl` 导出需要的时间范围。

如果安装时使用了 `--install-dir`，主服务应用文件路径随程序目录变化：

```text
<自定义安装目录>/AKStream.Next/logs/
```

可以读取 systemd 实际工作目录进行确认：

```bash
systemctl show akstream-next.service -p WorkingDirectory
```

## 在 Windows 上查看日志

官方默认安装下，主服务应用文件位于：

```text
%ProgramFiles%\AKStream.Next\AKStream.Next\logs\
```

在 PowerShell 中列出日志：

```powershell
Get-ChildItem "$env:ProgramFiles\AKStream.Next\AKStream.Next\logs" `
  -Filter 'akstream-next-*.log' |
  Sort-Object LastWriteTime -Descending
```

使用统一管理命令读取最新主服务日志：

```powershell
akn logs -n 500 -LogScope main
akn logs -f -LogScope main
```

只查看 NodeAgent：

```powershell
akn logs -f -LogScope agent
```

主服务没有产生文件日志，或者在文件日志初始化前退出时，打开“事件查看器 → Windows 日志 → 应用程序”，检查来源为 `AKStream.Next` 或 `AKStream.Next.NodeAgent` 的事件。

历史版本或自定义 Windows 服务宿主可能把相对日志路径解析到其他工作目录。`akn logs` 会在以下受信任位置中选择最新的 `akstream-next-*.log`：

- `%ProgramFiles%\AKStream.Next\AKStream.Next\logs`
- `%ProgramData%\AKStream.Next\Logs`
- `%ProgramData%\AKStream.Next\Config\logs`
- `%SystemRoot%\System32\logs`

如果发现日志落在非默认位置，应检查服务的实际启动命令和主配置，不要长期依赖兼容目录。

## 在 macOS 上查看日志

macOS 同时保存主服务应用文件和 launchd 捕获的标准输出、标准错误。

主服务应用文件默认位于：

```text
/Library/Application Support/AKStream.Next/AKStream.Next/logs/
```

launchd 日志默认位于：

```text
/Library/Application Support/AKStream.Next/Data/Logs/
```

其中包括：

```text
akstream-next.stdout.log
akstream-next.stderr.log
akstream-next-agent.stdout.log
akstream-next-agent.stderr.log
```

使用统一管理命令查看：

```bash
sudo akn logs -n 500 main
sudo akn logs -f main
sudo akn logs -f agent
```

也可以直接读取 launchd 文件：

```bash
sudo tail -n 500 \
  '/Library/Application Support/AKStream.Next/Data/Logs/akstream-next.stdout.log'

sudo tail -F \
  '/Library/Application Support/AKStream.Next/Data/Logs/akstream-next.stderr.log'
```

服务在首次配置、权限检查或运行时加载阶段退出时，`stderr` 往往比应用文件更早记录失败原因。

## 在 Docker 中查看日志

主容器中的应用文件默认位于：

```text
/app/Data/Logs/akstream-next-YYYYMMDD*.log
```

`/app/Data` 是宿主机持久化目录的挂载点。使用默认部署根目录时，宿主机日志位于：

```text
~/AKStream.Next-Docker/Data/Logs/
```

如果安装时通过 `--root` 指定了目录，则实际位置为：

```text
<部署根目录>/Data/Logs/
```

查看三个容器最近 500 行输出：

```bash
docker logs --tail 500 akstream-next
docker logs --tail 500 akstream-next-agent
docker logs --tail 500 akstream-next-mysql
```

持续跟踪主容器：

```bash
docker logs --follow --tail 500 akstream-next
```

查询 `/app/Data` 在宿主机上的实际目录：

```bash
docker inspect akstream-next \
  --format '{{range .Mounts}}{{if eq .Destination "/app/Data"}}{{.Source}}{{end}}{{end}}'
```

查看 Docker 日志驱动和底层日志路径：

```bash
docker inspect akstream-next \
  --format 'driver={{.HostConfig.LogConfig.Type}} path={{.LogPath}}'
```

使用 `json-file` 驱动的原生 Linux Docker 通常把容器输出保存在 `/var/lib/docker/containers/<容器ID>/<容器ID>-json.log`。Docker Desktop 会把该目录放在内部虚拟机中。不要直接编辑、截断或删除底层 JSON 文件，应使用 `docker logs`，并通过 Docker 日志轮转配置控制磁盘占用。

## 确认当前实例的真实路径

默认路径只适用于官方安装器生成的配置。最终文件位置由主配置中的 Serilog File Sink 决定：

```text
Serilog → WriteTo → Async → configure → File → Args → path
```

默认值为：

```text
logs/akstream-next-.log
```

它是相对路径，基于 AKStream.Next 主服务的实际工作目录解析。Docker 官方配置使用绝对路径 `/app/Data/Logs/akstream-next-.log`。

检查配置时只需要查看 `Serilog` 部分，不要把完整配置复制到聊天、工单或截图中，因为同一文件可能包含数据库密码和流媒体服务 Secret。

## 怎样确认已经找到正确日志

满足下面三项即可：

1. 日志文件或宿主日志的最后更新时间与当前服务器时间接近。
2. `akn logs -f`、`journalctl -f` 或 `docker logs -f` 能持续显示当前实例的新日志。
3. 日志中的节点 ID、集群 ID 和版本与 `akn info` 显示的当前实例一致。

如果服务无法启动，先保存最早出现的异常、完整堆栈和前后至少 50 行上下文。不要只截取最后一行，也不要先删除日志或反复重装。

下一步：[使用 `akn` 管理服务](https://github.com/chatop2020/AKStream.Next/wiki/zh-CN--deployment--commands)；如果日志已经找到但仍无法判断故障位置，进入[问题定位器](https://github.com/chatop2020/AKStream.Next/wiki/zh-CN--operations--problem-finder)。

## 周期截图提示超时，但找不到日志

周期截图由控制节点调度。旧版本的截图失败日志只在 Debug 记录，且仅包含通道编号：按设备或流设置的局部 Debug 规则无法匹配，实时日志分类也可能落在“其他”。排查旧版时先使用全局 Debug、全部分类，搜索“通道截图失败”或 `ChannelSnapshotWorker`，并核对当前查看的是控制节点。

新版会在首次失败、错误类型变化及持续失败每五分钟记录一次 Warning；中间重试为 Debug，恢复为 Information。截图日志同时归入流、录像与后台任务，包含设备、通道、媒体节点、流编号、后端、诊断码、阶段和耗时，不记录媒体 URL、票据或 FFmpeg 原始输出。

| 诊断码 | 优先检查 |
|---|---|
| `PlaybackDenied` | 媒体节点鉴权、截图票据和时钟 |
| `ConnectionRefused` / `MediaNotFound` | 媒体 HTTP 入口、端口和该流的 HTTP-FLV 产物 |
| `NetworkTimeout` | 控制节点到媒体节点的读取链路 |
| `DecoderUnavailable` / `InvalidMedia` | FFmpeg 解码器和视频编码 |
| `CaptureTimeout` + `OpenMedia` | 连接与媒体探测尚未完成 |
| `CaptureTimeout` + `WaitKeyframe` | 已识别输入但未得到输出，检查关键帧间隔和解码链路 |

网络读取无进展仍以 8 秒为限；整个 FFmpeg 截图尝试为 20 秒，给首帧探测、等待关键帧和 JPEG 编码独立留出总预算。页面错误会保留到下一次成功截图，旧错误不表示刚发生新故障；失败不会覆盖已有成功图片。

如果提示“截图读取失败”，还需区分图片下载与后台生成：查询接口可能已返回图片，但读取时因版本已轮换而收到 404。客户端应原样使用 `frames[].url`，不要用 JavaScript 数字重新拼接 `version`；版本是大整数，转换为 Number 可能丢失精度。槽位已轮换时重新查询列表并保留上次成功图片；403、500 或非图片响应应分别检查权限、服务和代理配置。

## 录像查询收到 SIP 200 后仍超时

`QueryRecordFile` 的 SIP 200 OK 只确认 MESSAGE 已收到；录像清单通过独立的 RecordInfo MESSAGE 返回，可能使用另一个 Call-ID。需分别核对原查询的 SIP 事务，以及业务回包中的 SN、DeviceID 与分包数量。收到 200 但尚无业务清单，不能直接判断设备没有录像或不支持查询。

平台命令 ID 可能带连字符，出站 SIP Call-ID 可能使用不带连字符的 GUID。排查时以实际报文中的 Call-ID 为准；统一信令查询对完整 GUID 兼容这两种形式。实时日志中的消息说明与信令表的 EventType 名称也可能不同，不应仅以日志中搜不到 `SipRequestSent` 等词判断请求未发出。

## 在 WebUI 里定位问题

打开“系统管理 → 日志与审计”，点击文件名阅读，或按 Ctrl / ⌘ + P 定位文件。可以按来源节点、日期和文件名缩小范围。点击“下载当前文件”保存原始文件，也可以按天或选中多个文件下载 ZIP。下载原始文件需要日志下载权限。

- 按 Ctrl / ⌘ + Shift + F 搜索文件内容。选择当前文件、筛选结果或全部文件，输入错误关键词或 Trace ID，点击“定位原文件”可跳到命中的字节位置，再返回搜索结果。
- 只读代码阅读器使用 Monaco。Ctrl / ⌘ + F 在当前文件或结果中查找，支持大小写、全词和正则。点击“跳行”定位当前正文任意行。字号按钮和 Ctrl / ⌘ + 滚轮可缩放正文。“全屏阅读”收起日期和目录。超过 2000 行时使用代码视图。勾选后可直接打包已选文件。复制选中只取划选文字，复制全部取当前筛选范围的全部正文。
- 打开文件自动分段读取整份正文。级别和分类覆盖整份文件，AI 分析包含取帧、推理和模型等记录。INF 为信息、WRN 为警告、ERR 为错误、FTL 为致命、DBG 为调试、VRB 为详细。点击“下一处异常”轮流定位警告和错误。分类依据日志内容推断，跨文件查找可直接搜索关键词。
- 选中日志后点“本地 / AI 分析”或双击行。即时规则分析在浏览器进行。点击大语言模型分析后会把选中行和同文件部分上下文发给已配置的模型服务。先核对服务地址和日志敏感信息。文件轮转或原文已变时需要重新选择。实时智能诊断代理仅对实时日志开放。
- 主菜单“实时日志”也支持代码阅读。后台筛选、搜索和导出覆盖当前缓冲；编辑器只加载其中一段（最多 1200 条），用“上一段”“下一段”浏览。向上滚动或划选时暂停跟随，点击“回到底部并继续跟随”恢复。
