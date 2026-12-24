# Release notes (20261223)

## 1.0.1.11

<!-- release-date: 20261223 -->

**Licensing correction in this build**  Earlier base licenses no longer enable AI and high availability automatically. Check the licensed capabilities on every installation before updating, particularly those running video analysis or failover.

The high availability page shows the local license status. Without a grant, users can view runtime status but cannot enable HA or join a group.

AI events support compressed and original-resolution snapshots. New rules save screenshots and positions by default. Capture and overlays can be disabled independently. Each simultaneous crossing retains its own picture. Review and download images with or without marks. Enable existing rules together in [event snapshot settings](https://github.com/chatop2020/AKStream.Next/wiki/en-US--video--ai-configuration).

AI features and high availability are now licensed by capability. Export a new offline request from the target installation, select its capabilities in the license portal and import the license on the same installation. Live analysis uses the existing stream allowance. Recording search still requires both recording access and a search entitlement.

Both the primary and standby instances require HA access. The initial setup wizard can provide a local offline request and import a license before HA configuration. Standalone deployments do not require HA.

On the meeting page the ticket, transport selector and join button now align. The UDP/TCP auto-switch option has its own line.

## 1.0.1.10

<!-- release-date: 20261222 -->

Fixed HTTP 400 on GB28181 talk, added HTTP compatibility and a busy microphone message. GPS history now supports paging, page jumps and narrow layouts.

GB28181 playback and download show other live sessions on the device, including auxiliary talk channels. Playback preserves paused live channels. The device map retains the last position and supports moving or minimizing the video window. Talk supports selecting a catalog output and streaming microphone audio over WebSocket.

Video meetings default to direct UDP. Choose a route before joining or change it during the call. Participants may enable automatic UDP/TCP switching for the current meeting. See [SDK and API examples](https://github.com/chatop2020/AKStream.Next/wiki/en-US--sdk--transports).

GB28181 playback now handles rejected invitations and explains SIP 486. GPS distinguishes device and channel locations. Talk controls support listening through an existing live stream and sending audio after device acceptance.

Local web upgrades reconcile successful akn transactions. Unclaimed local requests can be withdrawn.

Live capture supports Intel VAAPI and NVIDIA NVDEC with CUDA scaling on Linux x64 and VideoToolbox on macOS. Video acceleration shows the last decoder and scaler used by each worker.

Shared inference libraries use runtime_xxx folders beside the application. Hardware detection selects downloads after user consent. Reinstall the required packages for this layout. Old directories are not migrated.

Model Center now offers a separate official CUDA runtime download with user consent when GPU validation detects missing files. Restart the service and repeat validation when prompted.

Quality checks distinguish large scene changes from zero shift. Model Lab offers local uv installation, driver-aware training packages and password-protected LAN access.

Import ONNX and RKNN models in [AI configuration](https://github.com/chatop2020/AKStream.Next/wiki/en-US--video--ai-configuration). A separate converter can export trusted PT and PTH files to ONNX. Check the task, architecture, labels, input size and processing settings before verifying on the target device. Save a separate configuration using the same weights without changing existing rules.

Draw regions, exclusion areas and directional lines on a live frame and test rules on samples. Video quality diagnostics now have a separate entry and require no recognition weights. Improved frame and locator reuse and device scheduling. Fixed help icons covering switches and units in AI settings.

Download Model Lab from Model Center. It creates an isolated environment using uv or Conda and prepares training, export and RK3588 conversion dependencies on demand. Weights are separate. Hardware acceleration requires compatible devices and runtimes and verification on the deployment host.

## 1.0.1.9

<!-- release-date: 20261220 -->

Restored ONVIF profiles, GB28181 channels and manually added sources such as RTSP and HTTP now appear in the [channel list](https://github.com/chatop2020/AKStream.Next/wiki/en-US--devices--channels). Bound channels appear under their original group as disabled. Enable them after checking their settings. Unbound channels are marked pending activation. Restore alone starts neither streaming nor recording.

Fixed clipped license and upgrade file pickers in the standby maintenance console. The action buttons remain accessible on narrow screens and with long file names.

Fixed GB28181 invites sent before a local Keepalived VIP was available. Recovery now waits for the UDP signaling address. Publishing the same stream on the next primary no longer reopens an interrupted session or blocks a later reconnect. With the online check enabled, recovery waits for registration or a fresh heartbeat. The gateway acknowledges rejected invitations and retains the original error.

Improved [HA readiness checks](https://github.com/chatop2020/AKStream.Next/wiki/en-US--operations--ha-readiness). The shared recording target is checked ahead of expiry. A failed check, expired result or target change still requires successful verification before routing traffic. Rule-managed recording search with no enabled rules no longer requires an unused scheduling policy. The overview explains why a primary is waiting.

## 1.0.1.8

<!-- release-date: 20261219 -->

Repeated GB28181 registrations and concurrent catalog responses could leave duplicate pending channels. The [channel recycle bin](https://github.com/chatop2020/AKStream.Next/wiki/en-US--devices--channels) now previews matching unused entries before restore or permanent removal. Restore preserves the original settings and leaves the channel disabled.

Permanent removal can include associated recordings. The service checks ownership and the reviewed file list. If stopping creates another segment, preview again in the bin. Enabled or independently configured channels with the same ID stay protected.

HA standbys now follow active RTC meetings through the shared business database. The HA panel shows a summary. The new primary preserves the meeting, membership, permissions and continuous recording runs while retiring old media sessions. Update the SDK on each client to rebuild publications and subscriptions after a media change. See [RTC recovery checks](https://github.com/chatop2020/AKStream.Next/wiki/en-US--sdk--acceptance).

The managed media service starts readiness checks as soon as its listeners are bound. After a media restart the server notifies connected participants. Late negotiation, token refresh and capture callbacks are isolated from the new session. Update each client SDK and rebuild runtimes that embed native plugins.

## 1.0.1.7

<!-- release-date: 20261219 -->

HA now shares business settings by field. Members retain local addresses, directories, hardware choices and explicit resource budgets. Standbys check the group configuration before election. Administrators can request a one-time transfer to an eligible standby. See [HA configuration and handover](https://github.com/chatop2020/AKStream.Next/wiki/en-US--deployment--ha-database-writer).

Interrupted batches can check submitted installations again. Installation results, maintenance and entry readiness appear separately. Upgrade history rows and confirmation help now fit narrow windows.

Dynamic GB28181 live and playback receivers accept video addressed to the VIP. Conference publishing and subscription check host candidates for a single local VIP. Idle configuration checks, log catch-up and background page polling do less repeated work.

Access management now includes a channel recycle bin. Restore or permanently remove one or more channels, or empty the bin. Recording files are kept by default. GB28181 catalog updates no longer recreate removed channels automatically. See [Channel management](https://github.com/chatop2020/AKStream.Next/wiki/en-US--devices--channels).

Fixed standby election failures after a restart when an older primary supplied duplicate webhook event names. The upgrade page separates primary package preparation, LAN transfers and installation checks. Compatible members can verify and reuse an identical prepared archive. See [same-version replacement](https://github.com/chatop2020/AKStream.Next/wiki/en-US--deployment--online-upgrade).

## 1.0.1.6

<!-- release-date: 20261219 -->

Fixed a problem where uploads stayed at 0 KB after an HA upgrade or failover. When the original member is online and reachable, the new primary can read, play, download and transfer its recordings. The cache policy applies after remote readback and the index update succeed.

Transfer details now show the original member, executor and retry availability. A stale retry refreshes the status. For a file that already failed on an older version, choose Retry this file on the current primary. See [Recording storage and migration](https://github.com/chatop2020/AKStream.Next/wiki/en-US--deployment--recording-storage).

Stream changes and saved recording commands wake the local workers immediately, with polling as a fallback. Recording plans support multiple intervals and a weekly preview. Routine uploads now have their own section and connection tests show an explicit result.

The HA page lists members and takeover eligibility. Cluster upgrades show distribution, installation and verification per member, with receipt checks after failover. Local Keepalived deployments handle SIP and WebRTC addresses more consistently. Enlarge the log reader, change list density, locate problems and follow related identifiers. GPS cards open their own fields. Database and acceleration settings are at the bottom of Global parameters.

## 1.0.1.5

<!-- release-date: 20261219 -->

Filter log files by member, date and filename, search across members by keyword or trace ID, and export files in folders by source. Updated members resume transfers automatically. After failover, refresh the catalog to see copies already received by the new primary. Pending data requires the original member to return.

The default application log directory now persists across upgrades. Standard installations import eligible logs from recognized upgrade backups without changing the originals. Standbys run local retention and follow the ready primary’s saved log policy. Restart each member to apply a new roll size.

The API contract, Postman collection and public integration Skill are updated. See [Log file operations](https://github.com/chatop2020/AKStream.Next/wiki/en-US--operations--monitoring).

## 1.0.1.4

<!-- release-date: 20261219 -->

Added KingbaseES, Dameng DM8 and Vastbase G100 as business database options. KingbaseES and Dameng use dedicated drivers. Vastbase uses PostgreSQL compatibility mode. Have an administrator provision a dedicated empty database or matching schema and verify installation, writes and recovery on the target version.

Step 3 of setup and Global parameters both offer structured connection settings. Super administrators can check migrated table columns, business identity and privileges before backing up and saving this member’s settings. Restart to switch. Data migration remains an operator task. Remote pgvector and Qdrant settings are available in Global parameters and in recording search.

The API contract, Postman collection, public integration Skill and bilingual documentation now cover 720 public operations in 1.0.1.4.

## 1.0.1.3

<!-- release-date: 20261218 -->

The upgrade list now expands to show the primary and all registered standbys with explicit roles. Only eligible standbys can be selected. Fixed help popovers obscuring member names. Long names wrap and narrow windows show each member’s platform, version and eligibility together.

Fixed HTTPS preview rejecting a site file before it could be created. Local Nginx creates its managed site on publication. For a separate Nginx host, specify the trusted proxy source and the backend HTTP address separately. Manage certificates, renewals and reloads on that proxy. HTTP-01 preparation preserves an existing HTTPS listener.

Fixed HA join checks for Keepalived directory permissions and commented readiness tracking. A confirmed local apply checks the files and reloads the service. Cleanup waits for the joining node to release the business VIP. Review now lists registered files under verified historical recording roots. Before confirming permanent cleanup, cancelling restores the original installation lock and credentials and removes temporary join data. Permanent cleanup cannot be undone.

The application, API contract, Postman collection, public integration Skill and bilingual guides use 1.0.1.3 with 717 public operations.

## 1.0.1.2

<!-- release-date: 20261218 -->

The primary can now update selected HA standbys or all eligible ones. Choose official downloads or upload one matching archive per platform for the same release. All packages are checked before a rolling upgrade. A standby failure stops subsequent installations. The primary updates last. Older standbys can also catch up to the running primary later. Both ends must support this feature.

Fixed a failure where a registered GB28181 device could not stream because hostname lookup reported 127.0.0.1 as its media destination. By default, standalone GB28181 and RTC/SFU use an active local IPv4 address. HA advertises its configured VIP independently of local listeners. Multiple RTC routes retain their individual addresses and ports.

Added video hardware acceleration controls to Global parameters and Runtime environment. Both share decoding and scaling settings with recording search. Snapshots can use acceleration independently of AI rules. Applying only acceleration changes verifies effective values without downloading models. The AI page distinguishes rule changes from pending acceleration settings.

The application, API contract, Postman collection, public integration Skill and bilingual documentation now use 1.0.1.2. The 717 public operations remain under /api/v2.

## 1.0.1.1

<!-- release-date: 20261217 -->

A standby in maintenance can now check the official catalog, download the matching package on that member, track or cancel the download and validate the package. Verify the version and SHA-256 and enter UPGRADE separately to install. Only the selected member restarts and remains in maintenance.

Fixed a step 10 preflight error when joining HA from a standalone installation with a verified local index below the recording root or an empty legacy Qdrant directory. Cleanup rechecks volume identity, index ownership and file inventory. Conflicts identify the affected path and failed preflight no longer shows a contradictory installation notice.

A standalone installation can now import a member-specific .akha package in System management → High availability and standby. A super administrator reviews the target and confirms the interruption. After restart a dedicated wizard joins the existing group using its database, users and storage. Cancellation restores standalone operation before cleanup begins. Final confirmation permanently clears original standalone business data, managed local recordings, cache, remote recordings and replicas and attributable search data. No business data is merged. Back up independently before proceeding.

Fixed players expanding over adjacent windows and the sidebar in full-screen wall mode. Single, four, focus plus five, six, nine and sixteen-window layouts keep their grid. Double-clicking a cell changes focus without leaving full-screen wall mode.

Fixed playback being cleared or jumping to the oldest recording when a new file appeared before the timeline refreshed. When the newest clip ends, the player holds its last frame until a later playable clip appears in the refreshed list. The picture, audio, selected row and timeline now advance together. This fixes an issue where audio from the new clip could play over the previous clip’s frozen picture. A manual pause stays in effect.

A database-wrapped cancellation at the optional cache reclamation deadline no longer interrupts the following disk checks.

Recording transfers now show the source stream, channel, file name, size in KB, MB or GB, generation and upload times, destination and verification result. Search or filter the latest 200 entries and inspect errors, retry times and byte counts.

Step 10 of a standalone HA join shows the current stage, progress counts, percentages and the last update. Original MySQL, MariaDB and SQLite tables are cleared in primary-key batches in one transaction to avoid the previous 30-second full-table deletion timeout. After a failure, confirm that the previous transaction has ended before running preflight again.

Updated the application, API contracts, Postman, public integration Skill and bilingual documentation to 1.0.1.1 with 713 public operations.

## 1.0.1.0

<!-- release-date: 20261217 -->

### Upgrading from 1.0.0.186 to 1.0.1.0

Each instance now manages one local MediaServer. This release adds single-primary failover with multiple standbys, object storage for recordings and rule-based intelligent recording search. Standalone installations can keep using local disks. Upgrading leaves HA disabled on standalone systems, keeps historical recordings in place and preserves the selected vector service. This guide covers the cumulative changes since 186. See the [1.0.0 series](https://github.com/chatop2020/AKStream.Next/wiki/en-US--development--release-notes-1.0.0) for earlier entries.

### Identify your deployment before upgrading

| Current environment | Before upgrading | First checks after upgrading |
| --- | --- | --- |
| One local MediaServer per installation | Preserve the instance ID, media ID, configuration, keys and recording paths. Schedule a restart window. | Play an existing channel and an old recording. Check the location of a newly closed segment. |
| Multiple or independently managed remote ZLM servers in one instance | **Pause the upgrade.** Map channels and recordings to their owners, split them into independent deployments and verify each using the [migration guide](https://github.com/chatop2020/AKStream.Next/wiki/en-US--deployment--single-mediaserver). | Each instance manages only its own MediaServer. Historical references still resolve. |
| Clients using old APIs | Follow the [v1 migration guide](https://github.com/chatop2020/AKStream.Next/wiki/en-US--development--v1-migration) to update methods, parameters, permissions and result handling. | Old endpoints return 410. Clients use v2 and check final task outcomes. |
| HA already enabled on an intermediate version | Back up each member and the shared database. Identify the primary, eligible standbys and handover window. | Upgrade a standby first, resume candidacy, verify eligibility, hand over and upgrade the former primary. |

### Deployment, setup and identity

- **One MediaServer per instance**. The console no longer offers cross-server selection. The service checks ownership for configuration, processes, commands and AI targets. Preserve NodeId, mediaServerId, channel mappings and recording references. HA checks the group's stable media identity and the member's local configuration separately. A mismatch blocks native configuration changes.
- **First setup**. The [wizard](https://github.com/chatop2020/AKStream.Next/wiki/en-US--deployment--first-run) distinguishes a standalone installation, a new business group and joining an existing group. Reusing a database after clearing user tables requires explicit confirmation. Clearing tables destroys data. Never choose it for a routine upgrade or a join. Test database, object storage, vector service and coordinator connections during setup.
- **Application time**. Setup defaults to `Asia/Shanghai`. On Linux, the application and managed MediaServer use the configured zone after restart. The header clock shows the responding member's time, zone and offset. Windows local time depends on the host zone. Verify the effective zone. The application leaves global host and database settings unchanged and preserves existing names and dates. Check recording schedules, database field conventions, historical recordings and clock synchronization.

### Failover, traffic routing and maintenance

- **Failover**. Follow the [HA guide](https://github.com/chatop2020/AKStream.Next/wiki/en-US--deployment--ha-database-writer) to prepare an existing etcd or Consul service, a shared business database, shared recording storage, independent member directories and fencing for the former primary. Each member needs a unique ID and direct address. Keep the group ID, bootstrap member ID and stable media ID consistent. The bootstrap ID stays fixed across handovers. Operators manage availability of the database and other external dependencies.
- **Adding a standby**. Discover groups and member roles under the configured coordination prefix. Export an encrypted join package for the target member on the primary. Import it in step 2 on the standby, test connections and verify local hardware, paths, certificates and private keys. Use a hard-to-guess passphrase of 6–128 characters and send it separately. The package includes group security material, shared database and external vector credentials, ports, HTTPS settings, modules, performance settings and cache policies. Remote recording targets come from the shared database. Manage data files, recordings, models and certificate private keys separately. Joining checks the existing database and preserves tables and administrators.
- **VIP and load balancing**. Choose local Keepalived or an external gateway in setup or system management. On each Linux host, prepare an existing single-VIP instance and confirm the readiness check. The application backs up, validates and reloads the configuration. The CLI also supports `sudo akn keepalived`. External gateways should probe `GET /api/v2/ha/ready` at each direct address and route only to the member returning 200. Standby or recovering members normally return 503. Configure media, SIP, RTP and RTC forwarding using the [network plan](https://github.com/chatop2020/AKStream.Next/wiki/en-US--deployment--ha-network).
- **Overview**. Identify the primary, online and eligible standby counts, maintenance state and known offline members. Versions come from member processes holding leases. Lease confirmation is distinct from historical business heartbeats. Check coordinator reads, fencing, media recovery, licensing and VIP ownership separately. Resuming candidacy triggers another eligibility check. A returning former primary does not automatically take over.
- **Local maintenance**. Obtain a single-use code from the primary. Connect directly to the standby or maintenance member and redeem the code within 3 minutes for a 15-minute session. Manage that machine's license and review configuration impact. Maintenance pauses candidacy and allows local Keepalived checks and standard Linux upgrades. The console restricts changes to shared settings. Resume candidacy on the current primary. Permanent departure requires separate confirmation and returns to first setup for an independent identity, database and storage. Existing recordings remain intact.
- **Recovery expectations**. Readiness depends on leadership, fencing and service dependencies. Pending stream pulls and recordings retry after media recovery. Devices may need to register or reconnect. The final unarchived segment may be lost. Verify real traffic using [readiness diagnostics](https://github.com/chatop2020/AKStream.Next/wiki/en-US--operations--ha-readiness).

### Recording, storage and playback

- **Targets and migration**. Manage local disks, MinIO, RustFS and compatible S3 targets under [Recording and storage](https://github.com/chatop2020/AKStream.Next/wiki/en-US--deployment--recording-storage). New recordings close locally before upload and read-back verification. Old recordings remain accessible at their previous locations when targets change. Start historical migration explicitly. Monitor transfers, failures and retries. Verify old files and copies before retiring storage.
- **Capacity and retention**. Inspect local usage, cache, copies and transfer staging. Release verified cached copies. Retention days, channel limits and overflow policies apply to local and remote primary recordings. Choose to remove the oldest recordings or pause recording. Clip, merge and transfer staging are accounted for separately. Improvements cover multiple schedule windows, fractional limits, disk checks and empty-directory cleanup.
- **Recording workspace**. Search by channel and time. Check availability, pending verification and recycle bin state. Play, seek, download, soft-delete and restore recordings. Clip and merge by channel and time range with source and duration checks, retries and archiving. Permissions and safeguards remain in place for permanent deletion, active files and RTC archives.

### AI, models and intelligent recording search

- **Rules**. In [AI configuration](https://github.com/chatop2020/AKStream.Next/wiki/en-US--video--ai-configuration), choose sources, models and target frame rates per rule and manage search participation. Unbound local drafts are retained for review. Distinguish unsaved, saved pending application and active rules. Compare saved and running revisions before checking execution.
- **Live processing**. Scheduling considers actual frame delivery and available compute. Offline sources release resources. Online streams can continue inference when recording stops. Frames without matching recordings no longer accumulate indefinitely. Improvements cover repeated frames, segment association, long recording backfill and accelerator allocation. Verify performance on each device and model. Target frame rates are workload dependent.
- **Vector services**. [Intelligent search](https://github.com/chatop2020/AKStream.Next/wiki/en-US--video--intelligent-search) supports lightweight local SQLite-Vector, managed local Qdrant, external Qdrant and PostgreSQL with pgvector. Inspect the local index path, size and item count. Shared results require an external service. Local indexes stay on their host during failover. Migrate and verify data before switching vector stores.
- **Queries and licensing**. Import PostgreSQL business connection settings and adjust the vector database and schema. Check extensions and privileges in the [pgvector guide](https://github.com/chatop2020/AKStream.Next/wiki/en-US--deployment--pgvector). Exact search provides a baseline. HNSW approximate search can improve speed at the cost of missed matches. Find indexed clips with text or an image and play the results. Missing search entitlement pauses indexing and search while retaining configuration. Basic recording continues subject to its own requirements.

### Devices, GB28181 and RTC

- Duplicate GB28181 live requests reuse the existing session. Directory and recording queries handle multipart results more reliably. Recording state checks have improved. An unconfigured upstream cascade client no longer blocks overall readiness on its own. Verify registration, heartbeats, live requests and media receipt after handover.
- Protocol services, media services and network planning open the same **GB28181 / RTP port range** editor. Global parameters remain available. Choose dynamic, fixed or hybrid receiving. Dynamic reception requires at least 36 consecutive ports. Check adjacent RTCP ports, the sending pool, listener conflicts, NAT, ephemeral ports and restart requirements.
- RTC / SFU supports up to eight internal and external endpoints per media service. Check advertised addresses, ICE UDP/TCP ports, local listeners, TURN relay ranges and certificates. Configure forwarding and firewall rules separately. Test joining, two-way media and playback from both networks.

### Logs, operator feedback and permissions

- **Log files**. Under [Logs and audit](https://github.com/chatop2020/AKStream.Next/wiki/en-US--operations--monitoring), browse by application date. Select today, yesterday, the last 7 or 30 days or a custom range. Narrow by filename. Search filtered files by default, the current file or all listed files. Matches are highlighted. Open the original context, return to results, page through a file or jump to its end. Warnings and errors have distinct colors.
- **Downloads**. Download one file or create a ZIP for one date, the filtered list or selected files. Each archive contains complete files, up to 100 files and 256 MB in total. Viewing and downloading check `system.logs.view` and `system.logs.download` respectively. Only the responding member's logs are listed. Verify the member after handover and redact logs before sharing.
- **Configuration and feedback**. Press Ctrl / ⌘ + K to find a feature. Global parameters support individual and batch checks, difference review, read-back and restart notices. Results appear near controls. Long forms retain accessible save actions and video wall programs can be saved below the scene list. Successful navigation and automatic refresh stay quiet. Routine notices can be muted and close two seconds after the pointer leaves. Warnings, errors and decisions remain visible.
- **Access control**. Installation code, credential reuse and connection permission checks are stricter. Deleting a user clears stale role associations. Logs expose fewer sensitive fields. Review operator roles, download permissions and per-member licenses.

### Integration changes to verify

The public contract grew from 600 paths and 651 operations in 186 to 651 paths and 707 operations. Comparing HTTP method and path pairs shows 56 additions and no removals. Additions cover HA and maintenance, setup checks, server time, logs, RTP services, channel departments, recording availability, storage and migration. Check fields, permissions and target ownership against the [matching OpenAPI, Postman and integration Skill](https://github.com/chatop2020/AKStream.Next/wiki/en-US--development--assets).

Old AKStreamWeb and Keeper controllers and `/api/v1` return 410. Find replacements through `GET /api/v2/system/legacy-api-coverage`. Keep setup codes, business sessions, maintenance sessions and short-lived media tickets separate. Follow asynchronous submissions through to a final result.

### Upgrade, acceptance and rollback

1. Back up the business database, configuration, keys, certificates, media settings, recording indexes and storage references. Retain the previous executable, startup options and restorable backups. Rehearse on a copy. Choose the correct OS and architecture and verify the SHA-256 digest.
2. On a standalone host, follow the [upgrade guide](https://github.com/chatop2020/AKStream.Next/wiki/en-US--deployment--online-upgrade) to preflight and confirm. Older Linux management scripts may fail while backing up from another working directory. Run them from the root directory with an absolute path. For Linux x64, verify the actual filename before using this example.

```sh
(cd / && sudo akn upgrade /tmp/AKStream.Next-1.0.1.0-linux-x64.tar.gz)
```

3. For existing HA groups, follow [member maintenance and rollback](https://github.com/chatop2020/AKStream.Next/wiki/en-US--operations--backup-upgrade) one member at a time. Schedule downtime if only one member is available. The updated maintenance console accepts a same-version replacement. Check the version, platform, digest and restart impact before confirming. Downgrades remain blocked.
4. Verify runtime version, time zone, login, live preview, recording, historical playback and download. For object storage, check read-back of a new segment. With search enabled, verify active rules and play a match. For HA, verify exactly one ready member and test the VIP, device reconnection and restored standby eligibility.
5. If checks fail, stop further upgrades and preserve logs and transaction backups. Restore matching binaries, configuration and any necessary data snapshots using the original deployment procedure. Avoid a purge during rollback. On Linux, `akn uninstall --purge` removes local data and application-managed Keepalived checks and their backups. Operator-managed VIP rules remain.
