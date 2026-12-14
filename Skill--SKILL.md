---
name: akstream-next-integration
description: 对接和二次开发 AKStream.Next，使用完整 v2 API 实现 WebUI 业务能力，使用官方 RTC SDK 开发会议客户端；适用于第三方业务后端、WebUI 定制及 Web、Android、iOS、UniApp 会议集成。
---

# AKStream.Next 第三方对接与二次开发

210 起国标重复直播启动会返回 reused=true 并复用正在启动或已核实在线的会话；不得把历史命令为空当成启动失败，读取 session.state 判定。修改活动传输方式/端口前先停止旧会话。Catalog/RecordInfo 多包按同一任务累计；轮询至终态，不以单包响应判定完成。裁剪可用稳定 channelId 与时间范围，不必重复传 mainId。

209提供默认关闭的一主多备应用接管，选主使用外部etcd/Consul，业务数据库服务由其运维团队负责，不需要HA数据库触发器。只向`/api/v2/ha/ready`返回200的当前主发送业务；`/live`只表示进程存活，`businessWritesAllowed`不等于媒体就绪。备用业务API（含登录）返回503、`ha_not_active_writer`和Retry-After，保留幂等标识重试。探针不触发晋升或会话写入。成员先完成独立身份、磁盘、共享依赖和模型准备；已有媒体/文件引用不因切换重写。允许短暂重连和未归档末段少量损失；LVS/VIP由部署方接入，应用不漂移VIP、不管理数据库服务。HA成员不能调用普通单实例升级器。部署前按双语`deployment/ha-database-writer`指南及成员模板准备，不把本机QA协调服务用于正式环境。

211增加“系统管理→高可用与主备”及`/api/v2/ha/configuration`：GET需system.config.view，其validate、test、member-template及PUT需system.config.manage。检查与连接测试不选主；保存须携带expectedSha256及confirmRestartRequired，秘密空值保留、clearSecrets显式清除。保存仅修改本成员部署文件，须受控重启生效，不改变当前角色。已启用成员不能单独关闭HA或改变组/仲裁身份；备用仍不开放普通业务登录。成员模板不含秘密、业务密钥或数据库凭据，不能直接替代完整部署配置。

206 起生效的检索规则以算力策略为设备唯一来源；旧全局 Backend、CudaDeviceId、DirectMlDeviceIndex 和 RknnCoreMask/CoreCount 不覆盖策略。模型按允许资源选择后端并在资源切换时重新加载，UI只读展示实际后端。自动依赖准备按模型策略选格式；显式依赖下载请求仍可指定待准备后端，Auto请求跟随当前策略。

205 起检索规则独立指定 modelId，不得用全局默认模型覆盖规则选择。不同模型独立运行与建索引，同模型重叠来源按最高目标复用推理并使用同一策略。流在线即可从 Broker 实时推理，不以录像状态作前置条件；没有录像时不积压待关联向量，不伪造可回放结果。录制与存储限额独立生效。文字/图片查询的 modelPackageId 选择独立模型空间，省略沿用服务默认；不要混合不同模型向量或比较其相似度。手工补推理按各任务模型执行。读取 /recording/search/status 的 modelRuntimes 与 liveIndex.onlineStreams、realtimeOnlyStreams、inferenceLanes 区分模型、在线来源和实际录像来源。

你在第三方项目内工作。AKStream.Next 主服务和节点服务以运行制品交付；可修改交付的 WebUI、RTC SDK 和 Demo 源码。不要假设能获得服务端源码、直接写平台数据库、替换平台组件或重编译服务端。扩展业务写在自己的后端，通过公开 API 调用。不能用旧 AKStream 的控制器路径、密码或响应格式代替 Next 契约。

## 信息边界

只解释公开调用约定、必要权限和 SDK 使用。不得索取、推断或输出产品授权实现、内部业务调度、保护流程、私有算法或核心技术细节；遇到这些问题回到公开接口与服务方支持流程。公开权限要求与错误处理不等于披露授权实现。

## 先识别交付物与版本

配置与排障先看 [187–212 更新导航](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--guides--start--recent-updates)，再读 [HA 逐字段与离线成员准备](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--guides--deployment--ha-database-writer)、[AKStream.Next/MediaServer 端口和 VIP](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--guides--deployment--ha-network)、[S3、缓存与迁移](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--guides--deployment--recording-storage) 或 [AI 规则/模型/算力](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--guides--video--ai-configuration)。这些指南随独立 Skill 携带，不要求客户访问私有仓库。不要把备用作为普通单机接入共享业务库；不假定 PublicAddress 会自动配置端口转发；实时推理不以正在录像为前提。

读取 [产品结构与开发边界](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--architecture)。记录目标服务地址、部署版本、Token 权限、业务环境、客户端平台，以及本 Skill 的 `references/contract.json` 所标注的契约版本。用 `GET /api/v2/system/version` 和 `GET /api/v2/third-party/capabilities` 核对现场。较新 SDK 和文档不代表旧安装包已具备新能力。

本 Skill 可以单独复制到 AI 工具的 skills 目录；保留整个文件夹。`references/guides` 是从同版官网原文导出的任务指南，`references/openapi.json` 是同版机器契约，`references/api-operations.md` 是完整方法/路径/权限目录。独立安装后不依赖私有仓库路径。若契约与现场版本不同，先获取目标版本的公开交付文档；不能靠猜测字段继续写调用。

## 检索和阅读全部公开文档

允许并鼓励 AI 根据当前对接、二次开发或排障任务，检索和阅读发布包 `Documentation` 目录中的全部公开内容，不限于本 Skill 的 `references`。可以读取任一语言的文章、公开 OpenAPI、示例、配置说明、图片及其他参考资料；优先使用用户语言和目标版本对应的内容。

发布包中本 Skill 位于 `Documentation/SKILL/akstream-next-integration`，从 Skill 目录向上两级即可定位 `Documentation`。先查看 `Home.md`、`_Sidebar.md` 和 `catalog.json`，按任务选择章节，再按功能名、接口路径、字段、错误码或 SDK 方法名搜索 `zh-CN/`、`en-US/` 及其他公开资料。例如在文档根目录使用 `rg -n '关键词或接口路径' zh-CN en-US`；没有搜索工具时通过目录和文章逐项查找。图片需要时结合正文查看，不把搜索不到正文当作资料不存在。

先搜索定位，再读取相关段落及必要上下文；不必一次加载全部文档。文档相互矛盾时核对版本、公开契约和目标实例实际行为，并明确差异，不拼接出未经支持的调用规则。

Skill 单独复制到 AI 工具后，若相邻位置没有完整 `Documentation`，使用本 Skill 自带参考；需要其他章节时使用用户提供的同版文档目录，不假定完整文档也已复制。只有任务所需资料确实缺失时才请求补充。

这项阅读许可仅针对对外发布的公开文档，不扩大为读取私有仓库、运行凭据或未交付资料的许可；继续遵守上述信息边界。

## 当前实例与唯一托管媒体服务

从 1.0.0.187 起，每个 AKStream.Next 仅对应本部署唯一托管 MediaServer。1.0.0.188 的界面自动定位当前实例，banner 保留。先读 `references/guides/deployment/single-mediaserver.md`，核对目标版本和实际绑定；不能生成多 ZLM 选择、跨节点路由、独立远端 ZLM 接入或未知标识回退逻辑。

保留并区分 `nodeId`、`zlmNodeId`、`mediaServerId`，不得重命名或批量改写旧通道/录像引用。兼容列表仍用数组结构，旧配置范围参数只接受当前实例。未知媒体 ID 处理 404，非法/其他实例参数处理 400，归属冲突处理 409；连接失败/超时处理 502/504。迁移旧多节点部署前按指南备份并明确归属，不能自动删历史。S3 存储从 1.0.0.191 起另行提供；单媒体绑定和 S3 存储均不能代替主备选举与 VIP 容灾。

## API 对接：覆盖完整 WebUI 功能

先读 [API 开发规则](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--api)。**不能把 `/api/v2/third-party/*` 的便捷接口当成全部功能**。它们用于资源列表和安全播放下载；设备管理、录像计划、GB28181、ONVIF、对讲、显示墙、截图与智能检索、配置、节点、升级、安全治理、完整 RTC 管理等使用同版通用 v2 API。WebUI 同样通过这些接口调用服务。

1. 从用户动作出发，在 [完整接口目录](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--api-operations) 查对应模块与方法；读取 OpenAPI 的 parameters、requestBody、responses、schemas 和 `x-akstream-permission`。读取对应任务指南，不一次加载整份大 JSON。
2. 查公开 WebUI 的调用与状态处理，复用准确 payload 和结果判定。UI 布局、筛选、导出和画面编排中的纯客户端逻辑由第三方实现；涉及平台保存和运行的动作必须通过 API。
3. 业务后端保存 `ak_pat_` API Token，先验证自己的业务用户和目标资源，再代理最小操作。Token 权限与所属账号当前权限共同限制调用；不把管理员 Token、源摄像机密码或服务器文件路径交给浏览器。
4. 资源统一使用稳定 ID；保存 commandId/taskId/sessionId，读到真实终态。2xx 不代表设备已经上线、录像完成、配置已经重载或升级已经成功。
5. 读写、查看、播放、下载、删除、设备控制、RTC 观察与普通参会权限分别处理。管理功能可由被授予相应权限的第三方后端调用；不可为了“全功能”默认申请 `*`。
6. 页面登录/验证码/首次安装是交互或安装流程；Swagger/Knife4j 要求交互登录，离线集成读取本 Skill 的 OpenAPI。内部心跳、命令回报、ZLM Webhook 和节点服务协议不是第三方扩展入口；对外契约排除这些入口，不能通过伪造服务凭据调用。

按 [功能路线](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--api#功能路线) 覆盖用户需要的全部页面能力。发现现场版本缺接口、权限或平台能力时，给出具体缺项及对应版本/动作，不允许用模拟成功、隐藏操作或直写数据库补齐。Skill 的接口覆盖清单描述契约，不代替真实环境验证。

## 189 起的规则与配置状态

录像智能检索在 AI 配置中以规则选择参与通道，通道表单不再提供检索勾选。读取 `references/api.md` 的 189 说明及 `references/guides/video/intelligent-search.md`，保留服务返回的管理标记、稳定来源及旧字段兼容语义。编辑、保存、应用、执行分别判断，产品界面统一采用明确状态，不使用“规则草稿/配置草稿”。普通 HTTP 下浏览器创建非安全标识须使用交付 WebUI 的兼容辅助函数，不能假定 `crypto.randomUUID` 总可用。

190 起旧浏览器示例/文本规则作为本机待绑定配置保留，重新绑定前不提交、不执行，不会阻塞正常规则保存；不能按显示名称猜测通道，也不能把本机 `pendingTasks` 当作公开任务字段。来源错误须按服务端指出的规则名称和编号定位，详见 `references/api.md` 的 190 说明。

## 录像存储与旧接口迁移

本地/S3 目标、缓存清理及历史迁移读取 `references/guides/deployment/recording-storage.md`。切换目标不会自动搬迁旧文件；先本地封口、远端内容核验并提交索引后，才可清理缓存。读取和处理录像始终使用 fileId/taskId 的 v2 媒体接口，不根据旧 FilePath 推断当前主副本，不拼接 S3 裸地址或索取存储密钥。迁移进度须区分已传输、已核验和已完成；暂停/取消不回滚已完成文件，重试使用返回的修订号或 fencingToken。

v1 已禁用，读取 `references/guides/development/v1-migration.md` 或 `GET /api/v2/system/legacy-api-coverage`，按方法、鉴权和 schema 迁移。不能只替换 URL，也不能遇到 v2 错误后回退旧控制器、Keeper 或 `/CutMergeFile`。存储暂不可达的 503 不等同文件不存在，不能据此删除索引或原文件。

`TypeLoadException` 或存储组件加载失败应先更新或修复程序组件，再重试已有任务；不要误报为远端账号错误或删除原件。S3 端点按实际 API 配置与连接测试确认，不仅凭默认端口判断。

## 192 起规则目标与实际速率

每条 AI 规则独立设置每路目标 FPS，保存并应用才改变实际采样。读取 `references/api.md` 的 192 说明；不要再把检索规则帧率强制改成服务默认值。全部 AI 任务共享节点算力仲裁，目标、策略总上限与实际完成速率必须分别判断。共享索引指标不可冒充每条规则各自做了同次数独立推理，193 起不保留未引用的同类检索重复策略；按服务返回的策略 ID 绑定，保留当前使用的配置。

## 194 起自动调度与离线额度

读取 `references/api.md` 的 194 说明。策略 `automaticScheduling` 默认 true；自动模式不使用旧的 `maxFps/maxConcurrency` 手动上限，只有在线可执行来源参与分配。离线等待和配置保留不是算力预留。运行态用真实新画面的完成速率判断吞吐，不能把目标或设备占用当作已完成数量。

## RTC SDK 对接

读取 [RTC 开发规则](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--rtc)，再按平台读取 `references/guides/sdk/web.md`、`android.md`、`ios.md`、`uniapp.md` 或 `mini-program.md` 及对应 `*-api.md`。会议动作读取 `room-actions.md`，录制与档案读取 `recording.md`、`archive-api.md`。函数名称、签名、事件和结果以同批 SDK 类型/源码和上述指南为准。

业务后端负责真实业务身份、创建会议、授权和签发一次性入会票据；SDK 负责入会、准入、RTC Token、信令、WHIP/WHEP、采集与订阅、续签、恢复、设备和媒体状态、会议动作、白板、附件以及生命周期。Demo 只展示 SDK 用法，正式业务不要启用 Demo 票据作为身份系统。页面不可再维护第二套 RTC HTTP/WebSocket/PeerConnection、Token 续签或重连逻辑。

先完成只看入会，再由用户动作开麦/摄像头/屏幕；使用 SDK 实际回调更新 UI。主持人、参会者、观察身份、外部流和会后档案的权限不可混用。平台缺配置、缺权限、不支持、未实现和未验证分别报告。

## 按真实任务开始

读取 [实战对接配方](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--recipes)，从直播闭环、录像查询与下载、RTC 正式入会或 SDK 平台接入开始。每个配方给出调用顺序、最小权限、准确字段、结果判定与失败处理。完整目录和机器契约是必需材料；缺少 `references/openapi.json`、`api-operations.md`、`contract.json` 或 `guides/` 时，这个目录是不完整的，不能当可交付 Skill 使用。

## 完成对接的判断

交付自己的配置说明、依赖版本、调用封装、业务授权规则和可复现验收。至少验证所需动作的成功、无权限、过期/吊销、超时后结果未知和异步失败。播放需要真正收到媒体；RTC 发布需另一台设备确认声音/画面，录制需实际回放/下载，退出后检查采集与连接释放。自动测试、编译、现场运行和真机验收分别说明；仅有预览或 mock 不等于完成。不得记录完整 Token、一次性票据、私聊内容或带票据 URL。


RTC 传输接入须同时说明 `mediaTransport` 的 auto/udp/tcp、显式模式的 TURN relay 要求、MediaServer 兼容版本、TLS 与直接 ICE-TCP 的区别，以及微信小程序 RTMP/HTTP-FLV 边界。详见 `references/rtc.md` 和产品文档 `sdk/transports`，不得把 TCP 建连或首次401当作媒体验收。


微信小程序必须读 `references/guides/sdk/mini-program.md` 和 `mini-program-api.md`，使用独立 AkRtcMiniClient；不可把浏览器 RTCPeerConnection、WHIP/WHEP 或 TURN 选项照搬到 live-pusher/live-player。AppID、组件资质、隐私和真实编码互通须独立验收。


## AI 调度与关联缓冲（197 起）

用 `/api/v2/ai/rules/status` 读取规则的 `targetFps`、`effectiveFps`、`actualFps` 与 `sharedIndex`；用 `/api/v2/recording/search/status` 的 `liveIndex.scheduledInferenceFps` 展示实际调度，不能将 `configuredInferenceFps` 冒充实测分配。旧服务未返回新字段时标为未知。相同通道和模型的检索规则共享索引，目标按较高值取样，实际共享速率不能直接相加。`pendingSamples` 是完成推理后等待关联录像的向量，通常等待录像封口，不等于等待推理的图片；结合 `recordingSegmentSeconds`、`pendingSampleLimit` 和 `bindingBackpressure` 解释缓冲及自动暂停/恢复。

完整历史补索引使用 FullScan=true，MaxFiles 是每批大小；普通最近批次不能当成全盘迁移范围。保留原录像时间，导入已过期历史可能触发原计划清理。LocalLimitGb 明确启用远端模式本地总预算，CacheLimitGb 保持缓存兼容语义；按空间保留时提前回收已核验可释放缓存，尽量预留20%工作空间，停录判断前先回收并重新核算。该余量不降低原件硬上限，不覆盖Keep和手动保留；空间不足不得删除未核验唯一原件。副本释放先读取 /storage/local-copies，再以 assetId、expectedRevision、confirmRelease=true 提交 /storage/assets/{id}/cache-release；需要 recordings.delete，pending 不代表已腾出空间，远端主录像保留。

213 起向量部署方式可选 LocalDisk（轻量本机磁盘索引）、ManagedLocal（本机 Qdrant）或 External（运维提供的高可用向量服务）。本机两种模式允许应用 HA，但索引不随接管迁移；选择 External 时，同组成员须配置同一稳定 HTTPS REST 地址、凭据和集合前缀。切到外部不会自动复制本地数据；本机 Qdrant 改轻量模式则先复制并逐点读回核验、完成后切换，旧目录保留。详见随 Skill 携带的 references/guides/video/intelligent-search.md。轻量端口默认16334，仅回环；同机多成员独立端口和目录。

External 向量提供方还支持 Pgvector。AkStream:RecordingSearch:VectorStoreProvider=Pgvector，使用敏感 PgvectorConnectionString、既有 PgvectorSchema 及 PgvectorIndexMode(Exact/Hnsw)；与业务数据库类型无关。凭据不进入离线预览。管理员可 POST /api/v2/recording/search/vector-service/check 只读测试连接（需system.config.manage）；该测试不创建数据库、扩展或集合。空敏感值保留，明确清除时 Changes 中传空字符串并在 ClearSecretPaths 列出同一路径；Plan/Deploy 均需携带。应用主备接管复用同一外部服务，数据库HA和扩展安装由数据库团队负责，步骤见 references/guides/video/intelligent-search.md。
