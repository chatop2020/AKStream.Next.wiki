# API 开发规则

## 调用与认证

基础地址使用部署方提供的 HTTPS 地址。业务后端请求头为 `Authorization: Bearer ak_pat_<完整令牌>`；JSON 使用 UTF-8，SDP、文件、multipart 和 WebSocket 按契约处理。请求超时不代表未执行；写请求不无条件重放。保存状态码、Content-Type、code/errorCode、message、traceId 和服务端实际提供的 retryable；缺字段保持未知。

先调用 `/api/v2/third-party/capabilities` 确认有效权限，再读取 `/api/v2/security/permissions` 对应公开权限定义。便捷能力分类不代表通用管理 API 被禁用。准确权限在 `api-operations.md` 和 OpenAPI `x-akstream-permission`；还有资源/角色/配置约束时读取任务指南。`authenticated` 表示需有效身份；内部服务接口不会进入本契约，空权限不是生产安全豁免，健康和 HA 探针仅提供状态。一次性参会票据、安装码和交互式登录分别遵循各自流程。

普通 API Token 不能读取在线 Swagger；使用离线 OpenAPI。浏览器不保存长期 Token，可由自己的后端转发获准的操作。修改公开 WebUI 时保留 Cookie/CSRF、登录刷新和结构化失败反馈；不能把后端 Token 塞入 WebUI 编译配置。

## 迁移与资源身份

旧系统升级从 [v1 迁移表](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--guides--development--v1-migration) 和 `GET /api/v2/system/legacy-api-coverage` 开始。逐项核对方法、鉴权、参数和响应。不要在 v2 失败后自动回退旧地址。`third-party` 便捷入口只覆盖部分动作，其他功能按操作目录访问对应 v2 接口。

保留 `nodeId`、`zlmNodeId` 和 `mediaServerId` 原值。媒体服务列表仍可使用数组表示当前绑定。遇到 400 核对参数和实例范围，404 核对媒体 ID，409 核对归属冲突，502/504 排查连接和超时。已有资源的归属不要自动改写。

## 功能路线

下面的路径均相对于 `guides/`。先看任务，再查完整方法/路径，不从模块前缀猜请求。

| 功能与 WebUI 动作 | 任务指南 | 关键规则 |
|---|---|---|
| 总览、当前实例、托管媒体服务、命令、性能状态 | development/local-run.md | 配置存在与进程在线分开；节点操作等终态 |
| 用户、角色、Token、RTSP 鉴权、审计、授权 | development/repository.md、development/api-security.md | 限权并处理实时收权；原 Token 仅后端保管 |
| 普通通道、分组、激活、流管理、资源迁移、对讲 | development/webui.md | 查询真实能力；稳定 channelId；停流会影响共享使用 |
| GB28181 注册、目录、点播、回放、PTZ、告警、级联 | development/add-module.md | SIP 受理与设备应答分开；PTZ 必须停止/超时释放 |
| ONVIF 发现、接入、Profile、PTZ、预置位、图像、事件 | development/testing-release.md | 先读取设备能力；不要假定全部设备支持 |
| 录像计划、手工录像、文件、裁剪合并、磁盘和保留 | development/database.md、development/third-party-recording.md | 逐项结果；软删/恢复/硬删分开；任务完成再签链接 |
| 周期截图、帧预览/下载、智能检索与索引任务 | development/webui.md、development/database.md | 截图票据绑定通道/当前源/动作；模型与索引能力以现场为准 |
| 显示墙、大屏节目、布局和播放状态 | development/webui.md | 保存节目与启动节目分开；客户端布局不等于服务端运行 |
| RTC 建会、票据、主持治理、协作、观察、外部流 | development/first-integration.md、development/api-rtc.md | 管理后端与参会 SDK 分开，观察和私发权限不扩大 |
| RTC 持续录制、时间线、合成、导出与档案授权 | development/api-rtc-archive.md、sdk/recording.md | 公共回放不包含定向私发；查看/播放/下载分别授权 |
| 配置中心、ZLM 参数、TLS、日志、后台任务、升级与生命周期 | development/local-run.md | 按管理权限调用；保存后核对运行生效/重启/回滚状态 |
| 直播、录像播放下载和稳定 URL 租约 | development/third-party-start.md、development/third-party-live.md、development/api-third-party-contract.md | 播放不暗中启动离线通道；续租保留 URL，不能超过绝对寿命 |
| 运行状态事件、协议事件与第三方 Webhook | development/async.md、operations/outbound-webhook.md | 按订阅协议鉴权/去重/补偿；不把 ZLM 入站 Webhook 当业务通知 |

这张表提供全功能检索路线；精确操作集合由随版 OpenAPI 决定。第三方可实现相同平台业务动作，也需遵守相同账号、权限、授权、节点和设备能力。登录、首次安装和会中设备授权仍采用对应专用流程。

## 首次安装和重新配置

先读取 `GET /api/v2/setup/status`。需要安装时，使用部署方在目标实例取得的安装码，在安装请求中发送 `X-AK-Setup-Token`；这不是 `ak_pat_` API Token。随版 OpenAPI 的 `x-akstream-availability: installation-only` 表示只在安装模式开放，安装完成后一般返回 404。

已安装单机加入现有组，先由超级管理员交互会话调用 `POST /api/v2/ha/configuration/standalone-join` 预览。仅在用户明确同意中断原单机后确认暂停，返回的本次安装凭据不得记入日志。重启后由安装向导导入相同目标的 .akha。清理前可用 `POST /api/v2/setup/ha/cancel-standalone-join` 恢复单机。完成请求必须匹配最新预检的原库、本地和远端删除范围、确认短语和指纹。禁止代理用户自动确认删除。此流程不迁移原单机数据。

安装接口覆盖 catalog、文件目录的 roots/browse/directories/validate、database/test、detect/network、detect/nginx、notifications/test、media/build 的 inspect/status/start、ha/test、ha/groups、ha/import-join-package、ha/shared-database、ha/cancel-standalone-join、ha/remove-stopped-group、storage/test、vector/test、preflight 和 complete。安装向导的 23 个操作中，只有 `GET /api/v2/setup/status` 可以不带安装码，`GET /api/v2/setup/media/build/status` 也必须发送 `X-AK-Setup-Token`。精确字段使用 OpenAPI 的 FirstRun 请求模型和 `guides/development/local-run.md`。先验证配置和预检，再按明确的安装任务提交 complete；不要为普通业务接入把已经安装的实例重置为安装模式。目录创建、媒体构建和最终安装会改变环境，不在普通连通性测试中自动执行。

### 数据库连接

- 首次安装通过 `/api/v2/setup/database/test` 检查。KingbaseES、Vastbase（G100，PG 兼容模式）和 Dameng 先由 DBA 准备独立空库或模式，禁止将连接失败当作可自动建库的提示。
- 已安装实例仅允许超级管理员登录会话访问 `/api/v2/system/database/settings`、`/api/v2/system/database/test`、`/api/v2/system/database/apply` 三个同组接口。先取 fingerprint，检查 target，换地址、账号或 TLS 时重新输入密码。核实运维已迁移数据并停写后，五分钟内用同一会话提交 testId 与 confirmApply。密码、连接串和临时标识不得写入日志。保存只更新本机，重启后复查 running 与 saved，HA 另行协调全组。
- 向量服务仍使用原配置预览与应用接口，连接检查用 `POST /api/v2/recording/search/vector-service/check`。不要将业务库密码自动发送到其他主机。

### 加入与维护

- `configuration.keepalivedMode` 取 `Unmanaged`（保持现状）、`Local` 或 `Remote`。本机模式先校验，核对响应 `keepalived` 的实例、VIP、探测地址与变更，用户明确确认后把 `fingerprint` 作为 `keepalivedFingerprint` 随配置保存，使用超级管理员登录会话。安装流程从预检 `details.keepalived` 取值，放入 `ha.keepalivedFingerprint`。配置变化须重新预检。远程入口分别探测各固定地址的 `GET /api/v2/ha/ready`，仅 HTTP 200 接流量。`memberDetails` 可含离线成员，不能把名单长度当成可接管数。 `restoreTracking` 为 true 时须明确告知将恢复被注释的本机就绪跟踪，可能切换 VIP。磁盘配置一致也要在用户确认后才可重载。
- 单机入组预检返回的 `standaloneCleanup.historicalRecordRoots` 按历史根列出 `path`、`files` 和 `bytes`。永久清理前逐项核对。取消仅限可取消阶段，确认返回单机状态后再恢复业务。
- 异机代理使用 `ExternalNginx` 和明确的 `TrustedProxyAddresses`。生成模板时 `upstreamHost` 指向 AKStream.Next 的内网 IP。证书与重载由代理主机负责。本机 Nginx 的站点输出路径在预览时可以尚不存在。
- 标准 Linux 每机一套服务支持 HA 网页统一升级。只在本机执行 `akn upgrade` 时不会分发至其他成员。切主后应先核对成员版本和任务归属，勿向新主重复提交。单成员升级会短暂停机。
- 当前主节点上的超级管理员使用登录会话调用 `POST /api/v2/ha/configuration/join-package`。指定 `memberNodeId`、`memberInternalApiBaseUrl`、6 至 128 个字符的 `transferPassword`（可用纯数字） 和 `confirmExport=true`，安全传递 `package` 与口令，不记录到日志。旧版 `member-template` 仅用于离线覆盖层。
- 备用安装阶段使用安装码，按需调用 `POST /api/v2/setup/ha/groups` 只读查询。`POST /api/v2/setup/ha/import-join-package` 接受 `package`、`transferPassword` 和可选 `expectedGroupId`。191 加入包还提供 `details.settings` 配置摘要。连接密码只在服务端解析。沿用连接时，在 `database.joinTicket`、外部 `vector.joinTicket` 传同一票据，数据库用 `ReadOnly`，禁用建库和清表。修改连接时移除对应票据并手填凭据。只将返回的 `details.joinTicket` 在内存保留到完成，随 `ha.mode=Join`、成员身份、配置传递给检查、预检和最终提交。密钥不通过明文 API 传递，正式确认前不写入备用机密钥目录。
- 管理员确认维护时从 `GET /api/v2/ha/overview` 获取 `runtime.epoch` 和 `observation.memberDetails`。当前主节点超级管理员会话提交 `POST /api/v2/ha/configuration/maintenance`，发送 `groupId`、`nodeId`、`expectedEpoch` 和布尔 `maintenance`。切换主节点还需 `confirmPrimaryHandover=true` 并有可接管成员。恢复时传 false。维护是保留身份的暂停参选，不删除成员数据。超时后刷新再判定。

### 主备状态和安装确认

- 从 1.0.0.192 起，已登录的 `GET /api/v2/ha/overview` 通过 `warnings` 返回独立的可选功能提醒。显示给管理员即可，不能据此推断整机不可用。录像智能检索未授权时保留配置并暂停检索与索引，已授权业务仍可就绪。公开 `/api/v2/ha/ready` 按 HTTP 状态分流，不返回功能授权详情。
- `GET /api/v2/ha/overview` 需要 `system.config.view`。仅在 `runtime.enabled` 时显示。`observation` 为依赖采样，最多缓存 15 秒。`membershipStatus` 异常时不推断成员已离线。VIP 仅核对本机接口，Keepalived 仅核对本机 systemd。流量准入使用 `GET /api/v2/ha/ready`。
- 首次安装用安装码调用 `POST /api/v2/setup/ha/test`。已有组先显示 `details.members`、`liveMembers`、`leader` 和 `lastOwner`，区分重装、同名占用和另建独立组。优先选择 Join 并核对原安全材料。不得自动删除。只有停用全部旧成员、人工核对并输入组 ID 后，才可向 `POST /api/v2/setup/ha/remove-stopped-group` 单独提交 `ha`、`identity`、`preview`（取自本次 `details.removalPreview`）、`allMembersStopped=true` 和 `groupConfirmation`。5 分钟内有效。该操作立即生效，超时后重新只读检查。不能在重试、预检或登录失败时自动调用。
- `database/test` 返回 `details.recreateRequired=true` 时，先展示用户表数量并提示备份。人工确认清空后再传 `recreateIfExists=true`、与目标库名或 SQLite 文件名一致的 `recreateConfirmation` 和同次 `details.resetFingerprint` 对应的 `resetFingerprint`。最终确认将删除全部用户表及数据，保留库和扩展。加入已有组禁止清表。向量检查 `3D000` 时先判断是否尚未建库。启用外部检索要求目标库和扩展在最终安装前就绪。

### 对接中的状态判断

| 响应 | 客户端应做什么 |
| --- | --- |
| `GET /api/v2/ha/ready` 返回 200 | 可向该成员引流。未授权检索仍会拒绝业务请求 |
| `GET /api/v2/ha/ready` 返回 503 | 不引流。核对 `enabled`、`role`、`reasonCode`。备用或单机返回 503 可以是预期结果 |
| `GET /api/v2/ha/overview` 有 `warnings` | 只在登录后的管理页面展示。按 `runtime.servingReady` 与实时探针判断就绪，避免把每条提醒都作为宕机 |
| 文字检索返回 `409 feature_not_licensed` | 提示检查当前成员的模块授权，停止自动重试。无需重置业务库或故障切换 |
| 向量检查返回 `3D000` | 核对库名与建库时机。按[向量检查步骤](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--guides--deployment--pgvector)核对扩展和 Schema，避免直接修改数据库 |

## 一个真实直播闭环

业务后端调用 `GET /api/v2/third-party/channels?page=1&pageSize=50`，取 channelId。离线普通通道在具备 channels.manage 时 `POST /api/v2/third-party/channels/{channelId}/start`，保存命令标识，查询流到 Online；GB28181 的协议会话流程见国标指南。

再 `POST /api/v2/third-party/channels/{channelId}/playback-lease`，请求体例子：`{"protocols":["http-flv","http-fmp4","hls"],"leaseSeconds":120,"absoluteLifetimeSeconds":43200}`。后端只将 `sources[].url` 交给获准用户。到 renewAfter 用同一 Token 续租，播放器无需更换 URL；到绝对期限或收权后重新走业务授权。停止通道与撤销某个播放租约是不同操作。

401 检查 Token/账号/IP/时效；403 不自动扩大权限；404 核对版本、ID 和可见范围；409 先查状态；429 按 Retry-After 退避。批量动作检查 succeeded/failed 每项。非 2xx 不一定同一 JSON 结构，204 不强制解析 JSON。分页、时间单位、枚举大小写、可空字段和默认值均按 OpenAPI 与指南，时间保留 UTC/时区信息。


单实例 API 行为与迁移边界见 `guides/deployment/single-mediaserver.md`。兼容路径中的节点/范围字段仍须传真实标识，未知目标不会自动回退。


GB28181 重复发起直播时，若返回 `reused=true`，检查 `session.state` 和实际出画，不能只按历史命令是否存在判断。修改传输方式或端口前先停止旧会话。Catalog 和 RecordInfo 可以分多包返回，按任务累计并等待终态。

## 录像检索规则与配置状态

1. `GET /api/v2/ai/configuration` 读取 `nodeId`、`draft`、`revision` 和 `activeRevision`。把修改合入完整配置，保留其他任务、策略和稳定来源。
2. `PUT /api/v2/ai/configuration` 提交 `nodeId`、`configuration` 和当前 `expectedRevision`。若发生并发冲突，保留本次编辑并重新读取后合并。
3. `GET /api/v2/ai/configuration/plan` 按保存后的版本检查 `revision`、`canApply` 与 `issues`。版本变化或存在阻断项时不要继续应用。
4. `POST /api/v2/ai/configuration/apply` 提交同一 `nodeId`，将已核对的计划版本填入 `expectedRevision`，明确确认时传 `confirmApply=true`。重新读取实际生效配置和运行态。保存成功但应用失败时说明阻断项，不应显示已运行。


录像检索参与范围使用 `GET/PUT /api/v2/ai/configuration`、`GET /api/v2/ai/configuration/plan` 和 `POST /api/v2/ai/configuration/apply` 管理，权限为 `system.config.view/manage`，参与生效仍需录像与智能检索授权。保留 GET 返回的 `recordingSearchRulesManaged` 以及完整稳定来源标识；兼容字段 `draft` 代表已保存但未必已应用的配置，不应在产品界面称为草稿。

`recordingSearch` 响应描述规则是否已接管、检索服务开关、默认查询模型和采样设置、有效规则与参与通道。旧通道 `recordingSearchEnabled` 保留为有效范围投影/兼容读取，通道创建/更新/激活不能改变该值，只可省略或原值透传。不要继续生成通道勾选入口或直接写数据库。

首次 GET 自动承接原范围。保存不改变运行状态，显式应用才更新已启用规则的范围。规则可绑定本实例通道，离线来源允许预置。每条规则独立选择模型和目标 FPS。停录但在线时仍可实时推理，不会积压无录像可关联的帧。详见 `guides/video/intelligent-search.md`。

WebUI 使用“保存并应用”。自行集成仍须区分保存、检查和应用，失败时保留编辑内容，对照服务版本再合并。状态为已应用不代表外部源、模型、硬件或训练均已就绪；读取实际运行状态确认结果。

同一来源和同一模型使用同一算力策略，按最高目标帧率复用索引。不同模型可以同时运行，索引空间相互独立。


## 本机待绑定规则与保存错误定位

交付 WebUI 的旧示例/文本来源配置单独保留为本机待绑定规则；在用户明确重新绑定之前不进入公开 AI 配置的 `tasks`。本机缓存字段 `pendingTasks` 不是服务端契约字段，不应复制到 API 任务列表。服务端已有同 ID 的有效规则保持，不能因本机待绑定修改而删除。示例或文字来源直接提交 API 仍返回 400，消息含具体规则名称及编号。保存成功不代表本机待绑定规则已提交或启用，不要按名称猜测通道身份。


## 目标帧率与全局自适应

`tasks[].fps` 是每路目标值，范围 0.01–60。录像检索、YOLO 和其他 AI 规则通过统一资源仲裁，按实际等待与处理耗时调整采样速率。手动模式下 `maxFps` 限制合计速率，自动模式不使用该上限。不能把目标当作保底吞吐，也不能因降采样改写用户目标。

`GET /api/v2/ai/rules/status` 返回 `targetFps/effectiveFps/actualFps/capacityLimited/limitReason`；`sharedIndex=true` 时后两项速率及计数是共享通道索引，重叠规则采用最高目标复用。`policy_budget` 与 `global_compute_pressure` 分别表示预算与处理压力。旧客户端不得继续强制将检索规则 FPS 重置为 `recordingSearch.samplingFps`；后者仅为默认/兼容值。

策略按 ID 引用，重名显示须区分；不要按名称合并/删除策略或误把导入检索策略归入视频分析。参阅 `guides/video/intelligent-search.md`。

## 清理未使用的重复检索策略

配置读取和保存会剔除未被任何规则引用的同类检索重复策略。读取不改变配置修订或实际运行；保存按正常修订检查持久清理结果。保留当前引用策略的 ID、资源与参数，停用规则的明确引用也保留。浏览器本机待绑定规则仍保留其来源和设置；不得为了恢复多余卡片重新创建“历史导入策略”。

## 在线来源自动平衡

`policies[].automaticScheduling` 默认 `true`，自动按在线可执行来源的目标和资源进行有界调度，忽略保留的手动 `maxFps/maxConcurrency` 值；显式传 `false` 才启用手动总上限。规则目标仍是 `tasks[].fps`，不要因动态降采样改写目标。设备范围、隔离、内存及角色权限继续有效。

`GET /api/v2/ai/runtime` 的 `scheduler.sources` 返回当前参与来源的目标、`budgetFps` 调度参考上限、最大在途数、实际在途数及自动标记。来源键按不透明标识处理，不自行拆解。离线、模型依赖缺失或索引队列达到保护水位时不保留流算力份额，恢复后自动加入；已有原生调用完成前仍持有资源。录像检索状态新增 `automaticScheduling`，自动模式的 `configuredInferenceFps` 表示在线目标合计，手动模式才表示固定上限。

实际完成速率只反映处理的新画面。输入帧率低于目标、媒体处理慢和模型吞吐不足应分别核查；不得重复提交同一帧来满足或伪造目标 FPS。保存与应用仍分离，不能把保存成功当作新参数已执行。

## 模型、向量与计算资源

规则用 `modelId` 选模型，文字和图片查询用 `modelPackageId`。同来源同模型按最高目标复用，跨模型各自运行，不能混合向量或横向比较分数。设备和核心由算力策略决定，修改目标帧率不会重建历史索引。

查看 `GET /api/v2/recording/search/status` 的 `modelRuntimes` 及 `liveIndex`。实时取帧看在线来源，待关联缓冲按各路分片和调度速率变化。无录像时只推理，文件补推理需明确提交。模型驻留、正在推理和后台清理是不同状态。

| 部署方式 | 接入检查 |
|---|---|
| `LocalDisk` | SQLite + SQLite-Vector，独立目录与本机回环端口，默认 16334。查看实际文件、大小和进程内存。200 MB 是目标，不是硬限额。 |
| `ManagedLocal` | 托管 Qdrant，目录独立。本机模式之间切换前核对迁移计划、核验进度及旧库保留情况。 |
| `External` | 使用运维提供的 Qdrant REST 接口或 PostgreSQL + pgvector 可写入口。同组成员使用相同集合前缀或 schema，确保接管后能读取同一模型索引。 |

本机索引不随主备跨机迁移。切到 External 不自动复制本地索引。`POST /api/v2/recording/search/vector-service/check` 需 `system.config.manage`，连接检查不会安装扩展。Pgvector 使用 `PgvectorConnectionString`、`PgvectorSchema`、`PgvectorIndexMode`，支持 Exact/Hnsw。修改秘密时空值保留，需删除时按契约同时提交空值和 `ClearSecretPaths`。配置与运维步骤见 [向量服务设置](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--guides--video--intelligent-search)。

首次安装时，PostgreSQL 业务库信息可复制到 pgvector 分项表单。只传最终生成的 `pgvectorConnectionString`，不传编辑器状态。只读检查、预检和安装应使用同一连接参数。默认 `SSL Mode=Require;Trust Server Certificate=false`。仅在用户显式选择并确认使用隔离内网时，全部地址为私有 IPv4 或回环地址才允许 `SSL Mode=Disable`。多 Host 逐个检查，不自动降级。遇到 `28000` 核对成员出口地址和数据库访问规则，遇到 `28P01` 核对账号凭据。主备成员统一使用终端入口 URL，各自保留独立直连地址。

## 备用机 WebUI 与本机接口（1.0.0.193）

超级管理员在主节点使用登录会话和 CSRF 调用 `POST /api/v2/ha/configuration/maintenance-code`，提交 `groupId`、`nodeId`、`expectedEpoch`。核对固定地址和成员后直连，无需把凭据写入 URL。以下路径均相对于 `/api/v2/ha/local-maintenance/`，仅用 POST。`login` 的 `X-AK-Maintenance` 请求头携带 3 分钟单次码，其他调用改用登录返回的 `token`，有效期 15 分钟。不要记录请求头、请求码、授权码和安装码。

- `status` 查询成员、授权和升级状态，`logout` 结束本机会话。角色、进程或维护状态改变时重新取码。
- `license-request`、`license-import` 的 JSON 必须包含目标 `nodeId` 和 `groupId`。按目标安装的请求码单独签发。导入时另传 `confirmation=IMPORT` 和 `licenseCode`。保持参选状态。
- 以下操作需要已进入维护。`packages` 使用二进制流和 `X-AKStream-Package-Name` 文件名头。`start` 的 JSON 带目标身份、`upgradeId` 和 `confirmation=UPGRADE`。`keepalived` 用目标身份预览，应用需再传 `fingerprint` 和 `confirmation=APPLY`。
- `detach` 需目标身份、`confirmIndependentSetup=true` 和 `confirmation`（`DETACH` 加空格和完整节点 ID）。仅限操作者明确要求永久退组。之后进入本机独立配置，原成员不能直接恢复。不要自动重试。

## HA 在线版本与参选状态（1.0.0.194）

在已登录的主节点读取 `GET /api/v2/ha/overview`，仅在 `observation.membershipStatus=ok` 时按 `memberDetails[].nodeId` 关联成员。`online=true` 时使用该成员的 `version`，缺失表示旧成员未上报。不要从共享库的旧心跳或主节点版本推断备用机版本。`checkedAtUtc` 是租约采样时间。`supervisionAvailable=false` 表示监管条件未满足，缺失表示该成员未提供此信息。恢复参选后等待 `canTakeOver=true` 再安排交接。实际流量仍按各成员 `/api/v2/ha/ready` 的 HTTP 状态分配。

## 主备状态与升级回执（1.0.1.7）

从 `GET /api/v2/ha/overview` 的 `observation.memberDetails` 核对成员的 `memberAddress`、`runtimeId`、`reasonCode`、`version`、`online` 和 `canTakeOver`。字段未上报时不要从节点名称推测。成员观察不代替就绪探针。通过 `GET /api/v2/system/upgrades/ha` 核对 `batch.plan.id`、原主节点、当前主节点和步骤状态。下载、分发阶段使用 bytes/total，核验进度只计 Succeeded。Unconfirmed 时读取原主升级记录，禁止据此自动重复执行。

## HA 录像传输（1.0.1.7）

`GET /api/v2/recording/storage/transfers` 用 `isAutomatic=true` 筛日常上传，false 筛手动迁移，省略时查询全部。各取最近 200 项，返回 `originNodeId`、`executionNodeId` 和 `canRetry`。仅在允许重试时向 `POST /api/v2/recording/storage/transfers/{id}/control` 提交 `action=retry` 和当前 `expectedFencingToken`。409 且错误码为 `storage_revision_conflict` 时重新读取状态，避免自动重复提交。确认归档成功需核对 `state` 和 `verifiedBytes`。

## HA 日志文件（1.0.1.5）

`GET /api/v2/system/logs/catalog` 的 `nodeId` 标识响应节点，`haEnabled` 与 `members` 表示主备和同步状态。响应成员的 `policy` 返回 `retentionDays`、`cleanupEnabled`、`configuredMegabytes` 和 `activeMegabytes`，保存的分卷大小与启动值不一致时提示重启。文件及命中行的 `sourceNodeId` 标识来源。对 `POST /api/v2/system/logs/read` 提交 `sourceNodeId` 限定来源，省略即查全部可见来源。续页保持相同来源和筛选条件。切主后遇到 409 重新取目录，不能复用旧成员的游标和文件 ID。离线副本存在同步延迟。批量下载按来源分目录。

## 时钟、日志文件与参数变更（1.0.0.194）

- `GET /api/v2/system/clock` 需要已认证身份。`unixMilliseconds` 是服务器时刻，`timeZoneId` 是生效时区，`configuredTimeZoneId` 是配置值。首次配置使用 `identity.timeZoneId`。时间无偏移量时保留原业务墙钟读数，明确带偏移的时刻只转换一次。
- 1.0.1.0 起，目录返回应用日期 `today`、生效时区 `timeZoneId` 和每个文件的 `logDate`。使用文件名的轮转日，缺失时用应用时区的最后修改日。日期为 `yyyy-MM-dd` 字符串。按日搜索时将同一日期传给 `fromDate` 和 `toDate`，日期区间包含首尾，`fileNameContains` 可叠加文件名筛选。续读时原样保留筛选条件。按日期打包时，从同一成员的目录按 `logDate` 选出 `fileId`，向归档接口提交 `nodeId` 和 `fileIds`。归档内容为完整文件。
- `GET /api/v2/system/logs/catalog` 与 `POST /api/v2/system/logs/read` 要求 `system.logs.view`。用目录返回的 `nodeId` 绑定请求。单文件使用 `fileId`，全局搜索省略它并提交 `keyword`。续页传回 `cursorFileId` 与 `offset`，取上页的 `nextFileId`、`nextOffset`。即使本页为空也要看是否有后续页。
- `GET /api/v2/system/logs/files/{fileId}/download` 和 `POST /api/v2/system/logs/files/archive` 要求 `system.logs.download`。打包提交 `nodeId` 与 `fileIds` 数组。按二进制流保存响应，限制每批 100 个、合计 256 MB。
- 实例级配置预检省略节点选择，核对预检返回的节点。部署固定使用该节点 ID 和预期版本。切主或配置版本变化后重新预览，应用结果检查 `applied` 并回读有效配置。

## 1.0.0.194 修订版运维补充

- 维护成员的 `packages` 预检和 `start` 确认均允许同版正式包，低版本仍被拒绝。覆盖会重启进程，务必核对目标成员与 SHA-256，不能自动重试。
- GB28181 端口范围可通过全局配置预检和部署，一次提交 `AkStream:Zlm:Managed:RtpPortRange:Start`、`AkStream:Zlm:Managed:RtpPortRange:End`、`AkStream:Zlm:Managed:SendRtpPortRange:Start` 和 `AkStream:Zlm:Managed:SendRtpPortRange:End` 的修改。配置版本、目标成员及预期生效方式均需确认。保存后在维护窗口重启托管媒体并核对 `GET /api/v2/system/runtime/ports`。

## 国标设备回放与语音

对设备查询成功后仍收到 SIP 486，应检查同设备所有直播会话，包含音频辅助通道。通过 `/api/v2/gb28181/state-model` 确认 guardedLivePause。仅在获准中断未录制的目标直播后向 `/api/v2/gb28181/live/stop` 传设备、协议通道、expectedChannelId（统一通道）和 expectedSessionId。确认停止后再播放或下载。

对讲的 TargetID 应匹配设备反向 INVITE 的语音编号。已建立的会话可使用 `GET /api/v2/talk/sessions/{sessionId}/audio/ws`，子协议 `akstream-talk-pcma-v1`，等 ready 再发送 PCMA/8000，每 20 毫秒 160 字节。需要 devices.talk。传输握手及停止见[设备控制](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--guides--devices--control)。
