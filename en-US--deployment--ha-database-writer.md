# Application standby and automatic takeover

Version 209 adds an opt-in primary/standby mode. Members remain online, while only the qualified primary pulls streams, records, processes protocols and runs AI. Election uses an operator-provided etcd or Consul service. The business database remains an external shared dependency: AKStream.Next does not deploy database services, manage database failover, or install HA election procedures or triggers.

## WebUI configuration (211 and later)

Open **System management → High availability / primary and standby** (Chinese UI: 系统管理 → 高可用与主备). The page shows the local member role, epoch, lease and serving readiness. Configure the group, bootstrap member, stable media identity, direct member API, public VIP, etcd/Consul endpoints, credentials, certificates, timing, isolation and AI resource mapping here.

Validation checks parameters. The connection test only reads coordinator status; it does not acquire election leases, start workers or replace failover acceptance. Saving uses a configuration fingerprint, a backup and an atomic update of the local `akstream.next.Deployment.json`. It does not restart the process or change its live role. Saved changes take effect after a controlled restart and member preparation.

Secrets are never returned. Empty secret inputs retain existing values; explicit clear removes them. Viewing requires `system.config.view`; validation, testing, saving and template export require `system.config.manage`. Environment or command-line overrides make the page read-only. An active HA member cannot disable HA, change groups or reassign coordinator identity through this page.

Export a standby overlay using a distinct node ID, direct URL and port. It excludes passwords, business keys and database credentials. Merge it into a complete member configuration and prepare separate media ports, paths, services and shared dependencies. The page does not install peers or manage LVS. Standbys still reject normal business login and API calls; configure them before enabling HA, then use the documented deployment maintenance procedure.

## Requirements

Use the same application version, business ClusterId, HA GroupId and shared business database endpoint. Application failover has been checked with MySQL/MariaDB and PostgreSQL; the database team manages database availability. Each member has a unique NodeId, native MediaServer identity, installation/configuration/data directories, API listener and service name. Each member manages one local or same-unit MediaServer. ServiceMediaServerId preserves the group's existing business media references.

Select an available S3 target such as MinIO or RustFS for new recordings. Files are still sealed locally, uploaded and verified before the remote locator is published. Changing the target does not migrate history automatically. Distribute consistent business security material securely; keep member Agent identities separate.

Predeploy every enabled rule's model files, supported runtime and valid entitlement on each candidate. General model artifacts belong in the member's content-addressed Data/Ai/Models directory. Takeover checks local content and probes the selected device again; old device validation is not reused. Different hardware requires explicit AiResourceMap mappings. Missing resources do not cause a silent device fallback. Recording search requires a continuously reachable external vector service and matching model spaces; two members must not open one local vector directory.

## Member preparation

The member template bundle contains deployment overlays, MediaServer settings and independent systemd examples. Extracting it does not enable HA in an installed ordinary service. Example overlays intentionally omit coordinator endpoints and refuse to start until completed.

Configure Enabled, GroupId, BootstrapNodeId, ServiceMediaServerId, InternalApiBaseUrl and Coordination provider/endpoints. The original business instance initializes the group; subsequent failover is not restricted to that initial member. InternalApiBaseUrl must address the specific member directly, not the VIP. All coordinator endpoints must belong to one coordinator cluster. Supply authentication and certificates through deployment secret management.

Run locally on each member:

```bash
dotnet AKStream.Next.dll --prepare-ha-member --config-dir=/absolute/member/Config
```

Preparation operates on local configuration, business security material and disk identity only. It does not connect to the business database or start business services, and does not silently rebind a changed disk. Its output includes member service names. If example IDs change, adjust service filenames accordingly. Check the actual dotnet, program, Config and MediaServer paths. The native HTTP port must match the local BaseUrl.

Same-host deployments isolate API ports, installation/configuration/data/IPC directories, services and Agent files. Native Linux deployments retain the template's supervised process-group cleanup settings. Docker, Windows, macOS or unverifiable supervision requires a trusted external isolation endpoint. Lease expiry alone does not prove that the old media executor has stopped. A QA fencing broker is not a production deployment.

## Probes and LVS

| Endpoint | Meaning |
| --- | --- |
| GET `/api/v2/ha/live` | Process liveness and minimal role; 200 does not mean business readiness |
| GET `/api/v2/ha/status` | Local role, epoch, execution eligibility and recovery status |
| GET `/api/v2/ha/ready` | 200 only for the qualified primary with recovered core services and a fresh successful background dependency check; otherwise503 |

Probes need no login, do not update sessions and do not initiate election, storage checks or recovery. `businessWritesAllowed` is execution eligibility; route traffic using ready and `servingReady`. Standby business APIs, including login, return503, `ha_not_active_writer` and Retry-After. This also prevents implicit session, heartbeat and worker writes.

Operators deploy LVS/VIP separately. Set Ha.PublicAddress and Http.PublicBaseUrl when integrating the VIP, and route the HTTP, SIP, RTSP/RTMP, RTP/RTCP and WebRTC/ICE ports actually in use. PublicAddress changes advertised addresses, not physical listeners or internal management addresses. Do not route writable traffic to every live member.

## Recovery and file ownership

A primary stops business when coordination eligibility is lost or core readiness remains unhealthy. A standby promotes only after old-executor isolation, then restores business media ownership, streams, recording and applied rules. Still-valid manual work resumes too; a manual stop does not become an automatic recording plan. An offline camera, intentional quota pause or adaptive AI rate reduction alone does not make the whole node unhealthy.

Historical file IDs, origin nodes and paths are retained. New primaries read archived S3 recordings even if the origin is offline. Unarchived originals retain durable transfer intent. When the original member returns, it may serve local bytes or remove verified cache under current-primary authority; only the primary updates business indexes. An unreachable origin is not permission to delete its sole original.

Expect brief reconnects and possible loss of a small unarchived tail. Timing includes coordination, isolation, media startup, device reconnect and model preparation. Preserve idempotency identifiers when retrying. RTC/media connections use SDK reconnect paths; native connection state is not copied between executors.

## Maintenance and acceptance

Start the initializing member, verify ready=200, then join standbys. Check healthy-primary standby isolation, abrupt failure, network partition, non-preempting recovery of the old primary, dependency outages, manual/automatic recording recovery, old S3 playback/download/deletion, and each member's actual model backend. All cameras need not be online for core readiness.

HA changes require controlled restarts. Do not disable HA or change groups through one member, and do not clear live coordination state. The ordinary single-instance upgrader is blocked for HA members: remove a member from candidacy, then update its independent deployment directory. Infrastructure teams remain responsible for database, S3, coordinator and vector-service availability.

The member preparation command writes a local installation marker. A standby must not run the ordinary first-install wizard. Do not override shared business settings through member environment variables or CLI arguments: conflicting overrides block recovery with ha_shared_configuration_local_override instead of causing a restart loop. Physical identities, paths, listeners and coordination credentials remain local deployment settings.

## External isolation endpoint

Deploy a trusted FencingEndpoint when verified native Linux systemd deadline protection is unavailable. The application sends an HTTPS POST with FencingToken as Bearer authentication. The operator must confirm termination of the exact previous executor and its managed media and protocol children before returning success. An unreachable API or missed heartbeat is insufficient.

Request fields are requestId, groupId, nodeId, sessionId, epoch and requestedBy. A successful JSON response sets isolated=true and echoes requestId, nodeId, sessionId and epoch exactly. Return isolated=false or an error status when isolation cannot be confirmed. Target the previous session rather than a later process restarted with the same node identity. Handle repeated requests, use a trusted certificate, and complete or fail within the5-second call budget. Redirects and mismatched receipts are rejected. Never use an endpoint that unconditionally reports success.

After an old execution lease expires, the primary can continue queued manual recovery jobs for archived S3 files in its media group while retaining confirmed progress. Unarchived originals are not treated as local files on the new member; eligible jobs can continue after archival. Completed live vectors awaiting recording association remain eligible for binding or expiry cleanup without rewriting their capture-node or file origin.
