# Synchronize, disable, and delete channels

A channel is the video resource users ultimately see and operate. Playback, recording, permissions, and external systems all locate it by a stable channel ID, so rename, offline, disable, and delete are not the same operation.

## Start with the state diagram

```mermaid
stateDiagram-v2
    direction LR
    [*] --> Enabled: Add or synchronize
    Enabled --> Offline: Device or network failure
    Offline --> Enabled: Device recovers
    Enabled --> Disabled: Operator disables
    Disabled --> Enabled: Re-enable
    Disabled --> Deleted: Dependencies confirmed absent
```

- Online/offline is an observed runtime state and should not be fabricated manually.
- Enable/disable controls whether new playback, recording, or control operations can start; history remains.
- Rename changes visible text but should not change the channel ID.
- Delete can affect dependent business data and is normally the last choice.

## Synchronize channels for the first time

1. Find the newly added device and run Synchronize channels or Refresh catalog.
2. Wait for the task to finish, then open the device channel list.
3. Check the count, names, primary/sub streams, and protocol identity such as an ONVIF Profile token or GB28181 DeviceID.
4. Preview a sample channel to prove that synchronization did not create only an empty named record.

Test one device before a bulk sync, especially for multi-channel NVRs and large GB28181 catalogs. Later syncs must match existing channels by stable protocol identity; a name or order change must not create duplicates.

## Enable or disable PTZ control

Open **Asset details → Channel configuration → PTZ control**, inspect the reported device capability, change **Allow PTZ control**, and click **Save PTZ settings**. This saves only the PTZ policy; no restart is required and playback, audio, and recording are unchanged.

- GB28181 uses the Catalog received after registration, including nested `Info/PTZType`. Registration or the protocol name alone does not prove PTZ support. Fixed, missing, and unknown types do not enable controls by default.
- ONVIF uses the Profile `PTZConfigurationToken`; an ordinary video Profile is not automatically a PTZ Profile.
- Reported capability and operator permission are separate. A capable device can be disabled; allowing an incapable device does not invent support. Catalog/Profile refresh and device reconnection do not reset the operator switch.
- Disabling hides the panel and rejects new operations through unified channel control and registered protocol PTZ entry points. Stop commands remain available to safely end motion; disabling does not retract commands already dispatched.
- A failed save retains the draft. Read the settings again to confirm the stored value. Changing the policy requires `channels.manage`; operating the device still requires `devices.control`.

Use `GET /api/v2/channels/{channelId}/ptz/settings` and `PUT /api/v2/channels/{channelId}/ptz/settings`. Submit `{"enabled": false}` or `{"enabled": true}`. The response separates `reported`, `enabled`, and effective `canControl`. For legacy configurations, use the effective capability returned by the API.

For snapshot settings, queries, and downloads, see the dedicated [periodic snapshot guide](https://github.com/chatop2020/AKStream.Next/wiki/en-US--video--snapshots).

## When a channel should be temporarily unavailable

Choose Disable instead of Delete. A disabled channel should reject new streams while keeping recordings and audit history. Re-enable it when service should resume.

An enabled channel consumes license capacity. When capacity is full, adding or re-enabling is rejected; disabling, stopping streams, and cleanup remain available so capacity can be released. Do not bypass this rule by editing the database.

## Decide which name is authoritative before renaming

| Need | Recommended action |
|---|---|
| Make the platform easier to read | Change only the platform display name |
| The device must also be renamed | Use the supported protocol operation and read it back |
| The device is synchronized regularly | Decide whether sync may overwrite the platform display name |
| An external system is integrated | Keep mapping by channel ID; never use the name as the primary key |

After renaming, open historical recordings and the integrated business flow to confirm that relationships remain intact.

## Run 5 checks before deletion

1. Are there active streams, recording sessions, or unfinished control commands?
2. Are recordings, schedules, alarms, favorites, or external mappings linked?
3. Is the device only temporarily offline and expected to report again?
4. Is this a recoverable soft delete or an irreversible hard delete?
5. Have required audit and business records been retained?

For a bulk action, inspect per-item results and retry only failed items. Do not repeat successful operations merely because the overall batch is marked failed.

## Restore or permanently remove channels

Choose **Delete channel** from the resource tree or asset details. **Move to recycle bin** requests a recording and stream stop and preserves existing recordings. **Delete permanently** opens an impact review and requires the exact confirmation text.

1. Open **Access management → Pending resources → Channel recycle bin**. Search by name, channel ID or device ID. Soft-deleted video channels from older versions are also listed.
2. Choose **Restore** or **Restore selected**. Saved group, schedule, auto-pull and auto-record settings are retained. Restored channels remain disabled or return to pending activation if they have no media binding. Check the settings and AI indexing rules before enabling them. Resolve conflicts with existing IDs or routes and reconnect missing devices first.
3. **Delete selected permanently** uses only your selection. **Empty recycle bin** covers every page and appears when the search is cleared. Verify the count and confirmation text. The device, sibling channels and audit history are retained.
4. Keep recordings unless removal is intended. Selecting **Also delete associated recordings** changes the confirmation text. Review the count and size. This covers linked local and remote recordings and excludes conference archives. Check actual removal in the recording center. If stopping is incomplete or some file requests fail, the channel remains in the bin. Submitted file requests are not undone.
5. GB28181 catalog reports cannot recreate a recycled channel. After permanent removal, open **Blocked rediscovery**, choose **Allow rediscovery**, then query the device catalog. The new pending channel will not recover the old settings.

### The same GB28181 channel appears in the bin and the activation queue

Choose **Restore** or **Permanently delete** to preview the impact. Leave the pending copy inactive. Only unused, unbound pending entries with the same device, protocol channel and stream and no independent business settings can be merged. Restore keeps the original channel and recording plan. Permanent removal also removes the reviewed copies and keeps recordings by default.

To remove files, select **Also delete associated recordings** and review the updated confirmation. If the recorder closes a final segment, choose **Preview again** in the same dialog and confirm the new list. If you cancel, you can resume from the bin. If a matching channel is enabled, has independent settings or the recording owner is unclear, choose **Keep recordings and preview again** and check sources in the recording center. Keep unrelated bin entries intact.

### Find a channel after restore

After a successful restore, **Device onboarding → Channel list** highlights the restored entries. Search the paged list by name, channel ID, device ID or stream ID. Any failed items remain in the recycle bin with individual reasons.

- **Disabled** channels retain their binding and settings. Find them under the original device or standalone group. Choose **Enable channel** and confirm the pull and recording policies, or open the row in the resource tree to review its settings. Check the stream ID to distinguish ONVIF main and sub profiles.
- **Pending activation** means the binding is missing. Choose **Activate** and check the target before saving.
- Restoring a channel does not start media or consume a new online slot. Enabling a channel runs the normal permission, capacity and configuration checks.

### API workflow

From 1.0.1.9 the apply result lists successfully restored channel IDs in `restoredChannelIds`. Omit the `enabled` filter when querying `GET /api/v2/channels/` to include disabled channels.

The preview field `pendingDuplicateCount` counts pending copies to merge. The `count` field counts selected targets. Submit the exact returned `confirmation` string. If a direct purge returns `recycledId` in a failure, preview Purge again with that ID as the only item in `ids`. Omit `activeChannelId`.

Require `channels.manage` and additionally `recordings.delete` for recording deletion. Existing `DELETE /api/v2/channels/{channelId}` only moves a channel to the bin. Page through `GET /api/v2/channels/recycle-bin/items`. Use `suppressed=true` to list blocked GB28181 entries.

Send action and ids to `POST /api/v2/channels/recycle-bin/preview`. Restore, Purge and AllowDiscovery accept up to 100 listed row IDs. For direct permanent removal use Purge with activeChannelId instead. Clear takes no targets and covers the entire bin. Only Purge and Clear accept deleteRecordings=true. Review the impact, then send previewId and confirmation to `POST /api/v2/channels/recycle-bin/apply`. The preview is valid once for the same operator for three minutes. Preview again after failover, expiry or target changes. Inspect completed, failed and recordingRequests.

## Acceptance check

- One physical channel has one platform channel ID.
- Device restart, rename, and repeated sync do not create duplicate channels.
- Disable blocks new business operations while historical recordings remain searchable.
- Deletion follows the retention rules for recordings, audit, and external mappings.
