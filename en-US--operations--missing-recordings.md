# Recording Session Successful but Files Not Found

Check in the order of "Schedule → Scheduling → Session → File → Index → Query." Do not start by rescanning the entire disk.

```mermaid
flowchart LR
    A[Schedule] --> B[Scheduler]
    B --> C[Session]
    C --> D[Disk file]
    D --> E[Database index]
    E --> F[Page query]
```

## Distinguish a missing recording, a missing index and a read failure

| Symptom | First check |
|---|---|
| Gaps in the timeline | Zoom in and compare actual file boundaries. For genuine gaps correlate disconnects, restarts, schedules, low space and pause events |
| Local copy gone but the listing remains | Check the file location and readability. After remote verification the local copy may be released. Test playback and download through the platform |
| Closed segment missing from the bucket | Check its captured destination, queue, upload, read-back verification and errors by file ID. Closed segments can queue before the cache fills |
| Old recordings unavailable after a switch | Check the original credentials, bucket, prefix and access. Switching destinations does not move existing objects. On 503 restore the dependency and keep the index |
| Recording paused with free disk space | Check the local recording cap, per-channel plan, physical free-space threshold and write access separately. The only unverified copy is protected |

See [storage and migration](https://github.com/chatop2020/AKStream.Next/wiki/en-US--deployment--recording-storage) and [recording plans](https://github.com/chatop2020/AKStream.Next/wiki/en-US--video--recording).

## 1. Should the Schedule be Recording?

- Schedule is enabled, and the target channel is correct.
- Current day of the week, time zone, and time window are matched.
- Intervals crossing midnight are expressed correctly.
- Not blocked by a higher-priority policy or a disabled status.
- Use the schedule evaluate function to verify a specific point in time.

If manual recording also fails, the problem is usually not with the schedule itself.

## 2. Is the Session Actually Running?

Check the start time, final status, channel, media node, and errors of the recording session. Common blocking reasons include:

- Source stream is offline;
- Concurrent recording license quota has been reached;
- Target MediaServer is offline;
- Disk guard is blocking new recordings;
- Background tasks are not running or configuration is pending a restart.

## 3. Are Files Being Generated on Disk?

Check the corresponding time period on the correct media node and within the allowed recording root. Confirm:

- The running account has write permissions;
- The mount is not read-only, and the path has not changed;
- Sufficient bytes and inodes are available;
- MediaServer recording functionality and segment configuration are enabled;
- Filenames and time baselines comply with scanning rules.

Do not assume physical files do not exist simply because the database list is empty.

## 4. Has the Index Been Established?

If files exist but the list is empty, check the MediaServer WebHook, file scanning tasks, scanning cursors, batch errors, and backlogs. Confirm that the files belong to the current cluster and node, and that they remain within the allowed root after path normalization.

For large directories, use controlled scans by time or root directory; do not repeatedly perform full-disk scans, as this may cause an IO storm.

## 5. Is the Query Correct?

- The queried channel ID matches the one used during recording.
- The time range and time zone are correct.
- Soft-deleted files are not hidden by default.
- The account has query permissions.
- Page filter conditions do not have residual node or file statuses.

## 6. File Exists but Cannot Be Played

Check if the file is complete, its size and duration, whether the MediaServer write has finished, HTTP Range, proxy buffering, permissions, and codec. For clipped output, also check FFmpeg and the final task status.

## Recovery and Prevention

After restoring the index, spot-check the file content rather than just looking at the record count. Set up alerts for the following scenarios:

- No new files for an active recording exceeding one segment cycle;
- Scanning/WebHook backlog continues to grow;
- Low bytes or inodes on the recording disk;
- Write probe failure;
- Increase in session failure rate or license denials.

Record the first point of disconnection, the affected time range, and whether supplementary recording is required. Real-time content that has already been missed usually cannot be automatically recovered locally from the platform.

## Handling intermittent disk availability

From 1.0.0.178, deletion checks the file owner, managed directory, and current disk identity. A missing mount, read-only volume, or unverified identity retains the index as a failed deletion; temporary invisibility is not deletion success. Restore the original disk and mount before retrying. To retain a recording, soft-delete and restore it to invalidate an obsolete queued deletion. Files whose physical deletion has started cannot be restored.

Scanning marks absent files as missing while retaining their indexes. Scan again after recovery to restore available files. Files without indexes are imported rather than deleted. A scan for a remote media node returns `nodeCommandId` for the queued operation; inspect the node command for its final result instead of interpreting the initial zero counters as a completed scan.

Recover the original disk and mount. Do not clear storage alerts by deleting recording indexes or rebinding a different disk.

## Remote-storage checks

Separate active writing, sealed/upload-queued, transfer, read-back verification, published S3 location and evicted local cache. Missing cache does not mean lost video; remote 503 does not mean a missing object. Soft/physical deletion, budget pauses and retained migration sources are different states. Use the [storage troubleshooting route](https://github.com/chatop2020/AKStream.Next/wiki/en-US--deployment--recording-storage) for selection revisions, verification, local categories and original plan rules rather than delete indexes.
