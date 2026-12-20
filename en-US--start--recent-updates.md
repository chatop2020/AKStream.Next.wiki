# Configuration and usage guide for 1.0.1.9

For intermittent VIP outages, use the [HA readiness guide](https://github.com/chatop2020/AKStream.Next/wiki/en-US--operations--ha-readiness) to compare primary terms, storage, AI rules and routing events.

After a restore, review stream IDs in the [channel list](https://github.com/chatop2020/AKStream.Next/wiki/en-US--devices--channels) and enable or activate the channel. Standby file pickers now handle long filenames and narrow screens.

When restoring or permanently removing a GB28181 channel in the [recycle bin](https://github.com/chatop2020/AKStream.Next/wiki/en-US--devices--channels), check the duplicate count. If you include recordings, review the updated file count and size.

Review the configuration revision and choose a successor in [High availability](https://github.com/chatop2020/AKStream.Next/wiki/en-US--deployment--ha-database-writer). After an interruption verify each installation receipt and maintenance status.

If an upload stays at 0 KB after failover, check the origin, executor and retry schedule in [File upload and verification](https://github.com/chatop2020/AKStream.Next/wiki/en-US--deployment--recording-storage).

In [Log files](https://github.com/chatop2020/AKStream.Next/wiki/en-US--operations--monitoring), filter by member, date and filename, then search for a trace ID or export a daily ZIP. After failover refresh the list to check transferred copies and earlier logs by source.

Use [Database connections](https://github.com/chatop2020/AKStream.Next/wiki/en-US--reference--config) to switch to a migrated database and manage vector storage. See [first run](https://github.com/chatop2020/AKStream.Next/wiki/en-US--deployment--first-run) for KingbaseES, Vastbase and Dameng prerequisites.

Choose local or separate hosting when [setting up HTTPS](https://github.com/chatop2020/AKStream.Next/wiki/en-US--deployment--network). Check readiness tracking, VIP ownership and historical recording roots in the [HA guide](https://github.com/chatop2020/AKStream.Next/wiki/en-US--deployment--ha-quickstart) before joining a standalone host.

When both ends support distribution introduced in 1.0.1.2, a super administrator can [update selected standbys or synchronize them later](https://github.com/chatop2020/AKStream.Next/wiki/en-US--deployment--online-upgrade) from the primary. For manual uploads, supply one matching archive per platform for the same version.

**[Illustrated HA guide · From first install to handover](https://github.com/chatop2020/AKStream.Next/wiki/en-US--deployment--ha-quickstart)** Follow role-specific steps for setup, joining, traffic routing, testing and sign-off.

Before converting an existing standalone host to a standby, read section 08 of the [HA guide](https://github.com/chatop2020/AKStream.Next/wiki/en-US--deployment--ha-quickstart) on irreversible cleanup.

Use this guide to locate features and verify an upgrade to 1.0.1.9. See the [release notes](https://github.com/chatop2020/AKStream.Next/wiki/en-US--development--release-notes-1.0.1) for the full change summary.

Standby versions come from the running members. After resuming candidacy, verify the eligible count before pausing a primary. See [post-upgrade checks](https://github.com/chatop2020/AKStream.Next/wiki/en-US--deployment--ha-database-writer).

System management shows the last successful refresh time next to the refresh button. Successful initial loads, tab changes and background reads stay quiet. Expand the failure notice to inspect any unavailable sections. Check save results and the effective values after changes.

## Standby management and action feedback

License a standby directly. See [standby management](https://github.com/chatop2020/AKStream.Next/wiki/en-US--deployment--ha-database-writer) for upgrades and departure. AI controls stay visible when scrolling. Multi-scene wall programs can also be saved below the list. Distant results appear near the action. Muting routine notices keeps warnings and errors visible.

## Moving from 1.0.0.186 or later

| Task | What to do in 1.0.1.9 |
| --- | --- |
| Add a standby | [Export a join package](https://github.com/chatop2020/AKStream.Next/wiki/en-US--deployment--ha-database-writer) from the current primary. Import in step 2 on the standby and test the database and vector connections. The passphrase can be six digits or longer |
| Upgrade an existing HA member | Follow [member maintenance and rollback](https://github.com/chatop2020/AKStream.Next/wiki/en-US--operations--backup-upgrade) to preserve identity and shared data. Schedule downtime for a group with only one member |
| Initialize or reinstall | Choose join or bootstrap in step 2, review table removal in step 3 and choose a vector service in step 8. See [first setup](https://github.com/chatop2020/AKStream.Next/wiki/en-US--deployment--first-run) |
| Ask the database team for help | Share the [vector database checklist](https://github.com/chatop2020/AKStream.Next/wiki/en-US--deployment--pgvector), database name and target schema. Omit passwords |
| Check HA, licensing and routing | Open the runtime overview. Use the [readiness guide](https://github.com/chatop2020/AKStream.Next/wiki/en-US--operations--ha-readiness) to distinguish ownership, search warnings and dependency failures |


## Quick console actions

- Open the finder in the top bar or press Ctrl / ⌘ + K. Try RustFS, AI or etcd. Only authorized destinations appear. Press Esc to exit.
- Choose a channel and time to play or download a recording. Check the selection before permanent deletion. Expand the result details and retry only the failed items.
- In System management → Global parameters, search for a field, edit it, review the single change and confirm its effect. To change several settings together, stage them and confirm the batch. Submitting one field leaves other staged items alone. Review again if the input or server revision changes.
- Submitted jobs still run in the background. For a pending restart, check active sessions and schedule maintenance, then verify the running status. If confirmation fails, check the server state before resubmitting.
- When changing a database, mail, coordinator or external vector service address, enter the credentials for the new destination. If it needs no key, turn off retention or explicitly clear it where offered. Test before saving.

## Find your task

| Task | Guide / UI | Verify |
| --- | --- | --- |
| Primary/standby takeover | System management → HA; [field-by-field guide](https://github.com/chatop2020/AKStream.Next/wiki/en-US--deployment--ha-database-writer) | Exactly one ready=200 primary, other members standby |
| Application/media ports and VIP | [HA network plan](https://github.com/chatop2020/AKStream.Next/wiki/en-US--deployment--ha-network), [ports reference](https://github.com/chatop2020/AKStream.Next/wiki/en-US--reference--ports) | Web, SIP, RTP and ICE/TURN reach the same primary |
| One managed MediaServer | [Single-member media](https://github.com/chatop2020/AKStream.Next/wiki/en-US--deployment--single-mediaserver) | Preserve existing IDs and references; one local managed service |
| Local/MinIO/RustFS selection | Recording/storage; [storage and migration](https://github.com/chatop2020/AKStream.Next/wiki/en-US--deployment--recording-storage) | New segments use the new target; old files remain accessible |
| Small local disk and immediate cleanup | [Storage recipes](https://github.com/chatop2020/AKStream.Next/wiki/en-US--deployment--recording-storage#parameter-recipes) | Separate total usage from evictable cache; retain unverified originals |
| Retention, deletion or stop recording | [Recording](https://github.com/chatop2020/AKStream.Next/wiki/en-US--video--recording) | Original plan limits and recovery conditions still apply remotely |
| Rules, models and FPS | AI capabilities; [AI setup](https://github.com/chatop2020/AKStream.Next/wiki/en-US--video--ai-configuration) | Save and apply, then inspect actual backend and throughput |
| Low NPU utilization / pending vectors | [AI runtime guidance](https://github.com/chatop2020/AKStream.Next/wiki/en-US--video--ai-configuration#read-target-scheduled-and-actual-rates) | Offline sources get no allocation; avoid duplicate inference and stale-frame queues |
| Text/image search and manual recovery | [Search](https://github.com/chatop2020/AKStream.Next/wiki/en-US--video--intelligent-search), [models](https://github.com/chatop2020/AKStream.Next/wiki/en-US--video--recording-search-models) | Matching model space and playable retained recordings |
| Low-memory vectors and optional HA service | [Vector storage choices](https://github.com/chatop2020/AKStream.Next/wiki/en-US--video--intelligent-search) | Inspect RSS and verified cutover; local indexes do not migrate on failover |
| Retired v1 integrations | [v1 migration](https://github.com/chatop2020/AKStream.Next/wiki/en-US--development--v1-migration), [integration](https://github.com/chatop2020/AKStream.Next/wiki/en-US--development--first-integration) | Correct v2 method, permission, identifiers and terminal task state |
| GB queries, Agent and roles | [GB28181](https://github.com/chatop2020/AKStream.Next/wiki/en-US--devices--gb28181), [daily checks](https://github.com/chatop2020/AKStream.Next/wiki/en-US--operations--daily) | Reused live sessions, completed packet aggregation and actual runtime version |
| Cut/download/Range/soft delete | [Recording](https://github.com/chatop2020/AKStream.Next/wiki/en-US--video--recording), [recording API](https://github.com/chatop2020/AKStream.Next/wiki/en-US--development--third-party-recording) | Stable IDs, authorized Range access and lifecycle-aware recovery |

## Recommended post-upgrade route

1. Check version, Agent, the single managed media service and channels. Preserve original NodeId/media/file references.
2. Verify recording plans, newly sealed files, selected storage and an old file's playback/download/deletion path.
3. For remote storage, inspect upload/read-back verification and local usage categories, including explicitly retained copies.
4. Check AI saved/active versions, sources, models, policies and measured throughput, then make a real query.
5. Migrate v1 callers receiving 410 instead of re-enabling old endpoints.
6. HA remains a separate deployment operation. Keep it disabled until coordinator, dependencies and networking are ready.
7. Prepare coordination, shared SQL and S3, and each member’s staging disk. Prepare models for the enabled features and a shared vector service when index continuity is required.

## Acceptance boundaries

Code integration, dependency discovery, model loading and real business acceptance are separate. One GPU/NPU result does not certify every accelerator, driver and model. A visible capability without prepared models or entitlement is not runnable.

HA permits reconnection and small losses in unarchived tails; S3 does not copy native media connections. Database, coordinator, object and external-vector infrastructure availability remains its operators' responsibility.
