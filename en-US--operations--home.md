# Operations and Troubleshooting

**[Illustrated HA guide · From first install to handover](https://github.com/chatop2020/AKStream.Next/wiki/en-US--deployment--ha-quickstart)** Follow role-specific steps for setup, joining, traffic routing, testing and sign-off.

The goal of operations is to ensure that issues are detected by monitoring before users notice them, to enable rapid localization using a consistent set of evidence after a failure occurs, and to ensure that every upgrade or recovery has a fallback path.

```mermaid
flowchart LR
    A[Inspection and monitoring] --> B[Detect anomaly]
    B --> C[Fix time and impact scope]
    C --> D[Find first failed layer]
    D --> E[Change one variable]
    E --> F[Verify user path and record root cause]
```

For a primary that is not ready, a 503 at login or a search license warning, start with [HA readiness](https://github.com/chatop2020/AKStream.Next/wiki/en-US--operations--ha-readiness). Use the [symptom guide](https://github.com/chatop2020/AKStream.Next/wiki/en-US--operations--problem-finder) for other issues.


## Establishing an Operational Baseline

1. Use [Daily Inspections](https://github.com/chatop2020/AKStream.Next/wiki/en-US--operations--daily) to define shift, daily, and weekly checks.
2. Use [Monitoring, Logging, and Alerting](https://github.com/chatop2020/AKStream.Next/wiki/en-US--operations--monitoring) to cover the host, control plane, protocols, media, database, and disk.
3. Manage accounts, tokens, keys, networks, and auditing according to the [Security Baseline](https://github.com/chatop2020/AKStream.Next/wiki/en-US--operations--security).
4. To notify third parties about devices, RTC, MediaServer failures, streams, and recordings, configure the [Main-System Third-Party Webhook](https://github.com/chatop2020/AKStream.Next/wiki/en-US--operations--outbound-webhook).
5. Complete [Backup, Recovery, Upgrade, and Rollback](https://github.com/chatop2020/AKStream.Next/wiki/en-US--operations--backup-upgrade) before making production changes.

## When a Failure Occurs

If the layer where the problem exists is unknown, first refer to [Locating Problems by Symptom](https://github.com/chatop2020/AKStream.Next/wiki/en-US--operations--problem-finder). Common specialized areas include:

- [Device Offline or Not Discovered](https://github.com/chatop2020/AKStream.Next/wiki/en-US--operations--device-offline)
- [No Video or Playback Failure](https://github.com/chatop2020/AKStream.Next/wiki/en-US--operations--no-video)
- [Recording Session Successful but Recording File Not Found](https://github.com/chatop2020/AKStream.Next/wiki/en-US--operations--missing-recordings)
- [RTC or Browser Connection Failure](https://github.com/chatop2020/AKStream.Next/wiki/en-US--operations--rtc-failure)

## Effective Troubleshooting

Do not start by "restarting all services." First, preserve the scene:

- Start and recovery time of the failure;
- Affected users, devices, channels, and nodes;
- Whether it is a total failure or a failure of a specific protocol, browser, or network;
- Recent changes to configuration, certificates, network, version, or devices;
- Command ID, Task ID, TraceId, Call-ID, stream identifier, or recording index/file ID;
- Application, Agent, MediaServer, database, and proxy logs within the same time window.

Check backward from the user's final result to find the first inconsistency. Change only one variable at a time and record the results before and after the change.

## Restart Principles

Restarting can restore state, but it also destroys evidence and may affect more users. Execute a restart only after necessary logs have been saved and the scope of impact and rollback plan have been clearly defined. The root cause must still be identified after a restart; "it worked after restarting" is not a valid conclusion to close an issue.
