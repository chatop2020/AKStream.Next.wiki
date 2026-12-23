# Search, play, download, and clip recordings

First identify the source. Platform-local recordings are searched by file index in Recording Center. GB28181 device-side recordings require a device history query followed by device playback. They are not the same list.

## Interpret gaps on the timeline

Zoom in and compare the end of one file with the start of the next. Multiple files can cover a continuous period. For a real gap, check interruptions, restarts, stopped recording and disk thresholds in [missing recordings](https://github.com/chatop2020/AKStream.Next/wiki/en-US--operations--missing-recordings). Clips include available footage only. A selection of 32 minutes 50 seconds with a 50-second gap yields about 32 minutes. If output duration verification fails, expand the task details, verify source reads and working space, then retry the same interval.

With remote storage, check composition and archive verification separately. Source recordings remain independent. Intermediate files and finished clips consume physical space but do not count against the local recording budget. See [clip storage and cleanup](https://github.com/chatop2020/AKStream.Next/wiki/en-US--deployment--recording-storage).


## Find platform recordings on local disk, MinIO or RustFS

![Illustration · Numbered Recording Center search and playback controls](https://raw.githubusercontent.com/wiki/chatop2020/AKStream.Next/media/docs-media/guided-flows/recording-search.png)

Follow the numbers: ① select channel; ② select time; ③ search; ④ select a file; ⑤ play and verify. When results are empty, check the first three items before concluding that recording is missing.

1. Open **Recording Center** and select a channel first.
2. Choose the smallest useful start and end range and confirm the displayed time zone.
3. Click Search, then select a result from the file list on the right.
4. Click Play and compare video content, file time, and player duration.
5. Download only when the original file must be delivered.

If nothing is found, first widen the time range and verify the time zone. A file on disk but no result in the page means the WebHook, scanner, or index backlog needs attention; do not immediately record again.

Play by file ID. Old recordings keep their registered location after a storage switch. Zoom the timeline and compare the actual end and start times of adjacent files. For a real gap, check sources, schedules, storage and restarts in [missing recordings](https://github.com/chatop2020/AKStream.Next/wiki/en-US--operations--missing-recordings).

## What happens at the end of the newest recording

Keep Recording Center or the channel playback view open. When the current clip ends naturally and no later clip is available, the player holds the last frame. Once a list refresh finds a playable clip with a later start time in the query range, playback continues automatically. The picture, audio, selected row and timeline switch together. Clips play in start-time order even when they overlap by a second or two. Playback never wraps to the oldest file.

- If you pause or seek back while paused, a list refresh leaves playback paused. Press Play to continue.
- If the next clip starts after the end of your query, extend the time range and search again. If your browser blocks autoplay, press Play on the current video.
- To verify the transition, check that the camera timestamp advances and compare it with the selected row and timeline. You should hear no audio from a clip being preloaded.

## Why playback or download can fail

```mermaid
flowchart LR
    A[User selects file] --> B{Permission?}
    B -->|No| C[Access denied]
    B -->|Yes| D{Path under allowed root?}
    D -->|No| E[Safety gate rejects]
    D -->|Yes| F[Range playback or download]
```

The platform checks user permission, owning node, allowed recording root, normalized path, and physical file state. Large-file playback depends on HTTP Range; the reverse proxy must preserve `Range` and `Content-Length` and avoid buffering the entire file in proxy memory.

## Preserve wall-clock progress after leaving the page

While a recording is playing, the page records the current file position, leave time, and playback rate. On return it advances by real elapsed time: it seeks within the current MP4 when possible, selects the correct file after crossing a segment boundary, skips to the next segment when the target falls in a recording gap, and lands at the last segment end after the query range. Browser background suspension therefore does not resume several minutes behind.

A recording paused manually before leaving remains paused and is not advanced. This rule applies to platform-local files; GB28181 device-side playback still depends on the device implementation of pause, speed, and seek commands.

## Delete and restore

| Action | What happens | When to use |
|---|---|---|
| Soft delete | Hidden from the normal list while the file remains | Routine cleanup and mistake protection |
| Restore | Visible again if the file exists and the path is valid | Undo an accidental deletion |
| Physical delete | File is removed irreversibly | Only after scope and retention are confirmed |

Before bulk physical deletion, export the target list and check channel, time, node, and total size. Never permanently delete with an ambiguous filter.

## Clip or merge a recording segment

1. Select the channel and time range in the recording center. Drag the trim handles or enter times, create the merge job and inspect the output list.
2. A range can span many files. Gaps are skipped. A 32 min 50 s selection with a 50 s gap has about 32 min of footage. Check segment count, gaps and actual duration.
3. If the job fails, check source availability, work volume space, media tools and duration validation. After correcting the cause, retry the same range as a new job. The previous failure is retained.
4. Verify playback, seeking and download. A remote destination selected when the job was created determines output archival. Check transfer and read-back verification separately.

Clipping preserves the original recordings. The local recording budget does not cap the output size. The work volume still needs real free space. See [recording storage](https://github.com/chatop2020/AKStream.Next/wiki/en-US--deployment--recording-storage) for cleanup rules.

## GB28181 device-side recordings

Select a GB28181 channel in **Recording Center**, or open **Asset details → Recording**, then switch between **Platform recordings** and **Device recordings · GB28181**. Other channel protocols do not show the device tab. Local storage alone does not guarantee GB28181 RecordInfo and Playback support.

1. Select a start/end time and recording type, then query the device. Results can arrive in batches. Statistics describe this query only; missing size metadata remains unknown.
2. Play a segment or select a point on the timeline. A dedicated Playback session receives historical media; playback starts after the media stream is online. Segments continue in time order and timeline gaps advance to the next segment.
3. Pause, resume and speed controls wait for the final device command result. Unsupported controls display an error. Seeking or selecting another segment creates a new playback session. Leaving the device tab stops the viewing session.
4. Download a segment, or choose a clip range and create an export task. Another independent playback session saves media to managed platform storage, usually taking close to the selected recording duration. Requests are limited to six hours and processed sequentially on each media node. Completed outputs can be played and downloaded. Navigation does not cancel exports; pending or capturing jobs can be cancelled explicitly.

Exports do not change the original device recordings. Device-side delete, soft delete and restore are managed by the device storage policy and are not offered here. The device tab does not include AI search. Device file URIs and private paths cannot be used as browser playback URLs.

Querying requires `devices.view` and `devices.control`; viewing also requires `streams.view` and `streams.play`. Listing exports requires `recordings.view`; creating one requires `devices.control` and `recordings.download`. Output playback and download use `recordings.play` and `recordings.download` respectively.

Input and displayed times use the browser's local timezone; synchronize deployment and device clocks. Speed, seek, codecs and concurrent playback limits depend on the target model. An export whose actual duration differs from the requested range warns about possible recording gaps; verify its content before delivery.

### Why a recording list can load while playback or download fails

A query only retrieves a list. Playback and export each require a new historical media session. Some devices allow multiple live streams but reject playback with **SIP 486 Busy here** while any live stream remains active. Check other channels on the same device even if the selected channel is offline.

1. Open **GB28181 device recordings → Media sessions on this device** or **Asset details → Protocol channels** and refresh the sessions. Check live, talk and playback sessions, including audio entries hidden from the video tree. On some devices `audioInputTunnel` serves as a talk endpoint and may also carry video when started as a live stream. Automatic pull can keep it active without viewers depending on the no-viewer policy.
2. Check **Platform recordings** first if recording is active. **Pausing live video interrupts other viewers, and stopping a recorded stream creates a recording gap.** The panel never stops a live stream automatically. Choose **Pause and stop** on the intended row and confirm only when an interruption is acceptable. This requires `channels.manage`, `devices.control` and `recordings.view`. The panel blocks pauses when automatic recording is enabled, a recording remains open or the mapping is ambiguous.
3. Wait for the live session to end, then play the segment. If the device limits concurrency, stop playback before requesting an export and wait for the export to complete before downloading the file.
4. Select **Resume live** only for channels you paused temporarily. Verify the live stream and recording plan. Leave previously paused channels unchanged. If the auxiliary channel does not need continuous streaming, disable automatic pull in its channel settings. New type 132 mappings with the exact name `audioInputTunnel` default to automatic pull off. Existing settings are preserved.

When the device explicitly rejects playback without establishing a dialog, the platform verifies the original response and waits for the local receiver to close. If the previous session remains pending, check its Playback INVITE, BYE and local close commands in protocol diagnostics. Unanswered requests and established dialogs still require confirmation. Avoid repeated playback attempts, deleting session records or forcing ports to close.

For an invalid media announcement address, configure the device-reachable address on the selected media node and retry after its runtime state updates.

## Acceptance check

- An ordinary user can find a requested channel and time range within one minute.
- Browser playback and file download both complete on the real network.
- Accounts with different permissions cannot read each other's unauthorized recordings.
- Soft delete is recoverable and physical delete affects only explicit targets.
- A clip job has a final result and its output is traceable to source files.
