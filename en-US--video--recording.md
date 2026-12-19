# Produce recordings that can actually be played

## Set a weekly recording schedule

Open **System management → Recording storage → Global recording plans**. Choose continuous recording for 24 hours every day, or select multiple weekdays, weekdays only or weekends and add time intervals. The preview splits a Sunday 22:00 to 06:00 interval across Sunday and Monday. Each interval must exceed two minutes. Bind the plan to a channel and enable automatic recording. Check retention limits carefully because deletion includes remote originals.

A persisted stream change wakes the local webhook worker. A saved session and command wake the node worker. Compare stream notification, command creation and the `startRecord` response. The first file appears only after the segment closes. `WebhookConsumerPollSeconds` and `CommandPollSeconds` govern fallback polling. `PlanSchedulerSeconds` controls periodic reconciliation and `AutoRecordWebhookMergeSeconds` merges duplicate notifications. Media readiness, load, storage and licensing still matter.

A successful Start recording response means only that the command was accepted. Full success requires the entire chain: schedule match, running session, file on disk, indexed file, and successful user playback.

![Illustration · Numbered channel, time, search, file list, and player in Recording Center](https://raw.githubusercontent.com/wiki/chatop2020/AKStream.Next/media/docs-media/guided-flows/recording-search.png)

Follow the numbers: ① select a channel; ② enter start and end time; ③ run Search; ④ select a result from the file list; ⑤ verify content in the player. Recording is complete only when step ④ has a file and step ⑤ can play it.

## From button to recording file

Starting with `1.0.0.173`, manual starts inherit the current channel's segment duration when `maxSecond` is omitted; an explicit value takes priority. Stop an active recording and wait for completion before starting with new settings. Repeated starts return HTTP 409 with a stop-first message instead of silently retaining old parameters. See [Start and stop recording](https://github.com/chatop2020/AKStream.Next/wiki/en-US--development--third-party-recording#start-and-stop-recording).

```mermaid
flowchart LR
    A[Manual start or schedule match] --> B[Recording session]
    B --> C[MediaServer writes file]
    C --> D[WebHook / scan creates index]
    D --> E[Recording Center search]
    E --> F[Playback or download]
```

Troubleshoot the first stage without evidence. Do not immediately delete and recreate the schedule.

## Check 5 things before starting

From `1.0.0.174`, callback-reported file sizes alone cannot drive capacity cleanup. The owning node verifies the actual file length. Remote or temporarily unverifiable files appear in the pending-verification list until the owning node's recording maintenance task confirms them. Temporarily invisible files retain their index records for recovery.

Automatic cleanup pauses if indexed totals exceed the managed storage pool's physical capacity or physical capacity is unknown. Restore storage access, run recording scan compensation to correct metadata, and review the recording plan's reason. Do not delete database records to handle disk I/O errors.

1. The channel has stable live video and is not an empty offline record.
2. The recording root in System management is saved, bound to the real disk, and writable.
3. Disk capacity, inodes, retention days, and free-space alerts are configured.
4. The license allows enough concurrent recording channels.
5. In a multi-node deployment, you know which MediaServer node will write the file.

## Make one manual recording first

1. Select an online channel and click Start recording.
2. Wait for the session to become Running and cross at least one segment interval.
3. Click Stop and wait for the session to complete.
4. Open Recording Center and search the same channel and time range.
5. Play the file, then download it and inspect duration and content.

When the concurrent limit is full, a new recording is rejected; stopping is always allowed so capacity can be released.

The “VLC playback URL” is an HTTP URL with a short-lived `ak_ticket`; the “server file path” is the real file on the node. They are not interchangeable. Copy a fresh ticket from an authenticated page after expiry, and never place it in screenshots, tickets, or permanent links.

## Then create an automatic schedule

The base recording entitlement permits an everyday, all-day continuous schedule. Specific weekdays, partial-day windows, or multiple windows per day require `advanced-recording` and still obey the concurrent recording limit.

Before saving, check:

- the weekday and page time zone;
- whether an overnight window is split correctly;
- overlapping schedules for the same channel;
- whether enabling the plan evaluates the current time immediately;
- retry behavior while the device is offline;
- whether the current segment may finish at the stop boundary.

Use schedule evaluation for a specific timestamp, then wait through one real window. Correct schedule JSON alone is not completion.

## Four recording-plan limits: local and remote scope

A global recording plan is a template bound to channels, not a quota for an entire MinIO/RustFS bucket. Once a channel uses the plan and automatic recording is enabled, its own recordings are counted separately. Moving disks, changing storage targets or uploading does not restart retention age.

| Field | Local disk | MinIO / RustFS / other S3 | Meaning |
|---|---|---|---|
| Retention days | Calendar window based on original recording date | The same original date, not upload date | Supported range is 1–3650 days; zero does not mean permanent retention |
| Space limit GB | Total recordings of this channel | Combined local and remote primary recordings | Zero disables only the capacity ceiling; retention still applies. Other applications' bucket objects are not counted |
| Minimum free GB | Free space required on the local recording disk | Still protects the application's local recording/staging disk | Not the bucket's remaining capacity; the stricter global safety watermark also applies |
| Overflow policy | Delete oldest recordings or stop new recording | Also governs remote primary recordings | Deleting a recording removes the recording itself, not just its local cache |

### Examples matching the page

- **30 days, capacity 0, delete oldest**: no plan capacity ceiling, but AKStream.Next still requests deletion beyond the 30-day calendar window, including remote objects. Uploading does not imply indefinite retention.
- **30 days, 100 GB per channel, delete oldest**: both limits apply. Capacity pressure can remove old recordings before 30 days, so the day setting does not guarantee a full 30 days of history.
- **30 days, 100 GB per channel, stop recording**: preserve existing videos and stop new recording when either retention or capacity is exceeded. Recording resumes only after quota/watermarks recover and the schedule matches. This is not unlimited continuous recording.
- **0.2 GB local recording limit**: a separate remote-storage setting for recording segments, pending originals and recording copies on this member. It excludes exports and transfer staging. Reclaiming verified local cache preserves the remote primary recording.

Existing GB parameters use 1024³ bytes. Soft-deleted recordings and pending/failed physical deletions still occupy quota until deletion is confirmed; a queued request does not release capacity. Check task results for unavailable object storage or object locks instead of treating hidden indexes as reclaimed space.

AKStream.Next does not add a bucket-wide 30-day expiry policy when remote storage is selected. The example's 30 days comes from the application's recording plan. Bucket lifecycle, version cleanup and external scripts configured by operations are separate rules.

Remote totals are not compared against the local disk's physical capacity. Local primary recordings retain the physical-capacity sanity check; local writability, mount identity and free-space safety gates still apply.

## Reclaim space and resume recording

From `1.0.0.185`, an enabled plan using `DeleteOldestFile` cleans recordings beyond retention or channel storage limits and reclaims the channel's oldest completed recordings when free space crosses a safety watermark. Low space may trigger reclamation before the retention window expires: a 30-day setting cannot guarantee 30 full days when disk capacity is insufficient. `StopRecord` stops recording without automatic deletion.

The plan's minimum free GB, global minimum free bytes, and global minimum free percentage apply together; the stricter requirement wins. For example, a disk of approximately 458 GiB with a global 5% minimum needs approximately 22.87 GiB free. It can therefore cross the watermark while still exceeding a plan's 10 GiB minimum. Evaluation reasons identify both the safety watermark and plan requirement.

Reclamation uses bounded batches and a small recovery reserve. Failed deletion reports its reason. Queued remote deletion waits for physical cleanup and a new disk observation. Recording continues only after a disk check confirms sufficient space, the channel is online, and the schedule matches. Restore the original disk and mount after disk loss, read-only failure, or identity mismatch; cleanup does not bypass protection by deleting other directories or channels.

After upgrading, existing plans resume their configured retention policies; historical recordings older than 30 days may be automatically removed by the scheduler. Archive files that require long-term preservation according to your operational requirements.

## Add or replace a recording disk

“Disk identity authenticated” and “recording configuration saved” are two separate steps. Missing either step means the directory has not really changed.

1. In **System management → Recording and disks**, add the directory and finish read-only detection and identity authentication.
2. Remove the old directory from the page if it must no longer be used.
3. Click Save recording configuration at the bottom of the page.
4. Refresh; confirm that the new directory remains, the old one is gone, and the new status is writable.
5. Make a manual recording and check the server file path of the new file.

If an existing directory shows “unbound,” click Bind identity on that row, verify mount point, file system, UUID/device number, and capacity, then authenticate. Do not remove and re-add it first. Use Rebind current disk only after the physical disk was actually replaced or formatted.

The system writes a hidden disk marker in the recording root. If the path falls back to the system disk, the disk is replaced, or the marker differs, the safety gate refuses writes. This is protection and must not be bypassed directly.

## Where to look when a file is missing

| Layer | Evidence you should see |
|---|---|
| Schedule | Current time matches and the schedule is enabled |
| Scheduler | Automatic task evaluated and created or retained a session |
| Session | Running/completed with no entitlement, source, or node error |
| File | A valid segment appears under an allowed root on the correct node |
| Index | The file is searchable by channel and time |

For detailed handling, read [Recording succeeded but the file is missing](https://github.com/chatop2020/AKStream.Next/wiki/en-US--operations--missing-recordings).

## Customize recording query order

Recording queries support multi-field sorting such as `sort=startedAt:desc,sizeBytes:asc`, applied to all matching records before pagination. The default remains index creation time descending. See [recording query sorting](https://github.com/chatop2020/AKStream.Next/wiki/en-US--development--third-party-recording#sort-by-multiple-fields) for fields, null ordering, and errors.

## Acceptance check

- Manual and scheduled recording both produce playable files.
- Overnight windows, a short device outage, and service restart behave as expected.
- Concurrent-limit and low-disk cases have clear errors while Stop remains available.
- Database index, physical files, and retention policy agree, with full traceability.

From 1.0.0.179, a persistent ordinary directory on the system root filesystem can be a recording root without an additional confirmation. The first binding records the actual filesystem; subsequent checks compare it with that binding instead of rejecting `/`. Bind a dedicated recording disk while it is correctly mounted. If it disappears and the path falls back to eMMC, recording and deletion remain blocked; reconnecting the original disk needs no rebind.


## Local and S3 storage

Record locally before archiving remotely. Switching storage does not migrate history automatically. See [storage targets, caching and manual migration](https://github.com/chatop2020/AKStream.Next/wiki/en-US--deployment--recording-storage).
