# 从需求到可运行代码的对接配方

只使用本目录的公开契约、任务指南和客户获得的 WebUI/SDK/Demo；不需要也不应读取服务端源码。每个任务先输出“调用者、凭据、方法与路径、请求模型、结果判断”，然后在第三方项目实现。接口名称和参数不得凭常见产品经验推测。

## 配方一：后端查询通道，前端播放实时视频

需要 `channels.view`、`streams.view`、`streams.play`；启动普通离线通道另需 `channels.manage`。完整流程：

1. 业务后端 `GET /api/v2/third-party/capabilities`，核对实际权限。
2. `GET /api/v2/third-party/channels?page=1&pageSize=50`，根据自己的业务资源映射选 channelId。
3. 离线普通通道 `POST /api/v2/third-party/channels/{channelId}/start`，保存返回命令；查询 streams 和命令实际状态。国标源使用 `guides/development/third-party-live.md` 的协议流程。
4. 在线后 `POST /api/v2/third-party/channels/{channelId}/playback-lease`，JSON 为 `{"protocols":["hls","http-flv","http-fmp4"],"leaseSeconds":120,"absoluteLifetimeSeconds":43200}`。
5. 业务后端只把获准的 `sources[].url` 给播放器，到 renewAfter 续租；达到 absoluteExpiresAt 则重新授权和申请。撤销单个租约不等于停止整条通道。

查询 `openapi.json` 中这几个方法的请求与响应结构，读取 `guides/development/third-party-start.md`、`guides/development/third-party-live.md`；协议播放器选择以目标终端真实解码能力为准。成功需实际收到视频，不能仅凭创建租约返回 200。

## 配方二：查询录像，播放、下载和裁剪

查询用 `recordings.view`；播放另需 `recordings.play`，下载另需 `recordings.download`，裁剪管理用 `recordings.manage`，删除另需 `recordings.delete`。

先 `GET /api/v2/third-party/recordings`，使用 channelId、startTime/endTime、page/pageSize。时间带时区，查询是时间交集；fileId 才是后续稳定引用。列表给出的链接端点是下一步请求地址，并非已签发的媒体 URL。可用 `sort=startedAt:desc,sizeBytes:asc` 按从左到右的优先级排序全部结果后再分页；省略时仍按索引创建时间倒序。可排序字段、空值和 HTTP 400 处理见 `guides/development/third-party-recording.md` 的排序约定。

- 长播放：`POST /api/v2/third-party/recordings/{fileId}/playback-lease`，JSON `{"leaseSeconds":120,"absoluteLifetimeSeconds":43200}`；按 renewAfter 续租。
- 下载：`POST /api/v2/third-party/recordings/{fileId}/download-link`，JSON `{"lifetimeSeconds":120}`；业务后端检查当前用户有下载权后才转交 URL。
- 裁剪：`POST /api/v2/third-party/cut-merge/tasks`，先查 OpenAPI 的 CutMergeRequest；提交后保存 taskId，查询任务至成功，再获取 playback-link/download-link。提交受理不等于已经有成品。
- 删除：按需求选择 soft-delete、restore 或 hard-delete，使用 fileIds 数组并检查 succeeded/failed 每项，硬删除先明确目标。

读取 `guides/development/third-party-recording.md` 和 `guides/development/api-third-party-contract.md`。验收需核对文件实际可读、Range 行为、下载权限隔离、过期链接和失败任务。

### 切换存储与裁剪成品

1. 先读 `GET /api/v2/recording/storage/selection`，按同版契约测试目标和保存选择。核对已登记文件的原始位置，切换只影响后续新任务。对同一旧文件验证播放、Range 和下载。
2. 封口即可排队。按 `GET /api/v2/recording/storage/transfers` 检查实际上传、读回核验与错误。`GET /api/v2/recording/storage/local-usage` 用于排查本地录像占用。录像总上限不计剪辑临时文件、成品、传输预留或暂存。真实剩余空间和录像计划仍独立生效。
3. 合成任务按创建时的目标归档。`Closed` 后用 `GET /api/v2/recording/cut-merge/tasks/{taskId}/detail` 比较 `summary`、`gaps` 和 `planItems`。上传失败重试传输，合成失败才用核实后的通道和时间范围新建任务。正常收尾清理过程文件，原录像保留。
4. 历史迁移须显式选择。计划超限的 `DeleteOldestFile` 与 `StopRecord` 可作用于远端录像。回收站、物理删除和释放本地缓存各有独立后果。请用专用测试文件验证删除。

### 补登记与释放副本

`POST /api/v2/recording/files/scan` 需 `recordings.manage`。完整发现使用 `fullScan=true`，`maxFiles` 为每批大小。导入历史录像前检查真实时间与计划保留窗口，避免过期文件随计划进入清理。扫描只处理文件索引，远端迁移与 AI 手工补推理分别提交。

`LocalLimitGb` 限制远端模式下的本地录像总量，`CacheLimitGb` 控制可回收缓存。先 `GET /api/v2/recording/storage/local-copies`。如已明确确认释放已核验副本，用 `assetId` 填入 `POST /api/v2/recording/storage/assets/{id}/cache-release`，提交 `expectedRevision` 与 `confirmRelease=true`，需 `recordings.delete`。`pending` 时继续查进度。远端主录像保留。

播放、下载和剪辑都用文件或任务 ID，禁止由旧文件路径拼接桶地址。迁移暂停或取消不回滚已完成项。存储暂时返回 503 时保留索引和原件，先恢复读取能力。

### GB28181 设备本地录像

设备录像与平台文件索引分别查询。设备需实现国标 RecordInfo 和 Playback；设备具有 SD 卡或硬盘不等于已具备这两项协议能力。

查询收到 SIP 200 OK 后仍需等待 RecordInfo 业务清单；该业务 MESSAGE 可以使用不同的 Call-ID。诊断时区分原查询事务与业务结果中的 SN/DeviceID。平台命令 GUID 和 SIP Call-ID 可能分别采用带连字符和不带连字符的格式，不能仅凭字面形式不同判为无应答。

1. `POST /api/v2/gb28181/records/query`，提交设备编号、Catalog 通道编号、起止时间和 `recordType`。这里的 `channelId` 是设备通道编号，不能使用平台统一通道编号。
2. 用 `taskId` 轮询 `GET /api/v2/gb28181/records/query/{taskId}`，接收分批条目并检查命令最终状态。有效条目的 `playback.request` 可作为 `POST /api/v2/gb28181/playback/invite` 的请求体；需要时补充当前通道的媒体节点及 RTP 传输配置。
3. 等待回放媒体 Online，再用 `session.id` 申请 `POST /api/v2/third-party/gb28181/playback-sessions/{sessionId}/playback-lease`。向播放器交付 `sources[].url` 并按 `renewAfter` 续租；设备返回的内部路径不是 Web 播放地址。退出观看时调用 `POST /api/v2/gb28181/playback/stop`。
4. 需要下载或截取时，`POST /api/v2/gb28181/recording-exports/` 提交 `GbRecordingExportRequest`：`channelId` 此时使用平台统一通道编号，另含 `startTime`、`endTime`，单次最多六小时。通过 `GET /api/v2/gb28181/recording-exports/?channelId=...` 等待任务完成；任务独立于观看会话，可用 `DELETE /api/v2/gb28181/recording-exports/{id}` 取消尚未完成的回传。

设备查询需要 `devices.view`、`devices.control`；回放使用 `streams.view`、`streams.play`。导出列表需要 `recordings.view`，创建需要 `devices.control` 和 `recordings.download`。导出任务返回的平台媒体/下载入口仍要求相应播放或下载身份；第三方业务后端可按公开契约申请成品短时链接，不能将平台 Token 放进浏览器媒体 URL。

协议控制支持范围、回放并发限制和录像缺口按目标设备验收。设备录像页不包含 AI 检索，不提供设备原录像的删除、软删和恢复。

## 配方三：正式业务用户通过 Web SDK 进入会议

业务后端管理权限为 `rtc.manage`；浏览器不能持有这个平台 Token。先读 `guides/sdk/identity.md`、`guides/sdk/web.md`、`guides/sdk/web-api.md`。

已有房间时，业务后端调用 `POST /api/v2/rtc/rooms/{roomId}/access-tickets`：

```json
{"subjectIssuer":"business-app","subjectId":"已验证业务用户的ID","displayName":"张三","role":"viewer","capabilities":["publications.subscribe"],"expiresInMinutes":5,"bypassWaitingRoom":false}
```

subjectId、角色、能力由业务后端决定；网页不能自报主持身份。返回给指定设备 `serverUrl`、`roomId`、`accessTicket`。新建房间使用 `POST /api/v2/rtc/rooms`，参数按 CreateRtcRoomRequest，不随意编造媒体节点 ID；同设置失败重试沿用 idempotencyKey。

宿主示例，meeting 由自己的业务后端返回，showState/renderRemote 是应用实现的展示函数：

```js
import { AkRtcWebClient } from '@akstream/rtc-web-sdk'
const client = new AkRtcWebClient(meeting.serverUrl, {
  onState: (state, detail) => showState(state, detail),
  onRemoteTrack: ({ subscriptionId, track }) => {
    const element = renderRemote(subscriptionId, track.kind)
    void client.attachRemoteMedia(subscriptionId, element)
  }
})
const result = await client.join(meeting.roomId, meeting.accessTicket, { platform: 'pc-web' })
if (result.admissionStatus === 'Waiting') showState('Waiting', '等待主持准入')
// 开麦/开摄像头放在用户点击中，检查最终能力后调用。
// await client.startCameraAndMicrophone({audio:true,video:true})
// 路由退出和页面销毁：await client.leave()，同时移除宿主创建的视图。
```

完整移除回调和预览示例在 web.md。只看成功后再实现本地采集、共享和主持操作；不在页面另写 WHIP/WHEP、PeerConnection、Token 续签或重连。一次性票据失败后先检查消费状态，不能反复重放。需要主持 payload 时读取 room-actions.md；录制与会后档案读 recording.md 和 archive-api.md。

## 配方四：Android、iOS 或 UniApp 会议端

先选宿主，再读同平台指南与函数参考：

| 平台 | 必读 | 开始方式 | 关键验收 |
|---|---|---|---|
| Android | guides/sdk/android.md、android-api.md | 同批 AkNativeRtcClient，joinWithAccessTicket；Listener 更新 UI | 系统权限、音频路由、前后台、MediaProjection、第二设备实收 |
| iOS | guides/sdk/ios.md、ios-api.md | 同批 AkNativeRtcClient 和 delegate，joinWithAccessTicket | 可信 HTTPS、系统采集权限、音频会话、ReplayKit 配置 |
| UniApp | guides/sdk/uniapp.md、uniapp-api.md | AkRtcUniClient 与对应 Web/UTS 原生适配 | 自定义基座包含正确桥接；类型检查不替代原生运行 |

不要把 Web 方法签名直接翻成 Java/Swift。SDK 提供媒体、状态和操作，Demo 展示宿主布局。缺配置、缺权限、平台不支持、未实现、未实测分别报告。

## 配方五：其他完整 WebUI 功能

设备发现接入、PTZ/预置位、语音对讲、录像计划、截图、智能检索、显示墙、系统配置、节点、日志、任务、升级、安全管理和 RTC 观察等，按 api.md 的功能路线检索 api-operations.md，再在 OpenAPI 读取准确请求模型。只用 third-party 便捷接口无法完成全部管理功能。需要自己的业务端界面时可借鉴公开 WebUI 的调用与状态处理，仍执行相同权限和结果判断。

首次配置接口用 X-AK-Setup-Token 和 installation-only 契约，不能误用业务 Token，也不能在普通集成中重置已安装实例。

## AI 交付前自查

输出实际用到的接口表、请求模型、所需权限和 SDK 方法名，并逐项说明从哪些参考文件得到。缺少字段或目标版本不支持时明确缺项，不虚构响应。执行记录区分静态检查、编译、测试环境运行和真机验收；日志脱敏，保留可用于排障的 HTTP 状态、结构化错误和 traceId。

## HA 主节点可以登录，检索却不可用

1. 以每个成员直连地址读取 `GET /api/v2/ha/ready`。核对 `groupId` 和 `nodeId` 后统计返回 200 的成员。同一主机的固定地址和 VIP 不应重复计数。
2. 有 `system.config.view` 时读取 `GET /api/v2/ha/overview`。分别展示 `runtime`、`observation.checkedAtUtc`、`observation.membershipStatus` 和 `warnings`。名单不完整或读取失败时显示未知。
3. 使用当前成员的 `GET /api/v2/licensing/status` 核对模块。检索返回 `409 feature_not_licensed` 时，让管理员处理授权。已有授权时再查 `GET /api/v2/recording/search/status` 的模型、在线来源和索引进度。
4. 复验时区分基础录像、检索授权和检索命中回放。见[主备就绪排障](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--guides--operations--ha-readiness)。
