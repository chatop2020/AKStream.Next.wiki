# Online upgrade: complete guide to `akn upgrade` and page-based upgrade

## Replacing 1.0.1.7 with a corrected build

Obtain a corrected archive for the exact operating system and architecture and its new SHA-256 from the publisher. The same filename and version can identify different builds. **Sync to the current primary version** handles older standbys only. Online updates on the primary normally require a higher version. Use a manual upload for a same-version replacement.

1. Check current readiness, VIP ownership and takeover capacity. Repair an ineligible member before pausing the last healthy standby.
2. An older primary still controls its own upgrade batches. Open **System management → Overview → High availability**, pause only the target and issue its maintenance code. Open the local console on that member’s fixed address. Under **Upgrade and leave**, upload the corrected archive. Check the digest, type `UPGRADE` and confirm the installation or same-version replacement. Only this member restarts.
3. Verify the installation receipt, application and Agent. Resume candidacy from the current primary. Wait for the member to be online, eligible and out of maintenance before continuing. Upgrade the original primary last. Keep the existing group membership, join package and business database intact.
4. Manual upload in a unified upgrade includes the primary. Verify each platform and digest before submitting. Check eligibility separately from installation success. For a persistent override warning inspect deployment files, environment variables and command-line settings.

### Which host downloads the package

The primary prepares one archive per required platform from the official site, a validated cache or a manual upload. After verifying every archive it sends the matching complete package to each selected member over the direct internal connection. Standbys do not need internet access for a unified upgrade. A LAN transfer at 100% still needs the preflight receipt. An explicit online download in a standby’s maintenance console runs on that member alone.

A compatible standby can reuse an existing prepared file only after checking version, platform, size and the digest of the file on disk. Installed records, missing or damaged files and different builds do not qualify. A corrected primary makes bounded preflight checks on conflict. For older receivers without lookup support, it can retransmit once after confirming an updated preflight period and unchanged identity. Verify any change in primary, term, session or maintenance. Installation commands are never replayed automatically.

In `GET /api/v2/system/upgrades/ha`, `batch.packages` reports phase, source, bytes and total by runtimeId. Official, Cache, Upload and Local refer to the primary’s official download, verified cache, manual upload or prior local package. Match runtimeId to `batch.plan.files` for filenames and digests. Locating checks for an existing member package. Rechecking refreshes preflight evidence. Older runs may lack this information.

## Recover from an interrupted batch

An interrupted batch stops further distribution. A member that received its start request may still be installing. Check its original receipt, running version and maintenance separately. Reconciliation never resubmits installation. Keep intentional maintenance in place. Resume candidacy only after checking installation and health, then update remaining members separately.

Before the primary upgrades, at least one eligible standby must confirm the current configuration revision. Check the new leader, term, service readiness and VIP through the shared entry. Verify external routing separately. HTTP 503 while reconnecting only confirms temporary unavailability.

## Verify upgrades through a leadership change

Use the VIP and check the selected members and platforms. Download and distribution show actual bytes. Batch percentage counts verified members. Follow maintenance, restart, verification and return to election. The original primary upgrades last and the VIP may switch to a ready standby.

After reconnecting check the former and current primary, target version and receipt. Once the former primary is online and reachable, the new primary can read its latest batch result. If confirmation is pending, inspect the original member’s upgrade record before resubmitting. The browser only retains a temporary handoff hint in the same tab. Historical results and current versions are shown separately.

> **HA updates.** Keep HA enabled. Review [member status and takeover capacity](https://github.com/chatop2020/AKStream.Next/wiki/en-US--deployment--ha-database-writer). Avoid restoring standalone backups to a shared database.

**Older Linux manager reports `cp: 'usr/local/bin': No such file or directory`.** Check that no other upgrade is running. The installed manager handles backup before the target package takes over. On Debian 12, version 190 and early builds of 191 may fail at this step before service shutdown. Retry from the filesystem root with an absolute package path, for example `cd / && sudo akn upgrade /tmp/AKStream.Next-1.0.1.11-linux-x64.tar.gz`. Do not create a local `usr/local/bin`. Once this 192 build is installed, upgrades work from any directory.

AKStream.Next can check and download official website releases, accept a local package through WebUI, or run `akn upgrade` from the server terminal. All three paths reuse the same platform upgrade manager, version checks, backups, health checks and rollback rules.

> Website downloads require internet access from the AKStream.Next server. Automatic checks only notify administrators; installation requires explicit confirmation. Local package upload and CLI upgrades remain available offline.

> **An upgrade interrupts the page, APIs, NodeAgent, the managed MediaServer, and active media workloads.** Run it only in a maintenance window. After it starts, do not power off or reboot the host, remove upgrade directories, or submit another upgrade.

![Numbered layout diagram for the system-upgrade entry, upload, record, verification, confirmation, and reconnect result](https://raw.githubusercontent.com/wiki/chatop2020/AKStream.Next/media/docs-media/guides/system-upgrade-workbench.svg)

Use the direct standby address for local licensing. Pause candidacy before upgrading. Both members need the [standby WebUI](https://github.com/chatop2020/AKStream.Next/wiki/en-US--deployment--ha-database-writer) introduced in 1.0.0.193. Use the local CLI for the first upgrade of older standbys.

## Update standbys from the primary or synchronize versions later

Sign in to the current primary as a super administrator and open **System management → System upgrade → HA unified upgrade**. Check the group and member count. The primary appears first without a checkbox. All registered standbys follow, with their online, maintenance or offline status, platform and running version. The primary must be ready and able to reach each registered member address directly. Keep clocks synchronized. Use a trusted management network and trusted HTTPS certificates across networks.

**First upgrade to 1.0.1.2.** Older members do not have the distribution receiver. Update each standby once through its own maintenance console or CLI, verify it and restore candidacy before upgrading the original primary. Both ends need the new capability. Automatic installation supports standard Linux systemd installations on x64 and ARM64. Offline, legacy, unknown and unsupported targets remain visible with an explanation. Use the deployment-specific procedure for containers.

1. Choose **Official download** or **Manual upload**. Select some standbys or all eligible ones. Leaving the list unchecked keeps the local controls scoped to the primary. SSH commands and the standby maintenance console always operate on that machine alone.
2. The primary downloads each required platform once. Standbys need no internet access. For manual uploads, provide the same release for each listed platform. An x64 primary, one x64 standby and two ARM64 standbys need just one `linux-x64` and one `linux-arm64` archive. Reuse the selected local preflight record if appropriate. Supplemental files are stored separately. Do not rename packages to match another architecture.
3. Review the plan within ten minutes. Check the order, versions, file names, sizes and SHA-256 values against an independent release source. Enter `UPGRADE` and start distribution. A same-version replacement also restarts the member. A sole standby cannot take over while paused.
4. The primary prepares the packages and sends them to all selected standbys. Each must pass preflight before the first installation. The primary pauses, upgrades, checks the new process and restores candidacy on one member at a time. Members already paused stay paused. Only after all checks pass and a candidate is available can the primary upgrade. Expect a possible handover and brief interruption. Check the original primary and the other members in **Runtime overview**.
5. **Sync to the current primary version** targets selected older standbys only, including newly joined or previously skipped members. Upload matching archives or reuse a retained successful local package for the same platform. Missing packages are looked up by exact version on the official site. Supply them manually if only a newer release exists. Sync never downgrades a member or restarts the primary.

**Recovery.** Review the latest batch for progress and results by member. Failed downloads or staging checks prevent installation. Failed installs, rollbacks or verification timeouts stop the remaining rollout. Previously completed members keep their versions. Later members and the primary continue running. Check maintenance status, logs and the local installation record before restoring candidacy. Stopping at a safe boundary leaves submitted installations running. The initiating member keeps its own record. After a handover or restart, check actual versions before creating a fresh plan. No commands are replayed automatically.

## Download and install an official update on a standby

1. Check primary health and available failover capacity. With one standby, there is no replacement while it is paused. On the primary, choose **Enter maintenance** for the target in the runtime overview, then issue a new one-time maintenance code.
2. Connect directly to that member's management address. Check the member and group IDs and enter the code. Open **Local maintenance → Upgrade and departure**. Avoid a VIP that could route to another member. This requires a standard Linux systemd installation on x64 or ARM64.
3. Choose **Check official updates**. Verify the package name, architecture, version, size and SHA-256. Select **Download and validate locally**. The member contacts the official site and stores the package locally. You can monitor or cancel the download here. Use **Manual upload** if online updates are disabled or unavailable. Older consoles need one manual update to obtain the new controls.
4. Match the prepared package to the selected version and digest. Enter `UPGRADE` and confirm separately to install. Reinstalling the same version also restarts this member. An earlier prepared package may still be listed after a failed or cancelled download.
5. Obtain a new code if the session expires. After restart, check the actual version, license and readiness before restoring eligibility on the primary. Update one member at a time.

Use POST under `/api/v2/ha/local-maintenance/` with the `X-AK-Maintenance` session after login. Include `groupId` and `nodeId` for `online-check`, `online-download` and `online-cancel`. Downloads require `version`, `artifactId` and `confirmation=DOWNLOAD`. Cancellation requires `downloadId`. Poll `status` for `download` and `records` and match the prepared record by `upgradeId`. Use `start` with member identity, `upgradeId` and `confirmation=UPGRADE` to install.

## Check and download website updates

Open **System management → System upgrade**. The website panel shows the current version and platform, release notes, package size, SHA-256, platform coverage and check status. Checks start about 20 seconds after startup and repeat every six hours on the stable channel; failed checks retry after about 15 minutes. Administrators can also check manually.

Nonmodal reminders offer **Remind tomorrow** (24 hours) and **Ignore this version**. Preferences are stored per site and account in the current browser. A newer release is eligible for a new reminder; restore a suppressed reminder on the upgrade page.

Choose **Download and validate only** to prepare a package without interrupting service. Choose **Download and upgrade** and enter `UPGRADE` to authorize automatic installation after download and validation. The server performs the work in the background. Download cancellation is available before installation scheduling. Service restart, health-check and rollback results remain in the upgrade records.

The server matches the exact OS, architecture and native/container deployment. A missing platform package is shown explicitly; the highest available compatible version is listed separately. Network, checksum and preflight failures do not start installation. A configured trusted HTTPS website is required:

```json
{"AkStream":{"SystemUpdate":{"Enabled":true,"Website":"https://softnvr.com","CheckIntervalHours":6}}}
```

Use `GET /api/v2/system/upgrades/online` for status, `POST /api/v2/system/upgrades/online/check` to check, `POST/GET /api/v2/system/upgrades/online/download` to start/read downloads and `POST /api/v2/system/upgrades/online/cancel` to cancel. Reads require `system.upgrade.view`; writes require `system.upgrade.manage` and an interactive login session. Arbitrary download URLs are not accepted.

## Choose the correct entry point first

| Situation | Recommended entry | Why |
|---|---|---|
| Main service is healthy, WebUI login works, and NodeAgent is online | Page upgrade | Upload, preflight, execution status, and rollback result are shown together for routine operations |
| WebUI or the main service is unavailable, but the host and installed manager still work | `akn upgrade` | CLI does not depend on the main HTTP service and can read the installed assembly version before starting a recovery transaction |
| Automated maintenance or serial upgrade of multiple nodes | `akn upgrade` | Exit code, stdout, and transaction directory are easy for operations systems to collect |
| An administrator may view records but not execute upgrades | Read-only page | `system.upgrade.view` lists records; upload and execution require elevated permission |
| The installed version does not yet provide `akn upgrade` | Bootstrap with the manager from the new package | The new script upgrades the old installation and refreshes the global `akn` after success |

These are not two different implementations. The page adds authenticated permissions, streamed upload, deep archive preflight, NodeAgent scheduling, and polling across restarts. CLI enters the same platform transaction manager directly from a local package.

```mermaid
flowchart LR
  operator[Operator]
  cli[`akn upgrade`]
  page[System upgrade page]
  api[Main-service upgrade API]
  record[(Persistent upgrade record)]
  agent[NodeAgent]
  job[Detached system job]
  manager[Platform upgrade manager]
  backup[(Config, program, and system-file backup)]
  health{New version healthy?}
  success[Keep new version and record success]
  rollback[Restore previous version and verify again]

  operator --> cli --> manager
  operator --> page --> api
  api --> record
  api --> agent --> job --> manager
  manager --> backup --> health
  health -- yes --> success
  health -- no --> rollback
  job -. state file .-> record
  record -. page polling .-> page
```

## Complete these checks before upgrading

1. Read the target release notes, known limitations, and database/configuration compatibility notes.
2. Download the original complete package; never copy only `AKStream.Next.dll`, NodeAgent, or WebUI files.
3. Verify the filename, four-part version, operating system, CPU architecture, and extension.
4. Independently compare the archive SHA-256 with the release channel. The SHA-256 shown on the page is computed after local receipt and must match the published value.
5. Follow [Backup, recovery, upgrade, and rollback](https://github.com/chatop2020/AKStream.Next/wiki/en-US--operations--backup-upgrade) to prepare database, Config, security material, proxy configuration, recording index, and rollback points.
6. Stop creating new clips, transcodes, large recording scans, and other high-I/O jobs; wait for critical writes to finish.
7. Ensure both system and data disks can hold the original package, expanded package, current-install backup, and transaction backup.
8. Verify FFmpeg, database, NodeAgent, and current health. Page upgrade requires NodeAgent to have been seen within the last 15 seconds.
9. Define the maintenance window, rollback decision owner, and post-upgrade observation period.

### Filename and platform matrix

| Current deployment | Formal package example | Page/CLI format | RID |
|---|---|---|---|
| Linux x64 | `AKStream.Next-1.0.1.11-linux-x64.tar.gz` | `.tar.gz` | `linux-x64` |
| Linux ARM64 | `AKStream.Next-1.0.1.11-linux-arm64.tar.gz` | `.tar.gz` | `linux-arm64` |
| macOS Intel | `AKStream.Next-1.0.1.11-osx-x64.tar.gz` | `.tar.gz` | `osx-x64` |
| macOS Apple Silicon | `AKStream.Next-1.0.1.11-osx-arm64.tar.gz` | `.tar.gz` | `osx-arm64` |
| Windows x64 | `AKStream.Next-1.0.1.11-win-x64.zip` | `.zip` | `win-x64` |
| Windows ARM64 | `AKStream.Next-1.0.1.11-win-arm64.zip` | `.zip` | `win-arm64` |
| Docker amd64 | `AKStream.Next-1.0.1.11-docker-linux-amd64.tar.gz` | `.tar.gz` | `docker-linux-amd64` |
| Docker ARM64 | `AKStream.Next-1.0.1.11-docker-linux-arm64.tar.gz` | `.tar.gz` | `docker-linux-arm64` |

Use a formal package for the same operating system and architecture with the same or a higher four-part version. Downgrades and incorrect architectures are rejected. A same-version replacement restarts services. Verify the member and SHA-256 first. If the desired build is already installed, no further action is needed.

The original HA maintenance consoles in 193 and early 194 may accept the same version during upload, then incorrectly request another upload at confirmation. Repeating the upload cannot fix this. Confirm this member is in maintenance with another primary ready and run `sudo akn upgrade /tmp/AKStream.Next-1.0.1.11-linux-x64.tar.gz` locally for the first replacement if needed. Use the backup recovery procedure for rollback.

## Use `akn upgrade`

CLI is the essential recovery entry when the main service is unavailable. It uses the installed manager to read the installed assembly version, then lets the manager in the new package perform installation and health acceptance.

### Linux and macOS

```bash
akn info
akn status
sha256sum ./AKStream.Next-1.0.1.11-linux-arm64.tar.gz
sudo akn upgrade ./AKStream.Next-1.0.1.11-linux-arm64.tar.gz
```

On macOS, use `shasum -a 256` and substitute the `osx-x64` or `osx-arm64` package:

```bash
shasum -a 256 ./AKStream.Next-1.0.1.11-osx-arm64.tar.gz
sudo akn upgrade ./AKStream.Next-1.0.1.11-osx-arm64.tar.gz
```

### Windows

Run in an elevated PowerShell window:

```powershell
akn info
akn status
Get-FileHash .\AKStream.Next-1.0.1.11-win-arm64.zip -Algorithm SHA256
akn upgrade .\AKStream.Next-1.0.1.11-win-arm64.zip
```

### Docker

Run in the host environment where the Compose stack was initially installed. Do not execute it inside the application container:

```bash
akn info
akn status
sha256sum ./AKStream.Next-1.0.1.11-docker-linux-arm64.tar.gz
akn upgrade ./AKStream.Next-1.0.1.11-docker-linux-arm64.tar.gz
```

`akn update` in a formal customer package is not the transactional upgrade entry. Use `akn upgrade` for formal Docker releases because it saves Compose, configuration, and database backups and restores the old image and database when the new containers fail health acceptance.

### When the old version has no `akn upgrade`

Do not overwrite the installation directory manually. Extract the new package and use the **manager inside the new package** to process the original archive against the current installation:

```bash
 # Linux
sudo ./Deploy/linux/akstream-next.sh upgrade /absolute/path/AKStream.Next-1.0.1.11-linux-arm64.tar.gz

 # macOS
sudo ./Deploy/macos/akstream-next.sh upgrade /absolute/path/AKStream.Next-1.0.1.11-osx-arm64.tar.gz

 # Docker; --root must be the current deployment root
./Deploy/docker/akstream-next.sh upgrade /absolute/path/AKStream.Next-1.0.1.11-docker-linux-arm64.tar.gz --root /absolute/path/to/current-deployment
```

On Windows, run from the new package in an elevated PowerShell window:

```powershell
.\Deploy\windows\akstream-next.ps1 upgrade C:\Packages\AKStream.Next-1.0.1.11-win-arm64.zip
```

After a successful upgrade, the global `akn` is replaced by the controlled manager from the new version, so later upgrades can use the short command.

## Use the system upgrade page

Open “System management → System upgrade.” Viewing requires `system.upgrade.view`. Uploading, confirming, and starting require `system.upgrade.manage`, which also depends on system view, upgrade view, and lifecycle management capabilities.

### Step 1: upload and preflight

1. Select exactly one unrenamed and unrepacked formal release archive.
2. Drag it into the upload area or click the area to choose the file.
3. The browser checks the extension, file count, and 8 GB limit, but these are immediate hints only.
4. Click “Upload and validate package.” The server streams the raw request body to a temporary file while calculating SHA-256; neither the browser nor managed server memory holds the complete package.
5. Wait until the record shows “Prepared.” Preflight does not stop services or start an upgrade automatically.

If Nginx, a gateway, WAF, or load balancer is in front, its request-body and timeout limits must also support the package. The application raises only this Kestrel upload request to 8 GB. If an upstream returns 413, correct the proxy limit; do not split the package or bypass integrity checks.

### Step 2: review and execute

1. Compare current version, target version, RID, package size, and full SHA-256.
2. Confirm status `Prepared`, phase `validated`, and no other upgrade in `Queued` or `Running`.
3. Enter the case-sensitive confirmation text `UPGRADE`.
4. Click “Start upgrade.” The server uses only the saved target version and fixed paths; the browser cannot substitute an archive or manager at this step.
5. After the page reports that NodeAgent has queued the task, do not submit it again.

### Step 3: wait for reconnect and terminal result

The page refreshes every 8 seconds while idle and every 2 seconds while an upgrade is active or the connection is recovering. A temporary connection failure after the main service stops is expected; the detached system job continues.

```mermaid
flowchart LR
  A[Upload official package] --> B[Review and confirm]
  B --> C[Wait for reconnection]
  C --> D[Inspect final result]
```

## What the system validates

| Check | Page upload | `akn upgrade` | Stops service on failure? |
|---|---|---|---|
| Filename, extension, and one product root | Yes | Yes | No; preflight stops first |
| Four-part version equal to or greater than current | Yes | Yes | No |
| Operating system and CPU RID match | Yes | Yes | No |
| Non-empty package and declared/received size match | Yes | Local-file check | No |
| Maximum archive 8 GB, expanded total 16 GB, at most 200,000 entries | Yes | Platform manager applies safe archive checks | No |
| Absolute paths, `..`, empty path segments, symbolic/hard links, and special files | Rejected | Rejected | No |
| `VERSION` matches the filename version | Yes | Yes | No |
| Main service, NodeAgent, and platform manager are present | Yes | Yes | No |
| Page permission, `UPGRADE` confirmation, Agent seen within 15 seconds | Yes | Not applicable | No |
| No two upgrades run concurrently on one instance | Process gate | Lock directory | No |
| FFmpeg and installation runtime remain usable | Executor check | Yes | Checked before service stop where possible |

The page retains at most 50 recent metadata records and never exposes archive absolute paths. After receiving a task, NodeAgent validates again that archive, status, and manager paths all remain inside the automatically configured upgrade root, preventing browser or database content from becoming an arbitrary privileged command.

## Understand upgrade status

```mermaid
stateDiagram-v2
  [*] --> Prepared: Upload and preflight pass
  Prepared --> Queued: Enter UPGRADE
  Queued --> Running: Detached job writes state
  Running --> Succeeded: New version health passes
  Running --> RolledBack: New version fails, old version recovers
  Running --> RollbackFailed: New and old versions both fail
  Queued --> Failed: Scheduler or wrapper launch fails
  Running --> Failed: Manager fails without terminal rollback state
  Succeeded --> [*]
  RolledBack --> [*]
  RollbackFailed --> [*]
  Failed --> [*]
```

| Status | Page meaning | Next action |
|---|---|---|
| `Prepared` | Package is saved and passed deep preflight; business is not interrupted | Verify SHA-256, RID, and version; enter `UPGRADE` |
| `Queued` | Lifecycle operation exists and waits for NodeAgent | Verify Agent online; do not submit again |
| `Running` | Detached task is backing up, installing, accepting, or rolling back | Keep host online; inspect `phase` and job log |
| `Succeeded` | New version installed; main service and NodeAgent passed health acceptance | Perform post-upgrade acceptance and start observation period |
| `RolledBack` | New version failed and the previous version recovered | Keep transaction data, diagnose the new version, then publish a higher fixed version |
| `RollbackFailed` | New version and automatic old-version recovery both failed | Stop repeated actions, preserve evidence, and restore from the transaction backup |
| `Failed` | Scheduler, wrapper, or manager failed before producing a rollback terminal state | Diagnose from `phase`, `error`, and `log_path` |

Common phases include `validated`, `agent-queue`, `manager-start`, `backup`, `install`, `rollback`, `complete`, `upgrade-schedule`, `upgrade-launch`, and `manager-failed`. Platform managers may add more specific phases. Use terminal `status`, not phase wording alone, to decide success or rollback.

## How backup, switch, and rollback work

```mermaid
flowchart LR
  A[Upload official package] --> B[Review and confirm]
  B --> C[Wait for reconnection]
  C --> D[Inspect final result]
```

| Platform | Primary backup and rollback point | Success condition |
|---|---|---|
| Linux | Config, previous installation directory, managed systemd/akn/Nginx files, and transaction state; failure restores old directory and system files | Main health, NodeAgent, and post-install acceptance pass |
| macOS | Config, AKStream.Next/NodeAgent/ZLMediaKit/Tools/Deploy component backups, LaunchDaemons, and management command | Main health, NodeAgent, and post-install acceptance pass; one-shot launchd job has no KeepAlive |
| Windows | Config, tools directory, old installation directory, service definitions, and transaction state | Windows services, health, NodeAgent, and post-install acceptance pass |
| Docker | Config, Compose, old manager, old image, and consistent logical MySQL backup | New main-container health and NodeAgent online; failure restores old Compose, image, and database |

The package does not overwrite the formal Config or recording directory with package content. Whether an old binary can read data created during the upgrade still depends on database and configuration backward compatibility. For irreversible migrations, use the complete backup/restore instructions in the release notes.

## Find records and logs

| Platform | Page package/status root | Detached task log and transaction backup |
|---|---|---|
| Linux | `/var/lib/akstream-next-agent/upgrades/{packages,records,runtime}` | `/var/lib/akstream-next-agent/upgrades/jobs/<upgrade-id>/upgrade.log`; CLI transactions in `/opt/.akstream-next-upgrades/transactions/` |
| macOS | `/Library/Application Support/AKStream.Next/Data/Upgrades/` | `jobs/<upgrade-id>/upgrade.log` and `transactions/` |
| Windows | `%ProgramData%\AKStream.Next\Data\Upgrades\` | `jobs\<upgrade-id>\upgrade.log` and `transactions\` |
| Docker | Page state maps to `<deployment-root>/Data/Upgrades/` | `jobs/<upgrade-id>/upgrade.log`; transactions and database backups in `<deployment-root>/Updates/transactions/` |

On Linux, a page upgrade runs as a transient unit. Use the upgrade ID to inspect it:

```bash
sudo systemctl status akstream-next-upgrade-<32-char-upgrade-id>.service --no-pager -l
sudo journalctl -u akstream-next-upgrade-<32-char-upgrade-id>.service --no-pager
sudo tail -n 200 /var/lib/akstream-next-agent/upgrades/jobs/<32-char-upgrade-id>/upgrade.log
```

CLI prints package, target version, SHA-256, and transaction directory directly. After `RolledBack` or `RollbackFailed`, do not delete the transaction directory first; it is authoritative evidence for diagnosis and manual restoration.

## Handle common failures

| Symptom or message | Common cause | Correct action |
|---|---|---|
| Page upload returns 413 or proxy closes the connection | Nginx/WAF/gateway body or timeout limit is below package size | Correct the controlled upload-route limit and upload again; do not split or rename the package |
| “Filename must be four-part version-platform-architecture” | Package renamed, version is not four parts, or extension is wrong | Download again and preserve the official filename |
| Same version accepted at upload but rejected at confirmation | Older maintenance console | Verify the installed build and use the local command for an intentional replacement |
| “Package platform X, current platform Y” | OS/CPU/RID mismatch | Download the package for the current instance; do not rely on emulation |
| Stays in `agent-queue` | NodeAgent offline, control WebSocket broken, or operation not claimed | Inspect Agent status and logs; do not make the main process exit itself |
| No runtime state file within 30 seconds | systemd-run/launchd/Scheduled Task/runner did not start, or wrapper failed to parse | Inspect NodeAgent and system-job logs; on Windows also check the SYSTEM Scheduled Task |
| Page is briefly unavailable during upgrade | Main service is being replaced and restarted | Keep the page open and wait for automatic reconnect; do not start again after refresh |
| `RolledBack` | New installation or health acceptance failed; old version recovered | Continue on old version, retain diagnostics, and publish a higher fixed version |
| `RollbackFailed` | Old version, Config, database, or host environment also failed health | Stop automation, preserve evidence, and use transaction backup plus disaster-recovery runbook |
| Upgrade lock already exists | Another task runs, or an abnormal previous task left the lock | First prove no process/system job is running; only then handle the lock manually |
| FFmpeg unavailable | FFmpeg used by the formal installation is missing | Restore an executable matching the architecture before retrying |

## Perform post-upgrade acceptance

Upgrade-manager health is only the first layer. Continue with [Production deployment acceptance](https://github.com/chatop2020/AKStream.Next/wiki/en-US--deployment--verify):

1. `akn info` reports the target four-part version, RID, installation directory, and configuration directory.
2. `akn status` reports the main service, NodeAgent, and `/health` healthy.
3. Readiness has no blocking database, MediaServer, storage, licensing, or background-task issue.
4. Inspect configuration version and source for pending restart or path drift.
5. Verify one real-device live stream, stop, and resource release.
6. Verify new recording output, index query, and Range playback or download.
7. Exercise the required GB28181/ONVIF/RTSP/RTC path for the site.
8. Observe error rate, database timeouts, protocol-command timeouts, disk, and process resources.
9. Retain the source package, previous version, and transaction directory until observation completes.

For multiple nodes, upgrade a validation node first, observe it, and then expand in batches. Do not upgrade every control, protocol, and media node together. Existing live streams, recordings, RTP, and RTC sessions are not guaranteed to migrate losslessly across versions.

## Completion criteria

- The package is a complete formal release for the target platform and architecture with the same or a higher four-part version.
- External SHA-256, internal version, protection manifest, and core-file hashes are verified.
- Upgrade status is `Succeeded`, or failure is explicitly `RolledBack` with critical old-version paths restored.
- Main service, NodeAgent, database, MediaServer, recording, and required protocol paths pass acceptance.
- Upgrade logs, transaction directory, operator, time, target version, and observation decision are archived.
- `RollbackFailed`, unknown status, or long-running `Running` is not completion.

For other CLI parameters, see [Service management commands](https://github.com/chatop2020/AKStream.Next/wiki/en-US--deployment--commands). For consistent backup and disaster-recovery boundaries, see [Backup, recovery, upgrade, and rollback](https://github.com/chatop2020/AKStream.Next/wiki/en-US--operations--backup-upgrade).

## Web and command-line upgrades

Use the local result check if a web request is still waiting. Withdraw a queued local request before NodeAgent claims it. Cancel an online download during download or validation. Wait for an active installer or rollback to finish. Use the batch stop control for HA.

After akn upgrade succeeds locally, the service checks successful transactions recorded after submission against the platform, version and package SHA-256. An exact match completes the request. A different build of the same version or a later version supersedes the local request. A version alone, a rollback or an absent receipt cannot establish success.
