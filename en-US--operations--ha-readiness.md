# HA troubleshooting when a primary is not ready

## Review standby members

High availability lists current roles, direct addresses, platforms, versions, process supervision and maintenance status. An online member may still be ineligible for takeover. For offline, missing or uncertain status, check the sample time, refresh members and verify coordination and connectivity.

The node and maintenance table shows the current primary term in calendar months in the application time zone, followed by days, hours, minutes and seconds. Renewing a lease or refreshing the page preserves the start time. A new election starts a new term. A dash means standby or unavailable timing information. Lease confirmation shows the observation time.

**[Illustrated HA guide · From first install to handover](https://github.com/chatop2020/AKStream.Next/wiki/en-US--deployment--ha-quickstart)** Follow role-specific steps for setup, joining, traffic routing, testing and sign-off.

For 1.0.1.9, check `GET /api/v2/ha/ready` at the direct address of each member. **Route traffic only to an HA member returning HTTP 200.** A reachable web page, readable etcd endpoints, a running Keepalived service or an assigned VIP alone cannot establish readiness.

The coordinator count describes one read-only observation. `0 / 3` means the observation returned no member data, which does not establish that all three etcd nodes are offline. On restart, inspect the local role and term at `/api/v2/ha/status` and use `/api/v2/ha/ready` to check routing readiness. After a monitoring request fails, treat the last sample as historical.

Use the direct standby address for local licensing. Pause candidacy before upgrading. Both members need the [standby WebUI](https://github.com/chatop2020/AKStream.Next/wiki/en-US--deployment--ha-database-writer) introduced in 1.0.0.193. Use the local CLI for the first upgrade of older standbys.

Standby versions come from the running members. After resuming candidacy, verify the eligible count before pausing a primary. See [post-upgrade checks](https://github.com/chatop2020/AKStream.Next/wiki/en-US--deployment--ha-database-writer).

## Read the runtime overview

With permission to view system configuration, open **System management → Runtime overview → High availability**. The panel appears only when the running instance has HA enabled. Expand the details to see the direct API address, membership and endpoint results. The page refreshes every 20 seconds and may reuse dependency observations for 15 seconds. During a transition, query readiness directly.

![1.0.0.190 test UI showing a ready primary with a separate recording search warning](https://raw.githubusercontent.com/wiki/chatop2020/AKStream.Next/media/docs-media/first-run/v190-primary-with-warning.png)

This screenshot uses example data. The member `primary` is ready and `secondary` holds a membership lease. The amber notice means recording search is paused. This case requires no group reset, database change or manual switchover.

| Observation | Meaning and next action |
| --- | --- |
| Primary, writable, not ready | Election succeeded. Check `reasonCode` for recovering or unavailable dependencies and withhold traffic |
| Ready primary with a license warning | Licensed services can run. Verify licensing, models and vector services on each member if search is needed |
| Standby login returns 503 | A standby rejects normal logins and business API calls. Use the shared entry for the ready primary |
| Three out of three coordinator endpoints are readable, zero standbys | Three coordinator addresses responded. No other application member is registered to take over |
| Reads failed, membership unknown | Check the coordinator, network, certificates and permissions. Do not assume the group has no other members |
| Local VIP and running Keepalived | These are local observations. If `ready` returns 503, check the configured health port and path. A separate load balancer may own the VIP |

## Check members without signing in

Replace the example scheme, host and port with each member’s direct API address. Do not use the VIP for both requests. If there is only one application instance, query that member alone.

```bash
for member in http://192.0.2.11:5800 http://192.0.2.12:5800
do
  echo "$member"
  curl -sS --max-time 5 -w '\nHTTP %{http_code}\n' "$member/api/v2/ha/ready"
done
```

1. Compare `groupId` and `nodeId`. The fixed IP and VIP of a single host can reach the same member.
2. Expect one `Primary` returning 200 and the remaining standbys returning 503. Withhold traffic if none returns 200. If multiple addresses return 200, rule out duplicate routes to the same member. If distinct members are ready, stop routing and verify coordinator identity and isolation.
3. Use `/api/v2/ha/live` and `/api/v2/ha/status` for process, role and epoch information. Standalone mode also returns 503 from the HA readiness probe. Use `/health` and business checks for standalone instances.
4. After login, `GET /api/v2/ha/overview` returns `runtime`, `observation` and `warnings` with `system.config.view`. Public probes omit license details. Use HTTP status and stable fields for automation.

## Interpret the reason code

| Reason | Check first |
| --- | --- |
| `ha_member_maintenance` | Candidacy is suspended. Resume it from the current primary’s overview when maintenance ends |
| `ha_other_primary_active` | Another primary is active. Check whether the entry routed the request to a standby |
| `ha_previous_owner_isolation_required` | The process is waiting for the previous owner to stop safely, even on a single-member restart. The page rechecks local status every three seconds. Election continues automatically when safe. Do not remove the leader key or revoke its lease |
| `ha_duplicate_node_id` | A lease still occupies the instance ID. Use a unique ID for a new member. For a reinstall, stop the old process and wait for expiry |
| `ha_execution_supervision_required` | Verify local process supervision or external fencing against the [HA service templates](https://github.com/chatop2020/AKStream.Next/wiki/en-US--deployment--ha-database-writer) |
| `ha_coordination_unavailable` | Verify coordinator addresses, identity, certificates and group key permissions, including `last-grant` with per-key etcd ACLs |
| `ha_readiness_probe_stale`, `ha_core_dependencies_unavailable` | Check for timeouts. Older versions may only report a general failure. Compare storage transfers, database connectivity and media logs at the same time |
| `ha_database_not_ready` | Check the shared business database for restarts, disconnected sessions and slow queries |
| `ha_managed_media_not_ready`, `ha_managed_media_identity_not_ready`, `ha_rtc_recovery_not_ready` | Check the local media service, its instance ID and RTC recovery |
| `ha_ai_scheduler_not_ready`, `ha_video_ai_not_ready`, `ha_search_not_ready` | Check enabled rules, models and local compute policies. With rule-managed search and no active search tasks, the configured external vector service is still checked. No placeholder rule is required |
| `ha_recovering_services`, `ha_media_heartbeat_not_ready` | Verify the managed process, native media ID, heartbeat and current ownership |
| `ha_protocol_listener_not_ready` | Check the enabled inbound GB28181 listener address and port. Diagnose outbound cascade registration separately |
| `ha_local_recording_root_not_ready` | Check local staging volume, disk identity and write access. Confirm that the expected volume is mounted before rebinding |
| `ha_shared_recording_storage_required`, `ha_recording_storage_not_ready` | Verify an enabled, selected shared target. Test upload, readback, Range and delete permissions |
| `ha_configured_feature_unavailable` | Check the running version and license details. Base recording authorization or licensing service failures can still block readiness on 190 |
| `ha_required_model_not_installed`, `ha_vector_service_not_ready`, `ha_vector_space_not_ready` | For enabled and licensed search, check each member’s model files, compute resources, vector connection and dimensions. See [pgvector troubleshooting](https://github.com/chatop2020/AKStream.Next/wiki/en-US--deployment--pgvector) |

**Repeated restarts on 189** can occur after election when external vectors are selected and the trial lacks recording search. Version 190 keeps the configuration and rules, pauses search and indexing, and shows a separate warning. Text search can then return `409 feature_not_licensed`. Avoid increasing timeouts or clearing the database. Back up first and follow the [HA maintenance steps](https://github.com/chatop2020/AKStream.Next/wiki/en-US--operations--backup-upgrade).

## Investigate repeated VIP outages

1. Use each member’s fixed address to record the time, `nodeId`, `epoch`, `servingReady`, `reasonCode` and the HTTP status from `/api/v2/ha/ready`. The overview checks a waiting primary every three seconds. Readable coordination endpoints only confirm connectivity at sample time.
2. Compare `journalctl -u keepalived` with `ip -br addr` on each host. FAULT followed by MASTER on the same member and term can indicate a temporary withdrawal. If the term changed, record election, readiness and address assignment separately. There may be no routing target while the elected member is waiting.
3. Align time zones across database, object storage and application logs. If multiple members report storage failures, check the shared target’s write availability and latency first. Keep readiness and write protection enabled. Verify transfer and readback of a new recording segment.
4. With UDP signaling on a local Keepalived VIP, the listener starts before recovery sends invitations. Check the INVITE response, RTP arrival, live stream and new recording after registration. The protocol diagnostics window includes historical failures. Narrow the period and inspect the latest result for the device and command.

## Estimate takeover and check the returning primary

Defaults are a 15-second lease, a 3-second renewal and polling interval and 5 seconds for cleanup. With etcd, verified native Linux supervision and a healthy standby that promptly observes the last grant, allow **roughly 20–23 seconds for election**. A cold standby, a missed renewal, network delays or different fencing can increase this. The default 180-second startup recovery limit and 20-second unhealthy grace period apply to readiness failures, not election timing.

When a replacement is active, the returning member stays on standby. It can compete if the role is still open. The initializer is not a permanent primary. Allow additional time for routing and business recovery. Check the [entry and network configuration](https://github.com/chatop2020/AKStream.Next/wiki/en-US--deployment--ha-network), then test login, live playback, finalization of a new recording and playback of an older one from a client.
