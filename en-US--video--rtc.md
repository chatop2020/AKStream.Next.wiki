# Create an RTC meeting and troubleshoot connectivity

## Check HA media entry points

On Linux with a single local Keepalived VIP, update both the application and managed media component. After restart verify the VIP used for WebRTC media and ICE UDP. For multiple explicit entries check every address, port and return path. Configure external load balancing, NAT and the TURN relay pool for the deployment.

The Video meeting page combines participant cameras, microphones, and screens in an SFU room. 1.0.1.9 can attach authorized external channels, while specific GB28181/RTSP devices and codecs still need target-environment validation. Meeting media is not automatically transcoded for every client. An on-demand full-meeting MP4 is separate from live SFU forwarding.

![Numbered RTC create, join, ticket, and media status locations](https://raw.githubusercontent.com/wiki/chatop2020/AKStream.Next/media/docs-media/guides/rtc-join.png)

This numbered image comes from an earlier RTC page. In 1.0.1.9 the navigation item is “Video meeting.” Follow the room list, Join action, and object status in your installed version.

Follow the numbers: ① create or schedule a meeting; ② select Join in the meeting list; ③ for an integrated business flow, enter a short-lived join ticket and join; ④ select a participant or medium and verify publication, codec, bitrate, and packet loss in the inspector.

## Missing audio or frozen video on one side

Select direct UDP or direct TCP before joining. Open Media transport to change it during a call. Switching both ways requires explicit opt-in for this meeting. If video or audio stalls, try direct TCP on the receiver and check the RTC TCP media listener. TCP relay requires a working TURN service.

Keep the room, sender, resolution and frame rate fixed. Compare decoded frames, freeze duration and audio packets on the same receiving device. Then change only the receiver's network and repeat the UDP test. A responsive console or a successful ICE check cannot establish sustained media delivery. See [media transport](https://github.com/chatop2020/AKStream.Next/wiki/en-US--sdk--transports).

## Use only two participants for the first test

1. Open the RTC page over HTTPS and create a test meeting.
2. Join from the first browser and allow camera and microphone access.
3. Join the same meeting from a second browser or another computer.
4. Publish audio/video from both sides and subscribe to the other participant.
5. Let each side mute, disable video, share the screen, and leave normally.

Success means the member list matches real participants, both sides have audio and video, and participants and media sessions disappear after leaving.

## Browser-to-media-node flow

```mermaid
sequenceDiagram
    participant B as Browser
    participant A as AKStream.Next
    participant M as MediaServer SFU
    B->>A: Join room and obtain short-lived ticket
    B->>A: Publish SDP Offer through WHIP
    A->>M: Proxy this publication negotiation
    M-->>A: SDP Answer and session location
    A-->>B: Return authorized negotiation result
    B->>A: Subscribe through WHEP
    A->>M: Proxy this subscription negotiation
    M-->>B: Carry media after ICE connects
```

WHIP/WHEP bodies are `application/sdp`, not JSON. Use the matching RTC SDK to manage sessions, token renewal, and release. A direct protocol integration must handle the real session ID, Location, and ETag rather than saving only SDP text. Refresh and reconnect also require old device-session cleanup.

## Why HTTPS, STUN, and TURN matter

Mainstream browsers expose camera and microphone only in a secure context. HTTPS secures the page and signaling, but media connectivity still depends on ICE:

| Site network | Usually required |
|---|---|
| Same LAN | Host candidates may be enough |
| Ordinary home or public NAT | STUN discovers the public mapping |
| Symmetric NAT, strict enterprise network, carrier network | TURN relay |
| Network blocks UDP | TURN TCP/TLS path |

TURN credentials must be short-lived, and relay ports and bandwidth need separate capacity planning. A multi-NIC server must not publish unreachable interface addresses to browsers.

## Video without audio or only one side can watch

Check in this order:

1. Whether the browser address bar denied camera or microphone access.
2. Whether the relevant audio/video m-line exists in SDP with the correct direction.
3. Whether both sides share a codec and Safari received separate compatibility testing.
4. Whether ICE candidates are reachable or remain in checking/failed.
5. Whether the enterprise network blocks UDP and TURN TCP/TLS really works.
6. Whether an old Participant or MediaSession remains after refresh.

Room events resume by stable sequence or cursor and consumers must process them idempotently. When participant heartbeat expires, the platform should release related publications, subscriptions, and resources.

## Acceptance check

- Cover Chrome, Edge, and any Safari version required by the project.
- Cover LAN, public NAT, TURN relay, and UDP-disabled networks.
- Test two-party, multiple members, screen sharing, denied permission, and duplicate join.
- Test refresh, brief outage, sleep/wake, and resource release after a normal leave.
- Room recording reaches publication, file, and index rather than only returning control success.

If it still fails, continue with [RTC or browser connection failure](https://github.com/chatop2020/AKStream.Next/wiki/en-US--operations--rtc-failure).

## RTC access addresses and local listeners

With no extra mappings, a standalone deployment advertises its local IPv4. HA uses the configured public VIP. A standalone RTC override can select a different address. There is no need to repeat the same address in both the media settings and the RTC table.

For LAN and public access together, use separate table rows. Keep `Candidate` to one address. A single HA entry follows the VIP. Multiple entries preserve individual addresses and ports. Point LAN clients at the movable VIP and forward public traffic to the active member.

Review forwarding under **System management → RTC / SFU**. Labels identify entries. A media service supports up to eight entries. Each row has one client-visible address and four ports for media UDP, media TCP, ICE UDP and ICE TCP. Use separate rows for separate addresses and zero for a transport that should be omitted. Retain at least one usable media endpoint. Rewriting depends on the media server generating a candidate for that transport.

For example, LAN devices use VIP UDP 8000 directly. Internet clients reach UDP 18000, forwarded to VIP UDP 8000. Check TCP and UDP separately. Changing public ports leaves local listeners intact. For HA, route to the ready primary.

- Conference control uses business HTTPS / WSS. Expose native signaling only when required. A normal HTTP reverse proxy cannot forward UDP media.
- Built-in TURN also requires a reachable relay address and UDP allocation range. Port 3478 alone is insufficient. This table does not provision independent third-party TURN/TLS credentials or configure NAT rules. ICE TCP provides TURN control when enabled and listening.
- Test bidirectional media from LAN, public and restricted networks. Inspect the selected candidate, received bytes and reconnection. Local port checks cannot establish public reachability. Mini programs use the separate HTTPS, RTMP and HTTP-FLV fields.
