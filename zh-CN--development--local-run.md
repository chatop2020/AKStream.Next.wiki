# 系统、运维与节点接口

这一层回答“平台是否正常、节点是否在线、配置是否生效、日志去哪里查”。业务系统通常只读取状态；配置、进程和节点生命周期操作应留给管理员。

本页覆盖 **224** 个接口。每一行都回答五件事：接口地址、它做什么、何时调用、如何确认完成、谁可以调用。参数字段的精确定义以同版本 OpenAPI 为准。

> “业务接口”可以由 WebUI 或第三方系统按权限调用；“管理员接口”需要后台管理员；“内部接口/内部回调”只允许产品组件之间使用。

## 系统与健康

| 接口 | 用途 | 什么时候用 | 调完看什么 | 身份 / 权限 | 主要输入 |
|---|---|---|---|---|---|
| `GET /api/v2/config/center` | 查看配置中心快照。 | 页面加载、刷新状态或按条件检索数据时调用。 | 以返回数据、分页总数和目标资源的当前状态为准。 | 管理员接口<br>`system.config.view` | 无业务参数 |
| `PUT /api/v2/config/center` | 按白名单更新 JSON 配置。 | 用户提交业务动作或配置变更时调用。 | 重新读取目标资源，确认保存值和运行状态都已更新。 | 管理员接口<br>`system.config.manage` | AkConfigurationPatchRequest |
| `GET /api/v2/config/raw` | 查看受控原始 JSON 配置文件。 | 页面加载、刷新状态或按条件检索数据时调用。 | 以返回数据、分页总数和目标资源的当前状态为准。 | 管理员接口<br>`system.config.raw.manage` | fileName |
| `PUT /api/v2/config/raw` | 确认写入原始 JSON 配置。 | 用户提交业务动作或配置变更时调用。 | 重新读取目标资源，确认保存值和运行状态都已更新。 | 管理员接口<br>`system.config.raw.manage` | AkRawConfigurationApplyRequest |
| `POST /api/v2/config/raw/plan` | 预览原始 JSON 配置差异。 | 准备执行变更前先调用，用来预览影响范围，确认无误后再调用真正执行接口。 | 返回的是计划或评估结果，不会自动执行真正变更。 | 管理员接口<br>`system.config.raw.manage` | AkRawConfigurationPlanRequest |
| `GET /api/v2/config/runtime` | 查看.NET Runtime / GC 配置。 | 页面加载、刷新状态或按条件检索数据时调用。 | 以返回数据、分页总数和目标资源的当前状态为准。 | 管理员接口<br>`system.config.view` | 无业务参数 |
| `PUT /api/v2/config/runtime` | 确认写入 .NET Runtime / GC 配置。 | 用户提交业务动作或配置变更时调用。 | 重新读取目标资源，确认保存值和运行状态都已更新。 | 管理员接口<br>`system.config.manage` | AkRuntimeConfigurationApplyRequest |
| `POST /api/v2/config/runtime/plan` | 预览 .NET Runtime / GC 配置差异。 | 准备执行变更前先调用，用来预览影响范围，确认无误后再调用真正执行接口。 | 返回的是计划或评估结果，不会自动执行真正变更。 | 管理员接口<br>`system.config.manage` | AkRuntimeConfigurationPlanRequest |
| `GET /api/v2/events/outbox` | 查询 Outbox 事件。 | 页面加载、刷新状态或按条件检索数据时调用。 | 以返回数据、分页总数和目标资源的当前状态为准。 | 业务接口<br>`system.logs.view` | page、pageSize |
| `GET /api/v2/events/runtime/info` | 查询运行状态 WebSocket 协议说明。 | 在展示功能、生成表单或发起控制前，先用它确认当前版本和目标设备真正支持什么。 | 以返回数据、分页总数和目标资源的当前状态为准。 | 业务接口<br>`authenticated` | 无业务参数 |
| `GET /api/v2/events/runtime/ws` | 建立已认证的运行状态 WebSocket。 | 页面加载、刷新状态或按条件检索数据时调用。 | 连接升级为 WebSocket 只是开始；还要处理鉴权失败、断线重连和事件序号。 | 业务接口<br>`authenticated` | 无业务参数 |
| `GET /api/v2/ha/configuration` | 查看本成员HA配置、凭据设置状态及当前运行角色。 | 直接检查单个成员的当前状态。 | 以返回数据、分页总数和目标资源的当前状态为准。 | 业务接口<br>`system.config.view` | 无业务参数 |
| `PUT /api/v2/ha/configuration` | 保存本成员HA部署配置，备份原文件，重启后生效。 | 配置本成员时核对身份和依赖。 | 保存本成员配置后受控重启，再核对角色与就绪状态。 | 业务接口<br>`system.config.manage` | HaConfigurationRequest |
| `POST /api/v2/ha/configuration/join-package` | 当前主节点为指定备用成员导出加密加入包。 | 配置本成员时核对身份和依赖。 | 超级管理员登录当前主节点后，指定目标实例和直连地址。文件与口令分开保管。 | 业务接口<br>`*` | HaJoinExportRequest |
| `POST /api/v2/ha/configuration/maintenance` | 暂停或恢复指定 HA 成员参选，保留业务数据与配置。 | 配置本成员时核对身份和依赖。 | 超级管理员在当前主节点提交目标成员和任期。主节点维护须确认交接，恢复时不抢主。 | 业务接口<br>`*` | HaMaintenanceRequest |
| `POST /api/v2/ha/configuration/maintenance-code` | 为指定在线备用或维护成员签发 3 分钟一次性维护码。 | 配置本成员时核对身份和依赖。 | 超级管理员在主节点指定在线备用或维护成员、业务组和当前任期。一次性维护码 3 分钟有效，请勿记录。 | 业务接口<br>`*` | HaMaintenanceCodeRequest |
| `POST /api/v2/ha/configuration/member-template` | 导出独立备用成员的HA覆盖层，不包含秘密或业务库凭据。 | 配置本成员时核对身份和依赖。 | 复核检查结果或模板内容。此操作不会切换主备。 | 业务接口<br>`system.config.manage` | HaMemberTemplateRequest |
| `POST /api/v2/ha/configuration/test` | 只读测试etcd或Consul地址、认证与端点一致性。 | 配置本成员时核对身份和依赖。 | 复核检查结果或模板内容。此操作不会切换主备。 | 业务接口<br>`system.config.manage` | HaConfigurationRequest |
| `POST /api/v2/ha/configuration/validate` | 检查本成员HA参数及配置并发指纹，不选主或写入。 | 配置本成员时核对身份和依赖。 | 复核检查结果或模板内容。此操作不会切换主备。 | 业务接口<br>`system.config.manage` | HaConfigurationRequest |
| `GET /api/v2/ha/live` | 查看本进程存活与HA角色的最小状态。 | 直接检查单个成员的当前状态。 | 查看进程或成员角色。流量准入另查 /api/v2/ha/ready。 | 公开入口<br>`公开认证流程` | 无业务参数 |
| `POST /api/v2/ha/local-maintenance/detach` | 确认彻底退出原 HA 组，保留录像并回到独立首次配置。 | 配置本成员时核对身份和依赖。 | 直连备用成员。升级、修改入口与退组需先进入维护。X-AK-Maintenance 请求头在 login 时传一次性维护码，之后使用返回的本机会话。只处理本机操作，详情见主备部署说明。 | 业务接口<br>`maintenance-session` | X-AK-Maintenance（必填）、HaLocalActionRequest |
| `POST /api/v2/ha/local-maintenance/keepalived` | 预览或确认本机已有 VIP 的就绪检查。 | 配置本成员时核对身份和依赖。 | 直连备用成员。升级、修改入口与退组需先进入维护。X-AK-Maintenance 请求头在 login 时传一次性维护码，之后使用返回的本机会话。只处理本机操作，详情见主备部署说明。 | 业务接口<br>`maintenance-session` | X-AK-Maintenance（必填）、HaLocalActionRequest |
| `POST /api/v2/ha/local-maintenance/license-import` | 仅在当前备用或维护成员校验并导入本机授权。 | 配置本成员时核对身份和依赖。 | 直连备用成员。升级、修改入口与退组需先进入维护。X-AK-Maintenance 请求头在 login 时传一次性维护码，之后使用返回的本机会话。只处理本机操作，详情见主备部署说明。 | 业务接口<br>`maintenance-session` | X-AK-Maintenance（必填）、HaLocalActionRequest |
| `POST /api/v2/ha/local-maintenance/license-request` | 查看本机离线授权请求码。 | 配置本成员时核对身份和依赖。 | 直连备用成员。升级、修改入口与退组需先进入维护。X-AK-Maintenance 请求头在 login 时传一次性维护码，之后使用返回的本机会话。只处理本机操作，详情见主备部署说明。 | 业务接口<br>`maintenance-session` | X-AK-Maintenance（必填）、HaLocalActionRequest |
| `POST /api/v2/ha/local-maintenance/login` | 在指定备用或维护成员兑换一次性维护码。 | 配置本成员时核对身份和依赖。 | 直连备用成员。升级、修改入口与退组需先进入维护。X-AK-Maintenance 请求头在 login 时传一次性维护码，之后使用返回的本机会话。只处理本机操作，详情见主备部署说明。 | 业务接口<br>`maintenance-code` | X-AK-Maintenance（必填） |
| `POST /api/v2/ha/local-maintenance/logout` | 注销本机维护会话。 | 配置本成员时核对身份和依赖。 | 直连备用成员。升级、修改入口与退组需先进入维护。X-AK-Maintenance 请求头在 login 时传一次性维护码，之后使用返回的本机会话。只处理本机操作，详情见主备部署说明。 | 业务接口<br>`maintenance-session` | X-AK-Maintenance（必填） |
| `POST /api/v2/ha/local-maintenance/packages` | 向本机维护区上传并预检正式升级包。 | 配置本成员时核对身份和依赖。 | 直连备用成员。升级、修改入口与退组需先进入维护。X-AK-Maintenance 请求头在 login 时传一次性维护码，之后使用返回的本机会话。只处理本机操作，详情见主备部署说明。 | 业务接口<br>`maintenance-session` | X-AK-Maintenance（必填）、Stream |
| `POST /api/v2/ha/local-maintenance/start` | 确认并启动维护成员本机升级。 | 配置本成员时核对身份和依赖。 | 直连备用成员。升级、修改入口与退组需先进入维护。X-AK-Maintenance 请求头在 login 时传一次性维护码，之后使用返回的本机会话。只处理本机操作，详情见主备部署说明。 | 业务接口<br>`maintenance-session` | X-AK-Maintenance（必填）、HaLocalActionRequest |
| `POST /api/v2/ha/local-maintenance/status` | 查询本机维护状态、版本和升级任务。 | 配置本成员时核对身份和依赖。 | 直连备用成员。升级、修改入口与退组需先进入维护。X-AK-Maintenance 请求头在 login 时传一次性维护码，之后使用返回的本机会话。只处理本机操作，详情见主备部署说明。 | 业务接口<br>`maintenance-session` | X-AK-Maintenance（必填） |
| `GET /api/v2/ha/overview` | 查看运行中的 HA 角色、协调服务成员、本机 VIP 与 Keepalived 状态。 | 管理员在运行总览核对角色、租约、入口和告警。 | 核对 memberDetails 的在线成员版本和 canTakeOver，旧成员未上报版本时不要沿用历史心跳。流量准入仍查 ready。 | 业务接口<br>`system.config.view` | 无业务参数 |
| `GET /api/v2/ha/ready` | 查看HA流量接管就绪状态。 | 直接检查单个成员的当前状态。 | HA 入口只接收 200。单机、备用、接管中或依赖异常返回 503。 | 公开入口<br>`公开认证流程` | 无业务参数 |
| `GET /api/v2/ha/status` | 查看本机HA业务执行资格。 | 直接检查单个成员的当前状态。 | 查看进程或成员角色。流量准入另查 /api/v2/ha/ready。 | 公开入口<br>`公开认证流程` | 无业务参数 |
| `GET /api/v2/setup/catalog` | 查看首次配置选项。 | 仅在安装模式下使用本机安装码。 | 带 X-AK-Setup-Token。检查返回的状态、检查项或失败原因。 | 仅首次初始化<br>`setup-token` | X-AK-Setup-Token（必填） |
| `POST /api/v2/setup/complete` | 提交首次配置并查看结果。 | 仅在安装模式下使用本机安装码。 | 确认安装结果和重启提示，再从业务入口登录。超时先查安装状态。 | 仅首次初始化<br>`setup-token` | X-AK-Setup-Token（必填）、FirstRunInstallationRequest |
| `POST /api/v2/setup/database/test` | 测试安装数据库连接。 | 仅在安装模式下使用本机安装码。 | 只读预览。先看 databaseExists 和 recreateRequired。清表须确认库名或文件名并携带本次 resetFingerprint。 | 仅首次初始化<br>`setup-token` | X-AK-Setup-Token（必填）、FirstRunDatabaseInput |
| `GET /api/v2/setup/detect/network` | 检查安装网络环境。 | 仅在安装模式下使用本机安装码。 | 带 X-AK-Setup-Token。检查返回的状态、检查项或失败原因。 | 仅首次初始化<br>`setup-token` | X-AK-Setup-Token（必填） |
| `POST /api/v2/setup/detect/nginx` | 检查 HTTPS 代理环境。 | 仅在安装模式下使用本机安装码。 | 带 X-AK-Setup-Token。检查返回的状态、检查项或失败原因。 | 仅首次初始化<br>`setup-token` | X-AK-Setup-Token（必填）、FirstRunEnvironmentDetectionRequest |
| `POST /api/v2/setup/files/browse` | 浏览安装目录。 | 仅在安装模式下使用本机安装码。 | 带 X-AK-Setup-Token。检查返回的状态、检查项或失败原因。 | 仅首次初始化<br>`setup-token` | X-AK-Setup-Token（必填）、FirstRunPathRequest |
| `POST /api/v2/setup/files/directories` | 创建安装目录。 | 仅在安装模式下使用本机安装码。 | 带 X-AK-Setup-Token。检查返回的状态、检查项或失败原因。 | 仅首次初始化<br>`setup-token` | X-AK-Setup-Token（必填）、FirstRunDirectoryCreateRequest |
| `GET /api/v2/setup/files/roots` | 列出安装目录选择入口。 | 仅在安装模式下使用本机安装码。 | 带 X-AK-Setup-Token。检查返回的状态、检查项或失败原因。 | 仅首次初始化<br>`setup-token` | X-AK-Setup-Token（必填） |
| `POST /api/v2/setup/files/validate` | 验证安装目录。 | 仅在安装模式下使用本机安装码。 | 带 X-AK-Setup-Token。检查返回的状态、检查项或失败原因。 | 仅首次初始化<br>`setup-token` | X-AK-Setup-Token（必填）、FirstRunPathRequest |
| `POST /api/v2/setup/ha/groups` | 只读列出指定协调服务和键前缀下可见的 HA 业务组及成员。 | 仅在安装模式下使用本机安装码。 | 指定协调地址和前缀，只读查询可见业务组和成员。选择后仍需核对组密钥。 | 仅首次初始化<br>`setup-token` | X-AK-Setup-Token（必填）、FirstRunHaInput |
| `POST /api/v2/setup/ha/import-join-package` | 导入主节点生成的加密备用加入包，返回本次安装临时凭据，最终确认前不落盘。 | 仅在安装模式下使用本机安装码。 | 在备用安装页面导入加密加入包。临时凭据仅供本次 Join，确认前不写本机密钥。 | 仅首次初始化<br>`setup-token` | X-AK-Setup-Token（必填）、FirstRunJoinImport |
| `POST /api/v2/setup/ha/remove-stopped-group` | 确认旧成员全部停用后按检查快照删除指定 etcd 业务组的协调记录，保留业务库和录像。 | 仅在停用所有旧成员并人工确认放弃原组后调用。 | 立即清理指定 etcd 组的协调记录，保留业务库与录像。预览有效期 5 分钟。超时请重新检查，禁止自动重试。 | 仅首次初始化<br>`setup-token` | X-AK-Setup-Token（必填）、FirstRunGroupRemoval |
| `POST /api/v2/setup/ha/shared-database` | 检查加入业务组所用的共享数据库。 | 仅在安装模式下使用本机安装码。 | 加入模式只读核对业务库、账号和存储凭据。失败时检查原组密钥和库名。 | 仅首次初始化<br>`setup-token` | X-AK-Setup-Token（必填）、FirstRunInstallationRequest |
| `POST /api/v2/setup/ha/test` | 测试首次安装的 HA 协调服务。 | 仅在安装模式下使用本机安装码。 | 检查 success、errors 和 details。组已存在时显示成员与活跃租约，先让用户选择加入或换名。 | 仅首次初始化<br>`setup-token` | X-AK-Setup-Token（必填）、FirstRunInstallationRequest |
| `GET /api/v2/setup/media/build/inspect` | 检查媒体服务准备条件。 | 仅在安装模式下使用本机安装码。 | 带 X-AK-Setup-Token。检查返回的状态、检查项或失败原因。 | 仅首次初始化<br>`setup-token` | sourceMode、X-AK-Setup-Token（必填） |
| `POST /api/v2/setup/media/build/start` | 启动媒体服务准备任务。 | 仅在安装模式下使用本机安装码。 | 带 X-AK-Setup-Token。检查返回的状态、检查项或失败原因。 | 仅首次初始化<br>`setup-token` | X-AK-Setup-Token（必填）、FirstRunMediaBuildRequest |
| `GET /api/v2/setup/media/build/status` | 查看媒体服务准备状态。 | 仅在安装模式下使用本机安装码。 | 带 X-AK-Setup-Token。检查返回的状态、检查项或失败原因。 | 仅首次初始化<br>`setup-token` | X-AK-Setup-Token（必填） |
| `POST /api/v2/setup/notifications/test` | 测试通知配置。 | 仅在安装模式下使用本机安装码。 | 带 X-AK-Setup-Token。检查返回的状态、检查项或失败原因。 | 仅首次初始化<br>`setup-token` | X-AK-Setup-Token（必填）、FirstRunNotificationInput |
| `POST /api/v2/setup/preflight` | 预检首次配置。 | 仅在安装模式下使用本机安装码。 | 检查 success、errors、warnings 和最终端口。预检不执行清表。 | 仅首次初始化<br>`setup-token` | X-AK-Setup-Token（必填）、FirstRunInstallationRequest |
| `GET /api/v2/setup/status` | 查看安装状态。 | 安装前先判断入口模式。 | 公开查询安装状态，无需安装码。 | 公开入口<br>`公开认证流程` | 无业务参数 |
| `POST /api/v2/setup/storage/test` | 测试首次安装的录像存储。 | 仅在安装模式下使用本机安装码。 | 仅使用专属探测对象验证上传、读回、Range 和删除。 | 仅首次初始化<br>`setup-token` | X-AK-Setup-Token（必填）、FirstRunObjectStorageInput |
| `POST /api/v2/setup/vector/test` | 测试首次安装的向量服务。 | 仅在安装模式下使用本机安装码。 | 只读检查。选择 pgvector 时核对目标库、vector 扩展和 Schema 权限。待建库在第 10 步才创建。 | 仅首次初始化<br>`setup-token` | X-AK-Setup-Token（必填）、FirstRunVectorInput |
| `GET /api/v2/system/api-docs` | 跳转到受登录保护的 Knife4j API 文档。 | 页面加载、刷新状态或按条件检索数据时调用。 | 以返回数据、分页总数和目标资源的当前状态为准。 | 诊断接口<br>`system.view` | 无业务参数 |
| `GET /api/v2/system/background-tasks` | 查询当前进程后台任务注册结果。 | 页面加载、刷新状态或按条件检索数据时调用。 | 以返回数据、分页总数和目标资源的当前状态为准。 | 业务接口<br>`system.view` | 无业务参数 |
| `GET /api/v2/system/clock` | 查看当前响应节点的应用时间、运行时区、偏移量及待重启配置。 | 页面加载、刷新状态或按条件检索数据时调用。 | 以返回数据、分页总数和目标资源的当前状态为准。 | 业务接口<br>`authenticated` | 无业务参数 |
| `POST /api/v2/system/config/deploy` | 部署配置版本。 | 用户提交业务动作或配置变更时调用。 | 重新读取目标资源，确认保存值和运行状态都已更新。 | 管理员接口<br>`system.config.manage` | SystemConfigDeployRequest |
| `GET /api/v2/system/config/effective` | 查看带来源和生效方式的有效配置。 | 页面加载、刷新状态或按条件检索数据时调用。 | 以返回数据、分页总数和目标资源的当前状态为准。 | 管理员接口<br>`system.config.view` | scopeType、scopeId |
| `POST /api/v2/system/config/plan` | 预览白名单配置差异和最高生效级别。 | 准备执行变更前先调用，用来预览影响范围，确认无误后再调用真正执行接口。 | 返回的是计划或评估结果，不会自动执行真正变更。 | 管理员接口<br>`system.config.manage` | SystemConfigPlanRequest |
| `GET /api/v2/system/config/revisions` | 查看配置版本历史。 | 页面加载、刷新状态或按条件检索数据时调用。 | 以返回数据、分页总数和目标资源的当前状态为准。 | 管理员接口<br>`system.config.view` | scopeType、scopeId、limit |
| `POST /api/v2/system/config/rollback` | 回滚到历史配置版本。 | 用户提交业务动作或配置变更时调用。 | 重新读取目标资源，确认保存值和运行状态都已更新。 | 管理员接口<br>`system.config.manage` | SystemConfigRollbackRequest |
| `GET /api/v2/system/config/scopes` | 列出当前实例及托管媒体服务的兼容配置范围。 | 页面加载、刷新状态或按条件检索数据时调用。 | 以返回数据、分页总数和目标资源的当前状态为准。 | 管理员接口<br>`system.config.view` | 无业务参数 |
| `POST /api/v2/system/config/wizard/apply` | 确认后分组应用向导计划。 | 用户提交业务动作或配置变更时调用。 | 重新读取目标资源，确认保存值和运行状态都已更新。 | 管理员接口<br>`system.config.manage` | ConfigurationWizardApplyRequest |
| `GET /api/v2/system/config/wizard/assessment` | 评估目标节点资源、媒体负载、流媒体配置可读性和端口环境。 | 页面加载、刷新状态或按条件检索数据时调用。 | 以返回数据、分页总数和目标资源的当前状态为准。 | 管理员接口<br>`system.config.view` | nodeId |
| `GET /api/v2/system/config/wizard/catalog` | 查看AKStream.Next、流媒体服务与宿主机的完整向导参数目录。 | 页面加载、刷新状态或按条件检索数据时调用。 | 以返回数据、分页总数和目标资源的当前状态为准。 | 管理员接口<br>`system.config.view` | nodeId |
| `POST /api/v2/system/config/wizard/plan` | 把选中的向导建议转换为 AKStream、流媒体服务、宿主和外部操作计划。 | 准备执行变更前先调用，用来预览影响范围，确认无误后再调用真正执行接口。 | 返回的是计划或评估结果，不会自动执行真正变更。 | 管理员接口<br>`system.config.manage` | ConfigurationWizardPlanRequest |
| `POST /api/v2/system/config/wizard/recommend` | 按业务峰值、延迟与弱网目标逐项生成配置建议。 | 用户提交业务动作或配置变更时调用。 | 重新读取目标资源，确认保存值和运行状态都已更新。 | 管理员接口<br>`system.config.manage` | ConfigurationWizardRecommendRequest |
| `GET /api/v2/system/console/summary` | 查看系统中枢运行总览。 | 做页面概览、运行监控或排障时调用。 | 以返回数据、分页总数和目标资源的当前状态为准。 | 业务接口<br>`system.view` | 无业务参数 |
| `GET /api/v2/system/data-retention/cleanup/preview` | 预览中间数据保留清理范围。 | 准备执行变更前先调用，用来预览影响范围，确认无误后再调用真正执行接口。 | 返回的是计划或评估结果，不会自动执行真正变更。 | 业务接口<br>`system.config.view` | actor、reason |
| `POST /api/v2/system/data-retention/cleanup/run-once` | 立即执行一轮中间数据保留清理。 | 用户明确确认删除或清理后调用；调用前应先展示影响范围。 | 重新读取目标资源，确认保存值和运行状态都已更新。 | 业务接口<br>`system.config.manage` | DataRetentionCleanupRunRequest |
| `GET /api/v2/system/database-schema-audit` | GET /api/v2/system/database-schema-audit。 | 页面加载、刷新状态或按条件检索数据时调用。 | 以返回数据、分页总数和目标资源的当前状态为准。 | 业务接口<br>`system.view` | includeDdl、maxDdlChars |
| `POST /api/v2/system/filesystem/directories` | 在当前服务器目录中创建并回读验证一个直接子目录。 | 用户提交业务动作或配置变更时调用。 | 重新读取目标资源，确认保存值和运行状态都已更新。 | 管理员接口<br>`system.config.manage` | SystemDirectoryCreateRequest |
| `GET /api/v2/system/filesystem/entries` | 按配置字段语义浏览当前服务所在服务器的目录或文件。 | 页面加载、刷新状态或按条件检索数据时调用。 | 以返回数据、分页总数和目标资源的当前状态为准。 | 管理员接口<br>`system.config.manage` | fieldPath（必填）、path |
| `GET /api/v2/system/filesystem/roots` | 列出当前服务所在服务器的文件系统选择入口。 | 页面加载、刷新状态或按条件检索数据时调用。 | 以返回数据、分页总数和目标资源的当前状态为准。 | 管理员接口<br>`system.config.manage` | fieldPath（必填） |
| `POST /api/v2/system/filesystem/validate` | 校验手写服务器路径的存在性、类型、读取权限与可执行权限。 | 用户提交业务动作或配置变更时调用。 | 重新读取目标资源，确认保存值和运行状态都已更新。 | 管理员接口<br>`system.config.manage` | SystemPathValidationRequest |
| `GET /api/v2/system/info` | 查看系统基础信息。 | 在展示功能、生成表单或发起控制前，先用它确认当前版本和目标设备真正支持什么。 | 以返回数据、分页总数和目标资源的当前状态为准。 | 业务接口<br>`system.view` | 无业务参数 |
| `GET /api/v2/system/legacy-api-coverage` | 列出已禁用 v1 路径对应的 v2 请求方法、地址及迁移差异。 | 页面加载、刷新状态或按条件检索数据时调用。 | 以返回数据、分页总数和目标资源的当前状态为准。 | 业务接口<br>`system.view` | 无业务参数 |
| `GET /api/v2/system/lifecycle/agents` | 查看Node Agent 在线和版本状态。 | 页面加载、刷新状态或按条件检索数据时调用。 | 以返回数据、分页总数和目标资源的当前状态为准。 | 管理员接口<br>`system.lifecycle.view` | 无业务参数 |
| `POST /api/v2/system/lifecycle/agents/{nodeId}/enrollment` | 创建一次性 Node Agent 注册码。 | 用户提交业务动作或配置变更时调用。 | 重新读取目标资源，确认保存值和运行状态都已更新。 | 管理员接口<br>`system.lifecycle.manage` | nodeId（必填）、CreateNodeAgentEnrollmentRequest |
| `GET /api/v2/system/lifecycle/operations` | 查看节点生命周期操作。 | 页面加载、刷新状态或按条件检索数据时调用。 | 以返回数据、分页总数和目标资源的当前状态为准。 | 管理员接口<br>`system.lifecycle.view` | nodeId、limit |
| `POST /api/v2/system/lifecycle/operations` | 创建受 Agent 执行的节点生命周期操作。 | 用户提交业务动作或配置变更时调用。 | 重新读取目标资源，确认保存值和运行状态都已更新。 | 管理员接口<br>`system.lifecycle.manage` | CreateNodeLifecycleOperationRequest |
| `POST /api/v2/system/logs/agent/sessions` | 围绕所选日志创建只读、多轮大语言模型智能诊断会话。 | 用户提交业务动作或配置变更时调用。 | 重新读取目标资源，确认保存值和运行状态都已更新。 | 业务接口<br>`system.logs.view` | LogDiagnosticAgentStartRequest |
| `GET /api/v2/system/logs/agent/sessions/{id}` | 查看日志智能诊断会话状态。 | 页面加载、刷新状态或按条件检索数据时调用。 | 以返回数据、分页总数和目标资源的当前状态为准。 | 业务接口<br>`system.logs.view` | id（必填） |
| `POST /api/v2/system/logs/agent/sessions/{id}/cancel` | 取消日志智能诊断当前轮次，不删除已经采集的会话证据。 | 用户提交业务动作或配置变更时调用。 | 重新读取目标资源，确认保存值和运行状态都已更新。 | 业务接口<br>`system.logs.view` | id（必填） |
| `GET /api/v2/system/logs/agent/sessions/{id}/events` | 增量读取日志智能诊断中的模型消息、工具参数、工具结果与最终结论。 | 页面加载、刷新状态或按条件检索数据时调用。 | 以返回数据、分页总数和目标资源的当前状态为准。 | 业务接口<br>`system.logs.view` | id（必填）、after |
| `POST /api/v2/system/logs/agent/sessions/{id}/messages` | 在已有日志智能诊断上下文中继续追问并允许模型追加只读查询。 | 用户提交业务动作或配置变更时调用。 | 重新读取目标资源，确认保存值和运行状态都已更新。 | 业务接口<br>`system.logs.view` | id（必填）、LogDiagnosticAgentMessageRequest |
| `GET /api/v2/system/logs/analysis/status` | 查看日志大语言模型分析能力状态，不返回 API Key。 | 做页面概览、运行监控或排障时调用。 | 以返回数据、分页总数和目标资源的当前状态为准。 | 业务接口<br>`system.logs.view` | 无业务参数 |
| `POST /api/v2/system/logs/analyze` | 选择服务器环形缓冲中的日志，自动关联原始上下文并进行大语言模型故障分析。 | 用户提交业务动作或配置变更时调用。 | 重新读取目标资源，确认保存值和运行状态都已更新。 | 业务接口<br>`system.logs.view` | LogAnalysisRequest |
| `GET /api/v2/system/logs/catalog` | 列出当前成员允许读取的应用日志文件、文件 ID、日志日期、大小、更新时间和应用时区。 | 页面加载、刷新状态或按条件检索数据时调用。 | 以返回数据、分页总数和目标资源的当前状态为准。 | 业务接口<br>`system.logs.view` | 无业务参数 |
| `GET /api/v2/system/logs/files/{fileId}/download` | 下载白名单目录内的日志文件。 | 页面加载、刷新状态或按条件检索数据时调用。 | 检查 Content-Type、文件长度或 Range 响应，不要按普通 JSON 解析。 | 业务接口<br>`system.logs.download` | fileId（必填）、nodeId |
| `POST /api/v2/system/logs/files/archive` | 打包下载选中的本机日志，最多 100 个文件、合计 256 MB。 | 用户提交业务动作或配置变更时调用。 | 重新读取目标资源，确认保存值和运行状态都已更新。 | 业务接口<br>`system.logs.download` | LogArchiveRequest |
| `GET /api/v2/system/logs/query` | 按来源、级别、关键字和 TraceId 查询系统日志。 | 页面加载、刷新状态或按条件检索数据时调用。 | 以返回数据、分页总数和目标资源的当前状态为准。 | 业务接口<br>`system.logs.view` | Source（必填）、FileId、Level、Keyword、TraceId、From、To、TailLines |
| `POST /api/v2/system/logs/read` | 按位置分页浏览日志，按当前文件、日期范围、文件名或全部文件搜索关键字。 | 用户提交业务动作或配置变更时调用。 | 重新读取目标资源，确认保存值和运行状态都已更新。 | 业务接口<br>`system.logs.view` | LogReadRequest |
| `GET /api/v2/system/logs/sources` | 列出系统日志来源、集群节点、媒体服务和安全文件标识。 | 页面加载、刷新状态或按条件检索数据时调用。 | 以返回数据、分页总数和目标资源的当前状态为准。 | 业务接口<br>`system.logs.view` | 无业务参数 |
| `GET /api/v2/system/logs/stream` | 以 NDJSON 长连接实时输出可断线续传的 日志。 | 页面加载、刷新状态或按条件检索数据时调用。 | 以返回数据、分页总数和目标资源的当前状态为准。 | 业务接口<br>`system.logs.view` | after、sessionId、tail、nodeIds、mediaServerIds |
| `GET /api/v2/system/migration-audit` | 执行 迁移数据体检。 | 页面加载、刷新状态或按条件检索数据时调用。 | 以返回数据、分页总数和目标资源的当前状态为准。 | 业务接口<br>`system.view` | clusterId、includeSamples、sampleSize、includePassed |
| `POST /api/v2/system/migration-audit/removed-protocol-residues/cleanup` | 清理已移除协议历史残留数据。 | 用户明确确认删除或清理后调用；调用前应先展示影响范围。 | 重新读取目标资源，确认保存值和运行状态都已更新。 | 业务接口<br>`system.config.manage` | RemovedProtocolResidueCleanupRequest |
| `POST /api/v2/system/notifications/email/test` | 登录后台后测试系统 SMTP 运维通知配置。 | 用户提交业务动作或配置变更时调用。 | 重新读取目标资源，确认保存值和运行状态都已更新。 | 业务接口<br>`system.view` | SystemEmailTestRequest |
| `GET /api/v2/system/openapi-audit` | 审计 Swagger/Knife4j 接口文档质量。 | 页面加载、刷新状态或按条件检索数据时调用。 | 以返回数据、分页总数和目标资源的当前状态为准。 | 诊断接口<br>`system.view` | onlyProblems |
| `GET /api/v2/system/parity-audit` | 审计旧 AKStream 关键能力在 Next 中的覆盖关系。 | 页面加载、刷新状态或按条件检索数据时调用。 | 以返回数据、分页总数和目标资源的当前状态为准。 | 业务接口<br>`system.view` | clusterId、checkDatabase、includeDetails、includePassed |
| `GET /api/v2/system/readiness` | 执行系统验收检查。 | 页面加载、刷新状态或按条件检索数据时调用。 | 以返回数据、分页总数和目标资源的当前状态为准。 | 业务接口<br>`system.view` | checkDatabase、checkZlm |
| `GET /api/v2/system/roles` | 查看当前进程角色。 | 页面加载、刷新状态或按条件检索数据时调用。 | 以返回数据、分页总数和目标资源的当前状态为准。 | 业务接口<br>`system.view` | 无业务参数 |
| `GET /api/v2/system/runtime/diagnostics` | 查看当前 运行环境诊断。 | 页面加载、刷新状态或按条件检索数据时调用。 | 以返回数据、分页总数和目标资源的当前状态为准。 | 业务接口<br>`system.view` | 无业务参数 |
| `GET /api/v2/system/runtime/ports` | 按当前启用模块、实际配置和监听状态生成端口开放清单。 | 页面加载、刷新状态或按条件检索数据时调用。 | 以返回数据、分页总数和目标资源的当前状态为准。 | 业务接口<br>`system.view` | 无业务参数 |
| `GET /api/v2/system/runtime/tuning` | 查看当前宿主机白名单调优参数与执行能力。 | 页面加载、刷新状态或按条件检索数据时调用。 | 以返回数据、分页总数和目标资源的当前状态为准。 | 业务接口<br>`system.view` | 无业务参数 |
| `PUT /api/v2/system/runtime/tuning` | 通过 NodeAgent 与固定 root helper 应用并验证 Linux 宿主调优参数。 | 用户提交业务动作或配置变更时调用。 | 重新读取目标资源，确认保存值和运行状态都已更新。 | 业务接口<br>`system.host.manage` | HostTuningApplyRequest |
| `POST /api/v2/system/runtime/tuning/plan` | 预览 Linux 宿主句柄、IPv6 与 TCP 白名单参数差异。 | 准备执行变更前先调用，用来预览影响范围，确认无误后再调用真正执行接口。 | 返回的是计划或评估结果，不会自动执行真正变更。 | 业务接口<br>`system.host.manage` | HostTuningPlanRequest |
| `GET /api/v2/system/source-documentation-audit` | 审计服务端接口注释覆盖情况。 | 页面加载、刷新状态或按条件检索数据时调用。 | 以返回数据、分页总数和目标资源的当前状态为准。 | 诊断接口<br>`system.view` | onlyProblems、checkParameterAndReturnTags、maxResults |
| `GET /api/v2/system/swagger` | 跳转到受登录保护的 Swagger UI。 | 页面加载、刷新状态或按条件检索数据时调用。 | 以返回数据、分页总数和目标资源的当前状态为准。 | 诊断接口<br>`system.view` | 无业务参数 |
| `GET /api/v2/system/tasks` | 查看内置后台任务注册和运行状态。 | 页面加载、刷新状态或按条件检索数据时调用。 | 以返回数据、分页总数和目标资源的当前状态为准。 | 业务接口<br>`system.tasks.view` | 无业务参数 |
| `POST /api/v2/system/tasks/{taskName}/run` | 预览或人工执行受支持的内置任务。 | 用户提交业务动作或配置变更时调用。 | HTTP 成功只表示请求被接收；继续查询命令、任务、通道或会话状态，直到成功或失败终态。 | 业务接口<br>`system.tasks.execute` | taskName（必填）、RunSystemTaskRequest |
| `GET /api/v2/system/tls/acme` | 查看内置 .NET ACME、Let's Encrypt 证书、待验证订单和自动续签状态。 | 页面加载、刷新状态或按条件检索数据时调用。 | 以返回数据、分页总数和目标资源的当前状态为准。 | 业务接口<br>`system.config.view` | 无业务参数 |
| `POST /api/v2/system/tls/acme/apply-nginx` | 将已签发的正式 ACME 证书写入 Nginx 站点配置，校验成功后 Reload，失败自动恢复。 | 用户提交业务动作或配置变更时调用。 | 重新读取目标资源，确认保存值和运行状态都已更新。 | 业务接口<br>`system.config.manage` | 无业务参数 |
| `PUT /api/v2/system/tls/acme/automation` | 开启或关闭 每 12 小时的自动续签检查及 Nginx 自动 Reload。 | 用户提交业务动作或配置变更时调用。 | 重新读取目标资源，确认保存值和运行状态都已更新。 | 业务接口<br>`system.config.manage` | AcmeAutomationRequest |
| `POST /api/v2/system/tls/acme/complete` | 检查已生成的 HTTP/DNS 验证内容，完成 ACME 验证、CSR 和证书下载。 | 用户提交业务动作或配置变更时调用。 | 重新读取目标资源，确认保存值和运行状态都已更新。 | 业务接口<br>`system.config.manage` | AcmeCompleteRequest |
| `POST /api/v2/system/tls/acme/issue` | 使用 Let's Encrypt 测试或正式环境签发证书，并登记自动续签状态。 | 用户提交业务动作或配置变更时调用。 | 重新读取目标资源，确认保存值和运行状态都已更新。 | 业务接口<br>`system.config.manage` | AcmeCertificateRequest |
| `POST /api/v2/system/tls/acme/preflight` | 在签发前检查公网域名、HTTP 验证目录或手工 DNS TXT 前置条件。 | 用户提交业务动作或配置变更时调用。 | 重新读取目标资源，确认保存值和运行状态都已更新。 | 业务接口<br>`system.config.manage` | AcmeCertificateRequest |
| `POST /api/v2/system/tls/acme/prepare` | 由内置 .NET ACME 客户端创建订单并生成 HTTP 文件或 DNS TXT 验证内容。 | 用户提交业务动作或配置变更时调用。 | 重新读取目标资源，确认保存值和运行状态都已更新。 | 业务接口<br>`system.config.manage` | AcmeCertificateRequest |
| `POST /api/v2/system/tls/acme/renew` | 执行指定证书的续签演练或真实续签。 | 用户提交业务动作或配置变更时调用。 | 重新读取目标资源，确认保存值和运行状态都已更新。 | 业务接口<br>`system.config.manage` | AcmeRenewRequest |
| `GET /api/v2/system/tls/deployment` | 探测 Nginx、Kestrel、域名网络入口与 MediaServer 证书生效状态。 | 页面加载、刷新状态或按条件检索数据时调用。 | 以返回数据、分页总数和目标资源的当前状态为准。 | 业务接口<br>`system.config.view` | 无业务参数 |
| `POST /api/v2/system/tls/nginx/reload` | 校验成功后审计并重新加载 Nginx。 | 用户提交业务动作或配置变更时调用。 | 重新读取目标资源，确认保存值和运行状态都已更新。 | 业务接口<br>`system.config.manage` | NginxReloadRequest |
| `POST /api/v2/system/tls/nginx/template` | 生成不会自动落盘的 Nginx HTTPS/WSS 反向代理模板。 | 在展示功能、生成表单或发起控制前，先用它确认当前版本和目标设备真正支持什么。 | 重新读取目标资源，确认保存值和运行状态都已更新。 | 业务接口<br>`system.config.manage` | NginxTemplateRequest |
| `POST /api/v2/system/tls/nginx/validate` | 使用已探测的可执行文件和配置路径执行 nginx -t。 | 用户提交业务动作或配置变更时调用。 | 重新读取目标资源，确认保存值和运行状态都已更新。 | 业务接口<br>`system.config.manage` | 无业务参数 |
| `GET /api/v2/system/upgrades` | 查看当前实例最近的正式包升级记录和持久化执行状态。 | 页面加载、刷新状态或按条件检索数据时调用。 | 以返回数据、分页总数和目标资源的当前状态为准。 | 业务接口<br>`system.upgrade.view` | 无业务参数 |
| `GET /api/v2/system/upgrades/{id}` | 查看一个升级任务。 | 页面加载、刷新状态或按条件检索数据时调用。 | 以返回数据、分页总数和目标资源的当前状态为准。 | 业务接口<br>`system.upgrade.view` | id（必填） |
| `POST /api/v2/system/upgrades/{id}/start` | 二次确认后由本机高权限 NodeAgent 调度脱离主进程的升级事务。 | 用户提交业务动作或配置变更时调用。 | HTTP 成功只表示请求被接收；继续查询命令、任务、通道或会话状态，直到成功或失败终态。 | 业务接口<br>`system.upgrade.manage` | id（必填）、StartSystemUpgradeRequest |
| `GET /api/v2/system/upgrades/online` | 查看官网检查更新状态、当前平台对应正式包与版本覆盖。 | 页面加载、刷新状态或按条件检索数据时调用。 | 以返回数据、分页总数和目标资源的当前状态为准。 | 业务接口<br>`system.upgrade.view` | 无业务参数 |
| `POST /api/v2/system/upgrades/online/cancel` | 取消尚未进入升级调度的官网安装包下载。 | 用户提交业务动作或配置变更时调用。 | 重新读取目标资源，确认保存值和运行状态都已更新。 | 业务接口<br>`system.upgrade.manage` | 无业务参数 |
| `POST /api/v2/system/upgrades/online/check` | 立即检查官网稳定版更新。 | 用户提交业务动作或配置变更时调用。 | 重新读取目标资源，确认保存值和运行状态都已更新。 | 业务接口<br>`system.upgrade.manage` | 无业务参数 |
| `GET /api/v2/system/upgrades/online/download` | 查看当前实例官网升级包下载、预检与调度进度。 | 页面加载、刷新状态或按条件检索数据时调用。 | 检查 Content-Type、文件长度或 Range 响应，不要按普通 JSON 解析。 | 业务接口<br>`system.upgrade.view` | 无业务参数 |
| `POST /api/v2/system/upgrades/online/download` | 后台下载已选定官网正式包。 | 用户提交业务动作或配置变更时调用。 | 重新读取目标资源，确认保存值和运行状态都已更新。 | 业务接口<br>`system.upgrade.manage` | DownloadSystemUpdateRequest |
| `POST /api/v2/system/upgrades/packages` | 以流式请求体上传并预检当前平台正式升级包。 | 用户提交业务动作或配置变更时调用。 | 重新读取目标资源，确认保存值和运行状态都已更新。 | 业务接口<br>`system.upgrade.manage` | 无业务参数 |
| `GET /api/v2/system/version` | 查看版本信息。 | 页面加载、刷新状态或按条件检索数据时调用。 | 以返回数据、分页总数和目标资源的当前状态为准。 | 业务接口<br>`system.view` | 无业务参数 |
| `GET /api/v2/system/webhooks/catalog` | 查看第三方 Webhook 可选事件目录。 | 页面加载、刷新状态或按条件检索数据时调用。 | 以返回数据、分页总数和目标资源的当前状态为准。 | 业务接口<br>`system.view` | 无业务参数 |
| `POST /api/v2/system/webhooks/deliveries/{id}/retry` | 重试指定方案的一条失败投递。 | 用户提交业务动作或配置变更时调用。 | HTTP 成功只表示请求被接收；继续查询命令、任务、通道或会话状态，直到成功或失败终态。 | 业务接口<br>`system.config.manage` | id（必填） |
| `POST /api/v2/system/webhooks/outbox/{id}/retry` | 人工重试第三方 Webhook。 | 用户提交业务动作或配置变更时调用。 | HTTP 成功只表示请求被接收；继续查询命令、任务、通道或会话状态，直到成功或失败终态。 | 业务接口<br>`system.config.manage` | id（必填） |
| `GET /api/v2/system/webhooks/status` | 查询第三方 Webhook 状态。 | 做页面概览、运行监控或排障时调用。 | 以返回数据、分页总数和目标资源的当前状态为准。 | 业务接口<br>`system.view` | 无业务参数 |
| `GET /api/v2/system/webhooks/subscriptions` | 列出第三方 Webhook 推送方案。 | 页面加载、刷新状态或按条件检索数据时调用。 | 以返回数据、分页总数和目标资源的当前状态为准。 | 业务接口<br>`system.view` | includeArchived |
| `POST /api/v2/system/webhooks/subscriptions` | 创建一个地址对应的 Webhook 推送方案。 | 用户提交业务动作或配置变更时调用。 | 重新读取目标资源，确认保存值和运行状态都已更新。 | 业务接口<br>`system.config.manage` | OutboundWebhookSubscriptionRequest |
| `PUT /api/v2/system/webhooks/subscriptions/{id}` | 修改 Webhook 推送方案。 | 用户提交业务动作或配置变更时调用。 | 重新读取目标资源，确认保存值和运行状态都已更新。 | 业务接口<br>`system.config.manage` | id（必填）、OutboundWebhookSubscriptionRequest |
| `POST /api/v2/system/webhooks/subscriptions/{id}/archive` | 归档 Webhook 推送方案并保留历史。 | 用户提交业务动作或配置变更时调用。 | 重新读取目标资源，确认保存值和运行状态都已更新。 | 业务接口<br>`system.config.manage` | id（必填） |
| `GET /api/v2/system/webhooks/subscriptions/{id}/deliveries` | 分页读取指定方案的独立投递历史。 | 页面加载、刷新状态或按条件检索数据时调用。 | 以返回数据、分页总数和目标资源的当前状态为准。 | 业务接口<br>`system.view` | id（必填）、page、pageSize |
| `POST /api/v2/system/webhooks/subscriptions/{id}/test` | 向指定 Webhook 推送方案发送真实测试事件。 | 用户提交业务动作或配置变更时调用。 | 重新读取目标资源，确认保存值和运行状态都已更新。 | 业务接口<br>`system.config.manage` | id（必填）、OutboundWebhookTestRequest |
| `POST /api/v2/system/webhooks/test` | 发送第三方 Webhook 测试事件。 | 用户提交业务动作或配置变更时调用。 | 重新读取目标资源，确认保存值和运行状态都已更新。 | 业务接口<br>`system.config.manage` | OutboundWebhookTestRequest |
| `POST /api/v2/system/zlm-configuration/apply` | 确认单个有效预览后向本机托管 MediaServer 下发配置写入。 | 用户提交业务动作或配置变更时调用。 | 重新读取目标资源，确认保存值和运行状态都已更新。 | 业务接口<br>`system.config.manage` | ZlmConfigurationApplyRequest |
| `GET /api/v2/system/zlm-configuration/operations/{id}` | 查看目标媒体配置任务的真实状态和脱敏回读结果。 | 页面加载、刷新状态或按条件检索数据时调用。 | 以返回数据、分页总数和目标资源的当前状态为准。 | 业务接口<br>`nodes.view` | id（必填） |
| `POST /api/v2/system/zlm-configuration/plan` | 预览当前托管 MediaServer 的配置差异，不写入文件。 | 准备执行变更前先调用，用来预览影响范围，确认无误后再调用真正执行接口。 | 返回的是计划或评估结果，不会自动执行真正变更。 | 业务接口<br>`system.config.manage` | ZlmConfigurationPlanRequest |
| `POST /api/v2/system/zlm-configuration/read` | 查看当前实例唯一托管 MediaServer 的真实配置。 | 用户提交业务动作或配置变更时调用。 | 重新读取目标资源，确认保存值和运行状态都已更新。 | 业务接口<br>`nodes.view` | ZlmConfigurationContext |
| `GET /health` | 查看健康状态。 | 页面加载、刷新状态或按条件检索数据时调用。 | 以返回数据、分页总数和目标资源的当前状态为准。 | 公开入口<br>`公开认证流程` | 无业务参数 |

## 日志与安全

| 接口 | 用途 | 什么时候用 | 调完看什么 | 身份 / 权限 | 主要输入 |
|---|---|---|---|---|---|
| `GET /api/v2/logging/level` | 查看当前日志级别配置。 | 页面加载、刷新状态或按条件检索数据时调用。 | 以返回数据、分页总数和目标资源的当前状态为准。 | 业务接口<br>`system.logs.view` | 无业务参数 |
| `PUT /api/v2/logging/level` | 设置全局日志级别。 | 用户提交业务动作或配置变更时调用。 | 重新读取目标资源，确认保存值和运行状态都已更新。 | 业务接口<br>`system.logs.manage` | GlobalLogLevelRequest |
| `POST /api/v2/logging/overrides` | 设置模块、节点、设备、流或接口的日志级别覆盖。 | 用户提交业务动作或配置变更时调用。 | 重新读取目标资源，确认保存值和运行状态都已更新。 | 业务接口<br>`system.logs.manage` | LogLevelOverrideRequest |
| `DELETE /api/v2/logging/overrides/{scope}/{key}` | 删除日志级别覆盖规则。 | 用户明确确认删除或清理后调用；调用前应先展示影响范围。 | 重新读取目标资源，确认保存值和运行状态都已更新。 | 业务接口<br>`system.logs.manage` | scope（必填）、key（必填） |
| `PUT /api/v2/logging/zlm-module-output` | 设置 内部流媒体服务模块常规日志开关。 | 用户提交业务动作或配置变更时调用。 | 重新读取目标资源，确认保存值和运行状态都已更新。 | 业务接口<br>`system.logs.manage` | ZlmModuleOutputLogRequest |
| `PUT /api/v2/logging/zlm-process-output` | 设置流媒体服务子进程输出日志开关。 | 用户提交业务动作或配置变更时调用。 | 重新读取目标资源，确认保存值和运行状态都已更新。 | 业务接口<br>`system.logs.manage` | ZlmProcessOutputLogRequest |

## 集群与节点

| 接口 | 用途 | 什么时候用 | 调完看什么 | 身份 / 权限 | 主要输入 |
|---|---|---|---|---|---|
| `GET /api/v2/cluster/monitoring` | 查询全局监控快照。 | 页面加载、刷新状态或按条件检索数据时调用。 | 以返回数据、分页总数和目标资源的当前状态为准。 | 业务接口<br>`nodes.view` | clusterId、historyMinutes、historyNodeId、historyStart、historyEnd、historyBucketSeconds |
| `GET /api/v2/cluster/monitoring/current` | 查询不含历史趋势的当前监控快照。 | 页面加载、刷新状态或按条件检索数据时调用。 | 以返回数据、分页总数和目标资源的当前状态为准。 | 业务接口<br>`nodes.view` | clusterId |
| `GET /api/v2/cluster/monitoring/local-runtime` | 查询当前节点最新的轻量进程资源快照。 | 页面加载、刷新状态或按条件检索数据时调用。 | 以返回数据、分页总数和目标资源的当前状态为准。 | 业务接口<br>`nodes.view` | 无业务参数 |
| `GET /api/v2/cluster/status` | 查询当前实例和唯一托管媒体服务的有效运行状态。 | 做页面概览、运行监控或排障时调用。 | 以返回数据、分页总数和目标资源的当前状态为准。 | 业务接口<br>`nodes.view` | clusterId |
| `GET /api/v2/media-servers` | 查询流媒体服务节点列表。 | 页面加载、刷新状态或按条件检索数据时调用。 | 以返回数据、分页总数和目标资源的当前状态为准。 | 业务接口<br>`nodes.view` | clusterId |
| `GET /api/v2/media-servers/{mediaServerId}/references` | 查询流媒体服务节点退役前的业务引用明细。 | 页面加载、刷新状态或按条件检索数据时调用。 | 以返回数据、分页总数和目标资源的当前状态为准。 | 业务接口<br>`nodes.view` | mediaServerId（必填）、clusterId、sampleSize |
| `POST /api/v2/media-servers/{mediaServerId}/retire` | 预览或退役流媒体服务节点。 | 用户提交业务动作或配置变更时调用。 | 重新读取目标资源，确认保存值和运行状态都已更新。 | 业务接口<br>`nodes.manage` | mediaServerId（必填）、clusterId、RetireMediaServerRequest |
| `GET /api/v2/node/commands` | 分页查询当前集群的 node 命令。 | 页面加载、刷新状态或按条件检索数据时调用。 | 以返回数据、分页总数和目标资源的当前状态为准。 | 业务接口<br>`nodes.view` | page、pageSize、nodeId、zlmNodeId、status、commandType、requestedBy、localOnly、from、to、sinceHours、keyword |
| `GET /api/v2/node/commands/{commandId}` | 查看node 命令详情。 | 页面加载、刷新状态或按条件检索数据时调用。 | 以返回数据、分页总数和目标资源的当前状态为准。 | 业务接口<br>`nodes.view` | commandId（必填） |
| `GET /api/v2/node/commands/{commandId}/detail` | 查看node 命令详情。 | 页面加载、刷新状态或按条件检索数据时调用。 | 以返回数据、分页总数和目标资源的当前状态为准。 | 业务接口<br>`nodes.view` | commandId（必填） |
| `GET /api/v2/node/commands/local` | 查询当前 node 的本机命令。 | 页面加载、刷新状态或按条件检索数据时调用。 | 以返回数据、分页总数和目标资源的当前状态为准。 | 业务接口<br>`nodes.view` | status |
| `GET /api/v2/node/commands/stats` | 统计当前集群的 node 命令状态。 | 做页面概览、运行监控或排障时调用。 | 以返回数据、分页总数和目标资源的当前状态为准。 | 业务接口<br>`nodes.view` | nodeId、zlmNodeId、status、commandType、requestedBy、localOnly、from、to、sinceHours、keyword |
| `GET /api/v2/node/ffmpeg-templates` | 查询 FFmpeg 模板列表。 | 页面加载、刷新状态或按条件检索数据时调用。 | 以返回数据、分页总数和目标资源的当前状态为准。 | 业务接口<br>`nodes.view` | mediaServerId |
| `POST /api/v2/node/ffmpeg-templates` | 新增 FFmpeg 模板。 | 用户提交业务动作或配置变更时调用。 | 重新读取目标资源，确认保存值和运行状态都已更新。 | 业务接口<br>`nodes.manage` | SaveFfmpegTemplateRequest |
| `DELETE /api/v2/node/ffmpeg-templates/{templateName}` | 删除 FFmpeg 模板。 | 用户明确确认删除或清理后调用；调用前应先展示影响范围。 | 重新读取目标资源，确认保存值和运行状态都已更新。 | 业务接口<br>`nodes.manage` | templateName（必填）、mediaServerId |
| `PUT /api/v2/node/ffmpeg-templates/{templateName}` | 修改 FFmpeg 模板。 | 用户提交业务动作或配置变更时调用。 | 重新读取目标资源，确认保存值和运行状态都已更新。 | 业务接口<br>`nodes.manage` | templateName（必填）、SaveFfmpegTemplateRequest |
| `GET /api/v2/node/rtp/leases` | 查询 RTP 端口租约。 | 页面加载、刷新状态或按条件检索数据时调用。 | 以返回数据、分页总数和目标资源的当前状态为准。 | 业务接口<br>`nodes.view` | status、direction |
| `POST /api/v2/node/rtp/leases` | 申请 RTP 端口租约。 | 用户提交业务动作或配置变更时调用。 | 重新读取目标资源，确认保存值和运行状态都已更新。 | 业务接口<br>`nodes.manage` | RtpPortLeaseRequest |
| `POST /api/v2/node/rtp/leases/{leaseId}/release` | 释放 RTP 端口租约。 | 用户提交业务动作或配置变更时调用。 | 重新读取目标资源，确认保存值和运行状态都已更新。 | 业务接口<br>`nodes.manage` | leaseId（必填）、RtpPortReleaseRequest |
| `POST /api/v2/node/rtp/ports/{port}/release` | 按端口释放 RTP 端口租约。 | 用户提交业务动作或配置变更时调用。 | 重新读取目标资源，确认保存值和运行状态都已更新。 | 业务接口<br>`nodes.manage` | port（必填）、direction、RtpPortReleaseRequest |
| `GET /api/v2/node/zlm/config` | 查看本机流媒体服务config.ini。 | 页面加载、刷新状态或按条件检索数据时调用。 | 以返回数据、分页总数和目标资源的当前状态为准。 | 业务接口<br>`nodes.view` | 无业务参数 |
| `POST /api/v2/node/zlm/config/apply` | 应用本机流媒体服务config.ini 写入计划。 | 用户提交业务动作或配置变更时调用。 | 重新读取目标资源，确认保存值和运行状态都已更新。 | 业务接口<br>`nodes.manage` | 无业务参数 |
| `POST /api/v2/node/zlm/config/plan` | 生成本机流媒体服务config.ini 写入计划。 | 准备执行变更前先调用，用来预览影响范围，确认无误后再调用真正执行接口。 | 返回的是计划或评估结果，不会自动执行真正变更。 | 业务接口<br>`nodes.manage` | 无业务参数 |
| `GET /api/v2/node/zlm/config/raw` | 查看原始 MediaServer config.ini。 | 页面加载、刷新状态或按条件检索数据时调用。 | 以返回数据、分页总数和目标资源的当前状态为准。 | 业务接口<br>`system.config.raw.manage` | 无业务参数 |
| `PUT /api/v2/node/zlm/config/raw` | 备份并写入原始 MediaServer config.ini。 | 用户提交业务动作或配置变更时调用。 | 重新读取目标资源，确认保存值和运行状态都已更新。 | 业务接口<br>`system.config.raw.manage` | ZlmRawConfigurationApplyRequest |
| `POST /api/v2/node/zlm/config/raw/plan` | 校验并预览原始 MediaServer config.ini 差异。 | 准备执行变更前先调用，用来预览影响范围，确认无误后再调用真正执行接口。 | 返回的是计划或评估结果，不会自动执行真正变更。 | 业务接口<br>`system.config.raw.manage` | ZlmRawConfigurationPlanRequest |
| `GET /api/v2/node/zlm/core-settings` | 查看流媒体服务核心协议、延迟、端口和 HTTP 页面配置。 | 页面加载、刷新状态或按条件检索数据时调用。 | 以返回数据、分页总数和目标资源的当前状态为准。 | 业务接口<br>`nodes.view` | 无业务参数 |
| `PUT /api/v2/node/zlm/core-settings` | 校验、备份并写入流媒体服务核心配置。 | 用户提交业务动作或配置变更时调用。 | 重新读取目标资源，确认保存值和运行状态都已更新。 | 业务接口<br>`nodes.manage` | SaveZlmCoreSettingsRequest |
| `GET /api/v2/node/zlm/process` | 查看本机流媒体服务进程状态。 | 页面加载、刷新状态或按条件检索数据时调用。 | 以返回数据、分页总数和目标资源的当前状态为准。 | 业务接口<br>`nodes.view` | 无业务参数 |
| `POST /api/v2/node/zlm/process/reload` | 向本机流媒体服务进程发送热加载信号。 | 用户提交业务动作或配置变更时调用。 | 重新读取目标资源，确认保存值和运行状态都已更新。 | 业务接口<br>`nodes.manage` | 无业务参数 |
| `POST /api/v2/node/zlm/process/restart` | 重启本机流媒体服务进程。 | 用户提交业务动作或配置变更时调用。 | 重新读取目标资源，确认保存值和运行状态都已更新。 | 业务接口<br>`nodes.manage` | 无业务参数 |
| `POST /api/v2/node/zlm/process/start` | 启动本机流媒体服务进程。 | 用户提交业务动作或配置变更时调用。 | HTTP 成功只表示请求被接收；继续查询命令、任务、通道或会话状态，直到成功或失败终态。 | 业务接口<br>`nodes.manage` | 无业务参数 |
| `POST /api/v2/node/zlm/process/stop` | 停止本机流媒体服务进程。 | 用户提交业务动作或配置变更时调用。 | HTTP 成功只表示请求被接收；继续查询命令、任务、通道或会话状态，直到成功或失败终态。 | 业务接口<br>`nodes.manage` | 无业务参数 |
| `GET /api/v2/nodes` | 查询 节点列表。 | 页面加载、刷新状态或按条件检索数据时调用。 | 以返回数据、分页总数和目标资源的当前状态为准。 | 业务接口<br>`nodes.view` | clusterId |
| `POST /api/v2/nodes/{nodeId}/commands` | 创建 node 命令。 | 用户提交业务动作或配置变更时调用。 | HTTP 成功只表示请求被接收；继续查询命令、任务、通道或会话状态，直到成功或失败终态。 | 业务接口<br>`nodes.manage` | nodeId（必填）、clusterId、CreateNodeCommandRequest |
| `POST /api/v2/nodes/self/heartbeat` | 手动触发当前进程 node 心跳。 | 用户提交业务动作或配置变更时调用。 | 重新读取目标资源，确认保存值和运行状态都已更新。 | 业务接口<br>`nodes.manage` | firstPost |

## MediaServer 适配

| 接口 | 用途 | 什么时候用 | 调完看什么 | 身份 / 权限 | 主要输入 |
|---|---|---|---|---|---|
| `GET /api/v2/zlm/nodes` | 查看本部署唯一托管流媒体服务配置。 | 页面加载、刷新状态或按条件检索数据时调用。 | 以返回数据、分页总数和目标资源的当前状态为准。 | 业务接口<br>`nodes.view` | 无业务参数 |
| `GET /api/v2/zlm/nodes/{nodeId}/apis` | 查看当前托管媒体服务 API 列表。 | 页面加载、刷新状态或按条件检索数据时调用。 | 以返回数据、分页总数和目标资源的当前状态为准。 | 业务接口<br>`nodes.view` | nodeId（必填） |
| `GET /api/v2/zlm/nodes/{nodeId}/capabilities` | 探测当前托管媒体服务能力并核对原媒体身份。 | 在展示功能、生成表单或发起控制前，先用它确认当前版本和目标设备真正支持什么。 | 以返回数据、分页总数和目标资源的当前状态为准。 | 业务接口<br>`nodes.view` | nodeId（必填） |
| `GET /api/v2/zlm/nodes/{nodeId}/recording-status` | 查询指定流媒体服务节点上某路流的实际录像状态。 | 页面加载、刷新状态或按条件检索数据时调用。 | 以返回数据、分页总数和目标资源的当前状态为准。 | 业务接口<br>`nodes.view` | nodeId（必填）、vhost、app、stream、type |
| `GET /api/v2/zlm/nodes/{nodeId}/rtp-servers` | 查询唯一托管 MediaServer 实际开放的 RTP 接收服务。 | 页面加载、刷新状态或按条件检索数据时调用。 | 以返回数据、分页总数和目标资源的当前状态为准。 | 业务接口<br>`nodes.view` | nodeId（必填） |
| `POST /api/v2/zlm/nodes/{nodeId}/rtp-servers` | 为手动 RTP 输入创建异步接收服务命令，由 MediaServer 自动分配端口。 | 用户提交业务动作或配置变更时调用。 | 重新读取目标资源，确认保存值和运行状态都已更新。 | 业务接口<br>`nodes.manage` | nodeId（必填）、OpenManagedRtpServerRequest |
| `POST /api/v2/zlm/nodes/{nodeId}/rtp-servers/{streamId}/close` | 关闭手动 RTP 接收服务。 | 用户提交业务动作或配置变更时调用。 | 重新读取目标资源，确认保存值和运行状态都已更新。 | 业务接口<br>`nodes.manage` | nodeId（必填）、streamId（必填）、CloseManagedRtpServerRequest |
| `GET /api/v2/zlm/nodes/{nodeId}/version` | 查看当前托管媒体服务版本。 | 页面加载、刷新状态或按条件检索数据时调用。 | 以返回数据、分页总数和目标资源的当前状态为准。 | 业务接口<br>`nodes.view` | nodeId（必填） |
| `GET /api/v2/zlm/webhook-inbox` | 查询流媒体服务 WebHook 收件箱。 | 页面加载、刷新状态或按条件检索数据时调用。 | 以返回数据、分页总数和目标资源的当前状态为准。 | 业务接口<br>`system.logs.view` | page、pageSize、hookName、mediaServerId、status、businessStatus |

## AI 能力

| 接口 | 用途 | 什么时候用 | 调完看什么 | 身份 / 权限 | 主要输入 |
|---|---|---|---|---|---|
| `GET /api/v2/ai/configuration` | 查看当前 AI 已保存配置、未应用修改及生效状态。 | 页面加载、刷新状态或按条件检索数据时调用。 | 以返回数据、分页总数和目标资源的当前状态为准。 | 业务接口<br>`system.config.view` | nodeId、baseRevision |
| `PUT /api/v2/ai/configuration` | 保存 AI 配置，等待检查并应用。 | 用户提交业务动作或配置变更时调用。 | 核对保存版本，再检查计划并应用。 | 业务接口<br>`system.config.manage` | AiSaveConfigurationRequest |
| `POST /api/v2/ai/configuration/apply` | 确认并激活节点 AI 规则。 | 用户提交业务动作或配置变更时调用。 | 核对生效版本，另查来源在线、模型和实际帧率。 | 业务接口<br>`system.config.manage` | AiApplyConfigurationRequest |
| `GET /api/v2/ai/configuration/history` | 列出最近 100 次 AI 配置历史。 | 页面加载、刷新状态或按条件检索数据时调用。 | 以返回数据、分页总数和目标资源的当前状态为准。 | 业务接口<br>`system.config.view` | nodeId |
| `GET /api/v2/ai/configuration/plan` | 检查 AI 配置的资源冲突及部署前提。 | 准备执行变更前先调用，用来预览影响范围，确认无误后再调用真正执行接口。 | 返回的是计划或评估结果，不会自动执行真正变更。 | 业务接口<br>`system.config.view` | nodeId |
| `POST /api/v2/ai/configuration/rollback` | 将 AI 配置恢复为指定历史版本。 | 用户提交业务动作或配置变更时调用。 | 重新读取目标资源，确认保存值和运行状态都已更新。 | 业务接口<br>`system.config.manage` | AiRollbackConfigurationRequest |
| `GET /api/v2/ai/models` | 列出当前节点已登记模型与原始/推理权重。 | 页面加载、刷新状态或按条件检索数据时调用。 | 以返回数据、分页总数和目标资源的当前状态为准。 | 业务接口<br>`system.config.view` | 无业务参数 |
| `POST /api/v2/ai/models/{modelId}/infer` | 用目标节点的原生运行时分析一张图片。 | 用户提交业务动作或配置变更时调用。 | 重新读取目标资源，确认保存值和运行状态都已更新。 | 业务接口<br>`system.config.manage` | modelId（必填）、AiInferenceImageRequest |
| `GET /api/v2/ai/models/context` | 查看当前模型服务的执行节点身份及已安装模型。 | 页面加载、刷新状态或按条件检索数据时调用。 | 以返回数据、分页总数和目标资源的当前状态为准。 | 业务接口<br>`system.config.view` | 无业务参数 |
| `POST /api/v2/ai/models/import` | 导入推理权重或原始训练权重。 | 用户提交业务动作或配置变更时调用。 | 重新读取目标资源，确认保存值和运行状态都已更新。 | 业务接口<br>`system.config.manage` | AiModelImportForm |
| `POST /api/v2/ai/models/probe` | 在指定实际设备上加载并执行模型探针。 | 用户提交业务动作或配置变更时调用。 | 重新读取目标资源，确认保存值和运行状态都已更新。 | 业务接口<br>`system.config.manage` | AiProbeModelRequest |
| `GET /api/v2/ai/resources` | 查看执行节点的 AI 计算资源。 | 页面加载、刷新状态或按条件检索数据时调用。 | 以返回数据、分页总数和目标资源的当前状态为准。 | 业务接口<br>`system.config.view` | nodeId |
| `GET /api/v2/ai/results` | 查询当前节点最近的实际 AI 检测结果。 | 页面加载、刷新状态或按条件检索数据时调用。 | 回填成功后再查询对应命令、设备或会话，确认状态已经收敛。 | 业务接口<br>`streams.play` | 无业务参数 |
| `GET /api/v2/ai/rules/status` | 查询规则逐来源的实际执行状态。 | 做页面概览、运行监控或排障时调用。 | 以返回数据、分页总数和目标资源的当前状态为准。 | 业务接口<br>`streams.play` | 无业务参数 |
| `GET /api/v2/ai/runtime` | 查询节点实际排队、执行与模型驻留情况。 | 页面加载、刷新状态或按条件检索数据时调用。 | 以返回数据、分页总数和目标资源的当前状态为准。 | 业务接口<br>`system.config.view` | 无业务参数 |

## 其他接口

| 接口 | 用途 | 什么时候用 | 调完看什么 | 身份 / 权限 | 主要输入 |
|---|---|---|---|---|---|
| `GET /api/v2/display-wall/programs` | 查询显示墙节目。 | 页面加载、刷新状态或按条件检索数据时调用。 | 以返回数据、分页总数和目标资源的当前状态为准。 | 业务接口<br>`display-wall.view` | 无业务参数 |
| `POST /api/v2/display-wall/programs` | 创建显示墙节目。 | 用户提交业务动作或配置变更时调用。 | 重新读取目标资源，确认保存值和运行状态都已更新。 | 业务接口<br>`display-wall.manage` | SaveDisplayWallProgramRequest |
| `DELETE /api/v2/display-wall/programs/{id}` | 删除未在播出的显示墙节目。 | 用户明确确认删除或清理后调用；调用前应先展示影响范围。 | 重新读取目标资源，确认保存值和运行状态都已更新。 | 业务接口<br>`display-wall.manage` | id（必填） |
| `GET /api/v2/display-wall/programs/{id}` | 查看一个显示墙节目。 | 页面加载、刷新状态或按条件检索数据时调用。 | 以返回数据、分页总数和目标资源的当前状态为准。 | 业务接口<br>`display-wall.view` | id（必填） |
| `PUT /api/v2/display-wall/programs/{id}` | 保存显示墙节目，并通过修订号防止并发覆盖。 | 用户提交业务动作或配置变更时调用。 | 重新读取目标资源，确认保存值和运行状态都已更新。 | 业务接口<br>`display-wall.manage` | id（必填）、SaveDisplayWallProgramRequest |
| `GET /api/v2/display-wall/runtime` | 查看显示墙播出控制与轻量通道在线快照。 | 页面加载、刷新状态或按条件检索数据时调用。 | 以返回数据、分页总数和目标资源的当前状态为准。 | 业务接口<br>`display-wall.view` | 无业务参数 |
| `POST /api/v2/display-wall/runtime/start` | 从第一个场景启动节目轮询，所有已打开大屏按同一服务端时间同步播出。 | 用户提交业务动作或配置变更时调用。 | HTTP 成功只表示请求被接收；继续查询命令、任务、通道或会话状态，直到成功或失败终态。 | 业务接口<br>`display-wall.manage` | StartDisplayWallProgramRequest |
| `POST /api/v2/display-wall/runtime/stop` | 停止节目轮询并冻结在当前场景，不清空已经上墙的画面。 | 用户提交业务动作或配置变更时调用。 | HTTP 成功只表示请求被接收；继续查询命令、任务、通道或会话状态，直到成功或失败终态。 | 业务接口<br>`display-wall.manage` | 无业务参数 |

## 接口字段与示例

本页故意先讲清业务用途，不把几百个字段塞进说明文字。真正编码时，请使用与部署版本一起提供的 OpenAPI 和 Postman 资产查看请求体、响应体、枚举、文件类型与示例；不要拿网站最新契约调用旧版本服务。
