# Backup, Recovery, Upgrade, and Rollback

> **Upgrading HA members.** This revised 191 build supports [member upgrades](https://github.com/chatop2020/AKStream.Next/wiki/en-US--deployment--ha-database-writer) with one standard Linux systemd installation per host. The web action updates the current primary. The local command updates the host where it runs. Use the local command for the first upgrade from older builds. Keep HA enabled and never restore a standalone backup over a live shared database.

Upgrading is not simply copying new files. A reliable change must treat the program version, configuration, database schema, security materials, MediaServer, and recording index as a single recoverable entity.

Before executing a formal package upgrade, read [Online upgrade: complete guide to `akn upgrade` and page-based upgrade](https://github.com/chatop2020/AKStream.Next/wiki/en-US--deployment--online-upgrade). This page covers the broader governance principles for backup, recovery, and rollback.

## Maintain HA members without resetting the deployment

Keep the existing deployment identity during an upgrade. Leave the installation lock, coordinator group and database intact. Never start an existing member in standalone mode against the shared database. The standalone upgrade and database rollback instructions below do not apply to a live shared database.

1. Record versions, roles, addresses, readiness and current primary. Review the [runtime overview and probes](https://github.com/chatop2020/AKStream.Next/wiki/en-US--operations--ha-readiness). Schedule downtime if the group has only one application member.
2. Back up each member’s program, configuration, service definitions, disk bindings and shared security material. Agree on a consistent restore point with database and storage operators. Keep the previous package and checksums. Preserve each Agent identity, local paths and network settings.
3. For a single member, retain its candidacy and upgrade during downtime. With multiple members, upgrade a standby first, resume its candidacy and check takeover prerequisites before updating the primary. Custom deployments require their own service and directory procedures. Include `last-grant` in etcd key permissions. Schedule group downtime if mixed versions have not been validated.
4. Restore the services and supervision policy. Compare the original instance ID, group ID, stable media identity and direct URL. Route only when exactly one member returns `ready=200`. Check live video, new recording finalization, older playback and licensed search.
5. Check configuration, schema and data compatibility before rollback. Never restore a live shared database from one member independently. If restoration is necessary, stop group writes before the database team restores a consistent backup.

For reinstallation, [join the existing group](https://github.com/chatop2020/AKStream.Next/wiki/en-US--deployment--first-run) using the original keys and shared data. Consider removal of the group records only when permanently retiring the group.


## Preserve deployment overrides

Node addresses and policies saved in the UI may reside in `Config/akstream.next.Deployment.json`; it is not a disposable installer file. Installation and upgrade retain existing values, including `false`, zero, empty strings, `null`, arrays, and unknown fields. Only new installation parameters missing from both the main configuration and the override are added. New defaults do not shadow managed paths, flags, or FFmpeg settings already defined in the main configuration.

The managed ZLMediaKit `ZLMediaKit/config.ini` is also mutable runtime configuration, not a program file that can be replaced by package defaults. Upgrade uses the new package file as the structural baseline and adds newly introduced sections and keys, while every existing value, custom key, and custom section from the installed file keeps precedence. User-managed native latency, track-wait, RTSP/RTP, HLS, and other tuning therefore stay unchanged across an upgrade. Official ZLMediaKit files may split one logical section across multiple headers; the installer merges those headers, while duplicate keys or malformed lines stop the upgrade before the old services are stopped rather than silently choosing one value. After startup, media identity, Secret, hooks, security policy, managed listeners, RTC, and other keys explicitly owned by AKStream.Next are still reconciled from the preserved AKStream.Next configuration; that is not a package-default overwrite.

Malformed JSON and duplicate or case-conflicting keys are rejected before stopping the old service. Changes use an atomic same-directory replacement with an `akstream.next.Deployment.json.upgrade-backup.*` backup. A retired bootstrap override is not recreated when no new override is needed. Runtime/GC merging still uses the new runtime structure while preserving existing `configProperties` values.

If an older upgrade already lost an address, inspect the upgrade transaction's `Config` backup and restore the affected fields through the target node's configuration page. Do not overwrite the entire new configuration with an old file or publicly share backups containing credentials.

```mermaid
flowchart LR
    A[Consistent backup] --> B[Recovery test in isolation]
    B --> C[Production upgrade]
    C --> D{Critical paths pass?}
    D -->|Yes| E[Observe and complete]
    D -->|No| F[Rollback the consistent state]
```

## Backup Scope

| Content | Why it is Required |
|---|---|
| `Config` | Main configuration, node and media configurations |
| `Data/Security` | Tokens, signatures, and trusted materials |
| Database | Devices, channels, tasks, recording index, permissions, and audits |
| Recordings and Clip Files | Actual media evidence; can be fully backed up or stored independently based on business needs |
| Reverse Proxy and Certificates | Domain names, TLS, WebSocket, and media proxies |
| Installation Packages and Checksums | To roll back to the exact previous version |
| License Files/Public Keys | To restore authorization status and verification chains |

Databases and files must share a consistent point-in-time. Backing up only the index without the files, or vice versa, will not allow for a complete recovery of recording services.

## Recovery Drills

Perform the following regularly in an isolated environment:

1. Prepare a target system and database compatible with the production environment.
2. Restore configurations, security directories, and the database.
3. Restore or remount the recording root.
4. Start using a fixed older version and verify the connection between nodes and the MediaServer.
5. Spot-check login, devices, live streams, recording retrieval, and downloads.
6. Record the RPO, RTO, missing data, and manual steps required.

"Backup task successful" does not equal "recoverable."

## Pre-Upgrade

- Read the target version notes and known limitations.
- Verify the target operating system/RID package, version, and SHA-256.
- Back up and record the recovery point.
- Check that there are no abnormal backlogs in the database, recording scans, clipping, or asynchronous tasks.
- Perform regression testing in pre-production using real devices and critical user paths.
- Define the downtime window, observation period, rollback decision-maker, and commands.

## Upgrade Execution

1. Stop adding new high-risk tasks and wait for critical recordings or clipping to finish.
2. Stop/upgrade services according to the deployment script sequence; do not directly overwrite files currently in use.
3. Apply database and configuration migrations, and save the migration logs.
4. After startup, first check health, schema, configuration versions, and nodes.
5. Then verify devices, the first stream, recordings, RTC, and third-party integrations.
6. Observe error rates, resource usage, protocol timeouts, and file output.

## Rollback

Rollback trigger conditions should be defined before the upgrade, such as failure of core user paths, data migration errors, persistent recording interruptions, or uncontrollable performance degradation.

Program rollbacks must be compatible with the database and configuration. If the new version performed an irreversible data migration, you cannot simply swap back to the old binary; you must restore a complete consistent backup or execute verified downgrade steps.

## Multi-node Sequence

Upgrade in batches to maintain a protocol compatibility window. Upgrade verification nodes first, then expand the scope. Lossless migration of existing media sessions across nodes is not guaranteed; notify users of the impact and choose a low-traffic window before operating.

## Completion Criteria

- The target version is consistent across all components, with no health or configuration drift.
- Critical user paths have passed, and no new high-priority anomalies occurred during the observation period.
- Backups, upgrade logs, test evidence, and actual changes have been archived.
- Rollback materials are retained until the end of the observation period.
