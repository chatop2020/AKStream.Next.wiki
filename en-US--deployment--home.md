# Install and first setup: from package to first video

**[Illustrated HA guide · From first install to handover](https://github.com/chatop2020/AKStream.Next/wiki/en-US--deployment--ha-quickstart)** Follow role-specific steps for setup, joining, traffic routing, testing and sign-off.

This set of documents moves the process from "the program can start" to "the user can use it stably." The result of deployment is not just the creation of a process, but a closed loop encompassing the database, MediaServer, storage, network, host daemon, and security boundaries.

```mermaid
flowchart LR
    A[Plan hosts, network, storage] --> B[Choose install method]
    B --> C[Complete initial setup]
    C --> D[Onboard one real video]
    D --> E[Harden and accept production]
```

Follow the [ten-step wizard](https://github.com/chatop2020/AKStream.Next/wiki/en-US--deployment--first-run) for a fresh deployment. For an existing group, verify [member identity and takeover requirements](https://github.com/chatop2020/AKStream.Next/wiki/en-US--deployment--ha-database-writer) before choosing Join. Use the [vector database checklist](https://github.com/chatop2020/AKStream.Next/wiki/en-US--deployment--pgvector) when connecting PostgreSQL in step 8.


## Reading Sequence by Stage

1. [Prepare the deployment](https://github.com/chatop2020/AKStream.Next/wiki/en-US--deployment--plan): choose all-in-one or multiple nodes, database, recording disk, and network.
2. [Choose the package](https://github.com/chatop2020/AKStream.Next/wiki/en-US--deployment--install) and use the [layout guide](https://github.com/chatop2020/AKStream.Next/wiki/en-US--deployment--package-layout) to check OS and CPU architecture.
3. Install on [Linux](https://github.com/chatop2020/AKStream.Next/wiki/en-US--deployment--linux), [Windows](https://github.com/chatop2020/AKStream.Next/wiki/en-US--deployment--windows), [macOS](https://github.com/chatop2020/AKStream.Next/wiki/en-US--deployment--macos), or [Docker](https://github.com/chatop2020/AKStream.Next/wiki/en-US--deployment--docker).
4. Follow the [real first-setup screenshots](https://github.com/chatop2020/AKStream.Next/wiki/en-US--deployment--first-run) for database, media, ports, storage, and administrator.
5. Check terminal reachability with [network and HTTPS](https://github.com/chatop2020/AKStream.Next/wiki/en-US--deployment--network), then [connect your first video](https://github.com/chatop2020/AKStream.Next/wiki/en-US--start--first-value).
6. Before production, complete [security and go-live checks](https://github.com/chatop2020/AKStream.Next/wiki/en-US--deployment--verify). Use [management commands](https://github.com/chatop2020/AKStream.Next/wiki/en-US--deployment--commands), [logs](https://github.com/chatop2020/AKStream.Next/wiki/en-US--deployment--logs), and [online upgrade](https://github.com/chatop2020/AKStream.Next/wiki/en-US--deployment--online-upgrade) later.

## Shortest Path for First-time Installation

If you only need to get it running on a test server first, please complete the following in order: Verify the release package → Extract to a fixed directory → Run the `install` for the corresponding platform → Run `status` → Open port 5800 in a browser → Complete initial configuration → Connect one video stream. Each step has an observable completion marker; you do not need to read all the O&M documentation first.

Install from a complete package or image matching the OS and CPU. If runtime files, deployment scripts, or version manifests are missing, obtain a complete delivery rather than assembling files from different versions.

## Most Common Error Sequences

- Installing the program first, only to discover later that the recording disk, database, or UDP ports do not meet requirements.
- Treating the API port 5800 and the MediaServer media ports as the same entry point.
- Only verifying `localhost` on the local machine, without verifying from the camera network segment and the user browser network segment.
- Running binaries directly without installing systemd, Windows SCM, or launchd daemons.
- Using an ARM64 package on an x64 server, or copying only the main service while omitting the NodeAgent, WebUI static files, and version files.
- Only checking the page login after completing the setup wizard, without verifying the MediaServer, recording writes, and failover.

## Minimum Production Composition

A typical single-machine deployment includes AKStream.Next, NodeAgent, MediaServer, MySQL, and recording storage. On Linux the independent NodeAgent recovers the main service from local desired state while the main unit remains `Restart=no`; other platforms follow the single recovery owner declared by the current release.

MediaServer is directly managed in the current deployment; the database may be separate. Keep stable identities, paths, and network boundaries for each deployment. See [single-instance migration](https://github.com/chatop2020/AKStream.Next/wiki/en-US--deployment--single-mediaserver).

## Completion Standard

Deployment is only considered complete once all [Production Go-Live Acceptance](https://github.com/chatop2020/AKStream.Next/wiki/en-US--deployment--verify) tests pass. If acceptance fails, do not repeatedly reinstall; first use the [Problem Locator](https://github.com/chatop2020/AKStream.Next/wiki/en-US--operations--problem-finder) to determine if the failure lies within the host, control plane, protocol, media, storage, or browser.

## HA and shared storage

- [HA fields, offline standby preparation and enablement](https://github.com/chatop2020/AKStream.Next/wiki/en-US--deployment--ha-database-writer).
- [Application/media ports, same/separate hosts and LVS/VIP](https://github.com/chatop2020/AKStream.Next/wiki/en-US--deployment--ha-network).
- [MinIO/RustFS, cache, budget and manual migration](https://github.com/chatop2020/AKStream.Next/wiki/en-US--deployment--recording-storage).
- [Recent workflow changes](https://github.com/chatop2020/AKStream.Next/wiki/en-US--start--recent-updates).
