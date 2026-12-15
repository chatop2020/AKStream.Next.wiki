# Release notes (20261215)

This page consolidates changes for the `1.0.0.xxx` series, newest first. The title date is the latest update date for this series. A new document is started whenever the first three version segments change; for example, `1.0.1.xxx` uses `release-notes-1.0.1.md`.


## 1.0.0.225

<!-- release-date: 20261215 -->

The Linux ARM64 and x64 packages include the same console updates. On narrow screens, asset tabs wrap and export cards expand to show failure details and retry actions. The recording limit continues to exclude exports.

## 1.0.0.224

<!-- release-date: 20261215 -->

The local recording limit covers original recordings and their copies. Clip parts, merged outputs and their caches, staging and reservations are separate. The recording center uses a full-width export area and offers a retry for the original range when an export fails.

## 1.0.0.223

<!-- release-date: 20261215 -->

Export attempts gained private work directories and duration checks. This version charged exports to the recording budget. Version 224 separates them.

## 1.0.0.222

<!-- release-date: 20261215 -->

Console startup, alarm refresh and device selection skip unused signal history requests. Before restarting a recording based on a negative snapshot, the scheduler checks a reachable media service. Runtime connections recheck permissions during continuous events. Shutdown releases long-lived connections and idle models.

## 1.0.0.221

<!-- release-date: 20261215 -->

The console now offers a permission-aware finder, a direct AI entry and quicker access to playback, storage and common settings. Review and confirm one parameter independently of a staged batch. Feedback distinguishes accepted work, pending restarts, partial failures and completed actions.

Editing a recording plan preserves additional time slots and fractional limits. The local recording budget and verified cache quota are independent. The setup service no longer logs the setup code at startup. Check credentials when changing service addresses. Related dependencies have been updated. The documentation platform supports longer articles and checks existing documents by locale and identifier at startup.

## 1.0.0.220

<!-- release-date: 20261215 -->

Historical migrations, migration progress, upload verification details and copy maintenance now appear at the end of the recording/storage page, collapsed by default. Routine storage, disk and recording-plan settings remain ahead of maintenance tools; operations and durable progress are unchanged.

## 1.0.0.219

<!-- release-date: 20261215 -->

Recording-plan controls now explain local staging versus local/remote business quotas, show a live draft example and descriptive overflow choices. Remote totals are no longer incorrectly bounded by local physical capacity; local-primary metadata and disk safety checks remain. API contracts, the public integration Skill and bilingual guidance are synchronized.

## 1.0.0.218

<!-- release-date: 20261214 -->

The ten-step first-run wizard now configures HA bootstrap / join, MinIO / RustFS / S3 recording storage, local cache and upload budgets, and local / Qdrant / pgvector vectors. Joining members inspect shared data read-only and reuse accounts and storage. Failed connection or group-key checks block installation. Completion distinguishes standby role from the business entry. API contracts, the public integration Skill and bilingual installation guidance are synchronized.

## 1.0.0.217

<!-- release-date: 20261214 -->

Fixes AI workspace initialization and instance switching persisting an empty draft before the server baseline is available. Saved rules are no longer misrepresented as pending deletion. An untouched initial empty cache loads the current server rules while user edits remain recoverable. Save and apply retain baseline comparison and concurrency checks; API contracts, public Skill and customer documentation are synchronized.

## 1.0.0.216

<!-- release-date: 20261214 -->

- AI rule editors and the workspace now provide Save only and Save and apply. The latter saves, validates and activates in one action; successful editors close with visible feedback.
- Revision-only updates synchronize automatically when content is unchanged. Real conflicts preserve input and concurrency protection with a clear reload action; failed saves or validation are never reported as success.
- Untouched legacy examples are removed automatically. Customized unfinished drafts remain recoverable near the top of the rule page.
- Saving prevents duplicate submissions and accidental dismissal. Errors stay in the dialog footer, including on narrow screens.


## 1.0.0.215

<!-- release-date: 20261214 -->

Fixes high background CPU after AI inference stops. Model spaces are deduplicated by the database rather than transferring repeated historical rows to the application. One completed batch of late vectors registers each identical cleanup once. Staged history is pruned in bounded chunks without rewriting discarded rows; deletion tasks are scheduled fairly while preserving late-write replay and scope/model/tenant isolation.

Adds application cleanup/reconciliation index definitions. Existing deployments with AutoSyncStructure disabled should obtain differential DDL from the read-only schema audit and have their database operators review/apply the required application indexes. Do not enable whole-database auto-sync or change database service/HA settings for this fix.

Runtime reports background index-cleanup batches separately and labels loaded models idle when no inference is active. Retained completed vectors after stopping are not presented against the minimum new-sampling buffer limit. API contracts, metadata, Postman, public Skill and bilingual operations guides are synchronized.

## 1.0.0.214

<!-- release-date: 20261214 -->

Deleted rules remain visible as pending removal until application, alongside the active runtime state. Users can undo deletion; successful application removes the row, separating saved intent from execution.

Accounts for recording-binding buffers per channel and model, preferring the actual segment duration issued for the current recording session. One full buffer pauses only its own source; long segments are rate-limited proactively when staging budgets cannot cover their normal window, preserving short-source budgets. Runtime exposes per-source duration, pending vectors, limits and throttling. Staging holds completed embeddings, not images awaiting inference.

Identifies LocalDisk as SQLite + SQLite-Vector 1.2.0 and displays engine, effective directory, per-model files, dimensions, points, database/WAL/shared-memory file sizes and observation time. Users can enter an absolute server directory or browse for one; automatic paths are displayed separately. Live decoding and picture scaling controls are always visible, with recording-file recovery in its own expandable section.

Reduces repeated computation in high-frequency runtime checks and image normalization while preserving per-operation authorization and identical inference input values. Adds complete two-host Keepalived direct-VIP configuration, primary-readiness script, interfaces/ports, startup and failure verification; etcd/Consul still coordinates application leadership. API contracts, metadata, Postman, public Skill and bilingual guides are synchronized.

## 1.0.0.213

<!-- release-date: 20261214 -->

Adds lightweight local disk vectors alongside local Qdrant and an external HA vector service. Switching managed Qdrant to the lightweight mode copies data in batches, verifies every point by reading it back, mirrors concurrent mutations and cuts over only after verification. The original directory remains. Runtime reports migration progress and actual independent vector-process memory. Disk queries trade RAM for latency and require hardware/data-size acceptance.

Application HA now permits member-local vector modes without index migration. An external HA service uses identical stable endpoint and collection prefix across members so failover reuses the same index. Importing local data into an external service remains an explicit operator task.

Reduces idle polling during live-frame backpressure and batches recording-binding reads to lower unnecessary CPU and database calls. Database service parameters are unchanged. API contracts, metadata, Postman, public integration Skill and bilingual guides are synchronized.

Adds PostgreSQL + pgvector with WebUI provider selection, protected connection strings, schema, exact/HNSW search and read-only connection testing. Writable-primary reconnection and application takeover reuse shared vectors; inactive members cannot write. Database HA and extension preparation remain operated separately. Empty secrets preserve values, explicit clear and rollback agree, and saved cold settings are published before deployment success so takeover does not revert to the old backend.

## 1.0.0.212

<!-- release-date: 20261212 -->

Fixes clipped HA coordinator selection text. The etcd/Consul selection and provider fields display correctly. Read-only connection checks use the configured datacenter and credentials to read the business group scope, without requiring media settings first. Passing proves connectivity and read access; runtime write and lease/session permissions still require validation.

Improves standby authentication protection, primary read timeouts, lease renewal, shared desired VIP settings and continuous readiness checks for external vector storage. Execution remains bounded by the confirmed local monotonic deadline; expired ownership or permission denial stops the old executor. Coordinator endpoints and datacenter identity are consistently protected across configuration entry points while HA is running.

Improves takeover recovery of manual streams, recordings, pending cuts and captured upload intents, preserving GB28181 TCP selection. Cuts with available S3 inputs are requeued with their task IDs; unavailable inputs produce an explicit failure and may be resubmitted after recovery. Historical files are not automatically migrated. API companion contracts, Skill and operations guides are synchronized.

## 1.0.0.211

<!-- release-date: 20261212 -->

Adds a System management HA page for local member settings, etcd/Consul credentials, lease and isolation parameters, role and serving readiness. Supports read-only connection checks and independent standby overlay export without secrets. Peer installation and LVS remain deployment responsibilities.

Saving uses a configuration fingerprint, backup and atomic file replacement. Empty secrets retain their values; clearing is explicit. HA runtime settings remain fixed until a controlled restart. An active member cannot disable HA or change group identity on its own; standby business API protection remains in place. API contracts, metadata, Postman, public integration Skill and bilingual documentation are synchronized.

211 operations documentation: [HA fields/member preparation](https://github.com/chatop2020/AKStream.Next/wiki/en-US--deployment--ha-database-writer), [application/media ports and VIP](https://github.com/chatop2020/AKStream.Next/wiki/en-US--deployment--ha-network), and [187–211 workflow navigation](https://github.com/chatop2020/AKStream.Next/wiki/en-US--start--recent-updates).

## 1.0.0.210

<!-- release-date: 20261212 -->

Fixes repeated GB28181 live requests opening another RTP receiver and INVITE for an already published stream, causing a stream-exists error and a temporary offline projection. Concurrent starts reuse the pending session. Online reuse checks the actual media publication and preserves the SIP dialog and recording. Responses add reused; an expired historical INVITE command may be null. Active transport changes still require stopping the original session first.

Fixes concurrent Catalog and RecordInfo packets overwriting earlier aggregation results and timing out despite complete device responses. Packets merge in order, and late partial results cannot revive a terminal command.

Agents report their running version and environment on reconnect, replacing stale enrollment metadata after upgrades. User deletion releases role bindings; roles left only on historically deleted users can be removed. Protocol diagnostics use the managed media service terminology.

From 210, cut requests may use a stable channelId and time range without repeating a legacy stream/mainId. When both are supplied, channelId remains authoritative.

API contracts, metadata, Postman, public integration Skill and bilingual documentation are synchronized.

## 1.0.0.209

<!-- release-date: 20261212 -->

Adds automatic application failover with one primary and multiple standbys, disabled by default. External etcd or Consul provides coordination independently of the shared business database. No database HA tables, triggers or engine-specific election are required. Standbys do not start business workers or enter login and business write paths. A member stops execution after losing ownership; takeover requires isolation of the previous executor, and a returning member does not preempt a healthy primary.

Takeover restores the stable media identity, manual and automatic streams and recordings, and applied AI rules with resource mapping. Historical recordings retain their original ownership. Archived S3 recordings remain available across members for playback, download and deletion; unarchived originals can resume processing when their source member returns. Readiness returns200 only after core dependencies and configured models are ready. Reconnection and limited loss of an unarchived tail are possible.

Includes member configuration templates, service isolation and an offline preparation command. Operators deploy LVS/VIP separately. Keep HA disabled until production coordination is configured. API contracts, metadata, Postman, public integration Skill and bilingual documentation are synchronized.

## 1.0.0.208

<!-- release-date: 20261212 -->

Add shared-database single-writer protection, disabled by default. Standby instances do not start business workers or enter login/business API mutation paths while the primary is healthy. Expired ownership, stale results and raw SQL writes are protected as well. This stage supports MySQL/MariaDB, requires a controlled restart for configuration changes, and exposes minimal HA status probes.

Database protection is not complete media failover. Channel, protocol and media recovery still require integration and acceptance; the HA ready probe remains 503. Do not treat these probes as proof that an existing deployment supports automatic LVS failover.

API contracts, metadata, Postman, the public integration Skill and bilingual documentation are synchronized with this version.

## 1.0.0.207

<!-- release-date: 20261212 -->

Fix repeated recording interruptions caused by remote-storage caches reaching the local total budget. Reclaim verified disposable caches early to leave working space for new segments, and reclaim before deciding to pause recording. The configured hard limit stays unchanged. Unique originals, active readers and explicitly retained copies remain protected; remote failures still preserve originals and pause recording when the actual limit is exceeded.

API contracts, metadata, Postman, the public integration Skill and bilingual documentation are synchronized with this version.

## 1.0.0.206

<!-- release-date: 20261211 -->

Remove the duplicate global image/text device selector. Each model follows its compute policy; old global backend, GPU and core pins no longer block rule application or override execution. Device changes trigger backend reselection and automatic dependency preparation follows policy resources. Runtime retains actual backend reporting and omits empty backend placeholders.

API contracts, metadata, Postman, the public integration Skill and bilingual documentation are synchronized.

## 1.0.0.205

<!-- release-date: 20261211 -->

Search rules independently select image/text models. Different models use separate runtime contexts and vector spaces under the global compute scheduler; overlapping rules for the same model reuse the highest target. Add query-model selection, per-model runtime status and model-specific manual recovery without replacing rule models with the service default.

Live inference reads fresh Broker frames independently of recording state. Online sources continue during recording pauses without accumulating unbindable vectors. Recording resumes association of new frames; reading files remains explicit manual recovery. Storage budgets and recording pauses remain independent. Add model-load memory checks, failure backoff and policy-constrained backend fallback.

API contracts, metadata, Postman, the public integration Skill and bilingual documentation are synchronized.

## 1.0.0.204

<!-- release-date: 20261211 -->

Fix missed upload intent at a storage-switch boundary, omitted legacy local indexes, oversized migration candidate lists, premature cleanup of shared originals, and missing requeue after restoring recordings with pending uploads. New recordings receive upload priority while historical work retains progress; paused batches no longer hide ready work.

Add an explicitly enabled local recording budget covering originals, unindexed media, cache, staging, and reservations. Verified disposable copies may be reclaimed; otherwise new recording/staging pauses while local-original uploads continue. Existing cache limits keep their meaning. Verified local copies can be listed and released without deleting the remote primary.

Full index scans process all candidates in bounded batches and exclude private maintenance directories. Manual migration can discover local history first. Retention and DeleteOldestFile/StopRecord continue using original recording time and plan policy rather than upload time.

Rule-managed AI settings hide duplicate sampling/device-core/legacy-rate inputs and remove the old active-source count cutoff while retaining bounded global resource arbitration. API contracts, metadata, Postman, public integration Skill, and documentation are synchronized.

## 1.0.0.203

<!-- release-date: 20261210 -->

Move periodic AI sampling admission, pipeline timing, and capacity-window diagnostics to Debug. Detailed diagnostic text is generated only when Debug is enabled, while timing windows continue to reset regularly. Normal Info logs no longer include these performance details.

API contracts, metadata, Postman, the public integration Skill, and documentation versions are synchronized.

## 1.0.0.202

<!-- release-date: 20261210 -->

Fix a runtime type-loading compatibility issue in distributed storage components affecting S3 uploads, remote reads, and migrations. Release verification now checks all managed types. Component-loading failures instruct operators to repair or update the program rather than blaming remote connectivity; full exceptions are recorded in management logs.

Local recordings and indexes remain protected until transfer, complete readback validation, and index publication finish. API contracts, metadata, Postman, public integration Skill, and documentation versions are synchronized.

## 1.0.0.201

<!-- release-date: 20261210 -->

Correct sampling timer drift by preserving its time base and skipping missed slots. Planner overhead no longer adds another delay to each interval. Automatic mode uses admitted per-source rates and hardware concurrency without an additional aggregate-target wait.

Single admission, durable staging batches, current-picture capture, zero allocation to offline sources, and buffer backpressure remain enforced. API contracts, documentation, metadata, Postman, and public integration Skill versions are synchronized.

## 1.0.0.200

<!-- release-date: 20261210 -->

Remove duplicate per-source pacing inside device leases. Producers control new sampling using measured capacity, while leases arbitrate hardware concurrency and isolation. Intentional rate waits no longer feed back as slower processing and trigger further throttling. Closed-loop regression validates stable capacity and recovery after capacity increases.

Durable staging batches, current-picture capture, zero allocation to offline sources, association-buffer backpressure, and target/admitted/actual reporting remain in place. API contracts, documentation, metadata, Postman, and public integration Skill versions are synchronized.

## 1.0.0.199

<!-- release-date: 20261210 -->

Coalesce concurrent live-vector staging into bounded durable batches. Callers report success only after database persistence completes, reducing per-frame commit waits on slow system storage without weakening database durability. Brief source-state changes retain learned capacity instead of restarting at an inflated target.

Bounded preparation and persistence overlap more work while actual device concurrency remains globally arbitrated, and queued requests capture current pictures only after admission. Targets, admitted/actual rates, and association-buffer pause/resume remain distinct. API contracts, metadata, documentation, Postman, and public integration Skill versions are synchronized.

## 1.0.0.198

<!-- release-date: 20261210 -->

Dynamic admission now also uses recent completed throughput, correcting end-to-end capacity estimates that could be too high when based only on parallel slots and individual request duration. Small upward probes allow recovery as resources become available. Configured targets remain unchanged, captures use current pictures, and completed vectors stay subject to recording-closure windows and buffer limits.

This retains the target/admitted/actual runtime fields and association-backpressure pause/resume behavior in 197. API contracts, documentation, metadata, Postman, and public integration Skill versions are synchronized.

## 1.0.0.197

<!-- release-date: 20261210 -->

Feed measured processing capacity back into node-wide AI source admission and pace new work accordingly, retaining configured targets. Sampling rises as capacity recovers. Recording-association buffers pause new sampling when their controlled waiting window is exceeded and resume after draining.

Rule lists and recording-search runtime now distinguish configured targets, currently admitted FPS, and actual throughput. Search rules for the same channel and model share an index and use the higher target. Pending association counts represent completed vectors, usually waiting for recording closure, rather than images awaiting inference. API contracts, metadata, Postman, documentation, and public integration Skill versions are synchronized.

## 1.0.0.196

<!-- release-date: 20261210 -->

Optimize the recording lookup index used after segments close, reducing scans of older recordings as history grows. Together with the bounded vector batches and capacity reservations in 195, this improves association of high-rate live samples with playable recordings. Existing files are not automatically migrated or rebuilt.

Node-wide AI balancing, zero allocation to offline sources, parallel sampling, and fresh-frame deduplication remain in place. Program, API, documentation, Postman, and public integration Skill versions are synchronized.

## 1.0.0.195

<!-- release-date: 20261210 -->

Reduce repeated capacity-query overhead during high-rate live sampling and commit pending recording vectors in bounded batches. Full pages continue promptly to reduce search availability delays after recording segments close. Capacity protection, idempotent retry, and validation and cleanup after recording deletion or rule-scope changes remain enforced.

This release retains the online-source scheduling and parallel sampling introduced in 194: offline sources do not reserve compute, and active AI workloads share node resources dynamically. Program, API contract, documentation, Postman, and public integration Skill versions are synchronized.

## 1.0.0.194

<!-- release-date: 20261210 -->

AI policies now balance automatically by default. Only online, executable sources participate in demand and fair scheduling. Offline sources, stopped recordings and unavailable dependencies leave the allocation; eligible sources rejoin automatically. Targets, priorities and weights guide balancing under load. Automatic mode does not apply older fixed 1-FPS or single-concurrency limits; manual mode retains explicit ceilings.

Live indexing supports bounded work across available cores, samples new pictures and rejects duplicate frames before inference. Reconnection preserves frame-identity separation. Runtime distinguishes targets, actual completion rates, automatic scheduling and manual ceilings. Source FPS, models and media processing still bound throughput. Contract, Postman, documentation and the public Skill are synchronized.

## 1.0.0.193

<!-- release-date: 20261210 -->

Remove unused duplicate recording-search policies, retaining the referenced policy or the one with configured resources. Reading configuration leaves active revisions unchanged; saving removes redundant entries. Explicit references from active or disabled rules, resource settings and target frame rates remain. The UI no longer labels a duplicate as a historical import. Browser configuration and server responses follow the same rule.

Application, contract, Postman, documentation and the public integration Skill are synchronized to this version.

## 1.0.0.192

<!-- release-date: 20261210 -->

Allow independent target FPS for recording-search rules instead of a read-only shared value. Saved rules change execution only after application. Search and video analysis use adaptive sampling feedback from shared node resource waiting, processing cost and memory pressure, recovering when capacity returns without rewriting targets or recording/playback FPS.

Runtime separates target, effective and recent actual completion rates, and distinguishes policy ceilings from resource pressure. Overlapping search channels reuse the highest target without deleting old vectors. Classify policy purpose by capabilities, disambiguate duplicate names and preserve IDs/references when renaming or planning resources. Keep standby-policy checks separate from active allocations.

Contracts, metadata, Postman, bilingual guides and the integration Skill align with this version. Simulated capacity tests and automated regression do not replace new full-load hardware acceptance or prove a production deployment.

## 1.0.0.191

<!-- release-date: 20261210 -->

Add local/S3 recording targets, including MinIO and RustFS compatibility. Record locally, upload, verify remote content by readback, then publish the primary index. Cache options include age/space retention, immediate cleanup after verified publication, and keeping local copies. Default-target changes never migrate history; explicit migration jobs expose durable per-file progress, pause, resume, cancel and retry.

Playback, Range downloads, clipping, RTC track/composite/full exports, archive ZIPs, intelligent search and recording retention resolve unified storage locations. Legacy controller/Keeper endpoints return 410 with v2 methods and replacements. Complete availability, empty-directory cleanup, department-query and manual RTP receiver routes; retire static clipping-output access. Contracts, metadata, Postman and the integration Skill align with this version.

Include Linux upgrade stop ordering (Agent before main) and AI exclusive/borrowed resource handoff that waits for old leases. S3 support does not imply that leader election, VIP movement or split-brain protection is implemented. Hardware and production acceptance remain separate from automated checks.

## 1.0.0.190

<!-- release-date: 20261209 -->

Fix saving a correctly bound rule when another rule in an older browser configuration still uses example or legacy text sources. Those local configurations remain available under rules awaiting actual source binding; they are not submitted or executed and no longer block valid rules.

A pending local replacement preserves any existing server binding with the same ID. Users can rebind or remove the local configuration on the corresponding capability page. Save/apply notices distinguish pending local work from submitted rules. The server still rejects example/text sources and now identifies the affected rule by name and ID. Contracts, metadata, documentation, and the integration Skill are synchronized to 1.0.0.190.

## 1.0.0.189

<!-- release-date: 20261209 -->

AI rule creation now works on ordinary intranet HTTP origins by using the existing browser-compatible identifier helper. Rules can be saved to the server, with explicit unsaved, saved/pending, and applied states instead of draft terminology.

Recording-search participation moves into AI rules. Existing participation is presented without changing runtime state; saving is separate from applying. Enabled sources are combined, and participation projection, configuration revisions, and application events commit atomically. Channel APIs no longer change the participation flag. Disable, overlap, rollback, and permission-failure protections are retained.

System parameter, resource-allocation, and preview labels use explicit configuration states. Training and continuous video output remain limited where implementation is unfinished. Contracts, metadata, Postman, integration Skill, and bilingual documentation align at 1.0.0.189.

## 1.0.0.188

<!-- release-date: 20261209 -->

Page banners remain visible while legacy cluster scope selectors, cross-instance log filters, remote Agent enrollment, and redundant media pickers are removed. Management, monitoring, setup, AI, and RTC creation use the current instance's managed service.

Legacy API validation now rejects unknown media IDs with 404, invalid/foreign scopes and command actors with 400, and ownership conflicts with 409. Media connection failures/timeouts return 502/504. Existing identity fields and API paths remain compatible.

API contracts, metadata, Postman, integration Skill, and bilingual documentation align at 1.0.0.188. Automated regression does not replace external-device or hardware acceptance.

## 1.0.0.187

<!-- release-date: 20261209 -->

Each AKStream.Next instance now manages one MediaServer in its own deployment. The installer retains control and media roles. Independent remote ZLM attachment and multi-service configuration dispatch are unsupported. Media selectors show the current binding, and unknown IDs never fall back to the default service.

Legacy single-node configurations retain their media identity, channels, and recording references. Multi-node configurations fail with migration guidance instead of silently choosing a node or deleting history. Registration, media commands, and hooks are limited to the local binding; historical external media entries are excluded from runtime scheduling.

Program version, API contracts, metadata, Postman, integration Skill, and bilingual documentation are aligned at 1.0.0.187. S3 storage, leader election, and VIP failover remain future work; this change does not provide automatic failover.

## 1.0.0.186

<!-- release-date: 20261209 -->

This release combines recording stability fixes with the completed first stage of AI/YOLO integration, preserving the 185 low-space cleanup, physical disk recheck and recording recovery behavior. The AI interface connects to server-side configuration, model and execution APIs. Unfinished training, continuous media output and related capabilities remain explicitly blocked from activation.

Fix interrupted local recording deletion leaving completion state unwritten after the file has already been removed, which can retain stale deletion reservations and block recording recovery. Finalization uses an independent bounded token. The owning node reconciles stale local reservations without node commands: missing files are finalized, while files still present are retained and made retryable. Disk identity, managed-root, node ownership, RTC archive and active-task protections remain in force.

Add server-side AI configuration drafts, revision checks, application, history and rollback, together with execution-node resource discovery, model-weight import and device-specific probes. File installation, runtime visibility, successful probes and actual rule execution are reported separately. Offline streams keep their bindings; selecting a rule does not start a source stream.

Connect local native model execution, structured results and alert Webhooks to the existing signing, retry and delivery-history flow. Each concrete weight and backend requires target-device validation; CPU tests do not validate other accelerators. Recording-search rule bridging, training/conversion and continuous audio/video overlay with hardware encoding remain in development. Readiness checks block unfinished outputs, and existing recording-search settings remain available.

Synchronize the application, API contract, metadata, Postman assets, public integration Skill and supporting documentation to 1.0.0.186. API paths remain under `/api/v2`. Install this release on a node before using the new APIs.

## 1.0.0.185

<!-- release-date: 20261209 -->

Fix a recording scheduler issue that skipped old-file cleanup when a recording disk crossed its safety watermark, leaving recording stopped indefinitely. Enabled plans using `DeleteOldestFile` continue cleaning recordings beyond retention or channel storage limits. Under low-space pressure, they also reclaim the channel's oldest completed recordings, including files still within the retention window. `StopRecord` continues to stop recording without automatic deletion.

The plan's minimum free GB, global minimum free bytes, and global free-space percentage apply together; the stricter requirement wins. Reclamation runs in bounded batches with a small recovery reserve. Queued deletion does not count as released physical space: recording resumes only after an actual disk check on the owning node confirms recovery. Missing, read-only, or identity-mismatched disks remain protected from automatic deletion, and cleanup stays within managed roots and the owning channel.

The AI capabilities page organizes configuration and previews by module while preserving existing recording-search settings. New rules, training, and output settings remain configuration drafts and do not indicate that new model execution, training, or media-output capabilities are available.

The application, API contract, metadata, Postman assets, public integration Skill, and bilingual documentation are synchronized to 1.0.0.185. API paths remain under `/api/v2`.

## 1.0.0.184

<!-- release-date: 20261204 -->

Add per-media-node RTC network entries with independent client-visible UDP/TCP media and ICE/TURN addresses and ports. Internal port 8000 and external mapped port 18000 can coexist. Publication, subscription and compatibility endpoints apply the same policy. Saved changes affect new negotiations; established connections keep their current path. Configure the actual listeners, forwarding and firewall separately.

Web, Android, iOS and UniApp WebRTC paths preserve all internal/external candidates and mapped ports for the WebRTC ICE engine to check and select. Auto retains all candidates. Explicit UDP/TCP modes retain their client-to-TURN transport semantics and require an available matching relay service.

The WeChat Mini Program has separate RTMP/HTTP-FLV network entries: configure the HTTPS API entry, RTMP publishing root and HTTP-FLV playback root. The SDK matches its actual API entry; use networkEndpoint to select a name when multiple profiles share one origin. This path does not use ICE. Update the SDK bundled with the Mini Program or UniApp Mini Program to use this feature.

License details now list effective capability names, handle legacy server codes and unknown extensions, distinguish trial capabilities, and avoid presenting stale grants after a failed refresh. Synchronize the product, API contract, metadata, Postman, public integration Skill and bilingual documentation to 1.0.0.184; API paths remain under `/api/v2`.

## 1.0.0.183

<!-- release-date: 20261203 -->

Add website update checks for stable releases, matching the installed OS, CPU architecture and native/Docker deployment. Administrators can review release notes, platform coverage and package size, defer reminders for 24 hours, ignore a version or restore reminders. Checks do not install software. Deploy the matching website update to provide the release-query endpoint.

Support background server downloads, progress, cancellation and integrity checks. Choose download and validation only, or enter `UPGRADE` to authorize installation after download. Valid packages reuse the existing backup, installation, health-check and recovery flow. Network or validation failures do not start installation; local package upload and CLI upgrades remain available.

Add a Device map main-menu tab with search, pagination and GB28181 device selection. Read latest positions in one batch every second and show device time, receive time and offline/stale status. Preserve the map viewport; stop polling while paused, hidden or unmounted. Actual location changes depend on device reports. Reuse existing AMap configuration and retain the device list when a key or network is unavailable.

Open live device video within the map and switch active channels using existing playback permissions and authentication. Closing a viewer does not stop shared streams or recording. Synchronize the product version, API contract, metadata, Postman, public integration Skill and bilingual documentation to 1.0.0.183; API paths remain under `/api/v2`.

## 1.0.0.182

<!-- release-date: 20261121 -->

Fresh Docker deployments now open the ten-step web setup wizard. Use the setup code to configure the database, modules, mapped ports, storage and administrator; final confirmation restarts the container into business mode. New configurations no longer bypass setup as legacy installations, and the installer no longer instructs users to sign in with an account that has not been created.

Create the application database only after final confirmation. The bundled application account receives privileges for its selected database without access to the mysql system database. Preserve Compose listeners and RTP/TURN ranges, keep internal HTTP, configure HTTPS on the host or an external gateway, persist runtime data in volumes and let NodeAgent connect after setup completes.

Add the Docker host `init-admin` recovery command for older deployments, including 181, that have no users. Read the password without echo and submit it through container loopback. Preserve databases and the installation lock, keep remote bootstrap disabled and refuse initialization when users already exist.

Fix a GB28181 gateway initialization error while retaining event handling and media-client dependencies. Continue including the PostgreSQL first-run fix, WeChat Mini Program SDK/Demo and RTC UDP/TCP support. Synchronize the product, API contract, metadata, Postman, public integration Skill and bilingual documentation to 1.0.0.182; API paths remain under `/api/v2`.

## 1.0.0.181

<!-- release-date: 20261119 -->

Fix an incompatible binary-column declaration during PostgreSQL first-run schema initialization that caused `42704: type "blob" does not exist`, preventing complete table initialization and the installation completion lock. Use provider-native large binary storage while preserving MySQL/SQLite compatibility and sufficient capacity instead of falling back to a short default binary column.

Document why an installation retry can report an existing database: database creation may have succeeded before schema initialization failed. A successful connection probe does not establish completed installation. Existing databases still require explicit recreation consent and are not automatically cleared or silently reused by this fix.

For a failed fresh installation, update to the repaired version before validating with a new empty database name. Explicitly recreate the original name only after confirming that it belongs solely to the failed installation, contains no business data and is backed up as needed. Existing business deployments should follow the normal backup/upgrade workflow, not first-run database recreation.

Continue including the 1.0.0.180 WeChat Mini Program SDK/Demo improvements and existing RTC UDP/TCP integration capabilities. Synchronize the product, API contract, metadata, Postman, public integration Skill and bilingual documentation to 1.0.0.181. API paths remain under `/api/v2`, with existing interfaces and authentication compatible.

## 1.0.0.180

<!-- release-date: 20261112 -->

### WeChat Mini Program SDK and Demo

Improve admission, waiting-room, signaling and media failure handling. Failed initialization after admission releases its publication and participant session; a failed publication stop no longer skips the leave request. Returning to the foreground while waiting does not request media early. Admission denial stops the local session and polling, while late responses and historical control events cannot replace current session state.

Reconnect when signaling reports an error without closing, and forward native publishing/playback state and errors. Users can explicitly retry interrupted playback with renewed URLs; stale component callbacks do not change current media state. The Demo protects newly issued host tickets, clears tickets when the server or room changes, removes consumed tickets promptly and suppresses updates after page disposal.

Add TypeScript declarations and complete method/event references for the Mini Program SDK. Update the UniApp WeChat adapter and matching Demo.

### RTC transports and integration documentation

Continue delivering automatic, UDP relay and TCP relay selection for Web/H5, Android, iOS and UniApp. Explicit modes require the corresponding TURN URL without silently selecting another transport or a direct connection. TCP relaying describes the client-to-TURN leg, not TCP across every network segment.

Add Chinese and English WeChat integration and API guides covering AppID/component eligibility, domains, privacy/device permissions, business-backend admission tickets, receive-only and publishing flows, native callbacks, lifecycle, chat/files, whiteboard, host actions, recording and troubleshooting. Synchronize the public integration Skill, API contracts, metadata and Postman to 1.0.0.180. API paths remain under `/api/v2`.

### Compatibility and acceptance boundaries

The Mini Program uses RTMP combined publishing and HTTP-FLV playback rather than browser WebRTC transport selection; unsupported UDP/TCP options fail explicitly. Mini Program regression tests use a mocked WeChat runtime. Eligible AppIDs, native components, physical devices, cross-platform codecs, long sessions and weak networks still need project-specific acceptance. Automated SDK tests do not establish complete device-media acceptance.

## 1.0.0.179

<!-- release-date: 20261111 -->

Allow recording directories on the Linux system root filesystem, such as `/recordings` or `/home/gb/disk`. Initial installation and storage settings no longer reject an ordinary directory solely because its owning mount point is `/`, and no extra system-volume confirmation is required.

Retain checks against the originally bound mount point, filesystem UUID, and hidden volume marker. If a bound recording disk disappears and its directory falls back to eMMC or another system filesystem, recording and related deletion operations remain blocked. The fallback directory is never automatically rebound as the original disk; reconnecting the original disk restores identity validation.

Installation preflight now checks disk identity early. New directories can still be created during final application, and installation retries inspect existing bindings with the final node identity. Read-only filesystems, duplicate physical filesystems, and mismatched identities remain blocking conditions. Update setup/storage guidance and the API and integration documentation.

## 1.0.0.178

<!-- release-date: 20261111 -->

Fix concurrent ownership of identical SSRCs on the shared GB28181 ingress and reject invalid or zero SSRCs. Media events are checked against the virtual host and receiver session so stale callbacks and queued closes cannot directly advance a later session with the same stream name. Existing dynamic RTP allocation and MediaServer versions remain supported.

Live and playback stops confirm both device termination and local receiver closure. Failed or timed-out BYE commands retain the pending cleanup state and receive bounded retries; a new invitation waits for the original stop to complete. BYE/INFO responses are correlated with their SIP transactions so normal stops and playback controls can complete.

Physical recording deletion verifies the owning disk identity. Unreadable or unverified storage retains its index and reports a failed deletion; obsolete queued commands cannot delete restored files or files claimed by a newer request. Remote scans execute on the file owner and root matching respects directory boundaries. Missing indexes remain available for recovery and unindexed files are imported. API contracts, metadata, Postman, integration Skill, and bilingual documentation are synchronized.

## 1.0.0.177

<!-- release-date: 20261110 -->

Fix GB28181 device playback rejection, timeout, stopping and terminal-state reconciliation changing the same channel's live-source state. Playback sessions retain an independent lifecycle. Internal periodic-snapshot reads validate the actual media stream and media node while retaining channel enablement, snapshot settings and resource binding checks, preventing a stale channel projection from rejecting media that is still online.

While waiting for playback media, check the INVITE command result as well. SIP 486 Busy here promptly advises ending live preview or another device playback first; device-recording exports also report session occupancy explicitly. Program, API contracts, metadata, Postman, the integration Skill and bilingual documentation are updated together.

## 1.0.0.176

<!-- release-date: 20261110 -->

Fix periodic snapshots that were generated but could not be read in the page. The frontend uses the exact image URL returned by the API, avoiding precision loss when large integer versions pass through JavaScript Number. Replaced slots refresh while retaining successful images; one failed image no longer blocks the others. Permission failures, HTTP errors and non-image responses have separate messages.

Unified signal queries accept both hyphenated command IDs and compact SIP Call-IDs. Recording-query diagnosis distinguishes missing protocol replies from a successful SIP response without a RecordInfo business result, and shows the relevant identifiers. Successful commands no longer appear to be processing. The query page distinguishes no reply, an empty list and missing playback metadata, and ends client waiting when network requests remain unanswered. API contracts, metadata, Postman, the integration Skill and bilingual documentation are updated together.

## 1.0.0.175

<!-- release-date: 20261110 -->

Recording Center and asset recording pages add a GB28181 device-recordings tab with time/type queries, timeline positioning, playback, pause/resume, speed control and sequential playback. Downloads and range exports use independent background transfers to produce platform files. The device tab does not include AI search or deletion/restoration of original device recordings. Playback controls and media compatibility still require acceptance on each target device model.

Improve periodic snapshot failure log levels, categories and device/stream identifiers. Add redacted diagnostic codes, failure stages, elapsed time and exit codes, with rate-limited logging for repeated failures. Adjust first-frame probing and snapshot timeout budgets while preserving successful images after failures. API contracts, metadata, Postman, the integration Skill and bilingual usage documentation are updated together.

## 1.0.0.174

<!-- release-date: 20261106 -->

Recording callbacks now use the actual file length verified by the owning node, preventing erroneous sizes reported during disk failures from driving old-recording cleanup. Files awaiting verification remain `PendingVerification` and are checked in bounded batches by their owning node. They do not contribute to capacity cleanup until confirmed. Recording Center adds a pending-verification list.

Automatic cleanup checks indexed totals against physical storage capacity. Implausible totals or unknown capacity suspend cleanup and retain files for scan correction. Invalid duration and timestamp values no longer cause numeric overflow during indexing. Repeated callbacks preserve soft deletion and pending deletion states. Program, API contracts, the Skill, and bilingual documentation are updated together.

## 1.0.0.173

<!-- release-date: 20261031 -->

Manual recording starts now prioritize an explicit `maxSecond`. When omitted, use the current channel's recording segment setting before falling back to the system default. Zero or negative values return a parameter error.

If the stream is already recording or a recording start/stop command is still pending, the start endpoint returns HTTP 409 (`recording_already_active`) and asks the frontend to stop recording, wait for completion, and then submit a new request. Existing recording parameters are no longer silently reused. Scheduled recording checks remain idempotent. Program, API contracts, the Skill, and bilingual documentation are updated together.

## 1.0.0.172

<!-- release-date: 20261030 -->

Optimize duration validation after recording clips are merged. Read the MP4 container duration first to avoid unnecessary stream analysis, falling back to the original probe when no valid duration is available. Both attempts share the configured timeout budget. Stop the probe process on timeout or task cancellation while retaining validation of actual duration against expected duration.

The API documentation version now follows the program version automatically. Public integration contracts, the Skill, and companion documentation use the current version. API routes continue to use `/api/v2`.

## 1.0.0.171

<!-- release-date: 20261029 -->

Recording file queries and third-party recording queries support explicitly requesting larger pages. Without an override, the existing default of 50 records and maximum of 200 records per page still apply. Invalid sizes or pagination offsets outside the supported range return parameter errors. Filtering, sorting, access permissions, and response fields remain unchanged. Upgrade the server to use this capability.

## 1.0.0.170

<!-- release-date: 20261028 -->

Recording file queries and third-party recording queries now accept `sort` for ascending or descending ordering by public fields such as start/end time, file name, size, duration, and state, including multiple fields with independent directions. Sorting applies to all matching records before pagination. Nulls sort last, unique file IDs resolve ties, and invalid or duplicate sort fields return explicit parameter errors.

Omitting the parameter preserves the default index creation time descending order. Bilingual usage guidance, OpenAPI, and the integration Skill are updated. Upgrade the server to use this capability.

## 1.0.0.169

<!-- release-date: 20261006 -->

Release bundles use the same bilingual articles and images as the website and exclude ZLM patches and helper files used only for source builds. Fix Windows offline tool directory cleanup and dependency preparation. Build nodes use pinned dependencies supplied by the macOS release host.

Extend release protection and authorization checks for periodic snapshots, recording search and licensed features, with notices for prolonged verification failures. Search interfaces, public data properties, model inference and image preprocessing contracts remain compatible, without network checks in inference loops.

## 1.0.0.168

<!-- release-date: 20261004 -->

MediaServer bundles always include FrameBroker, Qdrant and the base image/text runtime, regardless of hidden legacy frontend options. Publishing validates broker platform, frame protocol, binary and dependency hashes. Model weights and large GPU runtimes remain separate downloads.

Live recording search rotates the pending binding queue at the existing limit of 100 samples every five seconds, preventing unmatchable older samples from blocking newer samples. Runtime cards show hardware metrics above inference activity, waiting requests, pending recording bindings and actual throughput. Successful image and text requests are counted separately using the existing ten-second refresh, without additional sampling or model calls. CPU, GPU and partially reported hardware use an independent business statistics section with all five metrics visible. Samples with ambiguous historical recording intervals remain unbound.

## 1.0.0.167

<!-- release-date: 20261004 -->

Show model, backend, filename and size during dependency downloads. Export recording plans with assets and explicitly choose whether to restore recording configuration on import.

## 1.0.0.166

<!-- release-date: 20261004 -->

Improve asset transfer and R2 configuration layouts. Add multi-file ZIP drag-and-drop, sequential uploads and per-file progress. Expose dependency download controls and offline instructions. Keep Linux upgrade transactions on the installation filesystem to avoid filling the system disk with previous backups.

## 1.0.0.165

<!-- release-date: 20261003 -->

### Managed assets and cross-platform rebuild

Runtime dependencies and original models are versioned under Assets. artifacts contains disposable generated output. Adds model guidance, credential-preserving device asset import/export and factory search configuration (disabled by default). Models and large CUDA/OpenVINO dependencies move to separate downloads at download.softnvr.com; model directories and persistent Docker mounts survive program upgrades. Includes Linux ARM64 for user-managed upgrade testing.

## 1.0.0.164

<!-- release-date: 20261001 -->

- Fixed GB28181 Catalog refresh copying raw `ON/OFF` values into video runtime state, which could falsely gray out snapshots and stop scheduled recording. Catalog availability stays in the protocol inventory; observed media streams determine runtime state.
- Image/text recording search now separates query input, channel/time/similarity filters, and results. Uploaded images have a visible preview, replace and remove controls. Result cards emphasize time and similarity, with source details on demand. A channel's recording tab defaults to that stream and permits changing the search scope.
- The Qdrant storage input displays the current path and uses the existing server directory browser, creation, and permission validation tools. A migration target is checked for emptiness and overlap with the source before configuration is applied.

## 1.0.0.163

<!-- release-date: 20261001 -->

- Periodic snapshots now wake at the next due time; a one-second setting no longer incurs an extra fixed one-second scheduler delay, and the page polls every second at that setting. Visible changes still depend on the camera's keyframe interval.
- The local ZLM frame pipe accepts up to two persistent Broker connections so snapshots and live indexing can fetch concurrently. The Broker reuses decoded output for the same GOP and can supply RN50's 224×224 RGB input directly without a JPEG round trip.
- Recording search settings now include default minimum similarity, top N, and the managed Qdrant data directory. Runtime status reports measured encoding rate and compact NPU, RGA, and available RKMPP driver metrics; utilization is not inferred when a driver does not expose it.

## 1.0.0.162

<!-- release-date: 20260930 -->

- CPU and RK3588 NPU encoding now run in the AKStream.Next .NET process through ONNX Runtime or the RKNN C ABI. Offline packages carry paired RN50 image/text models and the Chinese vocabulary, without a Python/PyTorch worker or the source `.pt` weight. RKNN core selection requires real board warmup; unvalidated CUDA/CoreML packages remain unavailable.
- Recording Center adds a minimum cosine similarity and top-N limit, initially 45% and 5 results. Scores are shown as model similarity, not calibrated recognition probabilities. Third-party search APIs accept the same `minSimilarity` and `maxSegments` parameters.
- The configuration page now shows everyday settings first and hardware/recovery controls on demand. Runtime status identifies CPU versus RK NPU and whether the model runs in the main process.

## 1.0.0.160

<!-- release-date: 20260929 -->

- The channel recording tab now offers image and text search scoped to that channel. A dedicated Recording AI Search entry beneath Recording & Storage exposes the global switch, sampling, compute backend, and resource limits.
- Linux and macOS upgrades from a slim package now retain an already managed MediaServer binary and its `config.ini` when ZLMediaKit is absent from the new package.
- Offline model runtimes and Qdrant now resolve the stable package architecture directory, avoiding false missing-component reports from distribution-specific .NET 7 runtime identifiers.

## 1.0.0.159

- The recording center adds a separately licensed image and text video-search module. Operators can enable it in system settings and select channels with recording configured. Results identify the device, stream, source recording, and hit time; video frames load on demand and playback seeks to the hit. Turning recording off later pauses new encoding while retained recordings remain searchable. Retention deletion or explicit search opt-out removes the corresponding vectors.
- CPU, CUDA, MPS, and RKNN choices now report observed runtime capability. Hardware video decoding and scaling have separate switches and backend choices. RK3588 exposes its three detected NPU cores; RK3568 and other Rockchip SoCs expose only the options supported by the observed driver. Chinese image/text RKNN models remain under validation and fail closed until both encoders pass real inference.
- Optional offline Qdrant and Chinese-model components are verified on the build host and packaged for the target architecture, so enabling the feature does not download dependencies on customer devices. Existing MySQL 5.7+ installations must apply the bundled recording-search migration before upgrading. Pending derived-vector deletion continues even when indexing is disabled or the advanced license expires.

## 1.0.0.158

- The video-meeting service and Web/H5, Android, iOS, and UniApp SDK integration code are now on the main branch, covering admission, media publication and subscription, host controls, chat, and whiteboard collaboration. Use server and client SDK builds from the same delivery; upgrading the server does not upgrade an existing app.
- Meeting recording now supports host or authorized API start and stop, separate original audio and video tracks, post-meeting member playback copies, on-demand full-meeting exports, and a timeline for chat, whiteboard, and meeting events. Archive query, playback, and download use short-lived tickets scoped to the meeting and permitted action. Live capture still copies the original encoding without real-time compositing.
- Previously connected non-RTC channels in the same cluster can join a meeting after host and source-access authorization; removing one does not stop the original channel. Device and codec combinations still require validation in the target environment.
- Periodic snapshot queries now include per-frame view and download URLs and short-lived tickets bound to the channel, current source, and action. Each read rechecks the original credential and playback permission.
- Release-package audits reject RTC verification records, RK3588 factory tools, and device-specific configuration from customer packages while allowing them in the source repository.

## 1.0.0.157

- Channel overview now offers background periodic snapshots, disabled by default, with a 10-second interval and two rotating images. Settings are per channel; switching off or setting either value to zero disables capture.
- Offline channels retain their latest snapshots with timestamps and a grayscale display, while original images remain in color. Reducing retention keeps the newest images; changing sources invalidates old previews.
- Snapshots reuse existing media streams with bounded, short-lived keyframe decoding. Image access and configuration require playback and channel-management permissions respectively.

## 1.0.0.156

- Live playback discards stale buffered media and reconnects when the page returns to the foreground, prioritizing the latest frame; multi-view reconnects are briefly staggered to protect media nodes.
- Recording playback advances by elapsed wall time and playback speed across files, gaps, and end boundaries; recordings paused by the user remain paused.
- All `1.0.0.xxx` notes are consolidated into one bilingual document. Local production packaging now gates on the series document and current-version section, while normal website documentation publishing remains unrestricted.

## 1.0.0.155

- Upgrades on all three platforms preserve every installed ZLMediaKit `config.ini` value, custom key, and custom section while adding new settings.
- Release gates prevent installers that reset Runtime, Deployment, or ZLM configuration from being published.
- Fixed canvas sizing and bottom blank space in container and browser-native video fullscreen while preserving source aspect ratio and camera OSD.

## 1.0.0.154

- Upgrades preserve node addresses, policies, empty values, arrays, and unknown fields in `Deployment.json`, adding only new settings.
- RTC can use an independent external address or follow the target ZLM Candidate/local IPv4; the target MediaServer must be restarted in a maintenance window after synchronization.
- Fixed status disagreement between the resource tree, preview, and program scheduling, and removed fullscreen URL-area layout space.

## 1.0.0.153

- GB28181 and ONVIF PTZ panels appear only after confirmed device capability.
- Added a channel-level PTZ operator switch so control can be disabled even for capable devices.
- Fixed false PTZ detection for fixed cameras and nested GB28181 Catalog capability parsing.

## 1.0.0.152

- Added ZLM configuration scoped by the top Cluster, Node, or MediaServer management context.
- Candidate, local IPv4, protocol outputs, no-reader policies, native settings, and INI synchronization can be managed per target.
- Changes are previewed, confirmed, backed up, and read back; restart-required settings are called out explicitly.

## 1.0.0.151

- GB28181 live and playback SDP uses the channel-selected ZLM address and actual RTP port.
- Loopback or invalid media addresses and unallocated ports are rejected for NAT, VPN, and multi-node deployments.
- Added redacted bidirectional SDP request and response logs to Server and Client signaling stacks.

## 1.0.0.150

- Focused display-wall panes and player fullscreen no longer expose protocol, URL, copy controls, or route footers.
- Added bilingual illustrated program-scheduling guides for scenes, rotation, audio, and sixteen-tile layouts.
- Normal controls return automatically after leaving fullscreen or restoring the grid.

## 1.0.0.149

- Upgrades on all three platforms preserve tuned .NET Runtime/GC values while adding new properties.
- Malformed or ambiguous runtimeconfig files fail before services stop.
- Display-wall controls are hidden by default and layout controls are more compact.

## 1.0.0.148

- Added default-muted master and per-window audio controls that persist through scene rotation.
- Replaced layout choices with six compact SVG previews in an auto-hiding toolbar.
- Video preserves the complete source frame and OSD; differing aspect ratios use symmetric letterboxing.

## 1.0.0.147

- Moved channel and recovery status outside video so camera OSD and native controls remain visible.
- Dense layouts such as sixteen-tile walls automatically use HLS to avoid exhausting browser connection budgets.
- Fixed autoplay misclassification and stale fallback-source reload races.

## 1.0.0.146

- Fixed standalone display-wall sizing, toolbar overlap, and multi-tile layout behavior.
- Added online-camera rotation generation, per-scene source selection, and scene preloading.
- Prevented third-party recording leases from returning unusable `file://` URLs.

## 1.0.0.145

- Fixed license-website administration timestamps appearing eight hours early and standardized display in Asia/Shanghai.
- Restored explicit UTC offsets for `*AtUtc` fields while accepting legacy offset-less timestamps.
- No database schema or historical data changes.

## 1.0.0.144

- Fixed documentation ZIP uploads when OpenResty/WAF replaces raw binary chunks with an HTTP 200 block page.
- Chunks now use small multipart files with legacy compatibility, and invalid gateway responses identify the failed phase, status, and content type.

## 1.0.0.143

- Fixed macOS ARM64 protection type-name collisions and added retries for transient Windows SSH readiness timeouts.
- Documentation ZIP uploads now resume in chunks and recover final results; the tree opens expanded and release cards prioritize the real failure cause.

## 1.0.0.142

- Recording and clip queries no longer expose physical paths, `file:///`, raw protocol data, or internal command IDs and instead return protected HTTP actions.
- GB28181 recording results include a Playback INVITE template; once online, `sessionId` can be used to request a short playback lease.

## 1.0.0.141

- Fixed playback 409 errors when media Candidate, BaseUrl, or HTTP port fields are missing.
- Origins now fall back through runtime data, ZLM configuration, and the current reachable host; guidance clarifies that lease creation requires an authenticated JSON POST.

## 1.0.0.140

- Fixed HTTP-FLV, HTTP-fMP4, and HLS ticket rejection, loopback URLs, and renewal timing.
- API Tokens now expose editable permissions, IP allowlists, and expiry, with corrected table alignment.

## 1.0.0.139

- Linux and macOS managers fall back to the `dotnet` command on PATH when apphost cannot discover a non-standard .NET runtime.
- Page and CLI version probes share the same dual-path strategy, stopping only when both paths fail and retaining diagnostics from both attempts.

## 1.0.0.138

- Added server-side API token integration for live video, recordings, clip/merge, deletion, device control, and RTC.
- Added renewable playback sessions that keep the player URL unchanged while the backend renews access.
