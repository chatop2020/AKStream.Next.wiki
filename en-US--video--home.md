# Where to start live preview, recording, and playback

Select an activated channel under **Asset details** first. Open preview for current video, or use **Recording Center** to save video. A live stream and a recording file are different things.

## Choose what you want to do

| Goal | Page entry | Continue with |
|---|---|---|
| Watch one live channel | **Asset details → select channel → Live preview** | [Live preview and playback protocols](https://github.com/chatop2020/AKStream.Next/wiki/en-US--video--live) |
| Inspect or download a channel's recent image | **Asset details → Channel overview → Periodic snapshots** | [Periodic channel snapshots](https://github.com/chatop2020/AKStream.Next/wiki/en-US--video--snapshots) |
| Watch multiple channels | Top navigation **Video Wall** | [Display wall and program scheduling](https://github.com/chatop2020/AKStream.Next/wiki/en-US--video--display-wall) |
| Record manually or schedule automatic recording | Top navigation **Recording Center** | [Manual recording and recording schedules](https://github.com/chatop2020/AKStream.Next/wiki/en-US--video--recording) |
| Find, play, download, or clip a file | **Recording Center → Files** | [Search, playback, download, and clipping](https://github.com/chatop2020/AKStream.Next/wiki/en-US--video--playback) |
| Find a moment by its visual content | **Recording Center → Image and text search** | [Recording semantic search](https://github.com/chatop2020/AKStream.Next/wiki/en-US--video--intelligent-search) |
| Use browser conferencing or low-latency publish/subscribe | Top navigation **RTC** | [Browser RTC](https://github.com/chatop2020/AKStream.Next/wiki/en-US--video--rtc) |

## Relationship between a live stream and recording files

```mermaid
flowchart LR
    C["Video channel"] --> S["Current online stream"]
    S --> L["Live preview"]
    S --> R["Recording session"]
    R --> F["Recording file on disk"]
    F --> I["Database index"]
    I --> P["Search and playback"]
```

A stream does not mean recording is active. A successful recording session does not mean the file is searchable yet. Start troubleshooting at the first broken step in the diagram.

## Correct order for the first verification

1. Play one channel continuously in the browser for 5 minutes.
2. Start one manual recording and wait longer than one segment period.
3. Stop recording and wait for the session to finish.
4. Find the file by channel and time in **Recording Center**.
5. Play or download it and verify content and duration.
6. Create an automatic schedule only after the manual route succeeds.

## How to choose a playback protocol

- **HLS**: widest compatibility and usually higher latency; use it first to prove playback works.
- **HTTP-FLV**: lower latency in desktop browsers and suitable for daily monitoring.
- **WebRTC/WHEP**: lowest latency but requires HTTPS and ICE, and may need TURN on the Internet.
- **RTSP**: suitable for VLC, NVRs, and SDKs; browsers cannot play it directly.

Do not choose by protocol name alone. Confirm the real user network, browser, and proxy support before optimizing latency.

## Success criteria

- Live preview plays continuously without repeated reconnects.
- Closing the page releases on-demand streams and viewers according to policy.
- Manual recording creates a playable file that Recording Center can find.
- Automatic schedules start and stop in a clear time window.
- Ordinary users cannot play or download unauthorized channels and files.

## If something fails

- Channel exists but has no video: see [No video or playback failed](https://github.com/chatop2020/AKStream.Next/wiki/en-US--operations--no-video).
- Recording reports success but the file is missing: see [Recording file is missing](https://github.com/chatop2020/AKStream.Next/wiki/en-US--operations--missing-recordings).
- WebRTC connection fails: see [RTC or browser connection failed](https://github.com/chatop2020/AKStream.Next/wiki/en-US--operations--rtc-failure).

- [Image/text model quality, performance and hardware selection](https://github.com/chatop2020/AKStream.Next/wiki/en-US--video--recording-search-models)

## AI and recording storage

Follow [AI setup](https://github.com/chatop2020/AKStream.Next/wiki/en-US--video--ai-configuration) for rules/models/resources, then verify [semantic search](https://github.com/chatop2020/AKStream.Next/wiki/en-US--video--intelligent-search). Configure targets/cache/migration in the [storage guide](https://github.com/chatop2020/AKStream.Next/wiki/en-US--deployment--recording-storage). Live inference and recording are separate states.
