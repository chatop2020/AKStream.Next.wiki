# RTC SDK integration: make a two-person meeting work first

These guides are for developers adding video meetings to their own products. Your application owns user sign-in, meeting eligibility, and UI. AKStream.Next owns room control and authorization. The RTC SDK owns devices, media, state synchronization, and leaving the room. Begin with a receive-only join, then enable microphone and camera separately.

![Business backend, RTC SDK, AKStream.Next, and MediaServer integration path](https://raw.githubusercontent.com/wiki/chatop2020/AKStream.Next/media/docs-media/sdk/integration.svg)

The backend keeps the long-lived API token; the client receives a one-use admission ticket.

**Version boundary:** Match SDK sources and public server contracts with the delivered server, Demo and installed app builds. Compilation, mocked runtime tests and physical-device media are separate evidence. Mini Program regressions use a mocked WeChat runtime; eligible-AppID publishing/playback and cross-platform codecs still require real device acceptance. Other pending checks are listed in their target guides and acceptance page.

```mermaid
sequenceDiagram
    participant User as Business user
    participant Backend as Your backend
    participant Server as AKStream.Next
    participant Client as RTC SDK
    User->>Backend: Request to join a business meeting
    Backend->>Backend: Check identity and eligibility
    Backend->>Server: Create room or issue one-use join ticket
    Server-->>Backend: roomId + accessTicket
    Backend-->>Client: Send approved device its join data
    Client->>Server: Join and maintain the session
    Client-->>User: Remote media and state events
```

## Choose your client target

![Web/H5, Android, iOS, and UniApp adapter boundaries](https://raw.githubusercontent.com/wiki/chatop2020/AKStream.Next/media/docs-media/sdk/platforms.svg)

| Target | Start here | Pay attention to |
|---|---|---|
| Browser, H5, Android/iOS WebView | [Web SDK](https://github.com/chatop2020/AKStream.Next/wiki/en-US--sdk--web) | HTTPS, browser capture permissions, host certificates and audio routing |
| Native Android | [Android](https://github.com/chatop2020/AKStream.Next/wiki/en-US--sdk--android) | Matching AAR/dependencies, OS permissions, Activity lifecycle |
| Native iPhone/iPad | [iOS](https://github.com/chatop2020/AKStream.Next/wiki/en-US--sdk--ios) | XCFramework/Swift Package, signing, ReplayKit extension |
| uni-app / uni-app x | [UniApp](https://github.com/chatop2020/AKStream.Next/wiki/en-US--sdk--uniapp) | UTS native plugin and custom base; Web target uses Web SDK |
| WeChat Mini Program | [Mini Program](https://github.com/chatop2020/AKStream.Next/wiki/en-US--sdk--mini-program) | AppID/component eligibility, domains, privacy, RTMP/HTTP-FLV codecs and device testing |

Read [Backend admission](https://github.com/chatop2020/AKStream.Next/wiki/en-US--sdk--identity), then join receive-only on your target. Once two devices can each send real camera frames and microphone audio to the other, add chat, whiteboard, host controls, or [recording and replay](https://github.com/chatop2020/AKStream.Next/wiki/en-US--sdk--recording). The [acceptance checklist](https://github.com/chatop2020/AKStream.Next/wiki/en-US--sdk--acceptance) lists the remaining target-specific checks.

Use the [Web/H5](https://github.com/chatop2020/AKStream.Next/wiki/en-US--sdk--web-api), [Android](https://github.com/chatop2020/AKStream.Next/wiki/en-US--sdk--android-api), [iOS](https://github.com/chatop2020/AKStream.Next/wiki/en-US--sdk--ios-api), and [UniApp](https://github.com/chatop2020/AKStream.Next/wiki/en-US--sdk--uniapp-api) references for public methods. [Room actions](https://github.com/chatop2020/AKStream.Next/wiki/en-US--sdk--room-actions) document host payloads; [archive methods](https://github.com/chatop2020/AKStream.Next/wiki/en-US--sdk--archive-api) cover post-meeting query and resource URLs. Each page covers inputs, results, grants, and failures; your app owns presentation.


See [WebRTC automatic, UDP and TCP](https://github.com/chatop2020/AKStream.Next/wiki/en-US--sdk--transports) for transport selection, relay-only explicit modes, server compatibility, TLS, Mini Program limitations and acceptance.


See [WeChat Mini Program integration](https://github.com/chatop2020/AKStream.Next/wiki/en-US--sdk--mini-program) and the [Mini Program SDK API](https://github.com/chatop2020/AKStream.Next/wiki/en-US--sdk--mini-program-api) for the native Mini Program project.
