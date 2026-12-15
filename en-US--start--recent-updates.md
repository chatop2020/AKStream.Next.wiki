# Recent configuration and usage guide (187–225)

This navigation follows current 1.0.0.225 behavior. Use the task guides below for configuration and the [release history](https://github.com/chatop2020/AKStream.Next/wiki/en-US--development--release-notes-1.0.0) for per-version changes. Historical milestones are not current operating instructions; the database-related 208 direction was superseded by independent coordination in 209.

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
7. Prepare standbys offline using the HA guide after shared database, S3, external vectors and local models are available.

## Version-to-workflow map

| Versions | User-visible effect |
| --- | --- |
| 187–188 | One managed MediaServer per instance, no media-cluster/executor selectors, retained banner and original IDs |
| 189–190 | Search scope managed through AI rules; create/save/apply are distinct; invalid local sources explicitly rebound |
| 191 | Local/MinIO/RustFS, local seal then verified archive, manual migration, unified file access and disabled covered v1 routes |
| 192–193 | Per-rule FPS, target/scheduled/actual distinction and unused duplicate-policy cleanup preserving references |
| 194–201 | Global online-source balancing, parallelism/throughput feedback, latest frames and bounded buffering; no need to rewrite user targets |
| 202 | Storage assembly loading repair; repair the application for component-loading errors rather than blame S3 credentials |
| 203 | Periodic detailed performance diagnostics move to Debug |
| 204 | Storage switching/migration/scan fixes, total local recording budget and remote plan retention/quota behavior |
| 205 | Independent models per rule, concurrent model spaces and live Broker inference without requiring recording |
| 206 | Remove duplicate global compute-device selection; resource policies choose devices and query defaults do not override rule models |
| 207 | Earlier safe-cache reclamation and segment working headroom to reduce unnecessary budget pauses |
| 208 | Historical milestone superseded by the 209 independent-coordinator design |
| 209 | Application primary/standby election, isolation, recovery and ready using etcd/Consul; database infrastructure remains separate |
| 210 | GB live/query concurrency, role cleanup and Agent runtime fixes; stable-channel-only cut requests |
| 211 | HA UI configuration, read-only coordinator checks, runtime role/readiness, pending restart and secret-free standby overlays |
| 212–215 | HA networking, local and shared vector services, reduced background work after stopping AI |
| 216–217 | Save or save and apply AI rules with draft protection and revision checks |
| 218–220 | First-run HA, storage and vector choices, recording quotas and a separate maintenance area |
| 221 | Console finder, single vs batch submission, retained recording ranges and independent budgets |
| 222 | Skip unused signal history, verify recording status at startup and improve connection shutdown and authorization checks |
| 223–224 | Export duration checks and retries. From 224 onward the recording allowance excludes exports. |
| 225 | Asset tabs wrap and export cards show failure details and retry actions on narrow screens. |

## Acceptance boundaries

Code integration, dependency discovery, model loading and real business acceptance are separate. One GPU/NPU result does not certify every accelerator, driver and model. A visible capability without prepared models or entitlement is not runnable.

HA permits reconnection and small losses in unarchived tails; S3 does not copy native media connections. Database, coordinator, object and external-vector infrastructure availability remains its operators' responsibility.
