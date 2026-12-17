# Monitoring, Logging, and Alerting

Video failures span devices, signaling, media, and storage. Monitoring must cover the entire chain and be able to link a single operation using correlation identifiers.

```mermaid
flowchart LR
    A[User request] --> B[Device and protocol]
    B --> C[MediaServer]
    C --> D[Playback or recording]
    D --> E[Final user result]
    T[TraceId / CommandId / StreamId] -.correlates.-> A
    T -.correlates.-> E
```

## Alert on the actual impact

| Signal | Action |
| --- | --- |
| No ready primary in a group | Inspect HTTP status, role and reason at each direct endpoint. A standby returning its expected 503 does not constitute a separate outage |
| Primary ready, zero standbys | Service continues without a replacement. Schedule standby recovery. Treat an unreadable list as unknown |
| Primary ready, `warnings` reports unlicensed search | Notify the feature owner, leave routing intact and review member licenses and model availability |
| Keepalived running but clients cannot connect | Verify VIP, proxy backends, SIP, RTP and ICE paths from the client network with the relevant protocol |

Show the last observation time. Use `observation.endpoints` for coordinator read results and live readiness probes for admission. See [HA diagnosis](https://github.com/chatop2020/AKStream.Next/wiki/en-US--operations--ha-readiness).


## Monitoring Layers

| Layer | Key Observations |
|---|---|
| Host | CPU, Memory, Swap, File Descriptors, NIC, Clock, Disk |
| AKStream.Next | Request Errors, GC, Thread Pools, Configuration Version, Task Status |
| NodeAgent | Heartbeat, Provider, Version, Recent Operations, Offline Back-filling |
| MediaServer | Process, Version, Node ID, Streams, Players, Recording, WebRTC |
| Database | Connections, Slow Queries, Locks, Space, Backups, Schema |
| Protocol | Device Online Status, Registration, Command Success/Timeout, Subscription, Signaling Errors |
| Recording | Active Sessions, File Output, Scan/Trim Backlog, Failures |
| RTC | Rooms, Members, Media Sessions, ICE, Release and Event Backlog |

## Log Sources

Unified collection of application structured logs, NodeAgent operation logs, MediaServer stdout/stderr and module logs, protocol message summaries, configuration/lifecycle/security audits, and channel runtime timelines.

Log timestamps must be synchronized and include environment, node, and component information. Do not log database passwords, API Tokens, MediaServer secrets, plain-text device credentials, full Cookies, or authorization private keys.

## Correlation Identifiers

Record based on scenario:

- HTTP: TraceId, User/Token summary, Route, Status Code.
- Asynchronous Commands: commandId/jobId, Target Resource, Final Status.
- GB28181: Device ID, Channel ID, Call-ID, SN, RTP Port.
- ONVIF: Device ID, Profile/VideoSource token, Operation Name.
- Media: mediaServerId, vhost, app, stream.
- Recording: sessionId, fileId, Physical Node, Time Range.
- RTC: roomId, participantId, mediaSessionId.

Once support personnel obtain any stable identifier, they should be able to trace backward to the request and forward to the business result.

## Recommended Alerts

- Main service health check fails consecutively or readiness is blocked.
- NodeAgent or MediaServer exceeds the heartbeat window.
- Configuration version drift or prolonged pending restart.
- Sudden spikes in protocol timeout rates, authentication failure rates, or device offline rates.
- Active recording sessions with no new files produced beyond the shard cycle.
- Bytes, inodes, or write probes fall below the threshold.
- Growth in backlogs for WebHooks, recording scans, trimming, or asynchronous tasks.
- Continuous growth of RTC session release failures.
- TLS certificates approaching expiration or renewal failure.

Alerts should specify the "affected object, current value, threshold, duration, recent changes, and the primary troubleshooting document."

## Retention and Sampling

Retention periods for security audits, authorization, and deletion operations are typically longer than for general debug logs. High-frequency success events may be sampled, but failures, timeouts, permission denials, and state transitions must not be unconditionally sampled out.

## Alert Closed-Loop

After an alert is triggered, record the acknowledgment, handler, impact, associated ticket, recovery time, and root cause. Acknowledgments, ignores, and recoveries in batch alert handling must have their results preserved separately; do not treat device arming states such as ONDUTY/OFFDUTY as new alert events.

## Browse, search and download application logs

Open **System management → Logs and audit → Log files** and check the responding member. Filter names, select a file and open its beginning or latest content. Page through the file in either direction. The latest view shows up to 64 KB from the end. Positions are byte offsets. Very long lines appear in segments.

- **Search** the current file or all listed files on this member by a single-line keyword or trace ID. Search ignores case. Filename filters do not limit all-file searches. Stop a scan or continue through more results. Open a match at its position, then return to the results. Check other hosts separately when investigating a handover.
- **Download** one file or select up to 100 files totaling 256 MB per ZIP. ZIP entries have numeric prefixes to avoid filename collisions. Raw logs may contain device details or credentials. Restrict access and redact before sharing. Viewing requires `system.logs.view` and downloading requires `system.logs.download`.
- **After rotation or failover**, refresh and reselect. The local catalog lists up to 10,000 matching application files. Structured audit queries remain available below.

## Confirm server time and configuration changes

Hover, click or focus the header clock to see the responding member, application time, zone and offset. The displayed clock follows periodic server samples and reports synchronization failures. See [first setup](https://github.com/chatop2020/AKStream.Next/wiki/en-US--deployment--first-run) for time zone selection.

Check and apply one change to submit only the current input. The batch action uses staged values. Verify the target and differences before confirming. Validation errors keep input without writing. After a write, the UI checks the revision and applicable hot-reload values. If results are unconfirmed or pending restart, verify the revision before retrying.
