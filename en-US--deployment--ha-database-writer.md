# Primary/standby: configure, prepare and verify takeover

**[Illustrated HA guide · From first install to handover](https://github.com/chatop2020/AKStream.Next/wiki/en-US--deployment--ha-quickstart)** Follow role-specific steps for setup, joining, traffic routing, testing and sign-off.

**Repurposing a standalone host** permanently clears prior business data and managed local and remote recordings on final confirmation. Use the .akha entry and review section 08 of the [enrollment guide](https://github.com/chatop2020/AKStream.Next/wiki/en-US--deployment--ha-quickstart) before proceeding.

For 1.0.1.7 and later. Open **System management → High availability / primary and standby** (Chinese UI: 系统管理 → 高可用与主备). All member processes may remain online, but only the qualified primary pulls streams, records, processes protocols and runs AI.

Leave Enable unchecked while preparing the deployment. Complete shared dependencies, independent member setup, ports and isolation before enabling. Saving does not change the running role. “Saved, restart required” means the file is saved while the process still uses its startup HA settings.

Start with [HA ports and VIP planning](https://github.com/chatop2020/AKStream.Next/wiki/en-US--deployment--ha-network). Preserve the original instance ID, stable media ID and recording references. Addresses below are documentation examples, not accessible services.

For an incident, start with the [overview screenshot and reason codes](https://github.com/chatop2020/AKStream.Next/wiki/en-US--operations--ha-readiness). Before updating a running member, read [HA maintenance](https://github.com/chatop2020/AKStream.Next/wiki/en-US--operations--backup-upgrade).

During rolling upgrades the effective webhook event and recipient lists are compared. Duplicates and empty entries alone do not require a restart. Genuine environment overrides still need review. If installation succeeds but a member cannot stand for election, check its group configuration and running version. See [mixed-version upgrades](https://github.com/chatop2020/AKStream.Next/wiki/en-US--deployment--online-upgrade).

## Choose the next primary

1. Sign in to the current primary through the VIP as a super administrator. Open **System management → High availability → Cluster members**. All candidates need transfer support. Check the target is online, eligible, running the same version and reporting the same group revision. Wait for upgrades, maintenance and configuration restarts to finish.
2. Choose **Switch to primary** on the target. Type its exact name and confirm. Existing connections can drop. The preference applies to this handover only. Other maintenance choices stay in place. The former primary can rejoin as a standby after restart and verification.
3. Verify the previous primary has stopped, the target holds a new term, business services are ready and the entry has recovered. Normal election resumes after the preference expires. After a disconnect, check the actual leader through the shared entry before taking any further action. Verify external routing separately. Test playback, new recordings and conference media.

For API use, read `GET /api/v2/ha/overview`. Check runtime.groupId, runtime.epoch, observation.leader and the target configurationRevision and memberFingerprint. Submit groupId, expectedEpoch, nodeId, memberFingerprint and confirmation to `POST /api/v2/ha/configuration/transfer`. Repeat nodeId exactly in confirmation. Only interactive super administrator sessions are accepted. Refresh the fingerprint after a restart. The response acknowledges submission only.

## Group configuration and local settings

| Scope | Examples | Operation |
| --- | --- | --- |
| Business policy | Recording schedules and retention, device protocols, publishing policy, meetings, GPS, notifications, selected external vector service | Edit on the current primary and check the revision on standbys. Use protected configuration channels for credentials |
| Overridable defaults | Scan periods, concurrency, cache, disk budgets, log retention and file size | A member inherits unspecified values and retains explicit settings |
| Member settings | Member and Agent identity, interfaces, directories, hardware, media management credentials, certificate files | Verify each host separately. Avoid copying an entire configuration directory |
| Coordinated changes | Business database, migrations, coordination, VIP, proxy trust, security switches, origins, deletion of pending events, update enablement | Use dedicated checks and approve changes on each host. Operations manages schema changes |
| Network settings | SIP advertisements, RTC candidates, port mappings | Derive from the service entry and local network, then verify listeners and firewall rules |

The join wizard provides one-time connection and network drafts for review. Routine synchronization does not switch databases or interfaces. A standby checks group revisions and skips unchanged content. Some settings require a restart. Members queue for restarts and maintenance pauses the check. For mismatches check environment and command-line overrides, file permissions and local dependencies. Retain pre-upgrade backups. The service cannot infer or undo historical overrides.

## VIP and traffic entry

Select the entry in step 2 or under System management → High availability. Existing installations default to unchanged. Upgrades and elections do not edit system configuration. Etcd or Consul determines the application owner. Traffic routing is configured separately.

The page detects the local Keepalived service. When it is missing, stopped or unmanaged, fill in the fixed member API address and copy the full readiness URL for operations. Recheck after starting the service. The node table puts the current primary first. An online heartbeat does not establish leadership.

- **Local Keepalived**. For a standard Linux systemd installation, operations prepares Keepalived, the interface, peers, VRID and the same VIP on each candidate. The preview supports a single standard instance dedicated to the selected VIP in `/etc/keepalived/keepalived.conf` or its `conf.d/*.conf` include. Existing checks stay in place. In step 10 confirm the file, VIP and URL. On an installed primary use a super administrator session. On a standby without ordinary login, run `sudo akn keepalived` on the member, review and type `APPLY`. This command only configures the local readiness check.
- **Remote Keepalived / LVS**. Copy the full direct URL of `GET /api/v2/ha/ready` for each member. Operations must route only to a 200 response. Exclude 503, other statuses, timeouts and connection failures. Never probe the VIP itself. An external director can own the VIP without a local address binding. Provision separate Web, SIP and media forwarding.
- **Unchanged**. Leave Keepalived untouched. Coordinate removal of old VIP rules with operations before changing architectures to prevent multiple owners.

The local check polls loopback every two seconds and requires HA, matching group and node, a writable primary and traffic readiness. One failure disqualifies the instance. Two consecutive successes restore eligibility. Direct HTTPS must validate on loopback. Applying the change may move the VIP. Backups go to `/etc/keepalived/.akstream-backups`. Validation precedes reload. Mirror the managed instance and script in Ansible to avoid replacement. See [traffic and port planning](https://github.com/chatop2020/AKStream.Next/wiki/en-US--deployment--ha-network).

Known members appear offline after membership expiry. This only indicates absence of a live membership lease. The machine may still be running. Check read permissions when membership is unknown. Older non-bootstrap members must run the new version once to register.

### Members on different operating systems

Group identity does not require one operating system. Match versions, protocols, group, keys, shared database, storage and stable media identity. Install each host's own platform package. For mixed Windows, macOS and Linux, use a remote entry with a separate Linux gateway pair managing the VIP and LVS or equivalent forwarding. Check `/api/v2/ha/ready` on each fixed member address and route only to a ready primary returning HTTP 200. Configure the required TCP and UDP rules for Web, SIP, RTP, RTC and TURN. Do not announce the same VIP from both gateways and application hosts.

A gateway cannot fence a previous primary. Members without verified native Linux supervision need an external isolation service. Equip all candidates in a mixed group to isolate any former primary and test network partitions for single-writer behavior. Verify service managers, certificates, paths, licensing, time zones, media capabilities and hardware per host. Test takeover, recording and playback in the actual target environment.

## Upgrade one HA member at a time

Use this procedure with one standard `akstream-next.service` and `akstream-next-agent.service` pair per Linux host. Back up programs, configuration and keys. Verify package version, architecture and SHA-256. Preserve group and member identity, the shared database, recording paths and the installation lock.

- **One host.** Schedule downtime for live streams and recording. Leave candidacy and HA enabled. Verify a local 200 from `/api/v2/ha/ready`, Agent connectivity and version before adding a standby.
- **From 190 or an earlier 191 build.** The old UI can accept uploads and then refuse execution. Place the new package outside the install directory. Run `cd / && sudo akn upgrade /tmp/AKStream.Next-1.0.1.11-linux-x64.tar.gz` on the target, adjusting path and architecture. Compare checksums to distinguish builds with identical names.
- **Subsequent web updates.** On the current primary, open System management → System upgrade, upload the same or a higher version, check it and confirm with `UPGRADE`. With no standby selected, only this member is updated. Recheck after a term or primary change. A VIP can show the new primary's local records. Verify the original member in the overview before attempting another operation.
- When both ends support distribution introduced in 1.0.1.2, a super administrator can [update selected standbys or synchronize them later](https://github.com/chatop2020/AKStream.Next/wiki/en-US--deployment--online-upgrade) from the primary. For manual uploads, supply one matching archive per platform for the same version.
- **Manual member updates.** Place a standby into maintenance, update it locally, check stability and resume candidacy. Verify takeover prerequisites before updating the primary. A stable standby or maintenance member can pass without a running media service. Primaries require business readiness and Agent connectivity. Custom units, multi-instance hosts and containers use their dedicated deployment procedures.

## Add a standby using an encrypted join package

Use 1.0.1.9 on both machines. Older 190 packages still work but require manual connection settings. For a fresh group, stop the old members and their automatic restarts, then initialize one member with a new group ID and dedicated database. Reuse a retired group name only after verifying that all former members have stopped. Wait for the first member to be ready.

### Export on the current primary

1. Sign in as a super administrator. Open **System management → High availability → Add standby**. Resolve pending edits and restart as required to use the active settings. Ordinary configuration accounts and API tokens cannot export group keys.
2. Enter a distinct instance ID such as `video-node2` and the standby’s fixed IP such as `192.0.2.12`. A bare IP uses the current port. Specify a full URL for a different port or HTTPS. Do not reuse the VIP or the primary’s direct endpoint.
3. Choose a transfer passphrase of 6 to 128 characters. Digits alone are accepted. Verify the target and confirm export of the `.akha` file. It contains group keys and credentials for the shared database. Short passphrases are easier to guess. Use HTTPS or a protected management channel. Deliver the passphrase separately, import within 24 hours and delete the file afterwards. Expiry only limits wizard import.

![Export on the primary using example member identifiers and addresses](https://raw.githubusercontent.com/wiki/chatop2020/AKStream.Next/media/docs-media/first-run/v191-export-join.png)

### Import and select a group on the standby

1. Open the standby’s direct address and verify its setup code. In step 2 choose Join or reinstall. Select the file and enter the transfer passphrase, then click Import.
2. To find a group first, enter the etcd or Consul endpoint, prefix and credentials below, then query available groups. Review the primary, initializer, stable media ID and online or maintenance state. Select a group and import a matching file. Selection alone cannot authenticate a member. Only the supplied prefix is read. If listing is denied, try a direct import and single-group check.
3. Confirm the instance ID, direct URL, public URL, advertised IP and coordinator. Supply any required local authentication, certificate and fencing settings, then check connectivity and group identity. For a duplicate ID, verify the deployment, stop the previous process for a reinstall and wait for its lease to expire.
4. In step 3 test the imported database connection. Switching to manual input requires a new password entry. For SQLite select the locally accessible shared file. In steps 4–7 verify performance, modules, media ports and local paths. The member web port comes from the standby direct URL. Host tuning requires local opt-in.
5. In step 8 check the vector connection, schema, query mode and cache policy. The active MinIO, RustFS or S3 destination and credentials are read from the shared database. Joining leaves tables and administrators intact and does not transfer recordings or local indexes. In step 9 verify HTTPS termination, domains and renewal settings. Select local certificate and private key files or accept issuance terms locally. Prepare coordinator authentication, AI and map keys, hardware and licensing per host.
6. Complete step 10 by the displayed deadline. Temporary credentials expire after at most two hours or at package expiry if sooner. Reimport after reloading the page or restarting setup. Final confirmation saves the keys in a dedicated local directory without overwriting previous keys. A standby rejects ordinary login. Verify membership from the current primary.

![Example group discovery and join import in the wizard](https://raw.githubusercontent.com/wiki/chatop2020/AKStream.Next/media/docs-media/first-run/v191-join-group.png)

**Legacy files.** The advanced JSON overlay helps operators merge offline settings. It contains no group keys and cannot be renamed into a join package. If the original `auth-keys.json` is already on the standby, the advanced field accepts its directory or full path on that server. A path on the browser computer or primary will not work. For a mismatched key, verify the group and export again from its current primary.

**External isolation.** Leave both fields blank when native Linux systemd supervision has passed and external isolation is unused. Otherwise obtain an HTTPS endpoint that can confirm the old primary has stopped and its dedicated token from operations. Do not enter an etcd address, Keepalived, VIP, login password or setup code.

## Enter maintenance and resume candidacy

Sign in to the current primary as super administrator. Open **System management → Runtime overview → High availability**, select the member and confirm maintenance. The group’s `maintenance/<member ID>` record persists across lease expiry and restarts. Identity, settings, keys and data are retained. Update all candidates first since earlier builds do not honor maintenance records.

![Runtime overview with the only standby paused for maintenance](https://raw.githubusercontent.com/wiki/chatop2020/AKStream.Next/media/docs-media/first-run/v190-maintenance.png)

- A paused standby cannot be elected. Pausing the only standby leaves no replacement during a primary failure.
- Pausing the primary stops its business process and triggers handover. Another online eligible member supporting this workflow is required. Verify standby dependencies in a maintenance window and expect an interruption. Sign in through the shared entry once the new primary is ready. Check that the supervisor has restarted the original member.
- To finish maintenance choose Resume candidacy on the current primary. An offline member still needs its service started. It will not preempt a valid primary. If a request times out or the term changes, refresh on the current primary before retrying.

## License, upgrade or retire a member from the standby WebUI

Both members require 1.0.0.193 or later. Standbys on 191 and 192 need a local command for this first update. An online standby can remain eligible during licensing. Use its direct address.

1. As a super administrator on the primary, open **System management → Runtime overview → High availability**. Select **Get and copy maintenance code** beside the online standby. Verify the member ID and address before opening its WebUI. If clipboard access fails, copy the masked value manually. Use HTTPS or an isolated management network. Keep codes out of URLs and logs.
2. Open the direct standby address, for example `http://192.0.2.12:5800/`. Redeem the code once within three minutes. The session lasts 15 minutes. Request another code after reload, restart, handover or maintenance changes. Ordinary logins and API tokens cannot replace it. If the primary or coordination service is unavailable, restore it first.
3. Check limits and features in **Local license**. Generate and copy the request code on this standby. Have the issuer sign a license for this installation, paste the returned code or choose its `.aklic` file and select **Import local license**. Check edition, features and expiry. Each machine needs its own request code. Licensing preserves candidacy.
4. Under **Settings and impact**, review database type, recording paths, performance, lease and ports. Each setting explains where to change it and its effect on failover. Shared database, storage, performance and election identity are read-only. **Traffic entry** shows VIP and probe information. If the VIP reaches a standby, check routing. A standby must return 503 on `/api/v2/ha/ready`.
5. Before an upgrade, applying local Keepalived checks or retiring a member, select **Enter maintenance** on the primary and issue another code. With one standby, failover is unavailable while paused. Preview the local check under **Traffic entry** before confirming. Under **Upgrade and departure**, select **Check official updates** and **Download and validate locally**, or upload an official Linux package matching this architecture with the same or a higher version. Verify version, platform and digest and enter `UPGRADE`. A same-version replacement also restarts the member. Verify SHA-256 and follow the [local upgrade instructions](https://github.com/chatop2020/AKStream.Next/wiki/en-US--deployment--online-upgrade) if an older console rejects it. This upgrade requires a standard Linux systemd installation. After restart the member stays paused. Get a new code, verify the version and resume candidacy from the primary.
6. Use **Leave group permanently** only to repurpose this machine. Verify another primary is ready and the VIP has moved away. Acknowledge independent deployment and type the exact member ID. The shared database remains intact and candidacy cannot be resumed for this ID. Reopen the fixed address and configure a fresh identity, database and independent recording directory. Existing recordings remain on disk without automatic relocation or indexing. Avoid this action for upgrades or temporary downtime.

## Inspect HA in the runtime overview

Open **System management → Runtime overview → High availability** from the business entry with system configuration read permission. This section appears only with HA running. Compare local role, readiness and write eligibility with coordinator reads, the primary and leased members. Expand for direct addresses, term, lease expiry and endpoint results. Refresh runs every 20 seconds with a 15-second probe cache. Failed reads leave membership unknown. Leases alone cannot establish failover readiness.

The advertised IP / VIP is compared with local interfaces. Keepalived reports the local Linux systemd unit. A separate load balancer may own the VIP. Check reachability from a client and route traffic using `/api/v2/ha/ready`.

### Verify an upgraded standby and its candidacy

Open **System management → Runtime overview → Node and maintenance status**. Starting with 1.0.0.194, each live process reports its own version. Standbys do not update the shared business heartbeat. The lease confirmation time is the last observation that verified the member was online. Standalone deployments retain the last business heartbeat.

- **During a rolling upgrade**, update a standby first and then the primary. An older primary may still show historical versions. Check the standby directly. A newer primary shows an unreported version for an older peer that sends no version. Offline or unreadable members have no current version. Avoid failover or reinstallation solely to refresh the display.
- **Online** means a member holds a lease. **Eligible** means the standby has reported its candidacy. The maintenance marker clears before the next registration. The page checks every three seconds for up to 30 seconds after resuming candidacy. Wait for at least one eligible standby before pausing the primary. If eligibility stays unconfirmed, check supervision, coordination connectivity and the standby version.
- After takeover, verify HTTP 200 from `GET /api/v2/ha/ready` on the new primary and check the public entry point.

### Why a ready primary can show a recording search license warning

Starting with 1.0.0.190, a member without the optional recording search entitlement retains its settings and rules but pauses search, frame inference and indexing. HA skips search model warm-up and runtime vector checks for that inactive feature. Configuring external pgvector or Qdrant no longer causes repeated exits solely because search is unlicensed. Licensed recording, live video and device access keep their own readiness checks.

Open **System management → Runtime overview → High availability** for the warning. To use search, apply the appropriate license to each relevant member and verify models, compute resources and vector storage. Dependency checks resume when the entitlement becomes effective. Setup still validates external connection settings. Use the HTTP status of `/api/v2/ha/ready` for routing. Lost ownership, shared storage or media failures and licensing service errors still block readiness.

## Restart timing and failback

One application member has no standby. Multiple etcd endpoints provide coordination only.

The wizard defaults to a 15-second lease, 3-second renewal and polling intervals and a 5-second cleanup allowance. With etcd and native Linux process supervision, a standby counts the 20-second safety window from its first observation of the latest confirmed grant. A live lease always blocks takeover. Each new grant resets the timer. The standby rechecks both the owner and the grant before taking over.

Allow roughly 20–23 seconds from the last renewal to election when an already running standby sees the final confirmation promptly. Cold starts, missed updates, older versions and coordinator issues can take longer. Consul and external fencing still use their respective checks. Application recovery, device reconnections and VIP health checks take additional time. Recording gaps remain possible.

Before upgrading, check read and write permissions on the group prefix, including `last-grant` if etcd access is scoped to individual keys. The primary updates this single key in the existing renewal transaction, once every three seconds by default. No additional lease is required. Manage revision history according to the coordinator’s retention policy.

A returning primary waits in standby while the new primary holds its lease. It can compete if the role is still open. The bootstrap ID only determines the first owner. Keepalived manages the VIP separately. When the VIP moves between application hosts, gate traffic on local `/api/v2/ha/ready` returning 200.

## When a group or member already exists

Step 2 checks the coordinator. A new group takes its initial member ID from the instance ID. An existing group keeps its original initializer across failovers.

- **Keep existing data** by joining the group. Check the prefilled bootstrap member and stable media ID. Supply the original group keys and shared database. Use a unique ID for an additional member. For a reinstall, stop the old process and wait until its lease expires before rechecking.
- **Start a separate deployment** with a new group ID and a separate database.
- **Reuse the name of a retired etcd group** only after disabling all previous members and their automatic restarts. Check the group ID, member records, active leases, current primary and last owner. Expired members may have disappeared. Zero recorded members cannot prove all machines are stopped. A fresh bootstrap can remove a verified inactive group. Confirm that every old member is stopped, type the full group ID and confirm removal. This immediately removes the group identity, recorded members and ownership history. Leaving setup cannot undo removal. The database, recordings and other groups remain intact. Check again after five minutes or any change. The new service initializes the same name at startup. This action is unavailable for Consul and reconfiguration.

## 1. Collect deployment inputs

| Input | What must be ready |
| --- | --- |
| Same-version application members | Independent installation, Config, data, local recording spool, services and Agent identity; one managed MediaServer per member |
| Shared business database endpoint | Supplied and operated by the database team; AKStream.Next does not install databases, manage replication or elect database primaries |
| Shared S3 target | A tested MinIO/RustFS-compatible target; every member still needs writable local recording storage |
| etcd or Consul | Client endpoints from one coordinator cluster, authentication, CA/client certificates and permitted key scope |
| Common business security material | Distributed securely and consistently; do not copy the entire installation, Agent identity or device-bound grant as a substitute |
| Vector deployment choice | An external HA service uses one stable endpoint and collection prefix across members. LocalDisk and ManagedLocal keep member-local indexes without failover migration; never share a local data directory |
| Models and runtimes | Prepare models, valid entitlements and the actual backend on each candidate; map different hardware explicitly |
| Isolation | Verified native Linux systemd process-group cleanup, or a trusted external fencing service |
| Public entry | Operator-managed LVS/VIP covering the required HTTP, SIP, RTP, RTSP and ICE/TURN paths |

**Do not attach a standby to the active shared business database as an ordinary standalone installation.** Choose Join in the first-run wizard or use the exported overlay and offline preparation in section 7. A running standby rejects ordinary business login, including implicit session writes.

## 2. Two-machine example

| Setting | Original member A | Standby B |
| --- | --- | --- |
| Host | 192.0.2.11 | 192.0.2.12 |
| NodeId | akstream-next-local, preserving the existing value | akstream-next-backup-1, distinct |
| Business ClusterId | default, preserving the existing value | default |
| GroupId | akstream-next-ha | akstream-next-ha |
| BootstrapNodeId | akstream-next-local | akstream-next-local |
| ServiceMediaServerId | akstream-next-local-zlm, preserving the original business media ID | akstream-next-local-zlm |
| Native MediaServer ID | akstream-next-local-zlm | akstream-next-backup-1-zlm, distinct |
| InternalApiBaseUrl | http://192.0.2.11:5800 | http://192.0.2.12:5800 |
| Public VIP | 192.0.2.100 | 192.0.2.100 |
| Public Web URL | https://video.example.com | https://video.example.com |
| Coordinator | One etcd endpoint set or one Consul cluster | Same cluster and scope |
| Recording spool | A's validated local root | B's independently validated local root |

The stable service media ID belongs to the business group. The native media ID belongs to a particular MediaServer process. Keep these separate. Existing channel and file references remain stable after takeover.

Same-host deployments may use API ports 5800 and 15800, but must also address media, SIP, RTP, ICE and TURN conflicts. Two processes on one host do not survive failure of that host. See [same-host planning](https://github.com/chatop2020/AKStream.Next/wiki/en-US--deployment--ha-network#same-host-members).

## 3. Identity and address fields

| WebUI field | Key under AkStream.Ha | How to fill it | Relationship |
| --- | --- | --- | --- |
| Enable automatic takeover | Enabled | Leave unchecked during preparation; enable only after the checklist and controlled restart | All final members use HA; do not turn one live member into standalone |
| Business group ID | GroupId | A stable name such as akstream-next-ha | Same |
| Bootstrap member ID | BootstrapNodeId | Original business instance NodeId, visible on its member card | Same; not the name of whoever is currently primary |
| Stable media service ID | ServiceMediaServerId | Preserve the original business MediaServer ID, not B's native ID | Same |
| Direct member API URL | InternalApiBaseUrl | Direct root HTTP(S) URL with actual API port, no path, embedded credentials or query | Different; neither VIP nor MediaServer API |
| Public VIP address | PublicAddress | Shared reachable IPv4, no scheme, port or path | Same; may remain empty until the entry is prepared |
| Read-only instance identity | NodeId / ClusterId | Supplied by the member installation; set B's distinct NodeId offline | Distinct NodeId, same business ClusterId |

BootstrapNodeId only controls initial group setup. Other qualified members can take over later. A returning original member does not preempt a healthy primary. The active HA identity fields are locked; changing group or leaving HA requires coordinated maintenance.

The Web public URL is configured separately under HTTPS/certificates or global Http.PublicBaseUrl. It is a full URL such as https://video.example.com, unlike PublicAddress.

## 4. Coordinator fields

Choose one provider per group. Do not mix etcd and Consul, or combine endpoints from independent clusters.

| Field | Guidance |
| --- | --- |
| Provider (Coordination.Provider) | Select the provider supplied by operations |
| Key prefix (Coordination.KeyPrefix) | Default /akstream-next/ha; same scope in a group, separate production/test scopes, never clear active coordination state |
| Endpoints (Coordination.Endpoints) | One client API root URL per line, at most 16; no console path, credentials or bucket |
| Allow internal HTTP (Coordination.AllowInsecureHttp) | Prefer HTTPS; explicitly allow non-loopback HTTP only when operations provides it; this does not configure TLS |
| etcd username/password (Coordination.Username / Coordination.Password) | Coordinator credentials, not AKStream.Next administrator credentials |
| Coordinator Token (Coordination.Token) | Token for that provider, not an application API Token or S3 secret |
| Fixed etcd cluster ID (Coordination.EtcdClusterId) | Optional constraint supplied by operations; do not guess |
| Consul datacenter/node (Coordination.ConsulDatacenter / Coordination.ConsulNode) | Match the coordinator's actual datacenter and session-node requirements |
| Client certificate path (Coordination.CertificatePath) | Server-local PFX/P12 or PEM path, not a path on the operator's workstation |
| Client private key path (Coordination.CertificateKeyPath) | Matching PEM key; usually empty for PFX/P12 |
| Certificate password (Coordination.CertificatePassword) | Fill for an encrypted certificate |
| Trusted CA path (Coordination.AuthorityCertificatePath) | Server-local PEM CA when required; hostname verification still applies |

A common etcd client URL is https://coord-a.example.com:2379, not its peer endpoint. Common Consul HTTP/HTTPS client ports are 8500/8501, not internal RPC 8300. Proxies can change these ports: use the actual service configuration. See [etcd configuration](https://etcd.io/docs/v3.6/op-guide/configuration/), [etcd TLS](https://etcd.io/docs/v3.6/op-guide/security/) and [Consul ports](https://docs.hashicorp.com/consul/docs/reference/architecture/ports).

Existing passwords and tokens are not returned. Empty secret inputs retain values; explicit Clear removes them. Exported overlays exclude secrets, which must be supplied securely on B. Never embed secrets in URLs, screenshots or support tickets.

The connection test requires a business group ID, coordinator provider and endpoints, with credentials and datacenter matching the service. Media and member addresses may be configured later. It reads coordinator status and tests read access to the group scope. It does not acquire election leases or prove all runtime permissions. Operations must grant the relevant key-scope reads, writes, conditional updates and lease/session operations, followed by actual takeover acceptance.

Once HA is running, the coordinator endpoint set and Consul datacenter are part of arbitration identity. The HA page, global parameters and raw configuration editor reject isolated changes. Use coordinated maintenance to stop business execution before consistently changing all members. Credentials, member addresses and lease timing remain subject to controlled restart.

## 5. Timing, isolation and AI mapping

Keep default timing for initial acceptance.

| Field | Default | Meaning |
| --- | --- | --- |
| LeaseSeconds | 15 seconds | Qualification window, not a promise that all video recovers within 15 seconds |
| RenewSeconds | 3 seconds | Renewal interval |
| SafetyMarginSeconds | 3 seconds | Local execution safety margin before coordinator expiry |
| FenceGraceSeconds | 5 seconds | Bounded cleanup of the previous execution unit |
| StartupTimeoutSeconds | 180 seconds | Startup and core recovery budget |
| UnhealthyGraceSeconds | 20 seconds | Grace for persistent core unavailability |
| Request timeout (Coordination.RequestTimeoutSeconds) | 2 seconds | Each coordinator request; WebUI permits 1–5 seconds |
| FencingEndpoint | Empty | Trusted HTTPS isolation service when native Linux supervision cannot be verified |
| FencingToken | Empty | Dedicated isolation-service credential |
| AiResourceMap | Empty | Compatibility field. Promotion does not map another member’s AI policy. |

The server checks timing consistency. Do not lower the lease alone to chase a short failover time. Native Linux services must retain the verified process-group cleanup settings so that a paused or stuck application cannot leave an old MediaServer executing. Heartbeat loss or API failure alone does not prove isolation.

An external fence must identify the old execution session and confirm that its whole managed unit has stopped. A service that always returns success is invalid. See the interface contract below.

**AI is configured per member.** Join packages exclude AI parameters, models, resource policies, rules and vector credentials. Promotion keeps the member’s own applied rules. A member without local rules starts no AI tasks. Configure and apply on that member while primary. Standby remains read-only. Review previously imported configurations, which are preserved. Upgrade all candidates before relying on this policy because older builds can still copy rules.

Prepare both stages of a two-stage model only on members that run it. Validate each model against the local backend. GPU and CPU members can use different models and rules.

Ensure independent availability of the coordination service.

## 6. Prepare recording and search dependencies

1. Configure, test and select S3 using the [recording storage guide](https://github.com/chatop2020/AKStream.Next/wiki/en-US--deployment--recording-storage), while retaining validated local recording roots.
2. Explicitly migrate historical local files if they must remain readable while the original host is offline. Changing the default target does not move history.
3. Choose LocalDisk or ManagedLocal for member-local indexes without failover migration, or External for a shared service. In External mode choose Qdrant or Pgvector. Qdrant uses one stable HTTPS REST endpoint; PostgreSQL + pgvector uses a writable database endpoint/candidate list and a prepared schema. Every member shares the provider, database/schema, credentials and collection prefix. See [pgvector setup](https://github.com/chatop2020/AKStream.Next/wiki/en-US--video--intelligent-search#configure-postgresql--pgvector). Service replication and database promotion remain operated separately.
4. Have vector-service operations migrate existing local vector data while preserving model spaces and collection settings. **Changing to External does not automatically migrate local vectors.** Verify old searches before switching.
5. Prepare each candidate's models, runtime, entitlement and resource policies; validate image/text models and actual queries on each device.

S3 video storage and vector storage are separate services. Putting MP4 files in MinIO/RustFS does not move Qdrant, and an S3 URL is not a vector-service endpoint.

## 7. Save A and prepare B offline

On A, fill the fields, validate and test the coordinator. Once shared dependencies, ports and isolation are ready, save Enabled=true. The current process retains its role until a controlled restart.

For offline deployment export the no-key template using B's distinct member ID, API port and direct API URL. The URL port and API port must match. The download is an overlay, not a complete install configuration: it excludes database credentials, common business security material, coordinator secrets and full media settings. B's hardware map is also not inherited.

Prepare B without connecting it as an ordinary standalone writer:

1. Install the same complete application version into independent program, Config, data, spool and service locations.
2. Merge the overlay into B's complete configuration. Supply the shared database endpoint while retaining B's NodeId, native media identity, ports and paths.
3. Distribute common business security material securely. Supply coordinator credentials, models, runtimes, full MediaServer INI and writable recording roots.
4. Run locally from B's application directory using B's absolute Config path:

    dotnet AKStream.Next.dll --prepare-ha-member --config-dir=/etc/akstream-members/b/Config

5. Preparation does not connect the business database or start workers. It validates local media settings and disk identity, writes the installation marker and prints member service names. Resolve identity mismatches rather than rebinding automatically.
6. Configure the main service using its printed name and real directories. Give the Linux Agent a distinct unit name by replacing the main prefix akstream-next-ha- with akstream-next-agent-ha- while retaining its member suffix; the Agent's managed target remains the main unit. Do not reuse old example names after changing identity.
7. Restart A under HA in a maintenance window, confirm ready=200, then start B. Expect exactly one Primary and the rest Standby.

Preserve the original NodeId and Agent identity of each machine. Standard Linux installations can use the per-member procedure on this page. Use dedicated deployment procedures for custom units, multiple instances on one host or containers.

## 8. Interpret the UI and probes

| Result | Meaning |
| --- | --- |
| Unsaved changes | Browser form only |
| Saved, restart required | On-disk parameters differ from current startup parameters; no live role change |
| Standalone / HA disabled | Current process is standalone, even if a newly edited form has Enable checked |
| Starting | Awaiting qualification and initialization |
| Standby | Waiting; ordinary business login/API returns 503 |
| Primary, not serving | Qualified but core recovery/readiness is incomplete; keep out of LVS |
| Primary, serving | Qualified and recovered; ready should return 200 |
| Fenced | Qualification lost, business execution stopped; investigate before recovery |
| Environment/command-line override | Read-only UI; change the deployment source |
| Fingerprint conflict, 409 | Reload the newer configuration rather than overwrite |

Anonymous probes do not update sessions:

    curl -i http://192.0.2.11:5800/api/v2/ha/status
    curl -i http://192.0.2.11:5800/api/v2/ha/ready

A 200 from /health or /api/v2/ha/live is only liveness. **Select HA backends by ready=200.** Standby, recovering or unhealthy members return 503. Disabled HA does not provide a positive HA readiness assertion.

Viewing needs system.config.view. Validation, testing, saving and export need system.config.manage. The UI does not bypass standby business protection.

## 9. Connect LVS and accept failover

The application manages qualification, isolation and recovery; operations manages the public entry. All enabled HTTP, SIP and media virtual services must choose the same primary. See [ports and VIP](https://github.com/chatop2020/AKStream.Next/wiki/en-US--deployment--ha-network).

Record actual recovery times for:

- Healthy primary with non-executing standbys and exactly one ready=200.
- Primary termination, verified old-unit isolation, standby recovery and non-preemptive return.
- Coordinator network partition without two writers.
- Database/S3/vector dependency failures and incomplete recovery.
- Old S3 playback/download/deletion while the original member is offline.
- Offline cameras, recording-budget pauses and AI downsampling without incorrectly declaring whole-member failure.
- RTC/RTSP reconnection; existing native connections are not moved seamlessly.

File IDs, original owners and paths remain unchanged. A returning source member may serve its original sealed files or clear verified copies under the primary's authorization; only the primary updates business indexes.

Takeover retries desired manual streams and recordings fairly, retaining GB28181 TCP selection. Sealed files with captured upload intents resume toward their original target; takeover does not automatically migrate history to the currently selected target. Pending cuts retain their task IDs and are requeued when all inputs are available in S3. Inputs available only on an unreachable member produce an explicit failure; resubmit after recovery.

When recording search is licensed and enabled, external vector dependencies remain checked after model warm-up. Transient coordinator failures never extend eligibility beyond its confirmed local deadline. Expiry, revoked ownership or permission denial stops the former executor. Qualification and complete serving readiness are separate stages.

## 10. Troubleshoot configuration

| Symptom | Check |
| --- | --- |
| Unsure which bootstrap ID | Original business NodeId, not the new standby |
| Connection test asks for a group | Supply the business group ID, provider and endpoints; media/member addresses may be configured later |
| Test passes but no primary | Runtime key/lease permissions, cluster consistency, common security material, bootstrap identity and isolation |
| Waiting for bootstrap | Start the designated original member; do not clear coordinator keys |
| Qualified but ready stays 503 | reasonCode, local media, S3, shared business configuration, models and external vectors |
| Enable checked but role is standalone | Form, saved file and running startup values differ; save and restart through member maintenance |
| Standby login 503 | Expected protection; use public status and local deployment maintenance |
| Same-host port conflict | Include media HTTP, SIP, ICE/TURN and RTP pools, not only 5800 |
| Old file unavailable on new primary | Archive status, shared security material and S3 reachability; local-only originals need the source member |
| Return to standalone | Coordinate the group in a maintenance window and ensure one executor before changing mode |

## How to identify the active member

A single bootstrap member can acquire leadership. Three etcd servers do not imply three application members. A single application member provides no host failover.

Under `/akstream-next/ha/<group ID>/`, inspect the following records.

| Key | Meaning |
|---|---|
| `members/<member ID>` | Leased registration. From 188 the JSON reports nodeId, role, state, servingReady, reasonCode and probe addresses. Older versions show a session ID. Monitoring can lag by one renewal cycle |
| `known-members/<member ID>` | A persistent directory marker attempted on etcd registration. Allow read/write for this group when using per-key ACLs. It grants no authority. Older members register after upgrade and startup. The group manifest identifies the bootstrap member as well |
| `leader` | Current owner of the primary lease. Media and storage may still be recovering |
| `last-owner` | Historical ownership and isolation evidence, retained after lease expiry |
| `last-grant` | Latest confirmed grant for the supervised Linux primary. Its revision changes on renewal while the leadership epoch stays stable. Retained after expiry, so it cannot establish live ownership. |
| `manifest` | Group identity. Do not delete or edit these keys manually |

Read `GET /api/v2/ha/status` directly on each member. Admit traffic only on HTTP 200 from that member's `GET /api/v2/ha/ready`. A port check on 80 or 5800 cannot determine the role. A standby displays its status. The primary can accept login once its write grant and database initialization are valid. After setup only a ready primary redirects. Lost probes display an unknown state.

- For `ha_execution_supervision_required` verify process supervision or external fencing. Run `systemctl show akstream-next.service -p MainPID,KillMode,SendSIGKILL,FinalKillSignal,TimeoutStopUSec` on Linux. Standard installations use `KillMode=mixed`, `SendSIGKILL=yes` and `FinalKillSignal=SIGKILL`. With control-group the stop timeout must fit the configured cleanup grace period. Back up older units, correct them during maintenance, reload and restart without disabling lease protection.
- Standard Linux installations use `akstream-next.service` and `/var/lib/akstream-next-agent` for Agent data. Dedicated members keep separate units and directories. If registration succeeds but local storage is read-only, check the service and its writable data path before requesting another one-time code.
- `ha_protocol_listener_not_ready` indicates an enabled inbound SIP listener is unavailable. From 188 outbound GB28181 registration is diagnosed independently. Selected shared vector services and enabled rules still require their dependencies.

## External fencing interface

The trusted HTTPS endpoint receives POST with Bearer authentication using FencingToken. Request fields are requestId, groupId, nodeId, sessionId, epoch and requestedBy. Successful JSON sets isolated=true and echoes requestId, nodeId, sessionId and epoch exactly.

Confirm that the particular old session and every managed executor have stopped before success. Otherwise return isolated=false or failure. Support repeated requests, trusted certificates and a 5-second completion/failure budget. Never kill a later session merely sharing the node name. Lease expiry and API failure do not replace isolation confirmation; redirects and mismatched receipts are rejected.

## Appendix: native Linux member service templates

These systemd examples place programs under /opt/akstream-members/a and Config under /etc/akstream-members/a/Config. B needs its own b paths, full media INI and ports. Verify real dotnet paths and directories first.

Use the preparation command's printed service name. Default example identities correspond to akstream-next-ha-62c6a622da8c3d2f.service; changed GroupId/NodeId requires the newly printed name.

    [Unit]
    Description=AKStream.Next HA member a
    After=network-online.target
    Wants=network-online.target

    [Service]
    Type=simple
    User=root
    WorkingDirectory=/opt/akstream-members/a/AKStream.Next
    Environment=LD_LIBRARY_PATH=/opt/akstream-members/a/ZLMediaKit
    Environment=AKSTREAM_NEXT_CONFIG_DIR=/etc/akstream-members/a/Config
    Environment=AKSTREAM_AGENT_CONFIG_DIR=/etc/akstream-members/a/Config
    Environment=AKSTREAM_UPGRADE_STORAGE_ROOT=/var/lib/akstream-members/a/Upgrades
    ExecStart=/usr/bin/dotnet /opt/akstream-members/a/AKStream.Next/AKStream.Next.dll --config-dir=/etc/akstream-members/a/Config
    Restart=always
    RestartSec=3
    KillMode=mixed
    TimeoutStopSec=5
    SendSIGKILL=yes
    FinalKillSignal=SIGKILL
    LimitNOFILE=1048576

    [Install]
    WantedBy=multi-user.target

Keep process-group cleanup, SendSIGKILL, FinalKillSignal and bounded stop timing. The ordinary standalone unit does not replace the HA member service.

Use a distinct Agent service, for example the original A's akstream-next-agent-ha-62c6a622da8c3d2f.service:

    [Unit]
    Description=AKStream.Next HA member a local agent
    After=network-online.target

    [Service]
    Type=simple
    User=root
    WorkingDirectory=/opt/akstream-members/a/NodeAgent
    Environment=AKSTREAM_AGENT_CONFIG_DIR=/etc/akstream-members/a/Config
    ExecStart=/usr/bin/dotnet /opt/akstream-members/a/NodeAgent/AKStream.Next.NodeAgent.dll --config-dir=/etc/akstream-members/a/Config
    Restart=always
    RestartSec=3
    KillMode=control-group
    TimeoutStopSec=10

    [Install]
    WantedBy=multi-user.target

Do not copy another member's Agent token/enrollment identity. After qualification the application prepares its member-specific Agent configuration; check that member's node-agent.json and service name before starting its Agent. A first-time standby must not bypass business protection through ordinary registration.

Save units in /etc/systemd/system, run systemctl daemon-reload and use printed names. Prepare members, start A under HA and confirm ready=200, join standbys, accept takeover, then enable boot startup. Do not start ordinary standalone services simultaneously against the shared database.

Windows, macOS and Docker need their own independent member service/container identities, not copied Linux units. Prepare external isolation wherever native Linux supervision cannot be verified. Docker main names, Agent targets and persistent paths must match the member.

Pre-HA hardware/resource validation must use isolated test configuration and an independent test database. Stop that test instance before preparing the production member. Do not attach a standalone standby to the shared database merely to inspect resources. If a bad member configuration prevents startup, recover its saved local configuration and investigate rather than clear coordinator state or modify the business database.

## RTC meeting continuity

From 1.0.1.8, open **High availability → Standby → RTC state** for the observed room, participant, publication, subscription and recording counts. The RTC role must be enabled. A waiting indicator means a fresh observation is unavailable. Partial counts cover a bounded working set. Older members can omit these fields. Use the readiness probe to route traffic.

Committed meeting state, leadership, permissions, device sessions, events and recording runs live in the shared database. Standbys follow updates without publishing or subscribing. On takeover the new primary checks committed state and retires stale media sessions. A short presence grace period allows clients to reconnect. Mutes, removals and closed rooms remain effective. Visible chat and whiteboard events can be replayed. Sealed recordings remain indexed. New publications can resume the recording on new tracks with a possible gap.

Use a common service hostname or VIP. Check certificates, group identity, shared storage, media ports, candidates and TURN reachability on every member. Live connections must be re-established. Update SDKs and rebuild native runtimes. Record the time from loss of the old primary to entry readiness separately from audio and video recovery. See [RTC acceptance](https://github.com/chatop2020/AKStream.Next/wiki/en-US--sdk--acceptance).
