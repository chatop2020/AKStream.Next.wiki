# AKStream.Next HA deployment and handover guide

For **1.0.1.9**. This walkthrough uses two independent Linux servers, an existing etcd cluster, PostgreSQL and S3-compatible storage. A initializes the group, B joins from an encrypted package and users keep one service address. Repeat B's procedure for additional members. Provision the database and coordinator separately.

For a new installation, follow 01–12 in order. If you already have a primary, start at 07. Operators can refer to 10–16 and users to 12. Screen examples use this version's components and synthetic data. Replace all example addresses, interfaces, ports and names with approved values.

## 01　Separate election, readiness and routing

![One active member and one standby. Both connect independently to coordination, database and recording storage.](https://raw.githubusercontent.com/wiki/chatop2020/AKStream.Next/media/docs-media/ha-1010/topology.png)

- **Election**. Each instance manages its own MediaServer. All members use one etcd or Consul cluster. A recovered former primary normally stays on standby.
- **Readiness**. After election, the application checks fencing, shared dependencies and media recovery. A Primary can still return 503.
- **Routing**. Local Keepalived moves a VIP between hosts. Alternatively, a separate gateway forwards traffic to the ready member. Entering a VIP in the wizard does not provision it.
- **Data**. The shared database holds channels and indexes. Archived recordings come from common object storage. Each host needs independent staging, services, Agent identity and licensing. Plan availability and backups separately for the database, coordination, storage and gateway.

> **Stop and check**　Exactly one member should be ready in steady state. Zero is possible during handover. If both return 200, pause traffic and write tests. Check for two standalone installations, separate coordinators or two probes reaching the same machine.

## 02　Prepare the site worksheet

Keep secrets and installation codes in a protected channel. These examples use direct HTTP on a protected management network and HTTPS for the user-facing address.

| Setting | A, first host | B, second host |
| --- | --- | --- |
| Fixed management IP | `192.0.2.11` | `192.0.2.12` |
| Instance ID | `video-a` | `video-b` |
| Direct API root | `http://192.0.2.11:5800` | `http://192.0.2.12:5800` |
| Bootstrap member ID | `video-a` | Keep `video-a` |
| Group / stable media ID | `video-ha` / `video-media` | Exactly the same |
| Coordinator / prefix | etcd / `/akstream-next/ha` | Same cluster and prefix |
| Advertised IPv4 / VIP | `192.0.2.100` | Same IP without scheme or port |
| User entry point | `https://video.example.com` | Same name, covered by certificate |
| Business database | `db.example.com:5432`, `video_business` | Same writable endpoint and database |
| Recording target | Bucket `video-archive`, prefix `video-ha/recordings` | Target from the shared database |
| Local staging | A's own disk, e.g. `/srv/video/stage` | B's own disk. Paths may match |
| Application zone | `Asia/Shanghai` | Same as A. Verify clock synchronization |

**Five address types**. Users and integrations use the service domain. Member identity, maintenance and gateway probes use fixed direct addresses. Device and media advertisements use the VIP. Media control points to the local managed MediaServer. Coordinator addresses must be client endpoints for the selected service.

**Converting a standalone instance**. Back up and rehearse restoring the database, configuration, security material, certificates, media settings, recording indexes and locators. Keep the original member and media identities. Provision the shared database and recording target first. Verify old recordings. On the existing host open System management → High availability and standby, configure the group, check connections, review and confirm, then schedule a restart. Never initialize the existing database as an empty one. Split old multi-server setups using the [migration guide](https://github.com/chatop2020/AKStream.Next/wiki/en-US--deployment--single-mediaserver) first.

## 03　Check shared dependencies from both hosts

| Owner | Check on A and B | Pass condition |
| --- | --- | --- |
| System | Architecture, clock synchronization, disk mount, free space, DNS | Both resolve expected addresses. Staging disks mount on boot and cover upload interruptions |
| Database | Stable writable endpoint, database, service account, backups | A may initialize the approved new database. B reaches that same database |
| Coordination | Same client endpoints, credentials and CA. Prefix reads, writes, conditional updates and lease or session operations | Per-key access covers the group manifest, leader, last-grant, members, known members and maintenance. Discovery also needs prefix listing |
| Storage | MinIO, RustFS or S3 API, bucket, prefix and service credentials | Write, read, range-read and delete a test object. Retention and capacity match requirements |
| Network | Fixed addresses, VIP, DNS, certificates, ports and VIP owner | One routing design, no duplicate VIP |
| Application | Licenses, modules, models, compute and fencing | Each candidate can carry the workload independently. Never run two standalone writers |

Run these read-only checks on each server with the actual staging path. Resolve missing mounts first to avoid recording to the system disk.

```bash
uname -m
date -Is
timedatectl status
ip -br -4 address
findmnt -T /srv/video/stage
df -h /srv/video/stage
getent hosts db.example.com objects.example.com coord-a.example.com
```

**Fencing**. Losing leadership must stop old media executors. A verified standard Linux systemd installation can leave the external fencing URL and token blank. On failure inspect the application, Agent, service directories and process-group cleanup. Unsupported platforms and unverified supervision require a trusted HTTPS [fencing service](https://github.com/chatop2020/AKStream.Next/wiki/en-US--deployment--ha-database-writer) that confirms the old execution unit has stopped. A readiness URL, coordinator, VIP or unconditional success response cannot provide that guarantee.

**Pass condition**　Independent installations reach the same dependencies. Hold production traffic until fencing and backups are ready.

## 04　Choose the entry point and plan ports

### Option A　Move the VIP directly between application hosts

Use this option where the network permits VIP movement and both Linux hosts have manageable Keepalived services. Hold back production traffic until both readiness checks are operational.

1. Check interfaces, subnet, address conflicts and VRRP communication. Allow IP protocol 112 between peers. Check virtual network rules for VIP movement and ARP.
2. On new Debian hosts prepare Keepalived, curl and Python 3. Back up existing configuration and inspect includes. Preserve unrelated VIPs.
3. The following base instance is for A. Replace `eth0`, VRID `66` and `/24`. Merge into the main configuration or an explicitly included `/etc/keepalived/conf.d/video.conf`. Reuse an existing matching instance if present.
4. On B keep the instance name, VRID and VIP. Set source IP to `192.0.2.12`, peer to `192.0.2.11` and priority to `100`. Use B's real interface. Both start as BACKUP.

```conf
vrrp_instance VI_VIDEO {
    state BACKUP
    interface eth0
    virtual_router_id 66
    priority 150
    advert_int 1
    nopreempt
    unicast_src_ip 192.0.2.11
    unicast_peer {
        192.0.2.12
    }
    virtual_ipaddress {
        192.0.2.100/24 dev eth0
    }
}
```

On a fresh host, `sudo apt-get install keepalived curl python3` installs prerequisites. Check `sudo systemctl cat keepalived` and verify that the main file includes the fragment. Restrict configuration writes to administrators. Review script user and script security. Avoid duplicate readiness scripts.

This fragment defines the VIP relationship only. A host may hold the VIP before the readiness check is installed. Validate both complete configurations on an isolated network or during an approved window. Select local mode in step 2 of setup and confirm the check in step 10 before pointing devices to the VIP.

```bash
sudo keepalived -t -f /etc/keepalived/keepalived.conf
systemctl is-active keepalived
sudo journalctl -u keepalived -n 40 --no-pager
```

After validation, enable a new dedicated service with `sudo systemctl enable --now keepalived`. Verify `systemctl is-active keepalived` returns `active`. For a running service, review impact and reload under change control with `sudo systemctl reload keepalived`.

![Choose automatic readiness integration once local Keepalived is running and manageable.](https://raw.githubusercontent.com/wiki/chatop2020/AKStream.Next/media/docs-media/ha-1010/local.png)

Automatic integration requires one unambiguous standard instance dedicated to the target VIP. It preserves existing checks, adds a local probe, backs up, validates and reloads. A listening-port check or negative priority adjustment alone can leave the VIP on a standby. Reflect the new check and script in configuration management.

**Verify VIP ownership before enrollment.** Keep HA traffic away from standalone hosts and the setup wizard. If a host holds the VIP while its ready endpoint fails to return 200, check the active primary, service logs and loaded tracking rules. Preview is read-only. Editing a file or running `keepalived -t` does not reload the daemon.

- The preview identifies the path, ownership, permissions or link at fault. Configuration, scripts and parent directories require root ownership. Avoid symlinks and group or public write access. Only `/usr/local` with `root:root 0775` gets an additional check for root group membership and extended access ACLs. Avoid recursive permission changes.
- For an intact managed check, preview can propose restoring a single commented reference in the matching instance. Resolve duplicate references, shared scripts or edited check blocks first.
- For example, if `track_script` contains `chk_web` and `#akn_ready_192_0_2_100`, review the instance and VIP. Confirmation retains `chk_web` and restores `akn_ready_192_0_2_100`. Even when the files already match, confirmation validates and reloads Keepalived and can move the VIP. Unchanged files need no new backup.
- While cancellation is available, the wizard leaves Keepalived files and running rules untouched. Cancelling preserves pre-existing rules and manual edits. Final submission verifies the inventory, fingerprint and current configuration before entering the irreversible phase. The wizard then applies the check and verifies that this machine released the VIP before deleting any data. If release cannot be confirmed, this attempt stops before deletion. After interruption, the applied check stays in place. Verify VIP ownership and repeat preflight to resume.

### Option B　Remote Keepalived, LVS or external load balancing

Use an independent gateway for routed networks or mixed host platforms. Local Keepalived is optional in this design. The gateway also needs forwarding rules.

![Remote mode provides the fixed member probe for the gateway operator.](https://raw.githubusercontent.com/wiki/chatop2020/AKStream.Next/media/docs-media/ha-1010/remote.png)

1. Select Remote Keepalived / LVS on each member. Give both direct URLs to the gateway operator. Never use the VIP as its own probe.
2. From the gateway issue GET requests to `http://192.0.2.11:5800/api/v2/ha/ready` and `http://192.0.2.12:5800/api/v2/ha/ready`. Accept only 200. Remove a backend on 503, timeout, refusal, redirect or any other result. Stop forwarding when none qualify.
3. Use the same readiness decision for all protocols. Check certificates, return routes, long-lived TCP connections and UDP sessions. Neither application host needs the VIP locally.
4. Leave unchanged preserves previous rules. Retire the previous VIP owner under change control when switching designs.

### Verify ports by workload

| Direction | Example | Check |
| --- | --- | --- |
| Browser → domain → primary | TCP 443 → application 5800 | HTTPS, WSS, uploads, Range and proxy timeouts |
| Gateway → direct IPs | TCP 5800 | Restrict to trusted probes and management |
| Camera → service | SIP 5060 over UDP or TCP | Registration, heartbeat, directory, streaming and any separate cascade port |
| Devices → media | Example dynamic pool 30000–31249 or fixed 10000 when enabled | RTP/RTCP pairs, sending pool, NAT and ephemeral port collisions |
| Players → media | RTSP 8554, RTMP 1935, media HTTP 18080 | Expose required playback only. Protect the control API |
| Participants → RTC / TURN | ICE 8000, TURN 3478 and configured relay pool | TCP, UDP, advertised mappings, TLS and relay ranges |

Confirm the effective port list under System management → Overview and verify actual listeners. See [network and VIP planning](https://github.com/chatop2020/AKStream.Next/wiki/en-US--deployment--ha-network).

## 05　Install A and complete wizard steps 1–2

1. Choose linux-x64 for `x86_64` or linux-arm64 for `aarch64`. Use the same application version and a managed MediaServer for each architecture.
2. Check the .NET 7 ASP.NET Core runtime and FFmpeg with `dotnet --list-runtimes` and `ffmpeg -version`. On Debian use `sudo apt-get install curl ffmpeg` as needed. Provision the runtime through approved sources or use `--install-runtime` where network access is allowed.
3. On A, verify the release checksum and filename. The example assumes Linux x64. Use the actual extracted folder. Stop on a checksum failure.

```bash
sha256sum -c SHA256SUMS.txt --ignore-missing
tar -xzf AKStream.Next-1.0.1.11-linux-x64.tar.gz
cd AKStream.Next-1.0.1.11-linux-x64
sudo ./Deploy/linux/akstream-next.sh install --package-dir "$PWD"
systemctl status akstream-next.service akstream-next-agent.service --no-pager
```

4. Open `http://192.0.2.11:5800/` over a protected network. In step 1 use **A's own installation code**. Read it privately with `sudo cat /etc/akstream-next/Config/.akstream-next-setup-token`. Never put it in tickets or screenshots.
5. In step 2 enter `video-a` and `Asia/Shanghai`. Select integrated deployment or the appropriate responsibilities. Choose **Initialize a new HA business group** on the first host only.

![A uses video-a as bootstrap member. The fixed direct IP and shared VIP have separate fields.](https://raw.githubusercontent.com/wiki/chatop2020/AKStream.Next/media/docs-media/ha-1010/boot.png)

6. Enter the worksheet group ID, stable media ID, direct address and VIP. Choose the entry point from 04. Select etcd and the shared prefix. Enter one client address per line.

```text
https://coord-a.example.com:2379
https://coord-b.example.com:2379
https://coord-c.example.com:2379
```

7. Enter coordinator authentication. CA and client certificate paths must exist on A. For Consul use the same cluster's HTTP API, token and required datacenter and node. Avoid peer ports, RPC addresses and database addresses.
8. Click **Check coordination connection and group identity**. Continue only with the expected new group. For a name collision contact the owner. Add members by joining. Separate businesses require a new ID and database. Never remove a stopped group to fix connectivity.

**Pass condition**　Verify connection and identity. Actual startup must still demonstrate write and lease permissions.

## 06　Finish steps 3–10 on A

| Wizard page | Action | Continue when |
| --- | --- | --- |
| 3　Database | Choose PostgreSQL, host, port, database and service credentials. Test the connection | The intended new target is confirmed. Stop on any unexpected reset, table removal or database name confirmation |
| 4　Performance | Choose a profile based on cores, memory and workload | Peak demand is covered. Review host tuning separately |
| 5　Modules | Choose required recording, protocol, RTC and AI functions | Both machines have the necessary licenses and dependencies |
| 6　MediaServer and FFmpeg | Check local paths, control endpoint and credentials | Only one local managed MediaServer |
| 7　Addresses and ports | Check direct address, domain, media VIP, SIP, RTP and RTC mappings | No conflicts. Forwarding plan confirmed |
| 8　Storage, vectors, logs and administrator | Select local staging and shared target, retention and first administrator | Storage test succeeds. Secure administrator credentials |
| 9　HTTPS | Check termination point, domain, chain, key and renewal | Probes reach the correct port. Direct HTTPS must also validate on loopback for local checks |
| 10　Preflight | Run database, path, permission, port and configuration checks. Review firewall requirements | Resolve blockers, confirm the plan and choose Finish installation and start AKStream.Next |

![Step 8 with an example MinIO target. Use the object API and retain local staging.](https://raw.githubusercontent.com/wiki/chatop2020/AKStream.Next/media/docs-media/ha-1010/storage.png)

**Step 8**. Choose MinIO, RustFS or S3. Enter the object API endpoint, bucket, prefix, region, credentials and addressing style. Avoid the administration console URL. Run upload, verification, Range read and deletion against the temporary test object. Configure cache limits and free space. The last unarchived segment may be lost on failover.

For shared search results use external Qdrant or PostgreSQL with pgvector. Verify extensions, schema, collection prefix, models and licensing. Local SQLite-Vector and managed Qdrant stay on their host. Verify basic recording first if search is disabled.

**Step 10**. In local mode verify the filename, instance, VIP and `http://127.0.0.1:5800/api/v2/ha/ready`. Confirm the local Keepalived plan for A only. Allow time for restart and media recovery. Check status before resubmitting after a disconnect.

## 07　Verify A and export a standby join package

Run from the management network using the actual scheme and direct port. These checks preserve the HTTP response code.

```bash
curl -sS --connect-timeout 3 --max-time 6 -w '\nHTTP %{http_code}\n' http://192.0.2.11:5800/api/v2/ha/ready
curl -sS --max-time 6 http://192.0.2.11:5800/api/v2/ha/status
```

1. Verify `enabled=true`, `nodeId=video-a`, `groupId=video-ha`, Primary, `servingReady=true` and HTTP 200 from ready. Sign in to A and verify coordination, media and storage. A has no standby yet.
2. A super administrator opens **System management → High availability and standby → Add standby**. Complete any pending restart first. An ordinary API token cannot export group keys.
3. Enter `video-b` and `192.0.2.12`. Enter the full direct URL for a different scheme or port. Check that the resulting address belongs to B.

![The primary exports a package using the target standby's ID and direct IP.](https://raw.githubusercontent.com/wiki/chatop2020/AKStream.Next/media/docs-media/ha-1010/export.png)

4. Enter and repeat a 6–128 character passphrase. Prefer a long random value. Confirm the identity and risks and export the `.akha` file. Send file and passphrase separately. Import within 24 hours and securely remove transfer copies.
5. The package contains group security material, database and external vector credentials, modules, ports, HTTPS settings, performance and cache policy. Recording targets come from the shared database. Recordings, database contents, local certificate keys, machine licenses and hardware stay separate. Supply coordinator credentials and local paths as required. An advanced template lacks the complete keys.

## 08　Install and join B

### Replace a running standalone installation with a new standby

**Decide whether to preserve this business first.** To retain this installation as the primary, use section 02. Use the following steps only to give up this host’s previous business and join a different group. Schedule downtime and verify independent backups of the old database, configuration, local and remote recordings. Users, channels and recordings are not merged.

1. Export a dedicated `.akha` from the ready primary for this member ID and fixed address. Sign in to the standalone host directly as a super administrator using HTTPS or a protected management network.
2. Open **System management → High availability and standby → Join an existing HA group**. Leave the manual enable switch alone. Select the file, enter its passphrase and preview. Check source, group, member, direct URL and expiration. Preview leaves the host running.
3. Confirm downtime, type the target member ID and pause the standalone host. Keep the page open. After restart the dedicated wizard opens at step 2. Restart manually managed processes yourself. After refreshing, use the local setup code and a valid package for the same target. Cancel and restore standalone operation before cleanup starts if necessary.
4. Verify coordination, certificates and routing. Check the shared database and storage as described below. Choose new independent staging. At step 10, review the old database, managed files, cache, bucket prefixes, remote recordings and uploads.
5. Verify that the dedicated old database and shared database are separate. Accept permanent removal, type the exact confirmation phrase and confirm cleanup and enrollment. Cleanup uses registered local paths and remote object locators, preserving unrelated objects, tables and the target database. Object locks, permissions or identity conflicts can stop completion. Deleted data cannot be restored by cancelling. Correct the cause and review the remaining scope again.
6. Verify member identity, version, license and eligibility on the primary. Application binaries and machine licensing remain. Independent backups, unregistered files and other owners’ objects remain the responsibility of their owners.

**If recording paths changed**, step 10 lists each former directory that still holds registered recordings, its file count and size. These are included in the local totals. The wizard selects the most specific saved binding and verifies the original mount and marker. Only verified files registered in the old database are eligible. Directories, markers and unregistered files remain. Do not add a whole disk back to the configuration. For missing bindings, marker mismatches or paths outside those boundaries, check the reported path and original disk. Never forge markers or edit database paths to bypass the check.

**Following a join in step 10**

1. Keep the page open after confirming. It polls every two seconds. During preflight the page shows the stage and elapsed time until counts are available.
2. The first pass checks the identity of every remote object. Only after all checks pass does the second pass recheck, delete and confirm absence. Already absent items count as processed. Each pass starts at zero.
3. The wizard processes confirmed local files, vector indexes and the original standalone tables. Current-table row counts can still roll back until the transaction commits. The cleanup percentage counts operations, including both remote passes and the database commit. At 100% cleanup, configuration and restart still remain. Verify membership at the primary.
4. If progress has not changed for 60 seconds, check service logs, storage connectivity, free space and database lock waits. Do not resubmit during a polling outage. After a failure have the database administrator confirm that the old transaction and any rollback have ended before running preflight again and approving the remaining inventory. Database rollback cannot restore deleted recordings or index files. Do not remove setup markers, empty databases manually or resume standalone writes.

During setup, operations tools can call `GET /api/v2/setup/progress` with `X-AK-Setup-Token`. The fields `processed`, `total` and `percent` refer to this stage. `cleanupPercent` covers all cleanup operations. `currentTableRows` counts rows processed in the current table. Percentages are `null` when the denominator is unknown. Counters exist only in the current setup process.

**If step 10 reports a vector directory conflict**, check the path in the error. A local index normally lives under `RecordingSearch/LocalDisk/<member-directory>` on the recording volume. This revision accepts a dedicated index directory on a verified volume when its owner marker matches the old standalone instance. Empty legacy Qdrant directories remain in place. Never remove or forge `local-vector.owner.json` or the volume marker. Check the original disk and backups if ownership, links, unexpected files or mounts fail validation. New staging must remain separate from the previous recording root.

**On an earlier build**, if Cancel and restore standalone operation is still available, cancel before cleanup begins, wait for the original service to return, update the local application and import again. Once cleanup has started, never force a return to the old configuration or manually remove the installation lock.

### A new, uninstalled machine

1. Repeat installation on B. Open `http://192.0.2.12:5800/` and use **B's installation code**. Never clone A's configuration directory, Agent data or license.
2. In step 2 select **Join existing group / reinstall member (preserve shared data)**. Choose the file exported for B, enter the passphrase and select Import join package.

![Join with a package or first query groups under the coordinator prefix.](https://raw.githubusercontent.com/wiki/chatop2020/AKStream.Next/media/docs-media/ha-1010/join.png)

Optional discovery uses coordinator addresses, prefix and authentication. Query joinable groups, check the primary, bootstrap member, stable media ID and members, then select the intended group. Discovery reads the specified prefix only. A matching join package is still required.

![B has instance ID video-b. The bootstrap member stays video-a.](https://raw.githubusercontent.com/wiki/chatop2020/AKStream.Next/media/docs-media/ha-1010/imported.png)

3. Confirm `video-b`, direct IP `192.0.2.12`, bootstrap `video-a`, group `video-ha` and stable media `video-media`. Check local routing mode, coordinator credentials, certificates and fencing. Test coordination and identity.
4. Test the original shared database in step 3. **If asked to reset tables, initialize another database or create an administrator, return to deployment mode immediately.** Never attach a standalone B to A's live database.
5. In steps 4–7 verify hardware, modules, paths, interfaces and ports. In step 8 check shared storage, retain the shared administrator and choose B's independent staging disk. In step 9 supply B's certificates and key. In step 10 preflight, review local readiness integration and confirm.
6. Complete setup before the displayed deadline, at most two hours and within package validity. Import again after refreshing or restarting setup. Resolve duplicate IDs before proceeding. Stop the original instance and automatic restart and wait for lease expiry before reinstalling.

**Pass condition**　B waits on standby with restricted login. A remains the only ready primary. Export a new package for each additional ID and direct address.

## 09　Verify both members and license B

On the primary open **System management → Overview → High availability and standby**. Refresh, expand members and leases and check roles, versions and observation times.

![A is ready, B eligible. Three readable coordinator addresses do not mean three application members.](https://raw.githubusercontent.com/wiki/chatop2020/AKStream.Next/media/docs-media/ha-1010/healthy.png)

| Signal | Expected | If different |
| --- | --- | --- |
| Primary | A is ready and writable | Check direct status, group, role and epoch |
| Online and eligible standbys | B online, at least one eligible | Check maintenance, supervision, dependencies and licensing before stopping A |
| Coordination | 3 / 3 readable in this example | This counts endpoints only |
| Version | Both 1.0.1.9 | Check the local console. Old business heartbeats are unreliable for standbys |
| VIP | A locally or the external gateway | Compare network addresses, backend state and user-facing node ID |

**License B**. On the primary, a super administrator selects B, obtains and copies its maintenance code and opens the standby WebUI. Alternatively use B's fixed address. Redeem the single-use code within three minutes for a 15-minute session. Keep it out of URLs and tickets. Obtain a fresh code after refresh or a role or maintenance change.

In B's local licensing section copy B's request code, obtain the license for B and import the returned code or `.aklic` file. Check expiry, capacity and features. Licensing does not require pausing candidacy. Use the primary for shared configuration. Parameters and impact explains restrictions.

## 10　Verify the route from three locations

**Direct members**. From one management host, compare identities and roles on `/status` with `/ready`. The `/live` endpoint only shows that a process responds.

```bash
for ip in 192.0.2.11 192.0.2.12; do
  printf '\n--- %s ---\n' "$ip"
  curl -sS --connect-timeout 3 --max-time 6 "http://$ip:5800/api/v2/ha/status"
  curl -sS --connect-timeout 3 --max-time 6 -o /dev/null -w '\nready HTTP %{http_code}\n' "http://$ip:5800/api/v2/ha/ready"
done
```

**User entry point**. From a user network check the service domain. Its node must match the direct member returning 200. If the proxy restricts the probe path, check the signed-in overview and gateway backend instead.

```bash
curl -sS --connect-timeout 3 --max-time 6 -w '\nHTTP %{http_code}\n' https://video.example.com/api/v2/ha/ready
```

**VIP owner**. In local mode run these checks on both hosts. Only the ready primary should own the address. In remote mode inspect virtual service, backend health and forwarding on the gateway.

```bash
ip -o -4 addr show | grep -F '192.0.2.100/'
systemctl is-active keepalived
sudo journalctl -u keepalived --since '-10 minutes' --no-pager
```

| Stage | A ready | B ready | User destination |
| --- | --- | --- | --- |
| Joined | 200 | 503 | video-a |
| A stopped, B recovering | No connection or 503 | 503 | No ready backend |
| B ready | No connection or 503 | 200 | video-b |
| A back on standby | 503 | 200 | video-b |

> **Common failure**　B is primary and returns 200 but the VIP shows A's standby page. Check for probes targeting the VIP, port-only checks and missing readiness integration on either host. Avoid repeatedly restarting B or bootstrapping A again.

## 11　Perform a controlled handover

Agree on a window, rollback owner and interruption target. Select an authorized test channel and record its current picture, last closed segment and one archived recording. Do not proceed with a single available member.

![Planned handover. A enters maintenance, B takes traffic after recovery, then A resumes candidacy.](https://raw.githubusercontent.com/wiki/chatop2020/AKStream.Next/media/docs-media/ha-1010/handover.png)

1. Check that B is **online and eligible**. Record identities, readiness, VIP ownership and time.
2. Select **A's row** and confirm Enter maintenance. Selecting B would only pause the standby. Expect a connection interruption.
3. Repeat section 10 every few seconds. Record A losing readiness, B's first 200, the first request reaching B through the entry point and the first restored stream. The default lease is 15 seconds with renewals every 3 seconds. Fencing, recovery and reconnection add time.
4. Sign in through the service address. Verify B is primary, read an old recording, restore a stream and wait for a new segment to close, archive, play and download.
5. From B resume candidacy for A. Start its service first if offline. Verify A is online and eligible. B stays primary. To switch back, first verify A can take over, then repeat the planned handover on B.
6. If recovery exceeds the window, stop the exercise, record roles, epoch and logs, confirm fencing and repair dependencies. Resume a candidate from the effective primary when possible. If no primary exists, restore coordination and valid candidates. Never edit the leader key or force two writers.

**Further testing**. In a controlled environment test application shutdown, host power loss and gateway failure separately. The Agent may restart an application. Keepalived may outlive it. Stopping only Keepalived can leave the application as primary. Avoid unplanned network partitions in production.

## 12　Acceptance checks for business users

Use the service domain. Users need neither setup nor maintenance codes. If a handover interrupts a session, reconnect after operators confirm recovery. Check the result of previous writes before retrying.

| Feature | Action | Pass condition |
| --- | --- | --- |
| Login | Open the usual domain with existing credentials | Correct permissions and channels without a standby page |
| Live | Watch the test channel and timestamps | Continuous updates, stop and reopen successfully |
| Historical recordings | Play, seek and download a pre-handover archived segment | Correct content at the requested time |
| New recordings | Wait for a complete post-handover segment | New file plays and the operator confirms upload and read-back |
| GB28181 | Verify registration, heartbeat, directory and live playback | Signaling and RTP recover. Some devices must register again or restart playback |
| RTC and search | Test two-way media, text or image search and playback if enabled | Both directions work and shared search finds the archived sample |

Report time, zone, entry point, channel alias, steps, error and reproducibility. Redact images, device IDs, addresses and credentials. Never send raw join packages or unredacted logs.

## 13　Maintain, configure and upgrade a standby

When both ends support distribution introduced in 1.0.1.2, a super administrator can [update selected standbys or synchronize them later](https://github.com/chatop2020/AKStream.Next/wiki/en-US--deployment--online-upgrade) from the primary. For manual uploads, supply one matching archive per platform for the same version.

![While B is in maintenance it is online but ineligible. Keep A running.](https://raw.githubusercontent.com/wiki/chatop2020/AKStream.Next/media/docs-media/ha-1010/paused.png)

1. On the current primary select the **target standby** and enter maintenance. Wait for the flag, obtain a new code and connect directly. Maintenance survives restart and logout.
2. To configure local routing, open **Traffic entry → Check local configuration**. Verify file, instance, VIP and loopback probe before choosing **Confirm and reload**. Reloading may affect all protocols on the VIP.

![B's local maintenance console previews the readiness check for VI_VIDEO in video.conf.](https://raw.githubusercontent.com/wiki/chatop2020/AKStream.Next/media/docs-media/ha-1010/console.png)

3. Verify service and probes again. Backups are under `/etc/keepalived/.akstream-backups`. A failed validation or reload triggers an attempted restore. Check files and logs if uncertain. On standard Linux `sudo akn keepalived` also previews changes. Enter `APPLY` only after review.
4. On a standard Linux systemd member open **Upgrade and departure → Check official updates → Download and validate locally**, or upload the official package for this architecture. Follow progress here. Downloading does not start installation. See [standby updates](https://github.com/chatop2020/AKStream.Next/wiki/en-US--deployment--online-upgrade). Confirm member, version, SHA-256 and restart impact. Enter `UPGRADE`. Same-version replacement also restarts the service. Obtain a fresh code after restart to check the running version.
5. Resume candidacy on the primary and wait for eligibility. Hand over to the verified member before maintaining the former primary. Work on one host at a time. Follow local upgrade procedures for older consoles and custom deployments.

**Permanent departure**. Use only when repurposing a member. Confirm another ready primary, VIP removal and backups. In maintenance, connect directly, choose permanent departure and confirm the complete member ID. Configure a new independent identity, database and storage. Existing recordings remain in place. Resuming candidacy cannot undo departure.

## 14　Troubleshooting and log collection

| Symptom | Inspect first | Next step |
| --- | --- | --- |
| 0 / 3 readable or unknown primary | Direct status, certificates, client ports and access | Compare role with overview read failures. Check coordinator cluster and prefix |
| Persistent 503 | Fencing, Agent, MediaServer, database and storage | Follow reasonCode. Never substitute live for ready |
| Online but ineligible | Maintenance, supervision, license, candidacy | Resample eligibility after resuming before handover |
| Missing group or key mismatch | Group ID, listing rights, intended member and expiry | Export a new package. Legacy manual setup requires original group keys on the standby |
| VIP stays on A | Local probes, addresses, VRRP, includes and gateway backends | Check duplicate VIPs, old checks, automation and ARP. Verify from the user network |
| Web works but video fails | Advertised address, SIP/SDP, RTP/RTCP, certificates and firewall | Test signaling, media receipt, UDP/TCP and return paths |
| Historical recordings or search unavailable | Archive completion, storage credentials and vector mode | Restore original storage access. Keep pending source disks. Check local versus shared indexes |
| Intelligent search unlicensed | Member license and enabled features | Separate paused optional search from recording failures. Test recording independently |

```bash
systemctl status akstream-next.service akstream-next-agent.service --no-pager
sudo journalctl -u akstream-next.service -u akstream-next-agent.service --since '-15 minutes' --no-pager
curl -sS --max-time 6 http://127.0.0.1:5800/api/v2/ha/status
```

On the current primary open System management → Logs and audit → Log files. Filter by date and filename and search for member ID or trace ID. Daily ZIP files contain whole logs. Collect from both hosts across handover and redact before sharing.

## 15　Acceptance and handoff record

Record site results against the agreed recovery target. These are checks to perform.

| Sign-off item | Required evidence |
| --- | --- |
| Installation and licensing | Operator, date, versions, platforms, backups and restore exercise |
| Shared dependencies | Owners and status of coordination, database, storage and optional vector service |
| Single primary | Both member IDs, epochs, readiness and observation times before and after |
| Routing | VIP owner or gateway backend, service domain response and device results |
| Business recovery | Last old recording, first new segment, interruption and recovery times per protocol |
| Standby restored | Current leader, eligible count, maintenance cleared and monitoring |
| Operations handoff | On-call contact, rollback criteria, next exercise and removal of temporary files |

## 16　Further reading

The website library contains these additional references. Sections 01–15 can be used offline.

[Setup wizard](https://github.com/chatop2020/AKStream.Next/wiki/en-US--deployment--first-run) · [HA configuration and fencing](https://github.com/chatop2020/AKStream.Next/wiki/en-US--deployment--ha-database-writer) · [Ports and VIP](https://github.com/chatop2020/AKStream.Next/wiki/en-US--deployment--ha-network) · [Readiness codes](https://github.com/chatop2020/AKStream.Next/wiki/en-US--operations--ha-readiness) · [Backup and rollback](https://github.com/chatop2020/AKStream.Next/wiki/en-US--operations--backup-upgrade) · [Upgrade from 1.0.0.186](https://github.com/chatop2020/AKStream.Next/wiki/en-US--development--release-notes-1.0.1)
