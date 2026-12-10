# Switch recording storage and migrate existing files

Select local disks or S3-compatible targets such as MinIO and RustFS. Changing the default affects newly produced recordings only. Existing files keep their original location until you explicitly create a migration. MediaServer always seals recordings on a managed local disk before upload; an S3 URL is not a recording root directory.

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
