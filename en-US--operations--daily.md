# Daily Inspection

Inspections should cover end-to-end business logic, not just process survival. The following is the minimum baseline that can be directly incorporated into the on-call manual.

```mermaid
flowchart LR
    A[Each shift: online rate, streams, recordings, disks] --> B[Weekly: sample real workflows and backups]
    B --> C[Monthly: recovery drill, security, capacity]
    C --> D[Turn manual findings into automatic alerts]
```

## Per Shift or Daily

- WebUI/API liveness and readiness are normal.
- Main service and NodeAgent are online; host daemons are not restarting repeatedly.
- Heartbeats, versions, ports, and stream counts for all required MediaServers are normal.
- Database connections, lock waits, slow queries, and disk space show no anomalies.
- Device online rate shows no sudden mutations compared to yesterday's baseline.
- Protocol command timeout rates, authentication failures, and registration fluctuations are within the baseline.
- Active recording sessions are continuously producing files; scanning and trimming are not backlogged.
- Recording disk and system disk bytes and inodes are above the safety threshold.
- WebHook, asynchronous command, and RTC release failures are not growing continuously.
- Certificates have sufficient time before expiration; the most recent renewal task was successful.

## Weekly

- Spot-check one real stream each for ONVIF, GB28181, and RTSP.
- Spot-check the retrieval, Range playback, and download of a new recording segment.
- Check for configuration version drift, pending restarts, and unclosed failed tasks.
- Review newly added administrators, roles, Tokens, and abnormal logins.
- Review capacity growth trends, rather than just current remaining space.
- Confirm backup jobs were successful and spot-check that backup files are readable.

## Monthly or Before Major Changes

- Perform a database and configuration recovery in an isolated environment.
- Verify host process recovery and alert notifications during a maintenance window.
- Review port exposure, reverse proxy, TLS, and TURN configurations.
- Update device model/firmware compatibility records.
- Clean up expired Tokens, orphaned devices, long-term failed tasks, and expired trimmed files.
- Evaluate version upgrades and prepare rollback materials.

## Key Metric Recommendations

Layer metrics by host, AK process, Agent, MediaServer, MySQL, disk, protocol, recording, and RTC. Metrics must at least include node and environment tags. Control the cardinality of device and channel metrics to avoid treating every short-lived stream as a permanent high-cardinality tag.

## Handling Inspection Anomalies

1. Record the time, metric value, threshold, and scope of impact.
2. Compare with the baseline from the same time yesterday or last week.
3. Confirm if there are planned changes or capacity growth explanations.
4. Use the TraceId, device identifier, stream identifier, or task ID to access the corresponding logs.
5. If users are already affected, use the [Problem Locator](https://github.com/chatop2020/AKStream.Next/wiki/en-US--operations--problem-finder).
6. After resolution, verify metric recovery and the end-user path, and record the root cause and preventive actions.

## Inspection Completion Standards

Every item must have a clear owner, data source, threshold, handling action, and escalation path. Issues discovered during manual inspections should be gradually converted into automated alerts; alerts that are long-term ignored should have their thresholds adjusted or be deleted, rather than becoming noise.

## Recent HA/storage/AI checks

For HA, probe every member and expect exactly one ready=200; standby business-login 503 is expected. Verify shared dependencies, old-source files and post-failover recording. Check seal/upload/read-back/index progress for remote video; actual backend, target/admitted/completed rates and last inference for AI. Agent should report its running version after upgrade. Detailed periodic performance JSON is Debug output, not routine Info. See [recent workflows](https://github.com/chatop2020/AKStream.Next/wiki/en-US--start--recent-updates).


## Linux host tuning results

After tuning, check host change history under Runtime. When a job reports failure, compare requested values, NodeAgent readback and current kernel values before retrying. If the values match but the service failed, inspect the tuning service journal and persistence settings before writing again. The open-file readback checks the service configuration. Check the running process after its next restart.


## Console branding

Open **System management → Global parameters → Branding · OEM**. Configuration managers can set the product name, console subtitle, login caption and standalone wall title. Use a square logo and optionally a separate browser icon. The browser converts PNG, JPEG or WebP images up to 4 MB to small PNG files. Preview and save to apply. Reopen existing windows to see the change. Reset to defaults requires saving. Branding is public before login.

GET /api/v2/auth/branding returns the public settings. PUT /api/v2/system/config/branding expects the full settings including the current revision. Use inline PNG data URLs of at most 256 KiB each. Logo and icon edges are limited to 512 and 128 pixels respectively. Reload after a revision conflict.
