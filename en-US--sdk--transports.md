# WebRTC automatic, UDP and TCP connections

The console, guest view, Web/H5, Android, iOS and Web/native UniApp clients default to direct UDP. Select the transport before joining or during the call. **Allow automatic UDP/TCP switching for this meeting** starts off and applies only to this device and admission. Changing transport preserves participant identity and permitted capture tracks. Affected tracks can pause while reconnecting. Joining again requires fresh consent.

| Selection | SDK value | Behavior |
|---|---|---|
| Direct UDP | `direct-udp` | Default, uses the media UDP listener |
| Direct TCP | `direct-tcp` | Uses the media TCP listener without TURN |
| Automatic | `auto` | Let the browser or native ICE engine choose |
| UDP relay | `udp` | Require UDP from client to TURN |
| TCP relay | `tcp` | Require TCP from client to TURN |

Only the two direct modes offer switching. When disabled, retries stay on the chosen protocol. When enabled, failed connections, stalled media or sustained severe packet loss can cause an affected connection to retry on the other protocol. A cooldown limits repeated changes. Turning switching off cancels future automatic changes and can leave a healthy path in place. Each participant decides independently. Switching both ways requires both listeners. A mandatory relay policy prevents direct connections.

## Integration and in-call changes

`GET /api/v2/rtc/session/rooms/{roomId}/connection-settings` requires a participant token. Optional query parameters `mediaTransport` and `allowAutoSwitch` check your selection. The response lists configured direct transports in `directTransports`. Test reachability separately. Reading settings leaves all active connections intact. With older servers that omit this field, verify the negotiated candidates.

In these examples `enabled` is true only after the user enables switching for this meeting. Web/H5 returns a Promise, Android reports asynchronous results through its listener and iOS uses async throws. Read the preference and consent with `getMediaTransport()` and `isAutoSwitchEnabled()`. Check each selected pair for the actual send and receive paths.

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

UTS clients can call `invokeRtcClient(id, 'switchMediaTransport', JSON.stringify({mediaTransport:'direct-tcp', allowAutoSwitch:enabled}), callback)`. Check the `mediaTransport` event and `getMediaTransport` operation. Native apps need an updated custom base with the matching AAR or XCFramework. WeChat Mini Program uses RTMP/HTTP-FLV and accepts only `auto`.

## Deployment and credentials

1. The business backend issues a one-time RTC ticket. After admission, the SDK reads the current room's `connection-settings`. Management API tokens and media administration secrets stay off clients.
2. Explicit relay modes filter server-provided URLs and preserve their associated usernames and credentials. Changing a UDP URL or port to TCP cannot enable a missing service capability.
3. UDP TURN uses the configured ICE UDP listener; TCP TURN uses the ICE TCP listener. Example URLs are `turn:media.example.com:3478?transport=udp` and `turn:media.example.com:3479?transport=tcp`. Use actual node settings and allow the matching NAT mappings, firewall rules and relay port range.
4. Direct ICE-TCP uses a separate RTC TCP media listener. It is not a TURN listener. `auto` can negotiate direct ICE-TCP; the explicit `tcp` option forces TURN/TCP.
5. `turn:...?transport=tcp` is not TLS. `turns:` requires a configured TLS TURN service, trusted certificate and matching credentials. The SDK does not enable TLS or deploy an external TURN server.

When the required direct or relay endpoint is missing, Web/H5 throws `RTC_TRANSPORT_UNAVAILABLE`; native SDK failure callbacks explain the reason, and UniApp reports it through the invocation result or error event. There is no silent protocol fallback. A configured URL still needs a compatible server, valid credentials and reachable ports.

## Verify the selected route

A relay candidate's `protocol` may be `udp` even with a TCP TURN connection. For the selected candidate pair, inspect the local candidate's `relayProtocol`:

```javascript
const stats = await peer.getStats() // A RTCPeerConnection owned by your integration
for (const transport of stats.values()) {
  if (transport.type !== 'transport') continue
  const pair = stats.get(transport.selectedCandidatePairId)
  if (!pair) continue
  const local = stats.get(pair.localCandidateId)
  console.log(local?.candidateType, local?.protocol, local?.relayProtocol)
}
// TCP relay: relay / udp / tcp. Do not log credentials or complete SDP.
```

Do not depend on private SDK fields. Use browser WebRTC diagnostics or statistics from a native PeerConnection you own, together with SDK media diagnostics. Confirm increasing audio/video byte counts, decoded video frames and audio playback. An isolated 701 error, successful TCP handshake, Binding response or initial 401 challenge is not a media acceptance test.

Web/H5, native and UniApp demos expose Automatic / UDP relay / TCP relay before joining. Test two-person audio/video over both UDP and TCP, followed by screen sharing, network changes and leave cleanup. Browser families, physical devices, corporate proxies and public networks require separate acceptance. See [acceptance and troubleshooting](https://github.com/chatop2020/AKStream.Next/wiki/en-US--sdk--acceptance).


For native WeChat Mini Program integration and limitations, see the [Mini Program guide](https://github.com/chatop2020/AKStream.Next/wiki/en-US--sdk--mini-program) and [SDK API](https://github.com/chatop2020/AKStream.Next/wiki/en-US--sdk--mini-program-api).

## Mixed internal/external networks and mapped ports

In automatic mode, Web, Android, iOS and native/Web UniApp clients give every server candidate and STUN/TURN URL to the WebRTC ICE engine. ICE checks and nominates reachable pairs; applications do not need to ping addresses. `auto` retains all candidates. Explicit `udp`/`tcp` modes select the client-to-TURN transport and require a matching available relay.

Configure internal and external entries for the same mediaServerId in **System management → RTC / SFU → Network entries**. For example, internal `192.0.2.10:8000` can coexist with external UDP `203.0.113.10:18000`, TCP port 28000 and ICE/TURN ports 13478/23478. Replace these example addresses with actual endpoints.

These are client-facing ports. Configure real listeners, NAT or Nginx stream forwarding and firewall rules separately. A normal HTTPS reverse proxy does not forward RTC UDP/TCP media. Entry changes affect new negotiations; established connections keep their path. Listener changes still follow the media-service restart procedure.

A zero port omits that transport. Keep at least one media receiving entry per WebRTC node, including an internal address reachable by TURN; an additional external entry may advertise only ICE/TURN. Clearing all entries restores the media server's original candidates. Participants must also reach the same AKStream.Next API/signaling service; keep these settings consistent across control instances.

The WeChat Mini Program uses RTMP/HTTP-FLV rather than ICE. Configure its separate API, publishing and playback roots as described in [Mini Program integration](https://github.com/chatop2020/AKStream.Next/wiki/en-US--sdk--mini-program).
