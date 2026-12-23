# Monitoring, Logging, and Alerting

## Analyze log pages

Enlarge the reader and press Esc to restore it. Choose compact, single-line or detailed rows, collapse days, drag the divider or hide the file list. Error and warning counters cover the whole opened file. Jump to the next issue or follow a trace or transfer identifier across the filtered files. Open a match to inspect its context.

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


## Live trends and historical comparisons

CPU, memory, network, disk and AI stay live in one row. Expand history underneath for independent queries from 15 minutes to 30 days or a custom range. Choose metrics and a sampling interval, hover to compare readings and drag to zoom. Close history to collapse the panel. The disk rate covers the host. Capacity cards show fixed data volumes and removable devices, excluding system images and boot partitions.

Standard installations keep heartbeats for 30 days by default. Existing explicit settings remain in effect. Host samples default to one second, accelerator measurements to ten seconds. Heartbeats persist batches to the database. Longer windows select a bounded subset of heartbeats and may miss brief spikes. Query a shorter interval to investigate.

Only driver-reported counters appear. GPU, NVDEC, NVENC, RKNPU and RKRGA use percentages. RKMPP uses tasks per second. DRM engine readings cover readable service and managed media process clients. Video engines may include VAAPI. Only explicitly reported RPU engines appear. Charts share a time axis and separate units. Keys in acceleratorValues use device type|device identifier|metric. load, decode, encode, coreN and memoryPercent use percent, memory uses MiB, clock MHz, temperature °C, power W and tasks operations per second.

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

Open **System management → Logs and audit → Log files** and check the member name and application time zone. To investigate last night, choose Yesterday, search for the trace ID, open the match in context and download the day's original files as a ZIP.

- **Dates and files**. Choose all dates, today, yesterday, the last 7 or 30 days, or an inclusive range. Files are grouped by the rotation date in their name. Undated files use their modification date in the application zone. A file that spans midnight stays together. Narrow the list by filename.
- **Reading and search**. Select a file to see up to 64 KB from the end or page from its beginning. Warnings and errors have distinct colors. Toggle line wrapping as needed. A single-line keyword or trace ID searches filtered files by default, ignoring case. Limit the search to the current file or choose all files to bypass member, date and name filters. Stop or continue a scan, open a match in context and return to results.
- **Downloads**. Download a single file or use the day action to archive the files shown for that date. The top action archives all filtered files until you select specific files. Changing filters clears the selection. Each ZIP contains entire original files, up to 100 files and 256 MB per batch. Split larger selections and redact sensitive information before sharing. Viewing requires `system.logs.view` and downloading also requires `system.logs.download`.
- **After rotation or failover**, refresh and reselect. The catalog lists up to 10,000 matching application files. Structured audit queries remain available below.

### Finding the former primary’s logs after failover

1. Upgrade all members to 1.0.1.5 or later and allow direct connections between their internal endpoints. Open Log files through the service address and refresh. The header identifies the responding member. The source controls show current roles, transfer states and last pull times.
2. Choose all nodes and the incident date, then search for a trace ID. Each match identifies its source. Select a member to narrow the scope. All files bypasses node, date and filename filters.
3. After failover refresh the catalog and select files again. Offline sources are limited to data already received. For a pending transfer or retry, check the original member, version, internal connectivity, available disk space and membership. Transfers resume automatically. Give each member its own persistent log directory with space for replicas. If local space runs low, free space on the receiving member to let transfers resume.
4. Save the level, both media log switches, retention days and file size on the ready primary. Online standbys follow saved settings. Temporary debug overrides stay local. Check for pending policy and restart indicators. Restart each member for a new roll size. Each member checks expiration hourly using last modification time and keeps the active roll. Keep the local retention task enabled.

Synchronization runs asynchronously with about ten seconds between passes. A sudden outage can leave recent entries unsent. Maintain separate backups for long-term audit needs. Live streaming remains local to the responding member.

Log files shows retention days, cleanup status and the roll size loaded at startup on the responding member. If the saved value differs, schedule a restart of that member. A 30-day policy expires old rolls by last write time. The available dates depend on existing files.

### Earlier log files

Standard Linux installations use `Data/Logs` under the installation root. Keep the data volume when replacing a container. Operators remain responsible for custom log locations. At startup the application copies eligible default logs from recognized installer backups and readable upgrade transactions, deduplicates matching content and labels imported files. Refresh after the import. Retention leaves backup originals untouched. Deleted backups cannot be recovered.

## Confirm server time and configuration changes

Hover, click or focus the header clock to see the responding member, application time, zone and offset. The displayed clock follows periodic server samples and reports synchronization failures. See [first setup](https://github.com/chatop2020/AKStream.Next/wiki/en-US--deployment--first-run) for time zone selection.

Check and apply one change to submit only the current input. The batch action uses staged values. Verify the target and differences before confirming. Validation errors keep input without writing. After a write, the UI checks the revision and applicable hot-reload values. If results are unconfirmed or pending restart, verify the revision before retrying.
