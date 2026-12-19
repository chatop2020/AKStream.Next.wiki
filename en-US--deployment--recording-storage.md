# Switch recording storage and migrate existing files

File upload and verification appears on the main recording storage page. Expand it for the latest 200 automatic transfers. Historical migration and maintenance at the bottom contains local copies, migration jobs and the latest 200 manual transfers. Collapsing a list leaves background tasks running. Connection tests show a green success or red failure with the target name.


Select local disks or S3-compatible targets such as MinIO and RustFS. Changing the default affects newly produced recordings only. Existing files keep their original location until you explicitly create a migration. MediaServer always seals recordings on a managed local disk before upload; an S3 URL is not a recording root directory.

Each recording segment keeps the default target in effect when it started. A segment already recording during a switch finishes against its original target; the next segment uses the new target. Historical files discovered by scanning still require manual migration.

## Check each file upload

Open **System management → Recording storage → File upload and verification**. The latest 200 transfers appear in descending update order. Search by stream ID, channel, file name or destination, or filter by outcome. Expand a row to see the transfer ID, queue time, attempts and byte counters.

- **Source** identifies the application, stream and channel. A merged output shows its source identifier separately. Sizes use KB, MB and GB with 1024 units per step.
- **Generated** means the end of the recording segment or completion of the merge. **Uploaded** means remote verification and index publication have succeeded. For historical jobs the successful finish time can be used instead. A dash means no time is available. Local restores show their own completion time.
- A transfer at 100% can still be awaiting verification. Pending cleanup means the new copy is verified and the old copy still needs attention. Check the error and retry schedule for a failure. Authorized users can retry that file after checking connectivity, capacity and permissions.

### An upload stays at 0 KB after HA failover

1. Open the transfer details on the primary. Search by file, stream or member name. The origin created the recording. The executor performs the current transfer. These can differ after a switchover.
2. If the source cannot be read during checksum calculation, verify that the original member is online, its internal address is reachable directly and the file still exists in a managed directory. Upgrade both ends to 1.0.1.6 or later. Preserve the original file and its index.
3. Scheduled retries continue automatically. For a file already marked Failed on an earlier version, choose Retry this file on the current primary. Valid transfers keep their existing progress. If a worker has already taken over, the page refreshes the status. Retry again only if the refreshed state allows it.
4. Check the transferred and readback bytes and the verification result. Keep the source member available until readback, index publication and cache checks finish. If that member holds the only copy, recovery depends on it returning online.

## Identify which limit applies

| Observation | Check first |
| --- | --- |
| Individual files are small but the local budget is full | Total local recordings include other channels, open segments, pending uploads, cache and retained copies. One segment cannot represent the total |
| Remote recordings expire or are deleted for capacity | Review [recording plans](https://github.com/chatop2020/AKStream.Next/wiki/en-US--video--recording) for retention, per-channel capacity and overflow policy, then check bucket lifecycle. Upload preserves the original recording time |
| A finished clip exceeds the local recording budget | Clip output has separate accounting. Check actual free space on the working disk |
| Composition finished but the clip is missing remotely | Verify the target chosen at creation and the transfer and readback status. Source recordings and clip outputs are tracked separately |

Check the current storage target and newly finalized files first. Existing files move only through explicit migration. Historical migration and progress are farther down the page.


## Configure a target

Open **System management → Recording and storage → Recording storage**. Create the bucket beforehand, then enter its endpoint, bucket, signing region, object prefix and credentials. MinIO and RustFS commonly use path-style addressing. Endpoints contain an HTTP(S) origin, without credentials, bucket paths or query parameters. Console URLs may differ from S3 endpoints: RustFS commonly serves its API on 9000 and console on 9001. Do not use a console login path as the endpoint.

Test the connection before selecting it for new recordings. The test uses a private probe object to check multipart upload, readback, Range and deletion. It does not prove that business recordings have been archived. Create a new profile when changing the endpoint, bucket or prefix; existing profiles keep stable locations for old files. Credentials may be rotated and are never returned in responses.

Grant the service account multipart upload/abort, object read/HEAD, Range and object deletion within its prefix. Versioned buckets also require read/delete access to specific object versions. Clients continue using authenticated AKStream.Next media/download routes; do not put S3 credentials in the browser.

## Set local cache policy

| Mode | Cleanup | Use |
| --- | --- | --- |
| Retain | Reclaim verified idle cache by age, space budget or disk low watermark | Recent local playback |
| AfterUpload | Reclaim after remote readback verification and the primary index commit; active readers delay eviction | Small local disks |
| Keep | Keep local copies without automatic cache eviction | Retain both local and remote copies |

Zero cache hours or GB disables that individual limit. A source copy explicitly retained by manual migration is protected from cache eviction. Unuploaded originals are not deleted to meet a cache budget. During remote outages, upload work and local files remain. Local originals are uploaded through bounded reads without copying an extra file or upload part. Remote-to-remote migrations stage one part at a time. The local disk must hold active segments, queued originals and necessary processing files; recording pauses when disk space or inodes become insufficient.

The sequence is local seal → multipart copy → remote content readback verification → primary index update → cache policy. Recording IDs remain stable across migrations. Lists report `storageKind` as Local/S3. `existsOnDisk` describes the local copy; an evicted local cache does not make an archived recording unavailable. Playback, Range seeking, download, clipping, RTC recording exports and intelligent search resolve the current primary location.

### Recording quota and export workspace

The local recording limit covers open recording segments, originals awaiting upload, unindexed recordings, and their cached or retained copies. **Temporary clip parts, exported videos and their copies, transfer staging and reservations do not count.** A recording limit of 0.2 GB still allows a video export over 0.2 GB. The work disk must physically hold parts and output during merging. If recording and export share a disk, the physical free-space safety threshold still applies.

Choose a start and end time in Recording Center and submit the export. Validation uses the covered video duration and skips gaps. Expand a failed entry for details. Retry creates a new task for the original source and time range and keeps the failed entry. Play or download the completed result. Free space on the work disk if necessary. Raising the recording quota will not add disk space.

### What happens to clip files

| Situation | Where to check | File handling |
|---|---|---|
| Local selected at creation | Clip results | The output stays local. Select completed clip tasks separately for later migration |
| MinIO, RustFS or another S3 destination selected at creation | Clip job, then transfer and verification | Successful output queues for the captured target. A subsequent default switch does not retarget it |
| Failed or cancelled job | Task details | Normal finalization removes temporary pieces, concatenation lists and partial output. Retry only the affected range |
| Finished output but failed upload | Transfer error, connectivity and credentials | Keep the usable output. Retry the transfer after recovery without repeating composition |
| Verified archive | Seek, play and download the output | The local copy follows the configured policy. Source recordings keep their own retention and deletion rules |

After power loss or an abnormal exit, check task status and preview cleanup scope. Never clear recording roots or remove files still in use.

## Migrate history explicitly

Select a destination and optional file IDs, channel IDs or time range. Empty filters select all available recordings. Restore to an existing managed local recording root. A batch supports up to 100,000 files; an explicit ID list supports up to 10,000. Use `cutTaskIds` to migrate completed clipping outputs separately (up to 10,000); do not combine that list with recording-file, channel or time filters. Scanner-imported unregistered files stay local and may be migrated explicitly; old files are never automatically treated as new recordings.

For small disks, also review the recording disk/plan startup watermarks below the storage panel. Upload/cache settings do not automatically change recording-start thresholds.

Sources are retained by default. Removing a source after verified publication requires `recordings.delete`. Each file commits independently; failures do not roll back completed files. A later change to the default target does not retarget queued work.

Pause keeps completed files and saved multipart progress. Resume/retry continues retained work. Cancel stops unfinished work and does not migrate completed files back. Progress reports file counts, copied bytes and readback-verification bytes separately; 100% transferred can still mean verification is running. `CleanupPending` means the new primary is ready and source cleanup is waiting for readers or its owner node. Explicit source removal is honored even when automatic cache policy is Keep; pausing does not roll back already committed files.

## Integrate the APIs

Use `/api/v2/recording/storage/profiles` (GET/POST), `profiles/{id}` (PUT), `profiles/{id}/test` (POST), `selection` (GET/PUT), `migrations` (GET/POST), `migrations/{id}` (GET), `migrations/{id}/control` (POST), `transfers` (GET), and `transfers/{id}/control` (POST). Check the same-version OpenAPI for request/response schemas. GET `/api/v2/recording/files/{fileId}/availability` checks the actual primary, including S3.

| Action | Method and path |
| --- | --- |
| List / create targets | GET / POST `/api/v2/recording/storage/profiles` |
| Update name and credentials | PUT `/api/v2/recording/storage/profiles/{id}` |
| Test a connection | POST `/api/v2/recording/storage/profiles/{id}/test` |
| Read / switch new-recording target | GET / PUT `/api/v2/recording/storage/selection` |
| Create / list migration jobs | POST / GET `/api/v2/recording/storage/migrations` |
| Migration progress / control | GET `/api/v2/recording/storage/migrations/{id}`; POST `.../{id}/control` |
| File progress / retry | GET `/api/v2/recording/storage/transfers`; POST `.../{id}/control` |
| Recording availability | GET `/api/v2/recording/files/{fileId}/availability` |

GET `/api/v2/recording/storage/targets` lists names/IDs without endpoints or buckets for recording operators. Target details/cache configuration use `system.config.view/manage`; migration uses `recordings.view/manage`. Source removal additionally requires `recordings.delete`. Use returned revisions for updates and migration controls. On 409, reload state instead of overwriting it. Cache policy is applied through the existing `/api/v2/system/config/effective`, `plan`, and `deploy` workflow.

Migration control takes `action` (`pause`, `resume`, `cancel`) and `expectedRevision`. File retry takes `action: retry` and `expectedFencingToken` from the transfer response. Unreachable storage returns 503 for availability; this is not evidence that a file is missing. Upload/checksum failure preserves the original and does not publish an unverified object. For signature errors, check region, credentials, clocks and proxy Host handling.

S3 provides a common recording location, not complete failover orchestration. Cross-instance access also requires a shared available database, the necessary shared configuration-encryption keys and distinct node identities. Leader election, VIP movement and split-brain protection are separate deployment capabilities.

If a transfer reports `TypeLoadException` or a storage component loading failure, update or repair the AKStream.Next program components, then retry the existing task. This does not indicate incorrect remote credentials. Keep the original files, indexes and migration tasks. Use the server's actual S3 API configuration and connection probe rather than inferring the endpoint from default port numbers.

Older compatible servers may not implement version listing or assign object version IDs. Verify core upload/readback/Range/deletion against the target; a successful connection probe does not certify every AWS S3 extension.


## Local recording budget and copy release

Retain mode reclaims verified disposable caches early, aiming to keep 20% of the total budget free for new segments. Disk guards reclaim and recheck before deciding to pause recording. This working headroom does not reduce the hard limit for originals and does not override Keep or explicitly retained copies.

`LocalLimitGb` explicitly enables a local recording budget in remote mode; zero disables it. It covers originals, unindexed recordings, recording cache and retained recording copies. Maintenance backups, databases, and models are excluded. `CacheLimitGb` controls only verified, evictable cache. Both settings save independently. For example, a 0.1 GB cache counts toward a 0.2 GB local budget. Changing the total leaves the cache limit unchanged. Neither sets a bucket capacity limit.

The service reclaims verified disposable copies first. Unverified originals, unfinished uploads, and explicitly retained copies are preserved. If space cannot be reclaimed safely, new recording pauses while uploads of existing local originals continue. Active segment checks and sealing can briefly exceed the threshold; allow for segments and in-flight work. Returning to a local target continues using recording-plan and physical-disk limits.

The verified-local-copies list can release cache or explicitly retained local sources without deleting the remote primary or logical recording. The server checks the remote locator and expected primary revision. Unverified/unreachable remote data or revision conflicts preserve the local copy. Active readers or other indexes still using that original delay physical cleanup.

## Full discovery, recording plans, and migration scope

Ordinary scanning handles the most recent 1,000 files by default. With `FullScan=true`, every candidate is processed in bounded batches of `MaxFiles`. Do not treat a limited scan as a complete inventory. The UI can discover local history before explicit remote migration; scanning does not automatically migrate originals. Private maintenance directories, transfer staging, RTC-specific archives, and symbolic links are excluded.

`ProbeDuration=false` quickly imports file identity and length; missing duration can be probed later. A verified primary locator is not marked Missing just because local cache was evicted. Review scanned/imported counts and the actual migration total.

Existing retention, capacity, and `DeleteOldestFile` / `StopRecord` policies cover both local and S3 primary recordings. Deletion must be physically acknowledged before capacity is released. StopRecord preserves files and resumes under the original rules when capacity returns. Retention uses recording time, not upload time. Importing already-expired history can immediately activate an existing deletion policy; adjust that plan first when retention is required.

New-recording uploads receive priority while bounded turns keep manual historical work moving. Pause a historical batch to free throughput. A task supports 100,000 candidates or up to 10,000 explicit file IDs; batch large migrations to review scope and duration.

| Action | Method and path |
| --- | --- |
| Physical local recording usage, budget, and categories | GET `/api/v2/recording/storage/local-usage` |
| Verified local copies (oldest 200) | GET `/api/v2/recording/storage/local-copies` |
| Release a local copy only | POST `/api/v2/recording/storage/assets/{assetId}/cache-release` |

Read requires `recordings.view`; release requires `recordings.delete` and `{"expectedRevision":returnedRevision,"confirmRelease":true}`. `removed=true` confirms reclamation; `pending=true` waits for readers or shared references. A 503 is not proof that an original is absent.

## Parameter recipes

Configure cache/upload settings under Recording and storage or their global AkStream:RecordingStorage parameters. Save and read effective values before checking new work.

| Parameter | Key | Scope |
| --- | --- | --- |
| New recording target | Storage selection | New segments only; no historical migration or queued-job retargeting |
| Local-copy policy | CacheMode | Retain, AfterUpload or Keep |
| Cache hours | CacheRetentionHours | Evictable verified cache lifetime; 0 unlimited |
| Cache capacity | CacheLimitGb | Automatically evictable cache, excluding sole originals and explicitly retained sources |
| Total local recording limit | LocalLimitGb | Remote-mode originals, unindexed recordings, recording cache and retained recording copies. Zero disables this limit |
| Download/migration free-space floor | MinimumFreeGb | Required remaining filesystem space, not cache capacity |
| Concurrent files | UploadConcurrency | Parallel file transfers, not camera or MP4 segment count |
| Upload part size | PartSizeMiB | S3 transfer parts, not recording segment duration; new jobs retain their selected part parameters |

Small disk: use AfterUpload and a total budget that can hold active segments and short network backlog. Cleanup follows full remote read-back verification and index publication; active readers delay eviction.

Hot cache: use Retain, for example 1 hour, 2 GB evictable cache and a 4 GB total budget. These are planning examples, not universal recommendations. Size them against sources, bitrate, segment length and available disk.

Local plus cloud: use Keep with adequate capacity. Keep and explicitly retained migration sources are not automatically reclaimed merely because a cache budget is small. If no safe space remains, new recording pauses until policy changes or explicit copy release.

The GB field uses the application's byte conversion: 0.2 is approximately 214,748,364 bytes, or 204.8 MiB. It does not cap the entire filesystem: database, models, system files and maintenance backups are outside the recording budget. Disk free/total cards describe the whole filesystem; inspect local recording usage categories for the limit.

Active writes and periodic checks may briefly differ. A budget smaller than required segment/working space causes protective recording pauses, not deletion of unverified originals.

## Why the cloud file appears later

Uploads are queued after a segment seals and becomes ready; they do not wait for the disk to fill. An unfinished MP4 is not a complete archive.

With 120-second segments, the first complete cloud object requires segment time plus queueing, transfer and read-back verification. New recordings have priority, but bandwidth, S3 performance, file size, verification and historical migrations affect completion.

After MinIO → RustFS selection, already started segments and queued jobs retain the old target. The next new segment uses RustFS. Inspect start time, selection revision and final storageKind rather than assume failure from a few seconds of continued MinIO writes.

Part-size changes do not rewrite in-progress multipart uploads. New jobs capture their parameters; existing work retains progress, and large files may require a larger effective part size to stay within part-count bounds.

## Migration finished but local disk remains large

Check total-usage categories, full verification/index completion, retained-source options, unindexed historical files, active readers/shared references and remote reachability. Default migration retains the source; such copies are not ordinary evictable cache. Release them explicitly after verification.

If the total limit remains exceeded, new recording can pause while upload and safe cleanup continue. Do not delete source files or indexes to conceal backlog.

## Retention and deletion remain business behavior

Recording plans and local cache budgets are distinct:

- **Retention and per-channel plan capacity** count local and remote recordings; capacity zero does not disable retention age.
- **Minimum free GB** protects physical disk space. The **local recording limit** counts recordings and their copies only. Cache age and size control eviction. Releasing verified local cache preserves remote objects.
- **Delete oldest** removes the recording itself, including its remote primary; **stop recording** preserves existing videos.

See the [four plan limits and examples](https://github.com/chatop2020/AKStream.Next/wiki/en-US--video--recording#four-recording-plan-limits-local-and-remote-scope), including 30 days with capacity zero.


Local and S3 recordings follow the original recording plan's age, space and overflow rules. Age uses original recording time, not upload time.

| Operation | Effect |
| --- | --- |
| DeleteOldestFile | Deletes eligible oldest files/objects; wait for physical completion before recalculating and resuming |
| StopRecord | Preserves video and stops new recording until quota/watermarks recover |
| Soft delete | Restricts normal listing/reading; recovery depends on canUndoDelete and its window, not immediate physical free space |
| Restore | Restores eligible data before physical deletion begins; does not create a new recording |
| Physical delete | Irreversible after completion; respect active readers, storage outages and task results |
| Release local copy only | Keeps remote recording/index and reclaims a verified local copy |

Use files/soft-delete, files/restore, files/delete and copy-release APIs as documented in [recording integration](https://github.com/chatop2020/AKStream.Next/wiki/en-US--development--third-party-recording). Direct console deletion of objects may leave inconsistent indexes/vectors.

AKStream.Next does not assign a universal “30-day expiry” merely because storage is MinIO/RustFS. Platform business rules still apply, while operator-configured bucket lifecycle, version cleanup, object locks and external scripts can also affect retention. Check both sides when long-term preservation is required.

## Storage acceptance route

Use owned disposable test files for Local → MinIO → RustFS → Local migration. Verify stable file IDs, identical content, Range seeking, downloads and cuts. Test soft delete/restore/physical delete and source-retention choices. After changing the default target, read/delete old-target files through their original locators. Finally verify a new automatic segment through seal, upload, read-back and index publication.

Do not bulk-delete business recordings for a capacity test. See [HA](https://github.com/chatop2020/AKStream.Next/wiki/en-US--deployment--ha-database-writer) for shared dependencies and returning source members.
