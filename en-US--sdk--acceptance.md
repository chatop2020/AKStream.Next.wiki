# Per-target RTC SDK acceptance before go-live

Source present, build passing, simulator playback, and a working physical target are different results. For each shipping target, record server version, SDK build, installed app version, device/OS, network, date, and real evidence. Mark anything not tested as “unverified.”

![A command ACK and the final state are separate results](https://raw.githubusercontent.com/wiki/chatop2020/AKStream.Next/media/docs-media/sdk/result-flow.svg)

## Shortest acceptance route

1. **Receive-only:** join a test room without local capture and confirm video and audio arriving from a second endpoint.
2. **Publish separately:** enable camera, then microphone. Confirm real frames and audio at the other device; a local preview or OS indicator is insufficient.
3. **Governance and collaboration:** verify ordinary-member permissions, admission, host transfer, forced mute and recovery, chat attachments, whiteboard, and screen share.
4. **Recovery:** after a brief network outage, app background/foreground, screen lock, or system call, compare media and membership state. Obtain a new admission ticket when joining again after leaving.
5. **Record and replay:** start/stop in an enabled room, await finalization, then inspect member video, device identity, sound, whiteboard, chat, speaking events, and attachments. Verify that unauthorized users cannot download.

## Evidence that each step passed

| Check | Evidence beyond the UI |
|---|---|
| Receive-only join | Server has current `participantId/deviceSessionId`; remote decoded frames and audio packets increase |
| Enable microphone | Other device hears real speech; publisher audio packet count grows |
| Enable camera | Other device keeps decoding new frames; log local preview separately |
| Mute or disable camera | Target media changes as expected; the other healthy medium remains |
| Host transfer | New host can control recording; previous host gets permission denial |
| Network recovery | Sessions, publications, subscriptions, and member count settle without duplicates or a stuck speaking outline |
| Archive replay | Run reaches Stopped, files exist and decode, chat/whiteboard appear at their recorded times |

When one check fails, record its time, target, and error before clicking the next control. “Video works, audio is silent” already proves part of the path; inspect microphone permission, sent packets, and received packets before recreating the entire room.

| Target | Additional checks |
|---|---|
| Web/H5 Demo | Capture permissions, autoplay, HTTPS, and return navigation in required browsers |
| Native Android and WebView | Physical-device network, prompts, foreground service, background restrictions, lab versus production CA |
| Native iOS and WKWebView | Developer trust, certificate chain, capture permissions, ReplayKit signing, system audio routing |
| uni-app / uni-app x | Custom base actually contains matching AAR/XCFramework; install both native targets |
| WeChat Mini Program | Real AppID, allowed domains/components, combined media and codec compatibility |

Current development evidence covers some real Android/iPhone recording, Web Demo, and simulator replay. Updated physical app builds, a UniApp custom-base end-to-end run, long recordings, weak networks, and a real mini-program environment still have open checks. Public claims should reflect actual evidence, not extrapolate one platform to all targets.

For failures, record time, room ID, anonymized member/device IDs, operation result, and actual media stats. Remove tokens, cookies, signed URLs, and personal data before sharing logs. Use [RTC or browser connection failed](https://github.com/chatop2020/AKStream.Next/wiki/en-US--operations--rtc-failure) to troubleshoot.


See [WebRTC automatic, UDP and TCP](https://github.com/chatop2020/AKStream.Next/wiki/en-US--sdk--transports) for transport selection, relay-only explicit modes, server compatibility, TLS, Mini Program limitations and acceptance.


For native WeChat Mini Program integration and limitations, see the [Mini Program guide](https://github.com/chatop2020/AKStream.Next/wiki/en-US--sdk--mini-program) and [SDK API](https://github.com/chatop2020/AKStream.Next/wiki/en-US--sdk--mini-program-api).

## Verify HA recovery

1. Join the same meeting from two devices. Mute one, publish a camera on the other, send chat and whiteboard events and start continuous recording. Note room and device session IDs and active publications.
2. Interrupt signaling briefly, restart only the media process, then exercise a planned primary transfer in a test group with an eligible standby. Use the same service entry. Keep healthy media on signaling-only recovery. After a generation change verify audio, video, screen and external sources under current permissions.
3. Measure outage to VIP readiness, readiness to two-way audio and readiness to first decoded frame separately. Check incoming bytes and decoded frames. Signaling and local preview alone do not prove remote reception.
4. Check for duplicate members, messages and subscriptions. Mutes and revocations must survive. Request screen capture permission again if the OS ended it. Check the original recording run and inspect any actual interruption in playback.
5. Test token expiry, loss of a refresh response, removal, explicit leave and meeting closure during cutover. If renewal fails with an invalid credential, the host application must authenticate again. Upgrade older clients to enable fast recovery.

Restart the media service while signaling remains connected and confirm that recovery can start before the next periodic probe. Mute, revoke sharing, leave and rejoin during transitions. Late callbacks must not restart disabled media. Check that a transient 503 just after waiting-room approval preserves the original identity.
