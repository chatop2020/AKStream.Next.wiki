# API 开发规则

## 调用与认证

基础地址使用部署方提供的 HTTPS 地址。业务后端请求头为 `Authorization: Bearer ak_pat_<完整令牌>`；JSON 使用 UTF-8，SDP、文件、multipart 和 WebSocket 按契约处理。请求超时不代表未执行；写请求不无条件重放。保存状态码、Content-Type、code/errorCode、message、traceId 和服务端实际提供的 retryable；缺字段保持未知。

先调用 `/api/v2/third-party/capabilities` 确认有效权限，再读取 `/api/v2/security/permissions` 对应公开权限定义。便捷能力分类不代表通用管理 API 被禁用。准确权限在 `api-operations.md` 和 OpenAPI `x-akstream-permission`；还有资源/角色/配置约束时读取任务指南。`authenticated` 表示需有效身份；内部服务接口不会进入本契约，空权限不是生产安全豁免，`*` 表示该路由要求超级权限。

普通 API Token 不能读取在线 Swagger；使用离线 OpenAPI。浏览器不保存长期 Token，可由自己的后端转发获准的操作。修改公开 WebUI 时保留 Cookie/CSRF、登录刷新和结构化失败反馈；不能把后端 Token 塞入 WebUI 编译配置。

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

安装接口覆盖 catalog、文件目录的 roots/browse/directories/validate、database/test、detect/network、detect/nginx、notifications/test、media/build 的 inspect/status/start、preflight 和 complete。精确字段使用 OpenAPI 的 FirstRun 请求模型和 `guides/development/local-run.md`。先验证配置和预检，再按明确的安装任务提交 complete；不要为普通业务接入把已经安装的实例重置为安装模式。目录创建、媒体构建和最终安装会改变环境，不在普通连通性测试中自动执行。

## 一个真实直播闭环

业务后端调用 `GET /api/v2/third-party/channels?page=1&pageSize=50`，取 channelId。离线普通通道在具备 channels.manage 时 `POST /api/v2/third-party/channels/{channelId}/start`，保存命令标识，查询流到 Online；GB28181 的协议会话流程见国标指南。

再 `POST /api/v2/third-party/channels/{channelId}/playback-lease`，请求体例子：`{"protocols":["http-flv","http-fmp4","hls"],"leaseSeconds":120,"absoluteLifetimeSeconds":43200}`。后端只将 `sources[].url` 交给获准用户。到 renewAfter 用同一 Token 续租，播放器无需更换 URL；到绝对期限或收权后重新走业务授权。停止通道与撤销某个播放租约是不同操作。

401 检查 Token/账号/IP/时效；403 不自动扩大权限；404 核对版本、ID 和可见范围；409 先查状态；429 按 Retry-After 退避。批量动作检查 succeeded/failed 每项。非 2xx 不一定同一 JSON 结构，204 不强制解析 JSON。分页、时间单位、枚举大小写、可空字段和默认值均按 OpenAPI 与指南，时间保留 UTC/时区信息。


单实例 API 行为与迁移边界见 `guides/deployment/single-mediaserver.md`。兼容路径中的节点/范围字段仍须传真实标识，未知目标不会自动回退。


## 189：录像检索规则与配置状态

录像检索参与范围使用 `GET/PUT /api/v2/ai/configuration`、`GET /api/v2/ai/configuration/plan` 和 `POST /api/v2/ai/configuration/apply` 管理，权限为 `system.config.view/manage`，参与生效仍需录像与智能检索授权。保留 GET 返回的 `recordingSearchRulesManaged` 以及完整稳定来源标识；兼容字段 `draft` 代表已保存但未必已应用的配置，不应在产品界面称为草稿。

`recordingSearch` 响应描述规则是否已接管、检索服务开关、统一模型/默认采样、有效规则与参与通道。旧通道 `recordingSearchEnabled` 保留为有效范围投影/兼容读取，189 起通道创建/更新/激活不能改变该值，只可省略或原值透传。不要继续生成通道勾选入口或直接写数据库。

首次 GET 自动承接原范围，保存不改变运行，显式应用才按已启用规则来源并集更新。新参与源必须可关联已配置录像的本实例通道；离线可预置。189–191 节点检索模型和采样使用检索服务统一值；192 起每规则独立设置目标 FPS，索引模型仍共享。详见 `guides/video/intelligent-search.md`。

UI 使用“新建规则、保存规则、未保存、已保存待应用、已启用/停用”。状态为已应用不代表外部源、模型、硬件或训练均已就绪；读取实际运行状态确认结果。

189–191 的启用检索规则共用同一算力策略、检索服务模型和采样频率；不同规则选择各自参与范围。混用检索策略时部署检查会阻止应用，不能把保存成功解释为分别调度成功。


## 190：本机待绑定规则与保存错误定位

交付 WebUI 的旧示例/文本来源配置单独保留为本机待绑定规则；在用户明确重新绑定之前不进入公开 AI 配置的 `tasks`。本机缓存字段 `pendingTasks` 不是服务端契约字段，不应复制到 API 任务列表。服务端已有同 ID 的有效规则保持，不能因本机待绑定修改而删除。示例或文字来源直接提交 API 仍返回 400，消息含具体规则名称及编号。保存成功不代表本机待绑定规则已提交或启用，不要按名称猜测通道身份。


## 192 起的目标帧率与全局自适应

`tasks[].fps` 是每路目标值，范围 0.01–60，保存/应用分离。全节点录像检索、YOLO 和其他 AI 规则通过统一资源仲裁，按实际等待与处理耗时调整有效速率；192–193 的策略 `maxFps` 是合计上限，不是每规则频率；194 默认自动模式不使用这个手动上限。不能把目标当作保底吞吐，也不能因降采样改写用户目标。

`GET /api/v2/ai/rules/status` 返回 `targetFps/effectiveFps/actualFps/capacityLimited/limitReason`；`sharedIndex=true` 时后两项速率及计数是共享通道索引，重叠规则采用最高目标复用。`policy_budget` 与 `global_compute_pressure` 分别表示预算与处理压力。旧客户端不得继续强制将检索规则 FPS 重置为 `recordingSearch.samplingFps`；后者仅为默认/兼容值。

策略按 ID 引用，重名显示须区分；不要按名称合并/删除策略或误把导入检索策略归入视频分析。参阅 `guides/video/intelligent-search.md`。

## 193 起清理未使用的重复检索策略

配置读取和保存会剔除未被任何规则引用的同类检索重复策略。读取不改变配置修订或实际运行；保存按正常修订检查持久清理结果。保留当前引用策略的 ID、资源与参数，停用规则的明确引用也保留。浏览器本机待绑定规则仍保留其来源和设置；不得为了恢复多余卡片重新创建“历史导入策略”。

## 194 起在线来源自动平衡

`policies[].automaticScheduling` 默认 `true`，自动按在线可执行来源的目标和资源进行有界调度，忽略保留的手动 `maxFps/maxConcurrency` 值；显式传 `false` 才启用手动总上限。规则目标仍是 `tasks[].fps`，不要因动态降采样改写目标。设备范围、隔离、内存及角色权限继续有效。

`GET /api/v2/ai/runtime` 的 `scheduler.sources` 返回当前参与来源的目标、`budgetFps` 调度参考上限、最大在途数、实际在途数及自动标记。来源键按不透明标识处理，不自行拆解。离线、停止录像、模型依赖缺失或索引队列达到保护水位时不保留流算力份额，恢复后自动加入；已有原生调用完成前仍持有资源。录像检索状态新增 `automaticScheduling`，自动模式的 `configuredInferenceFps` 表示在线目标合计，手动模式才表示固定上限。

实际完成速率只反映处理的新画面。输入帧率低于目标、媒体处理慢和模型吞吐不足应分别核查；不得重复提交同一帧来满足或伪造目标 FPS。保存与应用仍分离，不能把保存成功当作新参数已执行。
