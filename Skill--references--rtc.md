# RTC SDK 开发规则

## 身份和入会顺序

第三方后端验证自己的用户，读取当前实例的唯一托管媒体绑定和配置，使用获准 v2 管理 API 创建会议、签发业务主体一次性票据，再向客户端返回 serverUrl、roomId、accessTicket。客户端 SDK join 后检查准入状态；Waiting 不提前采集/发布。入会票据、参会 RTC Token、平台 API Token、档案短票据四者不可交换。一次性票据不能放在分享 URL 或重复消费。

正式建会可使用 idempotencyKey UUID；同参数重试复用，换会议用新 UUID，参数变更按服务端冲突处理。业务 creator 回调转交 SDK 提供的 UUID；跨进程恢复由业务持久化。网络失败先确认现有会议，不能无限重建。Demo 凭据和生产建会幂等键的性质不同，Demo 不代替生产授权。

## SDK 与宿主职责

Web/H5 使用 `@akstream/rtc-web-sdk` 的 `AkRtcWebClient`；Android/iOS 使用同批原生 SDK；UniApp 使用 `AkRtcUniClient` 门面及交付的 UTS/原生桥。按各端真实签名接入，不把 Web 方法逐字搬到 Java/Swift。

页面只负责业务身份、用户动作、布局与呈现、平台权限和生命周期转交。SDK 负责媒体与会话、设备、续签/重连、主持控制、白板和附件状态。核心补功能放在公开 SDK 及其桥接，不放在 Demo 私有网络逻辑。宿主不得并行实现信令、PeerConnection 或自动重试。

Web 先注册 onState、onRemoteTrack、onRemoteTrackRemoved，使用 attachRemoteMedia/detachRemoteMedia 绑定按 subscriptionId 管理的独立视图。join 成功且获准后，用户点击调用 startCameraAndMicrophone，将流交给 attachLocalPreview；setTrackEnabled 控制单类轨道，onLocalMediaState 决定按钮实际状态。startScreenShare 必须由用户手势触发，stopScreenShare 不应关闭摄像头。leave 释放会话并清理宿主视图。准确代码见 guides/sdk/web.md。

## 全功能检查

- 设备：枚举/切换相机、麦克风与输出；采集模式、实际尺寸/FPS、音频路由和统计。目标分辨率与设备实采分开，不能伪造设备能力。
- 媒体：单路本地预览、远端摄像头/屏幕/音频、每路全屏、镜像/旋转、屏幕共享与共享音频。publicationId 区分发布，subscriptionId 区分接收，不按名字合并成员。
- 成员与主持：等候室、准入、邀请、举手、角色/主持交接、成员或全局开麦/视频/共享限制、踢出、锁定和关会；操作按 room-actions.md 的 action/payload，不猜字符串。
- 协作：群聊/私发、白板申请批准收回、绘制/图片、附件上传及查看下载。提交失败或超时不自动重复上传；私发不因回放扩大可见范围。
- 录制与档案：持续录制启停和实际回调、原轨/成员合成/整场导出、真实时间线和缺口、聊天白板回放、附件/白板图片、独立档案授权与打包。宿主实现回放 UI，SDK 提供数据与获准资源。
- 平台已有外部源入会：主持与源资源权限同时满足；外部源不是参会用户，移出不停止其他业务用的流；编码不支持明确反馈。
- 观察台：与普通成员分离，按观察细分权限调用；普通参会或档案票据不能取得全部私聊或观察功能。

会议人数、发布人数、屏幕上限和实例流配额分别判断；额度不足可能只阻止新增发布，不应捏造“入会失败”。结构化错误中 rtc_participant_capacity、rtc_publisher_capacity、rtc_screen_capacity、rtc_screen_already_published 与 stream_capacity 含义不同。

## 恢复与平台边界

SDK 处理自动续签、前后台和断线恢复。事件实时与重放可能交错，恢复游标以完整 sync-complete 进度为准，不能用最大实时 Sequence 跳过历史。stateAfterSequence 用于避免将旧主持控制重施到新入会会话，聊天/白板历史仍按可见范围回放。业务不另写去重/续签层覆盖 SDK。

Web 媒体采集需可信 HTTPS；移动 WebView 需宿主授权和证书信任。Android 处理系统权限、前后台/前台服务；iOS 屏幕广播需 App Groups/扩展签名和音频会话；UniApp 的桥接需对应基座，类型检查不代表原生真机已运行。小程序按实际 AppID、RTC 组件权限与 SDK 交付能力判断。

档案使用独立 AkRtcArchiveClient/各端对应客户端和资源/动作绑定授权；退会后的访问走业务后端再次授权，不复用已消费入会票据。留存期限、文件清理和会议归档状态以服务端实际返回为准。

同一任务记录源码/SDK/服务版本、编译、运行和双设备验收。检查拒绝设备授权、收权、票据过期、断网恢复、正常离会/踢出、录制回放、附件失败和关闭会议；配置不足、平台不支持、尚未实现、尚未实测逐项写明，不因按钮存在宣布全端通过。


## WebRTC UDP/TCP 传输选择

按 [传输设置](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--guides--sdk--transports) 选择 `mediaTransport` 的 auto、udp 或 tcp。明确指定传输时，核对 TURN relay、兼容媒体版本及实际候选对。连接握手、鉴权挑战与双向持续收发须分开判断。正式接入先以只看模式验证订阅，再通过用户操作请求麦克风、摄像头和屏幕权限。


Web/H5 使用 `new AkRtcWebClient(serverUrl, events, {mediaTransport:'tcp'})`；Android 为 `client.setMediaTransport("tcp")`，iOS 为 `try client.setMediaTransport("tcp")`，UniApp 在创建选项或 join 载荷中设置 `mediaTransport`。可选 auto/udp/tcp，默认 auto；显式模式强制对应 TURN relay，缺项报错，不静默回退。主会话、订阅及原生屏幕共享继承选择；切换须先离会并重新取票据。必须配合同批含 TURN/TCP 兼容修复的 MediaServer，旧服务不能靠改 URL 或 JavaScript 获得支持。

TCP 表示客户端到 TURN，中继到媒体服务器通常仍是 UDP；直接 ICE-TCP 另有监听，不能填作 TURN 地址。`turn:` TCP 不等于 TLS，`turns:` 须有单独配置的 TLS TURN 服务。微信小程序媒体使用 RTMP/HTTP-FLV，不支持此 WebRTC 选项。请引导第三方阅读客户文档 SDK / WebRTC 自动、UDP 与 TCP，并通过选中 relay 候选的 relayProtocol 和实际音视频增长验收，不以首次401、701或Binding探针作结论。


## 微信小程序接入路径

独立指南为 `guides/sdk/mini-program.md`，API 为 `guides/sdk/mini-program-api.md`。入口是 CommonJS `AkRtcMiniClient`，配有 index.d.ts；原生组件上行 RTMP 组合流、下行 HTTP-FLV，控制面仍使用 RTC 票据和 v2 API。按 onSession/onTopology/onMediaSettings 绑定组件，并转交 statechange/error/netstatus、前后台和卸载。只看入会设 audio/video=false，Waiting 不读媒体。正式签票由业务后端完成，Demo 自动签票仅 Development。

排查时分开 AppID/组件权限、HTTPS/合法域名、隐私及设备权限、一次性票据、媒体节点和真实编码。API/模拟运行成功不等于微信真机媒体通过；不宣称 SDK 自动把 Opus 或任意编码转成兼容 HTTP-FLV。

## 主备切换与恢复

从 1.0.1.8 开始，核对心跳和信令 welcome、pong 中的 haEpoch、mediaGeneration、mediaReady。先比较任期再比较代次，保持十进制字符串精度。复用当前设备身份并复核权限，原会话失效后按授权路径续签或重新认证。普通信令重连保留健康媒体。参阅 [RTC 端点](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--guides--development--api-rtc) 和 [双端恢复验收](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--guides--sdk--acceptance)。

媒体重启后可以直接收到不带 messageId 的 pong。与心跳的任期、媒体代次和就绪标志一起核对，忽略过时回执。rtc_media_recovering 表示暂时不能协商。续签后用新令牌重连并继续补发，明确离会、撤权或设备被替换后停止重试。
