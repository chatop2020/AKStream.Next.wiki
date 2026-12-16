# 产品结构与开发边界

AKStream.Next 控制服务提供统一 API、业务资源与权限；节点/Node Agent 执行媒体和宿主操作；MediaServer 处理媒体收发、转发和录像。控制地址、节点地址、媒体地址可能不同，不把页面 Host 硬编码成所有媒体连接地址，使用返回的受控 URL 和 SDK 会话上下文。

第三方业务应用分为自己的业务后端、自己的前端和平台运行实例。业务后端负责真实用户、资源映射及平台 Token 保管；前端访问自己的后端取得短时资源授权。公开 WebUI 是调用范例，也可在交付的源码基础上定制；RTC SDK 提供会议客户端核心，Demo 展示布局和宿主接入。

平台服务端不是源码交付项目。客户可修改 WebUI、SDK、Demo 和自己的应用；通过平台公开配置/API 进行运行管理。不直接操作平台表、创建私有服务端模块、复制节点服务密钥或依赖内部类型。需要新服务端能力时明确提出 API 扩展需求。

稳定引用包括 clusterId、nodeId、mediaServerId、deviceId、channelId、fileId、taskId、roomId、participantId、deviceSessionId、publicationId、subscriptionId。按接口模型选用，名称不能代替 ID。统一 channelId 优先用于通道业务映射；app/stream/vhost 与节点定位来自返回值。

WebUI 浏览器通常使用 Cookie 会话和 CSRF；第三方后端用 Bearer API Token。RTC 票据入会后得到逐会议、逐设备的参会身份，不能调用平台管理接口。媒体短票据只准指定资源/动作。授权额度、账号权限、Token 权限、会议角色和设备能力都是实际能力边界。

获取同版交付物，保留源码包已有的依赖锁文件、SDK 资源和离线白板资源。不要自行安装公共仓库同名 SDK 并认定兼容。交付包组件可选：缺 WebUI/SDK 源码时使用随版契约对接 API，RTC 则向交付方取得相匹配的 SDK，不依赖服务器私有源码。


## 一套实例的部署边界

每个实例只托管一个本机 MediaServer。接口中仍有 `nodeId` 与 `mediaServerId`，按服务实际返回值传递，遇到未知 ID 应检查绑定，不能擅自改到默认服务。应用主备接管、远端对象存储、共享向量索引是三个独立选项。一个实例可以单独使用 MinIO 或 RustFS。

## 应用主备和入口

- 运维提供同一 etcd 或 Consul 集群，以及独立管理的共享业务数据库。每个成员有独立实例身份、目录、监听端口与媒体进程。组内使用一致的业务组、初始化成员和稳定媒体服务标识。不要用普通单机模式连接正在服务的共享业务库。
- 查询 `GET /api/v2/ha/configuration` 需 `system.config.view`。validate、test、member-template 和 PUT 需 `system.config.manage`。保存使用当前 `expectedSha256` 和 `confirmRestartRequired`。空秘密保留，明确清除用 `clearSecrets`。成员模板不带秘密和业务库凭据。受控重启后再查角色。
- etcd 配合原生 Linux 进程监管时，`last-grant` 是续租确认记录，逐键授权须允许本组读写此键。它和 `last-owner` 在失租后仍保留。不能据此路由流量，也不能用固定延时时间代替就绪探测。健康新主在任时，原主恢复后待命。
- `GET /api/v2/ha/live` 只看存活，`GET /api/v2/ha/status` 查看角色和任期。即使 `businessWritesAllowed` 为真也要单独检查 `GET /api/v2/ha/ready`。单机模式的 ready 为 503，不能作为单机健康检查。HA 组内仅把 200 成员接入 VIP，应用不会配置 LVS 或漂移 VIP。
- 备用不拉流、录像、执行 AI 或接收普通业务登录。遇到 `503 ha_not_active_writer` 时按 Retry-After 回到统一入口，先核实原请求结果再重试。接管可能短时重连，未归档末段有丢失风险。接管后核对新流、新录像和旧对象回放。

从 188 开始，etcd 的 `members/<成员 ID>` 包含角色及最近一次就绪状态。排障可看 `leader` 和本成员状态，业务流量仍只依据 `/api/v2/ha/ready` 的 200 响应。主角色不代表已就绪。备用不处理登录。安装时第 7 步与第 9 步共用一个 Web 入口，媒体 VIP 与成员固定 IP 分开填写。只有主节点就绪后才自动进入业务入口。
