# 一主多备：从填写页面到自动接管

适用 1.0.0.193 及之后版本。入口是 **系统管理 → 高可用与主备**。这里的“一主多备”指所有成员进程在线，但同一业务组仅当前有效主拉流、录像、处理协议和执行 AI，备用等待接管。

初次配置时先保持“启用一主多备自动接管”未勾选。完成共享依赖、独立成员、端口和隔离保护后，再按本页顺序启用。保存配置不会立即改变当前运行角色，页面显示“已保存，重启后生效”属于正常状态。

先看 [主备端口与 VIP 规划](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--guides--deployment--ha-network)。已有单机的原实例 ID、媒体 ID 和录像引用应保留，不能为了套用示例批量改名。以下地址均为文档示例，不是可直接访问的服务。

正在排查故障时，可直接看[主备总览截图和原因码对照表](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--guides--operations--ha-readiness)。已有服务需要升级时，先读主备成员维护。

## VIP 与流量入口

在首次配置第 2 步或系统管理的高可用与主备页面选择入口。已有部署默认保持现状，升级和选主不会自动修改系统配置。etcd 或 Consul 负责选主，流量入口单独部署。

打开页面时会检测本机 Keepalived 服务。未安装、未运行或当前环境不支持自动配置时，填写本成员固定 API 地址后复制完整探测地址交给运维。服务启动后点击“重新检测”。在系统管理的运行总览中，节点与维护状态表把当前主节点置顶。在线心跳不代表主资格。

- **本机 Keepalived**。适用于标准 Linux systemd 安装。先由运维在每台候选机器准备 Keepalived、网卡、对端、VRID 和同一 VIP。预检仅识别 `/etc/keepalived/keepalived.conf` 或它引用的 `conf.d/*.conf` 下只含目标 VIP 的唯一标准实例。已有检查保留。选择本机模式后，首次安装在第 10 步核对文件、VIP 及探测地址并确认。已安装的主节点用超级管理员登录后确认保存。备用成员不能普通登录，可在目标机器执行 `sudo akn keepalived`，核对信息后输入 `APPLY`。该命令只设置本机就绪检查，不修改应用配置。
- **远程 Keepalived / LVS**。在各成员复制 `GET /api/v2/ha/ready` 的完整直连 URL 交给运维。远程入口分别请求每个固定地址，HTTP 200 才转发，503、其他状态、超时或连接失败均摘除。不能用 VIP 自己作为探测目标。远程主机持有 VIP 时，本机不需要绑定该地址。运维须分别配置 Web、SIP 和媒体转发。
- **保持现状**。不修改 Keepalived。切换架构前，由运维协调撤销旧的 VIP 和检查规则，以免两套入口争用同一地址。

本机检查每 2 秒读取回环地址的就绪接口。必须启用 HA、组和成员相符、主资格有效且业务就绪。失败一次退出持有资格，连续两次成功恢复资格。直接 HTTPS 须在回环地址通过证书验证。配置更新立即生效，可能触发 VIP 切换。变更前自动备份到 `/etc/keepalived/.akstream-backups`，校验后再 reload。使用 Ansible 时同步受管实例和新增脚本，避免下次部署覆盖。详见[入口与端口规划](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--guides--deployment--ha-network)。

成员租约过期后，已知成员显示离线。离线表示没有有效成员租约，主机可能仍在运行。看不到成员名单时先查协调读取权限。旧版本未登记的非初始化成员需要在新版上线一次。

## 逐台更新 HA 成员

适用于每台 Linux 主机一套标准 `akstream-next.service` 和 `akstream-next-agent.service`。先备份程序、配置和密钥，核对安装包版本、架构与 SHA-256。升级保留原有组、成员、共享业务库与录像目录。不要删除安装锁、清库或重建组。

- **只有一台主机**时安排停机窗口。直播与录制会中断。保留参选资格，无需进入维护或关闭 HA。升级后核对本机 `/api/v2/ha/ready` 返回 200、Agent 在线、版本正确，再添加备用。
- **从 190 或旧版 191 更新**时，旧网页可能允许上传后才拒绝执行。请把新包放在安装目录以外，在目标服务器执行 `cd / && sudo akn upgrade /tmp/AKStream.Next-1.0.0.193-linux-x64.tar.gz`，按实际目录和架构替换路径。同版本重打的包名相同，以新校验值为准。
- **后续网页升级**时，从主节点“系统管理 → 系统升级”上传更高版本并预检，输入 `UPGRADE` 确认。只升级本次操作的成员。主资格或任期改变时重新核对，不能重复提交。切主后 VIP 可能显示新主的本机记录，请在运行总览核对原成员。
- **已有多个成员**时，先将备用置于维护，在备用机用本机命令更新，确认稳定后恢复参选。核实可接管后再升级主成员，逐台完成。正常待命或维护的成员不要求启动媒体。主成员必须通过业务就绪和 Agent 在线检查。自定义部署、同机多实例、容器等仍按各自服务管理方式维护。

## 用加密加入包添加备用节点

主、备均使用 1.0.0.193。旧版 190 加入包仍可导入，但需要手填连接等配置。若要全新搭建，先停用旧成员与自动拉起，第一台选“初始化一个新的 HA 业务组”，建议用新组 ID 和独立业务库。确认旧组已停用后才考虑同名重建。等第一台就绪再准备其他成员。

### 在当前主节点导出

1. 超级管理员登录当前主节点，在 **系统管理 → 高可用与主备 → 添加备用节点** 操作。先保存并按需重启，使用已生效的配置。普通配置账号和 API Token 不能导出密钥。
2. 填写备用实例 ID（如 `video-node2`）和备用机的固定 IP（如 `192.0.2.12`）。只填 IP 会沿用当前端口。使用其他端口或 HTTPS 时填写完整地址。不能使用 VIP 或与主节点相同的直连地址。
3. 设置 6 至 128 个字符的传输口令，可用纯数字，无字符组合要求。核对目标后确认并导出 `.akha`。包内有同组密钥、共享业务库和外部向量服务的连接凭据。短口令容易被猜出。通过 HTTPS 或受保护的管理通道操作，分开传递口令和文件，24 小时内导入，用后删除。到期只限制向导导入。

![主节点导出界面，使用示例成员 ID 和地址](https://raw.githubusercontent.com/wiki/chatop2020/AKStream.Next/SKILL/akstream-next-integration/references/media/docs-media/first-run/v191-export-join.png)

### 在备用机导入和选组

1. 直接访问备用机，验证这台机器的安装码。第 2 步选择“加入已有业务组 / 重装成员”。有加入包时可直接选文件，输入传输口令，点击“导入加入包”。
2. 需要先找组时，填下方 etcd 或 Consul 地址、键前缀和认证，再点“查询可加入的业务组”。查看主节点、初始化成员、稳定媒体 ID、在线和维护状态，点“选择此组”。选组仅填入组身份，还需导入匹配的加入包。只查看指定前缀，不扫描网段。前缀列表权限不足时，可直接导入并检查单组。
3. 核对实例 ID、直连地址、业务入口、VIP 和协调地址。按本机环境补齐所需的协调账号、认证、证书与外部隔离配置，点击“检查协调连接与业务组身份”。若提示同名成员在线，先核对是否重复安装，重装必须先停旧进程并等待租约失效。
4. 第 3 步点“测试数据库”。原连接和密码已带入。改为手填后须重新输入密码。SQLite 需指定本机可访问的共享文件。第 4 至 7 步核对性能、功能模块、媒体端口及本机路径。成员 Web 端口取自备用机直连地址。宿主调优需在本机勾选。
5. 第 8 步核对向量库连接、Schema、查询方式和录像缓存策略。MinIO、RustFS、S3 的当前目标和凭据从共享库只读获取。加入不会清表、创建管理员、复制录像或迁移本地向量。第 9 步核对 HTTPS 入口、域名和续签参数。已有证书请选择本机证书及私钥，自动签发需本机确认条款。协调认证、AI 和地图密钥、硬件与授权按本机准备。
6. 导入后按页面显示的截止时间完成第 10 步。临时凭据最多有效两小时，不能晚于加入包失效时间。刷新页面或重启安装服务后需要重新导入。最终确认时系统自动在本机独立目录保存同组密钥，不覆盖原密钥。备用启动后拒绝普通登录属于正常状态。回到主节点的运行总览核对成员。

![查询可加入的业务组与导入加入包，示例数据](https://raw.githubusercontent.com/wiki/chatop2020/AKStream.Next/SKILL/akstream-next-integration/references/media/docs-media/first-run/v191-join-group.png)

**旧文件有什么用**。高级离线模板只给运维合并配置使用，不包含同组密钥。不能把模板 JSON 改名导入。已有同组原始 `auth-keys.json` 且已放在备用服务器上时，展开高级选项，填目录或完整文件路径均可。该路径指向备用服务器，不能填浏览器电脑或主服务器上的路径。密钥不匹配时请核对组名并由该组当前主节点重新导出。

**外部隔离服务怎么填**。原生 Linux 已通过 systemd 进程监管且未采用外部隔离时，地址和 Token 都留空。使用外部服务时，由运维提供能确认旧主已停止的 HTTPS 接口与专用令牌。不能使用 etcd 地址、Keepalived、VIP、登录密码或安装码代替。

## 进入维护和恢复参选

超级管理员在当前主节点打开 **系统管理 → 运行总览 → 高可用与主备**。选择目标成员，点“进入维护”并确认。维护状态存放在协调服务的本组 `maintenance/<成员 ID>` 下，不随成员租约到期或重启消失。成员仍保留组身份、配置、密钥和数据。旧程序不支持维护标记，请先更新所有候选成员。

![运行总览的成员维护操作，示例中唯一备用已暂停](https://raw.githubusercontent.com/wiki/chatop2020/AKStream.Next/SKILL/akstream-next-integration/references/media/docs-media/first-run/v190-maintenance.png)

- 备用进入维护后不再参选。仅有一台备用时，维护期间没有其他成员接替故障主机。
- 主节点进入维护会停止本机业务并触发交接，要求存在其他支持维护且可参选的在线成员。请先在维护窗口确认备用依赖可用，预计会有业务中断。等待新主就绪后从统一入口重新登录，核对原成员是否已由服务管理器拉起。
- 结束维护时，在当前主节点对该成员点“恢复参选”。成员离线时仍需启动本机服务。恢复不会抢占有效主节点。若请求超时或任期已变，请从当前主节点刷新核对，不要连续提交。

## 从备用机 WebUI 办理本机授权、升级或退组

主、备两端都需要 1.0.0.193 或更高版本。191、192 的备用机没有这个入口，第一次请在目标机器用本机命令升级。日常办理授权时备用仍可参选。不要用业务 VIP 打开备用机。

1. 超级管理员在当前主节点打开 **系统管理 → 运行总览 → 高可用与主备**，在对应的在线备用成员旁点 **获取并复制维护码**。核对成员 ID 和固定地址，点 **打开备用机 WebUI**。如果浏览器禁止复制，手工复制遮盖框中的一次性码。使用 HTTPS 或隔离管理网络，切勿把维护码放进网址或日志。
2. 也可直接打开备用机的固定地址，例如 `http://192.0.2.12:5800/`。粘贴维护码，在 3 分钟内兑换一次。会话有效期为 15 分钟，刷新、重启、交接或切换维护状态后请重新取码。业务账号、普通 API Token 不能代替维护码。主节点或协调服务不可用时，先恢复主资格和协调连接。
3. 在 **本机授权** 查看额度和功能。每台机器单独办理。点击 **获取并复制本机请求码**，交给授权方为这台备用机签发，粘贴返回的授权码或选择 `.aklic` 文件，再点 **导入本机授权**。核对版本、功能和有效期。切勿用主机的请求码代办备用机。办理授权保持原参选状态。
4. 在 **参数与影响** 查看本机数据库类型、录像目录、性能、租约和端口。点 **查看修改影响** 核对影响和修改入口。这里不能单独改共享库、录像存储、性能或选举身份。**流量入口** 提供本机 VIP 和探测信息。若通过 VIP 进入备用机，请排查转发规则，备用机的 `/api/v2/ha/ready` 应返回 503。
5. 升级、应用本机 Keepalived 检查和退组需要先在主节点对该成员点 **进入维护**，再重新取码。仅有一个备用时，维护期间主机出故障将无人接替。在 **流量入口** 预览并确认后才应用本机检查。在 **升级与退组** 上传高于本机版本的正式 Linux 对应架构包，核对版本、平台和摘要，输入 `UPGRADE` 后确认。仅标准 Linux systemd 安装支持此网页升级。重启后仍保持维护，请重新取码核对版本，再从主节点恢复参选。
6. **彻底退出业务组** 仅用于改作独立机器。先确认另一台主节点就绪且 VIP 已移走，勾选独立部署确认并输入本成员完整 ID。确认后原组保留共享数据，该成员不能直接恢复参选。刷新本机固定地址进入首次配置，设置新身份、新库及新的独立录像目录。原录像文件保留，不会自动搬迁或导入新库。仅升级或临时停机请勿退组。

## 在运行总览查看主备

登录业务入口，打开 **系统管理 → 运行总览 → 高可用与主备**。运行中已开启 HA 且有系统配置查看权限时才显示。查看本机角色、业务就绪和写入资格，再看协调服务读取结果、主节点与持有租约的成员。展开可查看直连地址、任期、租约到期时间和各协调地址。每 20 秒刷新，依赖采样缓存 15 秒。读取失败时成员数未知。备用成员持有租约并不能证明它能完整接管。

VIP 显示媒体对外地址与本机网卡的比对结果。Keepalived 显示本机 Linux systemd 的服务状态。外部负载均衡可在其他主机持有 VIP。请从终端验证实际连通性，流量准入仍以 `/api/v2/ha/ready` 为准。

### 已显示业务就绪，为什么还有“录像智能检索未授权”提示

从 1.0.0.190 开始，如果当前成员未获得录像智能检索授权，系统保留配置与规则，暂停检索、取帧推理和索引。此时不会为这项功能预热模型或探测运行中的向量空间。即使已配置外部 pgvector 或 Qdrant，也不会仅因检索未授权而反复退出。已授权的基础录像、直播和设备接入仍按各自条件运行。

在 **系统管理 → 运行总览 → 高可用与主备** 查看具体提醒。需要检索时，请为相应成员导入包含“录像智能检索”的授权，并检查模型、算力和向量服务。授权生效后系统会重新检查这些依赖。首次安装仍会校验填写的外部连接。运维分流只看 `/api/v2/ha/ready` 的 HTTP 状态。主资格丢失、共享存储或媒体异常、授权服务异常等故障仍会阻止接管。

## 主机重启多久接管，恢复后会切回吗

只有一台应用成员时没有备用可接管。etcd 的三个服务地址也只负责协调，不能代替应用备机。

向导默认租约 15 秒，每 3 秒续租和检查，隔离清理时限 5 秒。使用 etcd 和原生 Linux 进程监管时，备机从首次读到最后一笔有效主资格确认起计算 20 秒保护窗口。旧租约仍有效就不能接管。任何新续租都需要重新计时，接管时再核对主身份与续租记录。

在已运行的健康备机及时看到最后一次确认的情况下，从停止续租到取得主资格可按约 20～23 秒估算。备机刚启动、漏看续租、运行旧版本或协调服务异常时可能更久。Consul 与外部隔离服务按各自机制判断。应用恢复、设备重连和 VIP 健康检查另计，录像仍可能出现空档。

升级前请确认各成员对本组协调键前缀有读写权限。使用按键授权的 etcd 时需覆盖 `last-grant`。主节点在原有续租事务内更新这一个固定键，默认约每 3 秒写一次，不创建额外租约。请按协调集群的既有策略管理版本历史。

新主已经接任后，原主恢复会作为备用等待，不主动抢回。如果仍未选出新主，恢复的原主也可参与竞争。初始化成员 ID 只用于首次建组。Keepalived 单独控制 VIP，应用节点直接漂移时应跟踪本机 `/api/v2/ha/ready`，只有返回 200 的节点应承接流量。

## 同名组怎么处理

第 2 步填写业务组 ID 并检查协调服务。新建组的初始化成员 ID 跟随上方实例 ID。已有组保留初始化成员 ID，主备切换不改变它。

- **保留原业务**时选“加入已有组，保留数据”。向导填入原初始化成员和稳定媒体服务 ID。准备原组密钥目录并连接原共享库。新增成员使用独立实例 ID。重装同名成员要先停止旧进程，等待租约到期再检查。
- **另建独立业务**时选“换组名新建”，同时使用独立业务库。
- **放弃已停用的 etcd 组并复用组名**时，先在所有旧机器停用服务和自动重启。核对业务组 ID、成员记录、活跃租约、主节点及最近主节点。已过期的租约记录可能消失，零条记录不能证明原机器已停用。仅新建模式、无有效租约且记录可核对时，才提供“删除旧组并同名新建”。勾选已停用所有旧成员，输入完整组 ID，确认后立即清理旧组身份、成员记录和接管历史。该操作独立于第 10 步，退出向导也不会还原。原库、录像和其他组不受影响。5 分钟超时或记录变化须重新检查。同名组随新服务初始化建立。Consul 和已启用 HA 的重新配置不提供此删除操作。

## 1. 先准备这些信息

| 信息 | 向谁取得、要确认什么 |
| --- | --- |
| 两个或更多同版 AKStream.Next 成员 | 每个实例独立程序、Config、数据、录像暂存、服务和 Agent 身份；每成员只托管一个 MediaServer |
| 共享业务数据库入口 | 由数据库团队提供可用入口和业务账号；应用不安装数据库、不管理数据库选主或复制 |
| 共享 S3 目标 | 使用已验证的 MinIO、RustFS 等；每成员仍须有本地可写落盘目录 |
| etcd 或 Consul | 使用运维提供的同一个协调集群；取得客户端地址、认证、CA/客户端证书及允许使用的键范围 |
| 同组业务安全材料 | 经安全渠道一致下发，用于读取共享业务配置与认证数据；不要复制整个安装目录、Agent 身份或设备绑定授权来代替准备 |
| 向量服务部署方式 | 选择高可用向量服务时，各成员连接同一稳定服务与集合前缀；选择轻量本机或本机 Qdrant 时，索引按成员独立保存，不随接管迁移。不能共开同一本地目录 |
| 模型与运行库 | 每候选成员准备规则所用模型、合法授权和本机实际后端；不同硬件单独设置资源映射和验收 |
| 隔离条件 | 经过核验的 Linux systemd 进程组清理，或运维提供的可信外部隔离接口 |
| 对外入口 | LVS/VIP 由运维配置；先规划 HTTP、SIP、RTP、RTSP、ICE/TURN，而不只规划 5800 |

**不要把备用以普通单机模式连接到正在使用的共享业务库来做首次安装。** 备用可在首次配置时选“加入已有业务组”，或按第 7 节导出覆盖层并离线准备。备用正常不进入普通业务登录，也不会靠登录会话更新数据库。

## 2. 一个跨机器例子

| 项目 | 原业务成员 A | 备用 B |
| --- | --- | --- |
| 机器地址 | 192.0.2.11 | 192.0.2.12 |
| 本成员实例 ID（NodeId） | akstream-next-local，沿用原值 | akstream-next-backup-1，独立新值 |
| 业务 ClusterId | default，沿用原值 | default |
| 业务组 ID（GroupId） | akstream-next-ha | akstream-next-ha |
| 初始化成员 ID（BootstrapNodeId） | akstream-next-local | akstream-next-local |
| 稳定媒体服务 ID（ServiceMediaServerId） | akstream-next-local-zlm，沿用原业务媒体 ID | akstream-next-local-zlm |
| 本机 MediaServer 原生 ID | akstream-next-local-zlm | akstream-next-backup-1-zlm，必须独立 |
| 本成员内部 API | http://192.0.2.11:5800 | http://192.0.2.12:5800 |
| 对外 VIP | 192.0.2.100 | 192.0.2.100 |
| Web 公共地址 | https://video.example.com | https://video.example.com |
| 协调服务类型和地址 | 同一组 etcd 地址或同一 Consul 集群 | 与 A 一致 |
| 本地录像目录 | 本机已绑定的受管目录 | B 自己已绑定的目录，不能直接照抄 A 的磁盘身份 |

稳定媒体服务 ID 是业务组的共同身份；原生媒体 ID 是每个 MediaServer 进程自己的身份，二者不能混填。HA 开启后的业务引用保持稳定，不需要改写原通道或历史录像。

同机部署可使用不同 API 端口，例如 A 5800、B 15800，但还必须处理媒体、SIP、RTP、ICE 和 TURN 的冲突。两进程运行在同一宿主，不提供宿主断电或硬盘故障容灾。详见 [同机端口方案](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--guides--deployment--ha-network#同机双实例怎么配置)。

## 3. 页面第一组字段逐项填

| 页面字段 | 配置键（AkStream.Ha 下） | 填写方法 | 各成员关系 |
| --- | --- | --- | --- |
| 启用一主多备自动接管 | Enabled | 准备阶段不勾选；完成下面检查后才启用并受控重启 | 最终同组都启用；不能把一个在线成员单独改成普通单机 |
| 业务组 ID | GroupId | 自定义稳定名称，例如 akstream-next-ha；不按每台机器取不同组名 | 相同 |
| 初始化成员 ID | BootstrapNodeId | 填原业务实例的 NodeId；在原成员上可从“本成员”卡片读取 | 相同；不是“当前谁是主” |
| 稳定媒体服务 ID | ServiceMediaServerId | 填原业务 MediaServer ID；沿用原值，不能用备用原生 ID 替换 | 相同 |
| 本成员内部 API 地址 | InternalApiBaseUrl | 填该成员直接可达的 API 根地址，包含协议和实际端口；不要带路径、账号、查询参数 | 不同；不填 VIP，不填 MediaServer API |
| 对外 VIP 地址 | PublicAddress | 填设备/浏览器能到达的共享 IPv4，例如 192.0.2.100；不带 http、端口或路径 | 相同；可以在 LVS 尚未准备时留空 |
| 当前实例身份 | NodeId、ClusterId，只读展示 | 来源于本成员安装配置；备用须在离线部署配置中设置独立 NodeId | NodeId 独立，业务 ClusterId 相同 |

“初始化成员”只控制首次建组，不表示故障时只能它当主。原主恢复后不抢占当前健康主节点。已运行 HA 时，页面锁定启用状态、组、初始化成员、稳定媒体及仲裁身份；换组或退出按整组维护流程做。

Web 公共地址不在 HA 表单中。请到 HTTPS/证书或全局参数中设置 AkStream.Http.PublicBaseUrl，例如 https://video.example.com；它和“对外 VIP 地址”用途不同，详见端口指南。

## 4. 协调服务怎么填

只选一种。etcd 与 Consul 不能在同一业务组混用；所有地址须属于同一个协调集群。

| 页面字段 | 填写方法 |
| --- | --- |
| 协调服务类型 (Coordination.Provider) | 运维提供 etcd 就选 etcd，提供 Consul 就选 Consul |
| 协调键前缀 (Coordination.KeyPrefix) | 默认 /akstream-next/ha；同组一致；不同业务环境采用明确的独立范围，不随意清空在用键 |
| 服务地址 (Coordination.Endpoints) | 每行一个客户端 API 根地址，最多 16 个，不带控制台路径、账号或桶名 |
| 允许内网 HTTP 协调地址 (Coordination.AllowInsecureHttp) | 正式优先 HTTPS；运维明确提供非回环 HTTP 时才勾选。这个开关不会给服务自动加 TLS |
| etcd 用户名、登录密码 (Coordination.Username / Coordination.Password) | 使用运维提供的 etcd 账号；不是 AKStream.Next 管理员账号 |
| 协调服务 Token (Coordination.Token) | 使用运维提供的该协调服务 Token。不要把平台 API Token、S3 密钥填到这里 |
| etcd 集群 ID (Coordination.EtcdClusterId) | 可选固定约束；由运维确认，没有准确值时不要猜填 |
| Consul 数据中心、节点 (Coordination.ConsulDatacenter / Coordination.ConsulNode) | 有指定数据中心或会话所属节点要求时填写，必须与协调服务实际配置匹配 |
| 客户端证书路径 (Coordination.CertificatePath) | 本成员服务器上的 PFX/P12 或 PEM 文件路径，不是操作员电脑上的路径 |
| 客户端私钥路径 (Coordination.CertificateKeyPath) | 使用 PEM 配套私钥时填写；PFX/P12 通常留空 |
| 客户端证书密码 (Coordination.CertificatePassword) | 有加密证书时填写 |
| 受信任 CA 路径 (Coordination.AuthorityCertificatePath) | 私有 CA 签发时填写本成员上的 PEM CA；证书名必须仍匹配所连接主机 |

常见 etcd 客户端 API 示例是 https://coord-a.example.com:2379，不是成员间的 peer 地址。Consul 常见客户端 HTTP/HTTPS 是 8500/8501；按实际服务配置填写，不使用内部 RPC 8300。端口不是类型识别依据，反向代理可能改用其他端口。可参考 [etcd 配置](https://etcd.io/docs/v3.6/op-guide/configuration/)、[etcd TLS](https://etcd.io/docs/v3.6/op-guide/security/) 和 [Consul 端口说明](https://docs.hashicorp.com/consul/docs/reference/architecture/ports)。

现有密码和 Token 不会回显。留空表示保留；勾选“清除现有值”才删除。导出备用模板不带这些秘密，需要通过安全渠道在备用补齐。不要把任何秘密放进地址、配置截图或工单。

“测试协调连接”需要先填写业务组 ID、协调类型及地址；认证和数据中心按实际配置填写，不要求先填完媒体和成员地址。它只读检查协调状态及该业务组范围的读取权限，不申请主资格、不创建选主租约，也不证明账号拥有全部运行权限。正式运行还需要该组键范围的读写、条件更新和租约/会话权限；让协调服务团队配置，随后做完整接管验收。

运行 HA 后，协调端点集合和 Consul 数据中心属于仲裁身份，专页、全局参数及原始配置入口都不能单独更换。需要改动时，先按整组维护流程停止业务，再一致更新各成员。认证材料、成员地址和租约参数仍按受控重启流程修改。

## 5. 租约、隔离与算力映射

首次部署建议保留默认时长，先跑通正常接管，再按网络与恢复时间调整。

| 字段 | 默认值 | 含义与填写建议 |
| --- | --- | --- |
| 租约有效期（LeaseSeconds） | 15 秒 | 主资格的有效窗口；不是承诺 15 秒内所有视频必恢复 |
| 续租间隔（RenewSeconds） | 3 秒 | 主向协调服务续期的频率 |
| 租约安全余量（SafetyMarginSeconds） | 3 秒 | 本机在远端租约完全到期前停止执行的余量 |
| 隔离清理时限（FenceGraceSeconds） | 5 秒 | 旧执行器及其托管子进程的有界清理时间 |
| 启动恢复超时（StartupTimeoutSeconds） | 180 秒 | 启动和核心依赖恢复等待时间 |
| 持续异常宽限（UnhealthyGraceSeconds） | 20 秒 | 核心服务持续不就绪达到该宽限才触发成员停止业务 |
| 协调请求超时（Coordination.RequestTimeoutSeconds） | 2 秒 | 单次协调请求预算，页面允许 1–5 秒 |
| 外部隔离服务地址（FencingEndpoint） | 空 | 非原生 Linux 或不能核验监督配置时，由运维提供可信 HTTPS 隔离服务 |
| 隔离服务 Token（FencingToken） | 空 | 隔离服务专用认证，与协调服务 Token 分开 |
| 本成员 AI 算力映射（AiResourceMap） | 空 | 同组资源标识与本成员实际资源不同时，每行填写 来源资源=本成员资源；资源相同可留空 |

页面会校验租约、续租、超时和安全余量是否相容；不要单独把租约调小来追求快速切换。Linux 原生成员须使用模板的受控进程组配置，确保主进程暂停或卡死时，旧 MediaServer 等执行器也能被清理。仅 API 失联、心跳超时或主进程退出都不能作为旧媒体已经隔离的证明。

外部隔离服务由运维实现，须定位旧执行器会话并确认整个部署单元停止后才确认成功；不能接一个总返回成功的占位接口。其接口要求见本页最后一节。

算力映射不下载模型、不安装运行库，也不替代本机验收。用 CPU 备用替代 NPU 主机时，必须显式准备并配置允许的资源，不会自动继承主机的 RKNN 可用结论。

协调服务本身应由运维保证可用性，避免与全部应用成员处于同一个故障域；两个 AKStream.Next 成员不会自动组成 etcd/Consul 仲裁集群。AiResourceMap 使用实际资源 ID，来源 ID 从原业务策略/资源清单读取，目标 ID 从本成员 GET /api/v2/ai/resources 获取，不把“NPU 核1”等展示名称直接当作 ID。

## 6. 先把共享录像与检索准备好

1. 按 [录像存储指南](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--guides--deployment--recording-storage) 配置并验证 S3，选择新录像目标；本地仍保留受管落盘目录。
2. 历史本地录像如需在原节点故障后继续播放，先显式迁移到 S3。仅更改默认目标不会搬历史文件。
3. 在 **录像智能检索 → 检索模型与服务设置 → 向量服务部署方式** 选择。本机 LocalDisk/ManagedLocal 允许应用 HA，但索引不随接管迁移。选择 External 后再选 Qdrant 或 Pgvector：前者填写稳定 HTTPS REST 地址，后者填写可写数据库入口/候选列表和既有 schema。同组成员保持提供方、数据库/schema、凭据和集合前缀一致；详见 [pgvector 配置](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--guides--video--intelligent-search#postgresql--pgvector-怎么配置)。服务复制与数据库故障提升仍由运维独立管理。
4. 仅在选择外部共享服务时，迁移已有本地向量索引由向量服务运维完成并保留模型空间和集合配置；**切换为 External 不会自动把本地向量数据搬到远端**。要查旧索引时先完成向量数据迁移和查询验证。
5. 在每候选成员准备所需模型、运行库、授权和资源策略；先分别做模型可用与查询验证，再参与接管。

录像 S3 和向量服务是两套依赖。把 MP4 放进 MinIO/RustFS 不会自动把 Qdrant 也放进去，更不能把 S3 URL 填成向量服务地址。

## 7. 保存原成员、导出并离线准备备用

在原业务成员页面按第 2 节填写，先检查配置、测试协调连接。确认端口、共享依赖和隔离服务准备好后，再设置启用并保存；当前运行角色仍不改变。

离线部署时展开“高级运维 · 导出无密钥配置模板”，填独立成员 ID、备用 API 监听端口及对应内部 API 地址。两处端口必须一致。下载文件是 **部署覆盖层**，只含必要 HA、身份与 API 部分，不是完整安装配置，不包含数据库密码、业务安全材料、协调秘密或完整媒体配置。目标成员的 AI 映射也需要重新配置。

在备用离线完成：

1. 准备同版完整程序及本成员独立 Config/数据/暂存/服务目录，尚不要运行普通首次安装向导去连接共享业务库。
2. 把覆盖层合并到备用完整配置，写入共享数据库入口；保留独立 NodeId、原生 MediaServer ID、端口和路径。
3. 安全下发同组业务安全材料，补齐本成员的协调认证、模型与运行库，配置完整 MediaServer INI 和本地受管盘。
4. 在该成员程序目录执行准备命令，Config 必须是本成员绝对路径：

    dotnet AKStream.Next.dll --prepare-ha-member --config-dir=/etc/akstream-members/b/Config

5. 准备命令不连接业务数据库或启动业务，会核验本机媒体配置与磁盘身份，写入安装完成标记并输出本成员服务名。已有磁盘身份不一致时先核对，不自动重新绑定。
6. 按命令输出的主服务名称和真实目录配置受控服务。Linux 的 Agent unit 使用独立名称，按附录例子把主服务前缀 akstream-next-ha- 改为 akstream-next-agent-ha-，保留成员后缀；Agent 配置中的管理目标仍是主服务名。修改标识后不能照抄旧服务名。
7. 先让原业务成员在维护窗口以 HA 配置重启，确认其 ready 返回 200，再启动备用。正常应是一个 Primary、其他 Standby，不能两个都 Primary。

保留各成员原有的 NodeId 和 Agent 身份。标准 Linux 安装按本页“逐台更新”操作。自定义服务名、同机多实例或容器部署使用各自独立目录和部署流程。

## 8. 页面与接口结果怎么理解

| 结果 | 正确含义 |
| --- | --- |
| 未保存修改 | 只是当前浏览器表单，未写入服务器 |
| 已保存，重启后生效 | 配置已落盘；当前进程还使用启动时 HA 参数，不会热切角色 |
| 单机运行 / 未启用 HA | 当前进程仍按普通单机运行；即便表单刚勾选启用，也需保存和受控重启 |
| Starting | 正在等待资格和初始化 |
| Standby | 在线待命，不承接业务；正常情况下登录和普通业务 API 返回 503 |
| Primary，但暂不承接 | 有主资格，核心恢复或就绪检查尚未完成；不要加进 LVS |
| Primary，可以承接业务 | 当前有效主且核心恢复完成，ready 应为 200 |
| Fenced | 当前执行资格已失效并停止业务，先查原因，不强行提升 |
| 配置被环境或启动参数覆盖 | 页面只读；从部署环境修改该覆盖来源 |
| 配置指纹冲突（409） | 其他操作已修改配置，重新读取再检查，不覆盖新值 |

探针不需要登录，不写用户会话：

    curl -i http://192.0.2.11:5800/api/v2/ha/status
    curl -i http://192.0.2.11:5800/api/v2/ha/ready

/api/v2/ha/live 或 /health 的 200 只表示进程存活。**LVS 必须按 /api/v2/ha/ready 的 200 选择业务成员**；备用、恢复中、依赖异常为 503。单机未启用 HA 时，HA ready 也不作为主备可服务证明。

页面读取需要 system.config.view；检查、连接测试、保存和模板导出需要 system.config.manage。备用不会为管理页面绕过业务门禁。

## 9. LVS 接入与故障验收

应用负责资格、隔离和接管恢复；LVS/Keepalived 负责对外入口。让 Web、SIP、RTP 和各媒体虚拟服务选择同一有效主，不要只切 Web 却把 RTP 留给旧主。具体见 [端口与 VIP 规划](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--guides--deployment--ha-network)。

启用后逐项验证并记录实际恢复时间：

- 主正常：备用不执行业务、不占摄像机媒体和 AI；只有一个 ready=200。
- 停止主节点：旧执行器停止后备用取得资格，恢复拉流、录像和规则；旧主恢复后不抢占。
- 协调网络隔离：失租节点停止；不能仅因心跳不通就强行让两边同时执行。
- 数据库/S3/外部向量服务中断：查看恢复状态，不能把选主成功等同全部就绪。
- 原主离线：旧 S3 文件可播放、下载和删除；原主未归档尾段允许少量损失，原节点不可达时不能伪造本地文件。
- 摄像机自身离线、录像预算主动停录或 AI 动态降频：不应独立触发整机切换。
- RTC/RTSP 等长连接：允许短暂中断与重连，不承诺旧连接无缝搬迁。

既有文件 ID、原件节点和路径不会重写成新主的路径。原节点恢复后，可受当前主授权提供原件读取和核验后缓存清理，业务索引仍由当前主更新。

接管会继续恢复仍要求在线的手动流和手动录像；暂时离线的来源按轮次重试，不阻塞其他来源，GB28181 保留 TCP 选择。已捕获远端上传意图的封口文件可继续上传，旧文件仍以原目标为准，不因接管自动迁到当前目标。未完成裁剪在全部输入已归档至可用 S3 时保留任务编号重排；输入仅在不可达成员本地时显示失败，待来源恢复后重新提交。

录像智能检索已授权并启用时，模型预热后仍持续检查外部向量依赖。协调网络短暂失败不会把本机资格延长到已确认期限以外；到期、明确失租或权限拒绝时停止旧执行器。运行就绪与仅取得主资格是两个不同阶段。

## 10. 常见卡点

| 现象 | 先检查 |
| --- | --- |
| 不知道初始化成员填谁 | 填原业务实例的 NodeId；不是新备用自己的 ID |
| 协调测试要求填写业务组 | 填写该组 ID、协调类型及地址；媒体和成员地址可稍后配置 |
| 测试通过但启动不成主 | 运行权限、协调集群一致性、同组安全材料、初始化成员、服务隔离条件；只读测试不验证全部租约/写权限 |
| 一直等待初始化成员 | 先启动指定 BootstrapNodeId 的原业务成员，不要清空协调键重试 |
| 主有资格但 ready 一直 503 | 读 reasonCode，检查本机媒体、S3、共享业务配置、模型与外部向量服务 |
| 页面勾选启用仍显示单机 | 表单值、已保存值、启动运行值不同；先确认保存，再按成员流程重启 |
| 备用登录 503 | 这是防止隐式业务写入的正常行为，通过公开状态探针及本机部署维护处理 |
| 同机启动端口冲突 | 不仅检查 5800，还查媒体 HTTP、SIP、RTC/ICE、TURN 和 RTP 池 |
| 旧录像在新主不可用 | 是否已归档、共享安全材料是否一致、S3 是否可达；尚未归档原件需等待原节点 |
| 想关闭 HA 回普通单机 | 在维护窗口停用整组候选并确认唯一执行者后操作；不能只在一个在线成员改开关 |

## 怎样判断有没有主节点

只安装首个 AKStream.Next 成员也可以取得主资格。etcd 的三台服务器属于协调集群，不会自动变成三个应用成员。单个应用成员不能在整机故障后接管自己的业务。

以默认前缀为例，查看 `/akstream-next/ha/<业务组 ID>/` 下的记录。

| 键 | 判断方法 |
|---|---|
| `members/<成员 ID>` | 当前成员的租约记录。188 起用 JSON 显示 `nodeId`、`role`、`state`、`servingReady`、`reasonCode` 和探针地址。旧版只显示会话标识。仅供监控，状态变化可能延后一个续约周期 |
| `known-members/<成员 ID>` | etcd 成员首次取得成员租约时尝试登记的持久标记。逐键授权请允许读写本组该路径。仅供离线名单展示，不参与选主。旧版成员升级并上线后补登记，初始化成员还可由组清单识别 |
| `leader` | 当前持有主租约的成员。角色已是 Primary 时仍可能在恢复媒体和存储 |
| `last-owner` | 最近一次主身份与隔离依据，失租后仍保留。不能据此判断当前有主 |
| `last-grant` | 原生 Linux 主节点最近一次确认的记录。版本随续租增加，主节点任期不变。该记录在失租后保留，不能据此判断当前有主。 |
| `manifest` | 业务组身份约束。不要清除或手工改写上述键 |

从每个成员的直连地址读取 `GET /api/v2/ha/status`。LVS 或 Keepalived 只能依据本机 `GET /api/v2/ha/ready` 返回 200 接入流量。只检查 80 或 5800 端口会把备用误认为主节点。备用的直连入口提供状态，主节点获得写入资格且完成数据库初始化后才允许业务登录。首次安装结束后只有就绪主成员自动跳转，探针断开时显示状态未知。

- `ha_execution_supervision_required` 表示缺少已核验的进程组监管或外部隔离。Linux 运行 `systemctl show akstream-next.service -p MainPID,KillMode,SendSIGKILL,FinalKillSignal,TimeoutStopUSec`。标准安装使用 `KillMode=mixed`、`SendSIGKILL=yes` 和 `FinalKillSignal=SIGKILL`。使用 control-group 时停止时限必须不超过已配置的隔离清理时间。旧安装应先备份，在维护窗口修正对应服务并重新加载和重启。不要绕开失租保护。
- 标准 Linux 安装的主服务是 `akstream-next.service`，Agent 在 `/var/lib/akstream-next-agent` 落盘。独立多实例按各自的成员模板隔离服务和目录。首次注册成功后若出现只读目录错误，先检查服务身份和数据目录，不要反复重用一次性注册码。
- `ha_protocol_listener_not_ready` 表示本机启用的国标服务端没有完成 SIP 监听。188 起客户端向上级级联的地址、注册和断线由协议模块单独报告。已授权的共享检索和启用的其他规则仍须通过依赖检查。

## 外部隔离服务接口

FencingEndpoint 接收 HTTPS POST，FencingToken 作为 Bearer 认证。请求包含 requestId、groupId、nodeId、sessionId、epoch、requestedBy；成功响应需 isolated=true 并原样回显 requestId、nodeId、sessionId、epoch。只有确认该旧会话的主进程和全部托管执行器已经停止才能成功，无法确认返回 isolated=false 或失败状态码。

接口应支持重复请求，使用受信任证书，在 5 秒调用预算内完成或明确失败；不能按节点名误杀后来启动的新会话。租约过期、API 不可达都不能代替隔离回执。应用不接受重定向或不匹配的回执。

## 附录：Linux 成员服务模板怎样落地

下面是 systemd 示例，程序位于 /opt/akstream-members/a，配置位于 /etc/akstream-members/a/Config。B 必须改成自己的 b 路径、完整媒体 INI 和端口。先核对真实 dotnet 路径和目录，不把示例直接覆盖现有安装。

文件名必须使用准备命令输出的 linux 服务名。默认示例组/成员对应 akstream-next-ha-62c6a622da8c3d2f.service；修改 GroupId 或 NodeId 后，必须用新输出名称。

    [Unit]
    Description=AKStream.Next HA member a
    After=network-online.target
    Wants=network-online.target

    [Service]
    Type=simple
    User=root
    WorkingDirectory=/opt/akstream-members/a/AKStream.Next
    Environment=LD_LIBRARY_PATH=/opt/akstream-members/a/ZLMediaKit
    Environment=AKSTREAM_NEXT_CONFIG_DIR=/etc/akstream-members/a/Config
    Environment=AKSTREAM_AGENT_CONFIG_DIR=/etc/akstream-members/a/Config
    Environment=AKSTREAM_UPGRADE_STORAGE_ROOT=/var/lib/akstream-members/a/Upgrades
    ExecStart=/usr/bin/dotnet /opt/akstream-members/a/AKStream.Next/AKStream.Next.dll --config-dir=/etc/akstream-members/a/Config
    Restart=always
    RestartSec=3
    KillMode=mixed
    TimeoutStopSec=5
    SendSIGKILL=yes
    FinalKillSignal=SIGKILL
    LimitNOFILE=1048576

    [Install]
    WantedBy=multi-user.target

KillMode、SendSIGKILL、FinalKillSignal 和清理时限属于隔离保护，不要删改成只杀主进程。普通单机 unit 不能直接替代 HA 成员服务。

Agent 使用对应的独立服务名，例如默认 A 的 akstream-next-agent-ha-62c6a622da8c3d2f.service：

    [Unit]
    Description=AKStream.Next HA member a local agent
    After=network-online.target

    [Service]
    Type=simple
    User=root
    WorkingDirectory=/opt/akstream-members/a/NodeAgent
    Environment=AKSTREAM_AGENT_CONFIG_DIR=/etc/akstream-members/a/Config
    ExecStart=/usr/bin/dotnet /opt/akstream-members/a/NodeAgent/AKStream.Next.NodeAgent.dll --config-dir=/etc/akstream-members/a/Config
    Restart=always
    RestartSec=3
    KillMode=control-group
    TimeoutStopSec=10

    [Install]
    WantedBy=multi-user.target

不要复制原成员的 Agent token/注册身份。主程序在取得资格后按本成员参数准备自己的 Agent 配置；启动前核对本成员 node-agent.json 和服务名。首次待命成员不能通过普通业务注册绕过备用保护。

文件保存到 /etc/systemd/system 后，执行 systemctl daemon-reload，再按准备命令输出的名称启动。顺序为：准备全部成员 → 原成员 HA 启动并 ready=200 → 加入备用 → 接管验收 → 配置开机启动。不要把两个普通单机服务同时启动并接入共享库。

Windows、macOS 和 Docker 使用各平台独立成员服务/容器身份，不能复制 Linux unit 当成已完成部署；无法核验原生 Linux 监督条件时须先准备外部隔离服务。Docker 的主容器名、Agent 对应目标和持久目录也必须与本成员身份一致。

若要在备用启用前验证硬件或获取资源清单，只能使用与业务隔离的测试配置/测试库；验证后停止该测试实例，再离线准备正式 HA。不要为了查看资源而把备用以普通单机接入共享业务库。填错成员配置导致启动失败时，先用本成员保存的配置备份恢复并检查；不通过清空协调状态或改动共享库来强行启动。
