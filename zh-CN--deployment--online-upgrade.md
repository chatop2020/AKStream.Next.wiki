# 在线升级：`akn upgrade` 与页面升级完整指南

## 1.0.1.7 同版本修复包与混合版本升级

已安装相同版本时，先从发布方取得对应系统和架构的修复包及新的 SHA-256。相同文件名、相同版本号都无法区分两次构建。**同步到主节点当前版本**仅处理较旧的备用节点。主节点官网更新通常只列出更高版本。要覆盖同版本，请使用手工上传并核对摘要。

1. 先在当前主节点核对业务就绪、VIP 和其他可接管成员。若只剩一台可接管备用，优先修复无法参选的成员，先不要暂停最后一台健康备用。
2. 当主节点仍运行旧版时，既有批次仍由旧版控制。进入 **系统管理 → 运行总览 → 高可用与主备**，仅暂停目标成员参选。确认维护后获取该成员的维护码，使用成员固定地址登录本机维护台，选择 **升级与退组**，手工上传对应平台的修复包。核对 SHA-256 后输入 `UPGRADE`，确认同版本覆盖或正常升级。此操作只更新该成员。
3. 核对本机安装成功、服务与 Agent 在线，再回到当前主节点恢复该成员参选。等到成员在线、可接管、没有维护标记，再处理下一台。所有备用核验通过后再安排原主升级。不需要退组、重新导入加入包或直接修改业务库。
4. 在主节点使用统一升级的手工上传时，主节点也在安装范围内。提交前核对每个平台的文件名和摘要，不要复用同名旧包。安装成功与恢复参选分开判断。若仍显示本机覆盖冲突，核对部署层、环境变量和命令行实际来源。

### 哪台机器在下载

统一升级的 **主节点备包** 区按平台展示官网获取、缓存复核或手工包校验。每个平台只准备一份，所有包核验完毕再向选中成员的内部直连地址发送整份安装包。备用机无需访问官网。**内网发送 100%** 后还需等待预检回执，安装进度另计。只有在备用机维护台主动选择本机官网下载时才由该成员自行下载。

支持查询的备用机若已有同版本、同平台、同大小且摘要一致的待安装包，会重读文件核验并跳过内网传输。已安装、失效、文件损坏或同版本不同摘要都不能复用。预检回执冲突时新版主节点会有限次重新核对身份。旧版备用不支持查询时，只有确认原成员身份未变且预检窗口已更新才允许重传一次。角色、任期、会话或维护标记变化时，先核对现场。不会自动重发安装命令。

接口 `GET /api/v2/system/upgrades/ha` 的 `batch.packages` 按 runtimeId 报告 phase、source、bytes 和 total。来源 Official、Cache、Upload、Local 分别表示主节点官网、缓存、手工上传和已有本机包。按 runtimeId 在 `batch.plan.files` 查文件名和摘要。节点阶段 Locating 表示查询本机已有包，Rechecking 表示预检回执复核。旧批次可能没有备包进度。

## 批次中断后如何处理

“批次已中断”表示后续分发已经停止。已收到启动命令的成员可能仍在安装。先核对该行的安装回执、运行版本和维护状态，再决定后续操作。页面会通过原任务核对结果，不会自动重发安装命令。手工维护的成员保留原状态。仅在确认安装和本机健康后恢复参选，再单独补齐剩余成员。

升级主节点前需要至少一台已核验组配置的可接管备用。请通过 VIP 查看当前主节点、任期、业务就绪和 VIP 挂载状态。外部代理或负载均衡需要额外核对。浏览器重连的 503 只说明入口暂时不可用。

## 切主期间怎样判断升级结果

通过 VIP 进入系统升级。先查看目标节点与架构，再预检。下载和分发显示已传字节，批次百分比按已核验节点数计算。安装时按步骤展示维护、重启、核验、恢复参选。主节点最后升级，VIP 可能切到已经就绪的备用节点。

重连后核对原主节点、当前主节点、目标版本及回执。原主恢复在线且内部地址可达后，新主可以只读核对其最近批次。“待核验”时先看原节点升级记录，避免重复提交。浏览器的切换提示只在同一标签页内短期保留。历史批次的安装结果与当前运行版本分别显示。

> **HA 成员升级。** 统一升级与单机操作都保留 HA 配置。请先核对[成员状态与接管能力](https://github.com/chatop2020/AKStream.Next/wiki/zh-CN--deployment--ha-database-writer)。切勿用单机备份覆盖共享库。

**旧版 Linux 管理器提示 `cp: 'usr/local/bin': No such file or directory`** 时，先确认没有其他升级在运行。执行备份的是当前已安装的脚本。190 和早期 191 的旧脚本可能在 Debian 12 停服前的备份阶段失败，目标包此时尚未接管。使用绝对路径从根目录重试，例如 `cd / && sudo akn upgrade /tmp/AKStream.Next-1.0.1.11-linux-x64.tar.gz`。不要在当前目录创建 `usr/local/bin`。192 安装完成后，升级不再依赖当前目录。

AKStream.Next 支持从官网检查、下载正式版本，也支持手动上传正式包和 `akn upgrade`。这些入口复用同一套平台升级管理器，共享版本校验、备份、程序切换、健康验收和失败回滚规则。

> 官网下载要求 **AKStream.Next 所在服务器**能够访问官网，仅管理员电脑能访问官网还不够。网络不可达时仍可通过页面上传或 CLI 使用离线正式包。自动检查只提示更新，安装需要管理员明确确认。

> **升级会中断网页、API、NodeAgent、托管 MediaServer 和正在进行的媒体业务。** 必须在维护窗口执行。开始后不要关机、重启宿主、删除升级目录或重复提交另一项升级。

![系统升级页面中入口、上传、记录、校验、确认和重连结果的编号布局示意](https://raw.githubusercontent.com/wiki/chatop2020/AKStream.Next/media/docs-media/guides/system-upgrade-workbench.svg)

备用节点可以直连办理本机授权，升级前需先进入维护。主备两端都要支持 1.0.0.193 的[备用机 WebUI](https://github.com/chatop2020/AKStream.Next/wiki/zh-CN--deployment--ha-database-writer)。旧版备用首次更新请在本机用命令行升级。

## 在主节点统一升级或补齐备用节点版本

用超级管理员账号登录当前主节点，打开 **系统管理 → 系统升级 → HA 统一升级**。核对业务组与节点总数。列表第一行是当前主节点，随后列出所有已登记的备用节点，显示在线、维护或离线状态、系统与架构和运行版本。主节点不提供勾选框。批次操作要求主节点就绪，主节点能够直连各备用节点登记的管理地址，成员时钟同步。使用可信的内部管理网，跨网时使用受信任的 HTTPS 证书。

**首次升级到 1.0.1.2** 时，旧节点还没有接收分发包的功能。先按下文的方法从各备用机维护台或本机命令行逐台升级，核实并恢复参选后再升级原主节点。之后两端都支持此功能才能统一升级。当前自动安装支持标准 Linux systemd 的 x64 和 ARM64。离线、旧版、平台未知、非标准安装及其他操作系统会显示限制，不能勾选。容器请使用对应部署流程。

1. 选择 **官网下载** 或 **手工上传**，勾选部分备用节点，或点 **全选可用节点**。留空时下方的本机操作只更新主节点。SSH 命令和备用节点维护台始终只作用于所在机器。
2. 官网模式由主节点下载，备用节点不需要外网。手工模式按页面列出的平台分别上传同版本正式包。例如 x64 主机、一个 x64 备用和两个 ARM64 备用只需 `linux-x64`、`linux-arm64` 各一份。可以复用下方已选的本机预检包。补传包单独存放。不要将其他平台的包改名使用。
3. 点 **预检升级计划**，逐一核对版本、执行顺序、文件名、大小和 SHA-256。先独立核对发布方提供的摘要。计划有效期 10 分钟。输入 `UPGRADE` 后点 **开始分发并升级**。同版覆盖也会重启。仅有一个备用时，它在维护期间无法接管业务。
4. 主节点先准备各平台包，向所有选中的备用节点传输并预检。全部通过后，按计划逐台进入维护、安装、重启、核对运行版本和恢复参选。原来处于维护状态的节点保持维护。只有前述步骤都成功并且有可接管成员，才提交主节点升级。此时可能切主，业务会短暂中断。请到 **运行总览** 核对原主节点及其他成员的版本。
5. **同步到主节点当前版本** 只升级勾选的较旧备用节点，适合漏选或新加入的成员。可手工提供对应平台包，同平台还可复用本机留存的成功安装包。缺少时从官网匹配主节点正在运行的确切版本。官网只有更高版本时请手工补包。不会降级较新的成员，也不会重启主节点。

**中断与恢复。** 最近批次显示每台的进度和结果。下载或分发预检失败不会启动安装。安装失败、回滚或核验超时会停止后续安装，已完成的节点保留新版本，未轮到的节点和主节点保持运行。检查故障节点的维护状态、日志和本机升级记录，确认健康后再恢复参选。**停止后续升级** 会等待安全边界，已经提交的安装仍会继续。记录保存在发起节点，切主或服务重启后不会自动续发。应先核对实际版本，再决定是否重新预检。

## 在备用节点从官网下载并升级本机

1. 先确认主节点和其他可接管成员正常。只有一个备用时，维护期间会暂时失去接管能力。在主节点的 **运行总览** 将目标成员设为 **进入维护**，再为它签发一次性维护码。
2. 直连这台机器的管理地址，核对成员 ID 和业务组，用新维护码打开 **本机维护台 → 升级与退组**。请勿使用可能转到其他成员的 VIP。当前仅支持标准 Linux systemd 安装的 x64 和 ARM64。
3. 选择 **检查官网更新**。核对文件名、架构、版本、大小和 SHA-256。选择 **下载到本机并预检**。由该成员访问官网并保存安装包。下载期间可以查看进度或取消。官网更新停用、网络不可达时仍可使用 **手工上传**。旧维护台只有上传入口时，先用该入口升级到包含新界面的版本。
4. 下载后请确认预检记录为本次选择的版本和摘要。只有输入 `UPGRADE` 并单独确认后才安装。同版本覆盖也会重启。下载取消、网络中断或校验失败时，不要把早先的预检记录当作本次结果。
5. 如果维护会话失效，重新获取维护码，直连本机刷新状态。升级重启后核对实际版本、授权和就绪条件，再到主节点恢复参选。不要同时更新整组。

对接时在 `/api/v2/ha/local-maintenance/` 下使用 POST。登录后只带 `X-AK-Maintenance` 维护会话。`online-check`、`online-download`、`online-cancel` 都要带当前 `groupId` 和 `nodeId`。下载另传 `version`、`artifactId` 和 `confirmation=DOWNLOAD`，取消另传 `downloadId`。轮询 `status` 查看 `download` 和 `records`，按 `upgradeId` 匹配预检记录。最后通过 `start` 传成员身份、`upgradeId` 和 `confirmation=UPGRADE`。

## 从官网检查、下载与升级

进入“系统管理 → 系统升级”，在“官网更新”查看当前版本、系统架构、上次检查时间、目标包大小、SHA-256、更新说明和平台覆盖。默认启动约 20 秒后首次检查，此后每 6 小时检查稳定版；连接失败约 15 分钟后重试，也可手动点击“检查更新”。

管理员登录后会收到页面内更新提醒，不抢占当前操作。选择“明天提醒”会对该版本延后 24 小时；“忽略此版本”仅忽略该版本，下一个可升级版本仍会提醒。选择按当前站点和账号保存在此浏览器，可在升级页“恢复此版本提醒”。普通只读用户不能下载安装。

- **仅下载并预检**：服务器后台下载并比对官网 SHA-256，随后完成正式包预检；不停止当前业务。完成后在下方记录输入 `UPGRADE` 执行安装。
- **下载并升级**：先阅读中断提示并输入 `UPGRADE`；服务器完成下载和校验后自动交给升级任务，不再要求浏览器持续在线。
- 下载可在进入安装调度前取消。网络中断、包损坏、平台不匹配或磁盘不足时不会启动安装；下载、预检、重连和失败原因均在页面展示。
- 最新版本缺少当前平台包时会明确提示，并单独显示本机平台最高可用版本。不会把其他操作系统或架构的包交给升级器。

高级部署可在配置中设置以下项；`Website` 必须是可信 HTTPS 根地址，默认官网为 `https://softnvr.com`。关闭检查后仍可手动上传正式包。

```json
{"AkStream":{"SystemUpdate":{"Enabled":true,"Website":"https://softnvr.com","CheckIntervalHours":6}}}
```

检查接口为 `GET /api/v2/system/upgrades/online`，主动检查为 `POST /api/v2/system/upgrades/online/check`；后台下载及进度为 `POST/GET /api/v2/system/upgrades/online/download`，取消下载为 `POST /api/v2/system/upgrades/online/cancel`。查看要求 `system.upgrade.view`，写操作要求 `system.upgrade.manage` 及交互式登录会话。接口不接受自定义下载 URL。

## 先选择正确入口

| 情况 | 推荐入口 | 原因 |
|---|---|---|
| 主服务健康、可以登录 WebUI、NodeAgent 在线 | 页面升级 | 上传、预检、执行状态和回滚结果集中展示，适合日常运维 |
| WebUI 或主服务已经不可用，但宿主和旧管理器仍可运行 | `akn upgrade` | CLI 不依赖主服务 HTTP 接口，可直接从已安装程序集读取当前版本并执行恢复事务 |
| 自动化维护窗口、串行批量节点升级 | `akn upgrade` | 退出码、标准输出和事务目录容易被运维系统采集 |
| 需要普通管理员查看记录但不能执行 | 页面只读 | `system.upgrade.view` 可看记录；上传和执行要求更高权限 |
| 当前版本还没有 `akn upgrade` | 使用新包内管理器引导 | 新包脚本可升级旧安装，并在成功后更新全局 `akn` |

页面与命令都应使用对应平台的正式安装包；选择入口后等待其最终结果，避免同时启动两次升级。

```mermaid
flowchart LR
  operator[运维人员]
  cli[`akn upgrade`]
  page[系统升级页面]
  api[主服务升级 API]
  record[(持久化升级记录)]
  agent[NodeAgent]
  job[独立系统任务]
  manager[平台升级管理器]
  backup[(配置、程序与系统文件备份)]
  health{新版健康验收通过?}
  success[保留新版并记录成功]
  rollback[恢复上一版并重新验收]

  operator --> cli --> manager
  operator --> page --> api
  api --> record
  api --> agent --> job --> manager
  manager --> backup --> health
  health -- 是 --> success
  health -- 否 --> rollback
  job -. 状态文件 .-> record
  record -. 页面轮询 .-> page
```

## 升级前必须完成

1. 阅读目标版本说明、已知限制、数据库和配置兼容说明。
2. 下载原始完整发布包，不要只复制 `AKStream.Next.dll`、NodeAgent 或 WebUI 文件。
3. 核对包名、四段版本、操作系统、CPU 架构和扩展名。
4. 从发布渠道独立核对归档 SHA-256。页面显示的 SHA-256 是接收完成后的本机计算值，应与发布值一致。
5. 按[备份、恢复、升级与回滚](https://github.com/chatop2020/AKStream.Next/wiki/zh-CN--operations--backup-upgrade)准备数据库、Config、安全材料、代理配置、录像索引和回滚点。
6. 停止新建裁剪、转码、大批录像扫描和其他高 I/O 任务，等待关键写入收尾。
7. 确认系统盘和数据盘同时有足够空间保存原包、展开目录、当前安装备份和事务备份。
8. 确认 FFmpeg、数据库、NodeAgent 和当前健康检查正常。页面升级要求 NodeAgent 最近 15 秒内在线。
9. 明确维护窗口、回滚决策人和升级后观察时间。

### 包名和平台矩阵

| 当前部署 | 正式包示例 | 页面/CLI 接受格式 | RID |
|---|---|---|---|
| Linux x64 | `AKStream.Next-1.0.1.11-linux-x64.tar.gz` | `.tar.gz` | `linux-x64` |
| Linux ARM64 | `AKStream.Next-1.0.1.11-linux-arm64.tar.gz` | `.tar.gz` | `linux-arm64` |
| macOS Intel | `AKStream.Next-1.0.1.11-osx-x64.tar.gz` | `.tar.gz` | `osx-x64` |
| macOS Apple Silicon | `AKStream.Next-1.0.1.11-osx-arm64.tar.gz` | `.tar.gz` | `osx-arm64` |
| Windows x64 | `AKStream.Next-1.0.1.11-win-x64.zip` | `.zip` | `win-x64` |
| Windows ARM64 | `AKStream.Next-1.0.1.11-win-arm64.zip` | `.zip` | `win-arm64` |
| Docker amd64 | `AKStream.Next-1.0.1.11-docker-linux-amd64.tar.gz` | `.tar.gz` | `docker-linux-amd64` |
| Docker ARM64 | `AKStream.Next-1.0.1.11-docker-linux-arm64.tar.gz` | `.tar.gz` | `docker-linux-arm64` |

同一操作系统和架构的正式包可以安装同版或更高的四段版本。低版本和错误架构会被拒绝。同版覆盖仍会替换程序并重启服务。只想升级的用户如果看到两侧版本相同，先核对正在操作的成员和包的 SHA-256，已是所需构建时直接退出即可。

早期 193 和首批 194 的 HA 维护台可能允许同版本上传，却在确认时要求重新上传。重复上传同一个文件不能解决。请先确认本机仍处于维护且另有就绪主节点，使用 `sudo akn upgrade /tmp/AKStream.Next-1.0.1.11-linux-x64.tar.gz` 进行一次本机替换。仅当需要此修复时才覆盖同版本。若要回退，请按备份恢复流程操作。

## 使用 `akn upgrade`

CLI 是主服务不可访问时的重要恢复入口。它使用当前已安装的管理器读取当前程序集版本，再用新包中的管理器完成安装和健康验收。

### Linux 与 macOS

```bash
akn info
akn status
sha256sum ./AKStream.Next-1.0.1.11-linux-arm64.tar.gz
sudo akn upgrade ./AKStream.Next-1.0.1.11-linux-arm64.tar.gz
```

macOS 可用 `shasum -a 256`，并把文件名替换为 `osx-x64` 或 `osx-arm64` 包：

```bash
shasum -a 256 ./AKStream.Next-1.0.1.11-osx-arm64.tar.gz
sudo akn upgrade ./AKStream.Next-1.0.1.11-osx-arm64.tar.gz
```

### Windows

在管理员 PowerShell 中运行：

```powershell
akn info
akn status
Get-FileHash .\AKStream.Next-1.0.1.11-win-arm64.zip -Algorithm SHA256
akn upgrade .\AKStream.Next-1.0.1.11-win-arm64.zip
```

### Docker

必须在最初安装该 Compose 栈的宿主环境运行，不要进入业务容器执行：

```bash
akn info
akn status
sha256sum ./AKStream.Next-1.0.1.11-docker-linux-arm64.tar.gz
akn upgrade ./AKStream.Next-1.0.1.11-docker-linux-arm64.tar.gz
```

正式客户包中的 `akn update` 不是事务升级入口。Docker 正式版本使用 `akn upgrade`，因为它会保存 Compose、配置和数据库备份，并在新容器不健康时恢复旧镜像与数据库。

### 老版本没有 `akn upgrade`

不要手工覆盖安装目录。解压新包后，用**新包内管理器**读取原始归档并升级当前安装：

```bash
 # Linux
sudo ./Deploy/linux/akstream-next.sh upgrade /absolute/path/AKStream.Next-1.0.1.11-linux-arm64.tar.gz

 # macOS
sudo ./Deploy/macos/akstream-next.sh upgrade /absolute/path/AKStream.Next-1.0.1.11-osx-arm64.tar.gz

 # Docker；--root 必须是当前部署根
./Deploy/docker/akstream-next.sh upgrade /absolute/path/AKStream.Next-1.0.1.11-docker-linux-arm64.tar.gz --root /absolute/path/to/current-deployment
```

Windows 在新包目录的管理员 PowerShell 中运行：

```powershell
.\Deploy\windows\akstream-next.ps1 upgrade C:\Packages\AKStream.Next-1.0.1.11-win-arm64.zip
```

升级成功后，全局 `akn` 会被新版本受控管理器更新，后续继续使用短命令。

## 使用系统升级页面

页面入口位于“系统管理 → 系统升级”。查看页面需要 `system.upgrade.view`；上传、确认和开始升级需要 `system.upgrade.manage`，该权限还依赖系统查看、升级查看和生命周期管理能力。

### 第一步：上传并预检

1. 只选择一个未经改名或重新打包的正式发布包。
2. 把文件拖入上传区，或者点击上传区选择文件。
3. 页面先检查扩展名、单文件数量和 8 GB 上限，但这只是即时提示。
4. 点击“上传并验证安装包”。服务端以原始请求体流式写入临时文件，同时计算 SHA-256；不会把整个包放入浏览器或服务端托管内存。
5. 等待记录显示“已预检”。预检不停止服务，也不会自动开始升级。

如果入口前还有 Nginx、网关、WAF 或负载均衡，它们的请求体大小和超时也必须支持大包上传。应用只把本次 Kestrel 上传请求提高到 8 GB；上游返回 413 时应修正代理限制，不能拆包或绕过保护检查。

### 第二步：核对并执行

1. 核对当前版本、目标版本、RID、包大小和完整 SHA-256。
2. 确认状态为 `Prepared`、阶段为 `validated`，且没有另一项 `Queued` 或 `Running` 升级。
3. 输入区分大小写的固定文本 `UPGRADE`。
4. 点击“开始升级”。服务端只使用已保存记录中的目标版本和固定路径，浏览器不能在这一步替换归档或管理器。
5. 页面显示任务已进入 NodeAgent 队列后，不要再次提交。

### 第三步：等待重连和最终结果

页面空闲时每 8 秒刷新；升级执行或连接中断时每 2 秒重连。主服务停止后短暂出现“无法连接”属于预期，独立系统任务仍会继续执行。

```mermaid
flowchart LR
  A[上传正式包] --> B[核对并确认]
  B --> C[等待重新连接]
  C --> D[查看最终结果]
```

## 系统会检查什么

| 检查 | 页面上传 | `akn upgrade` | 失败时是否停服务 |
|---|---|---|---|
| 文件名、扩展名和唯一产品根目录 | 是 | 是 | 否，预检即停止 |
| 四段版本等于或高于当前版本 | 是 | 是 | 否 |
| 操作系统和 CPU RID 匹配 | 是 | 是 | 否 |
| 空包、声明大小和实际大小一致 | 是 | 本地文件检查 | 否 |
| 最大归档 8 GB、最大展开 16 GB、最多 200,000 条目 | 是 | 平台管理器执行安全归档检查 | 否 |
| 绝对路径、`..`、空路径段、符号链接、硬链接和特殊文件 | 拒绝 | 拒绝 | 否 |
| `VERSION` 与包名版本一致 | 是 | 是 | 否 |
| 主服务、NodeAgent 和平台管理器存在 | 是 | 是 | 否 |
| 页面权限、`UPGRADE` 确认、Agent 15 秒内在线 | 是 | 不适用 | 否 |
| 同一实例不并发执行两次升级 | 是 | 锁目录保证 | 否 |
| FFmpeg 和安装所需运行环境仍可用 | 执行器检查 | 是 | 尽量在停机前检查 |

以页面或命令返回的预检和执行结果为准；不要自行更改任务文件。

## 理解升级状态

```mermaid
stateDiagram-v2
  [*] --> Prepared: 上传与预检通过
  Prepared --> Queued: 输入 UPGRADE
  Queued --> Running: 独立任务写入状态
  Running --> Succeeded: 新版健康验收通过
  Running --> RolledBack: 新版失败且旧版恢复成功
  Running --> RollbackFailed: 新版失败且旧版也未恢复
  Queued --> Failed: 调度或包装器启动失败
  Running --> Failed: 管理器异常且没有终态
  Succeeded --> [*]
  RolledBack --> [*]
  RollbackFailed --> [*]
  Failed --> [*]
```

| 状态 | 页面含义 | 下一步 |
|---|---|---|
| `Prepared` | 包已保存并通过深度预检，尚未中断业务 | 核对 SHA-256、RID 和版本，输入 `UPGRADE` |
| `Queued` | 生命周期操作已创建，等待 NodeAgent 领取 | 确认 Agent 在线；不要重复提交 |
| `Running` | 独立任务已启动，正在备份、安装、验收或回滚 | 保持主机在线，查看 `phase` 和任务日志 |
| `Succeeded` | 新版已安装，主服务和 NodeAgent 通过健康验收 | 执行升级后验收并进入观察期 |
| `RolledBack` | 新版失败，上一版已自动恢复 | 保留事务目录，分析新版失败原因后重新发布 |
| `RollbackFailed` | 新版和自动恢复都未通过 | 立即停止重复操作，保留现场并按事务备份人工恢复 |
| `Failed` | 调度、包装器或管理器在形成回滚终态前失败 | 根据 `phase`、`error` 和 `log_path` 定位 |

常见阶段包括 `validated`、`agent-queue`、`manager-start`、`backup`、`install`、`rollback`、`complete`、`upgrade-schedule`、`upgrade-launch` 和 `manager-failed`。平台管理器可以增加更具体阶段；判断成功或回滚必须以终态 `status` 为准，不能只看阶段文字。

## 备份、切换和回滚怎样工作

```mermaid
flowchart LR
  A[上传正式包] --> B[核对并确认]
  B --> C[等待重新连接]
  C --> D[查看最终结果]
```

| 平台 | 主要备份和回滚点 | 成功判定 |
|---|---|---|
| Linux | Config、安装目录上一版、受管 systemd/akn/Nginx 文件和事务状态；失败时恢复旧目录与系统文件 | 主服务 health、NodeAgent 和安装后验收通过 |
| macOS | Config、AKStream.Next/NodeAgent/ZLMediaKit/Tools/Deploy 组件备份、LaunchDaemon 与管理命令 | 主服务 health、NodeAgent 和安装后验收通过；一次性 launchd 作业不 KeepAlive |
| Windows | Config、工具目录、旧安装目录、服务定义与事务状态 | Windows 服务、health、NodeAgent 和安装后验收通过 |
| Docker | Config、Compose、旧管理器、旧镜像和一致的 MySQL 逻辑备份 | 新主容器 health、NodeAgent 在线；失败时恢复旧 Compose、镜像和数据库 |

升级包不会用包内 Config 覆盖当前正式配置，也不会主动覆盖录像目录。程序回滚能否安全读取升级期间产生的数据仍取决于数据库和配置向后兼容性；存在不可逆迁移时，必须按版本说明执行完整备份恢复。

## 查找记录和日志

| 平台 | 页面上传/状态根 | 独立任务日志与事务备份 |
|---|---|---|
| Linux | `/var/lib/akstream-next-agent/upgrades/{packages,records,runtime}` | `/var/lib/akstream-next-agent/upgrades/jobs/<升级ID>/upgrade.log`；CLI 事务在 `/opt/.akstream-next-upgrades/transactions/` |
| macOS | `/Library/Application Support/AKStream.Next/Data/Upgrades/` | `jobs/<升级ID>/upgrade.log` 与 `transactions/` |
| Windows | `%ProgramData%\AKStream.Next\Data\Upgrades\` | `jobs\<升级ID>\upgrade.log` 与 `transactions\` |
| Docker | 页面状态映射到 `<部署根>/Data/Upgrades/` | `jobs/<升级ID>/upgrade.log`；事务和数据库备份在 `<部署根>/Updates/transactions/` |

Linux 页面任务由 transient unit 执行，可结合升级 ID 检查：

```bash
sudo systemctl status akstream-next-upgrade-<32位升级ID>.service --no-pager -l
sudo journalctl -u akstream-next-upgrade-<32位升级ID>.service --no-pager
sudo tail -n 200 /var/lib/akstream-next-agent/upgrades/jobs/<32位升级ID>/upgrade.log
```

CLI 会直接在终端显示包、目标版本、SHA-256 和事务目录。无论页面还是 CLI，`RolledBack` 或 `RollbackFailed` 后都不要先删除事务目录；它是定位失败和人工恢复的权威证据。

## 常见失败怎么处理

| 现象或信息 | 常见原因 | 正确处理 |
|---|---|---|
| 页面上传返回 413 或连接被代理提前关闭 | Nginx/WAF/网关请求体或超时小于包大小 | 调整受控上传路由限制后重新上传；不要拆包或改扩展名 |
| “文件名必须是四段版本-平台-架构” | 包被改名、版本不是四段或扩展名错误 | 重新获取并保留官方原始文件名 |
| 同版预检通过但确认时提示重新上传 | 旧版维护台确认条件不同 | 核对是否已安装目标构建，需要同版修复时用本机命令 |
| “平台为 X，当前要求 Y” | OS/CPU/RID 不匹配 | 下载当前实例对应包，不能依赖模拟层 |
| 长期停在 `agent-queue` | NodeAgent 离线、控制 WebSocket 中断或操作未领取 | 查看 Agent 状态和日志；不要直接让主服务自我退出 |
| 30 秒内没有运行状态文件 | systemd-run/launchd/计划任务/runner 未启动，或包装器解析失败 | 查看 NodeAgent 与系统任务日志；Windows 同时检查 SYSTEM 计划任务 |
| 页面升级时短暂无法访问 | 主服务正在被替换和重启 | 保持页面打开等待自动重连；不要刷新后重复开始 |
| `RolledBack` | 新版安装或健康验收失败，旧版已恢复 | 继续使用旧版，保留诊断目录，修复新版后发布更高版本 |
| `RollbackFailed` | 旧版、配置、数据库或宿主环境也无法恢复健康 | 停止自动操作，保留现场，按事务备份和灾难恢复 Runbook 处理 |
| 提示升级锁已存在 | 另一任务正在执行，或上次异常留下锁目录 | 先确认没有升级进程/系统任务；只有确认无人执行后才人工处理锁 |
| 提示 FFmpeg 不可用 | 当前正式安装依赖的 FFmpeg 路径丢失 | 在停服务前恢复同架构可执行 FFmpeg，再重试 |

## 升级后验收

升级工具的健康通过只是第一层。继续按[生产上线验收](https://github.com/chatop2020/AKStream.Next/wiki/zh-CN--deployment--verify)执行：

1. `akn info` 显示目标四段版本、RID、安装目录和配置目录正确。
2. `akn status` 显示主服务、NodeAgent 和 `/health` 正常。
3. readiness 中数据库、MediaServer、存储、授权和后台任务没有阻断项。
4. 查看配置版本和来源，确认没有待重启或路径漂移。
5. 验证一条真实设备实时流、一次停止与资源释放。
6. 验证新录像文件产生、索引查询、Range 播放或下载。
7. 使用 GB28181/ONVIF/RTSP/RTC 的现场必需路径做最小回归。
8. 观察错误率、数据库超时、协议命令超时、磁盘和进程资源。
9. 在观察期结束前保留原包、上一版本和事务目录。

有多个独立部署时，先在一套部署验证再分批扩大；不要同时中断所有业务。已有直播、录像、RTP 或 RTC 会话不保证无损跨版本迁移。

## 完成标准

- 使用与目标平台和架构一致的正式完整包，版本不得低于当前版本。
- 包外 SHA-256、包内版本、保护清单和核心文件哈希均已核对。
- 升级状态为 `Succeeded`，或者失败时明确为 `RolledBack` 且旧版关键业务恢复。
- 主服务、NodeAgent、数据库、MediaServer、录像和必需协议路径通过验收。
- 升级日志、事务目录、操作者、时间、目标版本和观察结论已归档。
- `RollbackFailed`、未知状态或长期 `Running` 不能作为完成。

CLI 参数的其他含义见[服务管理命令](https://github.com/chatop2020/AKStream.Next/wiki/zh-CN--deployment--commands)；一致性备份和灾难恢复边界见[备份、恢复、升级与回滚](https://github.com/chatop2020/AKStream.Next/wiki/zh-CN--operations--backup-upgrade)。

## 网页与命令行升级

若网页显示等待执行，请先点击“核对升级结果”。NodeAgent 尚未领取的本机任务可以点击“撤回升级”。官网下载或校验阶段可点“取消下载”。进入备份、切换、重启或回滚阶段后请等待，不要强行结束进程或清除锁。HA 批次用批次页面的停止入口。

本机通过 akn upgrade 完成安装后，服务恢复时会核对本次任务启动以后的成功事务。平台、版本、安装包 SHA-256 匹配时显示升级成功。另一份同版本重编包或更高版本成功安装时，本机旧请求显示“已由其他包完成”，不再占用升级入口。同版本号本身不能证明成功。回滚和未取得回执的任务不会被标记为成功。
