# WebRTC 的自动、UDP 与 TCP 接入

新版管理台、访客、Web/H5、Android、iOS 以及 UniApp 的 Web 和原生端默认选择 UDP 直连。入会前和会中都能修改“媒体传输”。**本次会议允许自动切换 UDP / TCP** 默认关闭，仅影响本设备本次参会。切换时保留成员身份和已授权的采集轨，受影响的声音或画面会短暂停顿。退出再加入时要重新选择是否允许自动切换。

| 设置 | SDK 值 | 行为 |
|---|---|---|
| UDP 直连 | `direct-udp` | 默认选项，使用媒体 UDP 入口 |
| TCP 直连 | `direct-tcp` | 使用媒体 TCP 入口，无需 TURN |
| 自动选路 | `auto` | 将原有候选交给浏览器或原生引擎选择 |
| UDP 中继 | `udp` | 强制客户端到 TURN 走 UDP |
| TCP 中继 | `tcp` | 强制客户端到 TURN 走 TCP |

只有前两项提供自动切换。关闭时只按所选协议重试。开启后，建连失败、媒体长时间不前进或持续严重丢包时，客户端会对受影响的媒体连接尝试另一种直连协议。两次自动切换之间设有冷却时间。关闭开关会停止后续自动切换，当前可用连接可以继续使用。两端需各自选择。服务端只提供一种媒体入口时无法双向切换，要求中继的策略也不允许直连。

## 接入与运行时切换

`GET /api/v2/rtc/session/rooms/{roomId}/connection-settings` 需要有效的参会令牌。可选查询参数 `mediaTransport` 与 `allowAutoSwitch` 用于核对选择。响应中的 `directTransports` 列出配置的直连入口，无法保证公网可达。这个只读请求不会替客户端改动连接。旧服务未返回该字段时以实际协商结果为准。

以下示例中的 `enabled` 只在用户明确打开本次开关后为 true。Web/H5 的 `switchMediaTransport` 返回 Promise。Android 通过监听器回报异步结果，iOS 使用 async throws。通过 `getMediaTransport()` 和 `isAutoSwitchEnabled()` 读取选择和授权。实际收发协议可不同，需核对选中候选对。

Web/H5

```javascript
rtc.setMediaTransport('direct-udp', enabled)
await rtc.join(roomId, accessTicket, { platform: 'pc-web', passcode })
await rtc.switchMediaTransport('direct-tcp', enabled)
```

Android

```java
client.setMediaTransport("direct-udp", enabled);
client.joinWithAccessTicket(serverUrl, roomId, accessTicket, passcode);
// After admission
client.switchMediaTransport("direct-tcp", enabled);
```

iOS

```swift
try client.setMediaTransport("direct-udp", allowAutoSwitch: enabled)
client.joinWithAccessTicket(baseURL: serverUrl, roomID: roomId,
                            accessTicket: accessTicket, passcode: passcode)
// After admission
try await client.switchMediaTransport("direct-tcp", allowAutoSwitch: enabled)
```

UniApp

```javascript
await uniClient.join({roomId, accessTicket, mediaTransport:'direct-udp', allowAutoSwitch:enabled})
await uniClient.switchMediaTransport('direct-tcp', enabled)
const selection = await uniClient.getMediaTransport()
```

UTS 可调用 `invokeRtcClient(id, 'switchMediaTransport', JSON.stringify({mediaTransport:'direct-tcp',allowAutoSwitch:enabled}), callback)`。通过 `mediaTransport` 事件和 `getMediaTransport` 操作核对选择。原生端需要更新包含 AAR 或 XCFramework 的自定义基座。微信小程序使用 RTMP/HTTP-FLV，仅支持原有 `auto`。

## 部署和凭据

1. 业务后端签发一次性 RTC 入会票据，客户端入会后由 SDK 读取当前房间的 `connection-settings`。不要把管理 API Token 或媒体管理密钥写入客户端。
2. 自动模式同时允许节点提供的 UDP/TCP TURN；指定中继模式会筛选服务端返回的 URL，并保留它对应的用户名和凭据。不要把 UDP 端口直接改成 TCP 后猜测服务能力。
3. UDP TURN 使用节点的 ICE UDP 监听；TCP TURN 使用 ICE TCP 监听。以实际配置为准，例如 `turn:media.example.com:3478?transport=udp` 和 `turn:media.example.com:3479?transport=tcp`。对外映射、主机防火墙及中继端口范围须配套允许。
4. 直接 ICE-TCP 的 RTC TCP 监听与 TURN TCP 监听不同，不能把 RTC TCP 媒体端口填进 TURN URL。`auto` 可由协商选用直接 ICE-TCP；`tcp` 选项明确强制 TURN/TCP。
5. `turn:...?transport=tcp` 不代表 TLS。`turns:` 需要另有已配置的 TLS TURN 服务、可信证书和相应凭据；SDK 不会替节点开启 TLS，也不会自动部署外置 TURN。

指定直连或中继但没有匹配地址时，Web/H5 抛出 `RTC_TRANSPORT_UNAVAILABLE`；原生端通过现有失败回调返回具体原因，UniApp 通过调用结果或错误事件反馈。不会静默换协议。存在地址但服务未修复、映射不通或认证失败时，ICE 仍会失败，不能把配置成功当成媒体成功。

## 确认实际走的协议

WebRTC 中 relay 候选的 `protocol` 可能为 `udp`，它描述中继候选这一段。判断客户端是否使用 TCP TURN，要看选中候选对所关联的本地候选 `relayProtocol`：

```javascript
const stats = await peer.getStats() // peer 为业务持有的 RTCPeerConnection
for (const transport of stats.values()) {
  if (transport.type !== 'transport') continue
  const pair = stats.get(transport.selectedCandidatePairId)
  if (!pair) continue
  const local = stats.get(pair.localCandidateId)
  console.log(local?.candidateType, local?.protocol, local?.relayProtocol)
}
// TCP 中继应为 relay / udp / tcp；不要记录凭据或完整 SDP。
```

第三方无需读取 SDK 私有字段；可使用浏览器 WebRTC 诊断页或自己持有的原生 PeerConnection 统计，并结合 SDK 媒体诊断确认音视频字节、视频解码和音频播放持续增长。单独出现 701、TCP 建连成功、Binding 成功或收到首次 401 都不能替代媒体验收。

Web/H5、原生及 UniApp Demo 都在入会区域提供“自动 / UDP 中继 / TCP 中继”。先分别用 UDP、TCP 完成两人音视频，再验证屏幕共享、切换网络和离会资源释放；不同浏览器、手机真机、企业代理和公网环境须单独验收。参见[验收与排障](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--guides--sdk--acceptance)。


微信原生小程序的完整接入、能力边界与函数参考见[小程序指南](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--guides--sdk--mini-program)和[小程序 SDK API](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--guides--sdk--mini-program-api)。

## 内外网混合会议与不同映射端口

在自动模式下，Web、Android、iOS 和 UniApp 原生/Web 端将当前媒体节点的全部 ICE 候选、STUN/TURN 地址和端口交给 WebRTC 引擎。引擎进行连通检查并选定可用候选对，业务页面无需自行 ping IP。`auto` 保留全部候选；手选 `udp` 或 `tcp` 是客户端到 TURN 的传输选择，并强制中继，需要相应的 TURN 入口可用。

在“系统管理 → RTC / SFU → RTC 内外网入口与端口映射”为同一媒体编号配置内网和公网行。例如内网地址 `192.0.2.10`、媒体 UDP/TCP 8000，公网地址 `203.0.113.10`、媒体 UDP 18000、TCP 28000，公网 ICE/TURN UDP 13478、TCP 23478。这些是示例地址，使用时替换为实际节点和转发配置。

表格端口是参会端访问端口。媒体节点本机仍须监听对应的实际端口，NAT 或 Nginx stream 负责把公网访问端口转发到本机端口。普通 HTTPS 反向代理不替代媒体 UDP/TCP 转发。保存入口配置后新协商生效，当前连接保持原路径；修改本机监听端口仍按媒体服务重启流程处理。

一个入口的某项端口为 0 时不通告该传输。同一媒体节点需保留至少一条媒体接收入口，可为 TURN 可达的内网地址；可另配只有 ICE/TURN 端口的公网行。清空全部入口后恢复媒体服务原有候选。所有参会端还需能够访问同一 AKStream.Next 的 API 和信令入口；多控制实例应保持此配置一致。

微信小程序使用 RTMP 与 HTTP-FLV，不使用以上 ICE 自动选路。请为对应行补齐小程序 HTTPS 接入根地址、RTMP 根地址和 HTTP-FLV 根地址，详见[小程序接入](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--guides--sdk--mini-program)。
