# First setup in ten steps

> From 1.0.0.187, each instance requires one locally managed MediaServer, with control and media roles enabled. Standalone control, standalone media-node, and external ZLM modes are unsupported. Related optional controls in older screenshots are superseded by the current wizard.

Initial setup defines this AKStream.Next server's identity, database, modules, media service, network, storage, administrator, and HTTPS entry in one flow. Do not click Next by instinct. Reach the visible completion result described in each section before continuing.

The images below were captured from the real `FirstRunSetupView` running in a browser with isolated test data; exact prompt wording follows the installed version. They are not redrawn mock interfaces and contain no real setup code, password, or secret.

> **Two different confirmation points.** Confirmed removal of a retired etcd group takes effect immediately in step 2. Table removal confirmed in step 3 runs at final submission in step 10. To preserve the group and its data, choose Join and avoid either cleanup action.

## HA, object storage and vectors in the first-run wizard

The wizard still has ten steps. Step 2 now includes HA; step 8 includes local / MinIO / RustFS recording storage, upload and cache budgets, and vector services. Standalone, local recording and the lightweight local index are defaults. Operations must supply existing coordinators, object stores and databases; the wizard does not install those services or extensions.

## What each of the 10 steps does

| Step | What this page decides | What you should see before continuing |
|---:|---|---|
| 1 | Verify the correct server | Setup code accepted, with OS, CPU, memory, and software probes |
| 2 | Cluster, node, and deployment model | Names, stable IDs, and this machine's responsibilities are defined |
| 3 | Business database | Connection test succeeds and an existing-database decision is explicit |
| 4 | Runtime performance | A small, balanced, or high-throughput profile matches real hardware |
| 5 | Feature modules | Only required device protocols, recording, RTC, and related features are enabled |
| 6 | MediaServer and FFmpeg | Executables, configuration, API, and secret are validated |
| 7 | Public address and ports | Client URL, external IP, and SIP/RTP/RTC ports do not conflict |
| 8 | Recording, vectors, logs and administrator | Verify local staging, remote storage and vector database. Joining members reuse existing accounts |
| 9 | HTTPS and certificate | Nginx/Kestrel entry, certificate source, and final URL are decided |
| 10 | Preflight and final submit | No blockers remain and the firewall list has been reviewed |

## Prepare before opening the wizard

| Prepare | Where to get it | Important note |
|---|---|---|
| Local setup code | Read the file in the server configuration directory. The service omits the code from startup logs. Use the `.akstream-next-setup-token` file | It is not an admin password; never put it in chat, tickets, or screenshots |
| Database information | MySQL/PostgreSQL/SQL Server administrator or DBA | The account needs database, table, and schema-change privileges |
| Deployment identity | Implementation plan | Decide single-server all-in-one versus separate control/media nodes first |
| Media files | Packaged MediaServer, `config.ini`, and FFmpeg, or existing server paths | The server must validate the paths; laptop paths are invalid |
| Network plan | Domain, public/NAT address, firewall, or security group | RTC, SIP, RTP, and TURN use different ports |
| Recording directory | A dedicated data disk or a persistent directory on the system filesystem | Ordinary directories such as `/recordings` or `/srv/video/stage` are supported; avoid temporary directories subject to cleanup |
| First administrator | A new username and password owned by the platform operator | Do not reuse the database or device password |

On Linux, the setup code is normally at `/etc/akstream-next/Config/.akstream-next-setup-token`. On Windows it is normally at `%ProgramData%\AKStream.Next\Config\.akstream-next-setup-token`. On macOS, use the Config directory printed by the installer. Never include real passwords, secrets, or setup codes in installation screenshots.

## Step 1: verify the local setup code

![Actual step 1: setup-code verification and server probe results](https://raw.githubusercontent.com/wiki/chatop2020/AKStream.Next/media/docs-media/first-run/real-step-01.png)

| Reading order | What to do on the page | Correct result |
|---:|---|---|
| 1 | Confirm Start installation is active and the header says step 1/10 | No prerequisite has been skipped |
| 2 | Read the code on the AKStream.Next server and paste it | The field has a value, but documentation and screenshots keep it hidden |
| 3 | Select Verify and read probe results | A success message appears with OS, architecture, CPU, memory, Nginx, MediaServer, and FFmpeg probes |

### Completion check

A green setup-code success message appears and the detected OS and CPU architecture match the target server. Only then should Save this step and continue become available.

### If you cannot continue

- Invalid setup code: read the file from this server; do not use an administrator password.
- Code rotated: read the file again. Draft values entered in later steps are preserved.
- OS or architecture is clearly wrong: stop and check whether the browser points to another server or an old port.

## Step 2: Instance identity and deployment

Set a stable instance name and ID, then choose standalone, initialize a new HA group, or join an existing group. Each instance manages one local MediaServer. Standalone needs no coordinator. HA members share group identity and coordination scope but have unique member IDs and direct addresses.

Preserve an existing instance ID when reconfiguring. Hidden compatibility identities must not be cleared or rewritten. Read [single-instance migration](https://github.com/chatop2020/AKStream.Next/wiki/en-US--deployment--single-mediaserver) before changing deployment ownership.

### Choose a deployment mode

| Mode | Intended use | Application database behavior |
|---|---|---|
| Standalone | Single instance, or coordinator not yet available  | Reuse empty databases. Clearing existing user tables requires confirmation. |
| Initialize a new HA group | The first member of a new group  | Create a database or confirm table removal in an existing one, then create the first administrator. |
| Join an existing group / reinstall a member | Additional members or an existing HA member | Reads existing tables, users and storage; does not create / drop databases, migrate schema, create administrators or change the storage selection |

Install and start the designated bootstrap member first. Members share the business cluster ID, group ID, bootstrap member ID, stable media service ID, coordinator cluster and key prefix. Each member has a unique instance ID, local paths and direct API address. The bootstrap ID remains the original initializer, regardless of which member currently leads.

The public media IPv4 / VIP field accepts a reachable IPv4 address without scheme, port or domain; configure the business URL in the network step. Use a directly reachable member address such as `http://member-IP:application-port`, not the VIP. Coordinator endpoints are etcd client endpoints (usually 2379) or Consul HTTP API endpoints (usually 8500), not a web console. Supply authentication and TLS files as directed by operations; non-loopback HTTP requires explicit opt-in. The connection / group identity test reads status and group information without obtaining an election lease. It is not a failover acceptance test.

To join, have a super administrator export the encrypted package on the current primary in System management → High availability. Import the `.akha` file here, verify the target member and run the group check. Optionally list groups by coordinator and prefix before importing. Use the shared database in step 3. Join never clears tables or creates an administrator. See the [export, import and maintenance walkthrough](https://github.com/chatop2020/AKStream.Next/wiki/en-US--deployment--ha-database-writer). Version 191 accepts transfer passphrases of 6 to 128 characters, including digits alone. Test the imported database and external vector connections, review ports, modules, performance and cache settings, then select the local certificate and private key on the standby.

After HA installation, the completion screen shows this member's role and readiness instead of redirecting a standby to normal login. Standbys reject ordinary business login. Follow the [HA network / port guide](https://github.com/chatop2020/AKStream.Next/wiki/en-US--deployment--ha-network) and [HA deployment guide](https://github.com/chatop2020/AKStream.Next/wiki/en-US--deployment--ha-database-writer) to configure the business entry and test takeover. The wizard does not install LVS / Keepalived or create VIP, VRRP or forwarding rules.

### When a group or member already exists

Step 2 checks the coordinator. A new group takes its initial member ID from the instance ID. An existing group keeps its original initializer across failovers.

- **Keep existing data** by joining the group. Check the prefilled bootstrap member and stable media ID. Supply the original group keys and shared database. Use a unique ID for an additional member. For a reinstall, stop the old process and wait until its lease expires before rechecking.
- **Start a separate deployment** with a new group ID and a separate database.
- **Reuse the name of a retired etcd group** only after disabling all previous members and their automatic restarts. Check the group ID, member records, active leases, current primary and last owner. Expired members may have disappeared. Zero recorded members cannot prove all machines are stopped. A fresh bootstrap can remove a verified inactive group. Confirm that every old member is stopped, type the full group ID and confirm removal. This immediately removes the group identity, recorded members and ownership history. Leaving setup cannot undo removal. The database, recordings and other groups remain intact. Check again after five minutes or any change. The new service initializes the same name at startup. This action is unavailable for Consul and reconfiguration.

![190 example of an existing group. Consider removal only after retiring the entire group](https://raw.githubusercontent.com/wiki/chatop2020/AKStream.Next/media/docs-media/first-run/v190-existing-group.png)

### Completion criteria

The instance name is clear, existing IDs remain stable, and the deployment directly manages its own MediaServer.

## Step 3: choose and test the database

![Actual step 3: database type and connection page](https://raw.githubusercontent.com/wiki/chatop2020/AKStream.Next/media/docs-media/first-run/real-step-03.png)

| Reading order | What to enter or choose | Recommendation and meaning |
|---:|---|---|
| 1 | MySQL, PostgreSQL, SQL Server, SQLite, KingbaseES, Vastbase or Dameng | Prefer MySQL for ordinary production; SQLite fits smaller validation environments |
| 2 | Database host, port, and database name | MySQL normally uses 3306; a blank name becomes `AKStreamNext` |
| 3 | Database username and password | Use a dedicated account; re-enter the password even if the installer prepared MySQL |
| 4 | Select Test database | The full test must succeed; an open TCP port alone is not enough |

### Completion check

### Preparing a compatible business database

| Selection | Default port | Preparation |
|---|---:|---|
| KingbaseES | 54321 | Dedicated KingbaseES driver. Use PG compatibility mode and a dedicated database and writable schema |
| Vastbase G100 | 5432 | PostgreSQL client path. Requires PG compatibility mode and compatible authentication. Validate other editions and modes separately |
| Dameng DM8 | 5236 | Dedicated Dameng driver. Create a regular user and a matching schema, preserving case. Do not use a system account. Configure any client certificates according to your deployment |

Use the port configured by your DBA. These three options require a pre-provisioned target. For a new instance, provision an empty business database or schema. The initial probe is read-only. Step 10 checks again before initializing application tables. No database is created and no existing tables are dropped. HA joins check the shared database read-only. Automatic database creation after departure and automatic purging of a standalone source on these engines are unavailable. Join a new member instead.

**Compatibility scope.** Driver and protocol integration do not certify every vendor release. Test initialization, sign-in, channel creation, recording, search, upgrades and recovery with the actual product version and mode in isolation. For existing data, have operations migrate it first and follow [database switching and vector settings](https://github.com/chatop2020/AKStream.Next/wiki/en-US--reference--config).

### Existing four providers

MySQL / MariaDB, PostgreSQL, SQL Server and SQLite share the same flow. Testing in step 3 is read-only. Missing databases are created at step 10 if allowed. Empty databases are reused. For standalone or new HA groups, review the server, database, table count and preview. The preview lists up to 30 tables. Reset includes all user tables. Select another target to preserve data. After backing up and verifying exclusive use, check the reset box and enter the database name or SQLite filename. Final confirmation in step 10 removes every user table and its data, including other applications and vectors in that database. Recheck if the target or table list changes. Joining or reinstalling an existing member keeps the shared database read-only during setup.

![Illustration · Check reset risks before reusing a database](https://raw.githubusercontent.com/wiki/chatop2020/AKStream.Next/media/docs-media/guided-flows/reuse-database.png)

The database, schemas, PostgreSQL extensions, SQLite file and physical recordings remain. The account must see and manage all target tables. Dependencies such as views can prevent removal. MySQL / MariaDB table drops cannot be rolled back. Later installation failures do not restore deleted data.

### If you cannot continue

- Connection refused: test the database IP and port from the AKStream.Next server, not from your laptop.
- Verify permissions with the database team. Never drop tables, rebuild the database or create an administrator to resolve a join error.
- Never clear a database still in use by another instance.
- Retest after changing any connection field.

### An installation retry reports that the database already exists

A successful connection probe does not prove that schema initialization completed. The first submission may create the target database before a later initialization error; without the completion lock, another submission then encounters the existing-database safeguard.

Retain the first failure log and address that error. For `42704: type "blob" does not exist`, use a build containing the PostgreSQL binary-type compatibility fix; changing database names or repeatedly recreating databases cannot repair the old type declaration. With the repaired build, a new empty database name provides a safe validation path. Before explicitly clearing the original database, verify that it belongs only to the failed installation, contains no business data and is backed up as needed. Do not delete an existing business database.

## Step 4: choose a performance profile for the server

![Actual step 4: hardware probe and performance profile page](https://raw.githubusercontent.com/wiki/chatop2020/AKStream.Next/media/docs-media/first-run/real-step-04.png)

| Reading order | What to check or choose | Recommendation and meaning |
|---:|---|---|
| 1 | Detected OS, architecture, CPU, and memory | If they do not match the real server, return to step 1 and check the target instance |
| 2 | Small, Balanced, High throughput, or Custom | For a first installation, use the profile marked Recommended for this host |
| 3 | Sampling, heartbeat, and GC memory limit | The profile fills these values; do not change them without measurement |
| 4 | Whether to save host-tuning targets | An authorized deployment component applies and reads them back; otherwise they remain external actions |

### Completion check

A specific profile is selected, hardware facts are correct, and the GC memory limit is reasonable. New users normally leave Advanced intervals collapsed.

### If you cannot continue

- Do not select High throughput on a low-memory server.
- In containers, check container memory limits in addition to total host memory.
- A host-tuning failure must remain visible as an external action, not be reported as success.

## Step 5: enable only the modules needed now

![Actual step 5: feature module selection page](https://raw.githubusercontent.com/wiki/chatop2020/AKStream.Next/media/docs-media/first-run/real-step-05.png)

| Reading order | What to choose | When to enable it |
|---:|---|---|
| 1 | Managed MediaServer | Enable for all-in-one and media nodes; control-only can disable it |
| 2 | Recording and storage | Enable for platform-local recording; step 8 then requires a recording root |
| 3 | GB28181 server/client and ONVIF | Enable only protocols that the deployment really uses |
| 4 | RTC, AI, and GPS | Leave disabled without a current requirement; they can be configured later |

### Completion check

The selected-module summary matches project scope. Required process roles are filled automatically, with no feature enabled on a node that cannot execute it.

### If you cannot continue

- GB28181 client is needed only when this platform registers to an upstream platform.
- Watching cameras does not by itself require RTC.
- AI endpoint and API key can be configured after installation and should not block the basic video platform.

When enabling semantic search, check recording and local MediaServer prerequisites. The wizard sets an initial model. Each rule can select a model and the compute policy assigns devices and cores. In step 8 set the path or connection for the selected [vector service](https://github.com/chatop2020/AKStream.Next/wiki/en-US--video--intelligent-search).

## Step 6: validate MediaServer and FFmpeg

![Actual step 6: MediaServer provisioning and server path page](https://raw.githubusercontent.com/wiki/chatop2020/AKStream.Next/media/docs-media/first-run/real-step-06.png)

| Reading order | What to enter or choose | Recommendation and meaning |
|---:|---|---|
| 1 | Existing MediaServer, local source, or online build | Prefer validating a packaged executable when available |
| 2 | MediaServer executable, `config.ini`, and work directory | Use Select and validate; these are server paths, not browser-computer paths |
| 3 | FFmpeg executable | It must validate; `/usr/bin/ffmpeg` is a common Linux path |
| 4 | MediaServer API URL and secret | Local deployments often use `http://127.0.0.1:18080`; leave secret blank to generate a strong value |

### Completion check

MediaServer, `config.ini`, and FFmpeg all validate, and the API URL is reachable. For a build mode, wait until the job succeeds and output paths are filled automatically.

### If you cannot continue

- Path not found: reopen the server path picker; do not guess the location.
- Missing build dependencies: run the platform-specific command shown by the page and probe again.
- Download fails in mainland China: use the Gitee mirror; use GitHub for suitable international networks.
- Navigation is intentionally locked while MediaServer is compiling so half-complete paths cannot be saved.

## Step 7: enter public addresses and ports

![Actual step 7: client URL, external IP, and port planning page](https://raw.githubusercontent.com/wiki/chatop2020/AKStream.Next/media/docs-media/first-run/real-step-07.png)

| Reading order | What to enter | Recommendation and meaning |
|---:|---|---|
| 1 | Internal HTTP port and real client URL | Browsers, apps, and SDKs use the client URL, normally an HTTPS domain behind a proxy |
| 2 | RTC/SIP external IP | Auto-detection helps, but NAT deployments must match the actual mapped entry |
| 3 | RTC, ICE, and TURN ports | Needed only for RTC; TURN is a range, not one port |
| 4 | SIP port and RTP ingress mode | Prefer a per-stream port for ordinary deployments; fixed 10000 requires known device and SSRC compatibility |

**Private HA example.** Suppose the fixed member IP is `192.0.2.11` and operations has routed both web and media through VIP `192.0.2.100`. Enter `http://192.0.2.11:5800` for the direct API. The terminal URL in steps 7 and 9 is one shared value, `http://192.0.2.100:5800`. Set the advertised media IPv4 and RTC / SIP IP to `192.0.2.100`. When clients use an HTTPS proxy, enter the real HTTPS domain. If media uses a different entry, supply its actual address. Outbound IP discovery cannot confirm a VIP.

### Completion check

The client URL works from the real user network, the external IP is reachable by devices/browsers, and no port ranges overlap. Step 10 generates the firewall list from these exact values.

### If you cannot continue

- A working Web page does not prove RTP, RTC, or TURN ports are open.
- Across NAT, never enter `127.0.0.1` or a container-only address.
- Fixed 10000 is not simply fewer firewall ports. Keep per-stream dynamic mode when device compatibility is unknown.

## Step 8: recording storage, vector services, logs and administrator

![Actual step 8 upper section: recording root, low-space protection, and logs](https://raw.githubusercontent.com/wiki/chatop2020/AKStream.Next/media/docs-media/first-run/real-step-08.png)

![Actual step 8 lower section: first super administrator and matching passwords](https://raw.githubusercontent.com/wiki/chatop2020/AKStream.Next/media/docs-media/first-run/real-step-08-admin.png)

| Reading order | What to enter | Recommendation and meaning |
|---:|---|---|
| 1 | Select and validate a recording root | A dedicated disk or an ordinary directory on the system filesystem is supported; mounts, permissions, writes, and disk identity are checked |
| 2 | Low-space protection | Example: stop new recordings below 10 GiB or 5% |
| 3 | Log level, retention days, and file size | Production normally uses Information or Warning with explicit retention |
| 4 | Initial administrator | Enter a distinct password twice for standalone or bootstrap. Join uses the original shared account |

### Local, MinIO, RustFS or S3 recording storage

For remote storage, enter its name, actual S3 API endpoint, bucket, prefix, signing region and credentials. An endpoint must not be a console URL or bucket path. MinIO commonly uses 9000 for S3; RustFS must use the actual port supplied by operations. Keep path-style access and `us-east-1` unless your deployment requires other settings.

The connection test creates a unique small probe object, performs multipart upload, complete readback and Range reading, then deletes it. Existing recordings and bucket policies are unchanged. Final installation repeats the check before saving encrypted credentials and the current selection in application tables. Joining members only inspect the existing shared selection.

Remote recording still needs a writable local recording root. Open segments are written locally; each closed file uploads and verifies promptly, without waiting for disk saturation. The only unuploaded original is never deleted as cache.

| Setting | Scope |
|---|---|
| Verified local copy policy | Remove after verified upload / index commit, retain by age / size, or retain indefinitely |
| Verified cache hours / GB | Local copies already stored safely remotely |
| Total local recording limit GB | Open segments, pending originals and local cache; exceeding it pauses recording while uploads continue; zero means unlimited |
| Upload concurrency / part MiB | Concurrent files and multipart sizing, independent of local occupancy limits |
| Minimum free local GB | Local free-space protection |

The existing GB parameters use 1024³ bytes: 0.2 corresponds to approximately 204.8 MiB (214.7 MB). Size the local budget for bitrate, segment length, concurrent files and upload throughput. Recording-plan retention and capacity policies continue to manage remote recordings; this page does not add bucket expiry policies. A remote selection affects new recordings and does not automatically migrate historical files.

### Vector services

The lightweight local index uses SQLite + SQLite-Vector. Its independent directory and loopback port are configurable; an empty directory field chooses a separate directory on the current data volume. Managed local Qdrant is another option, with its own data directory. Neither local option migrates vectors during cross-machine HA takeover; instances must not share a writable SQLite file.

For a shared index choose the existing highly available vector service. Use the HTTP endpoint and API key for external Qdrant. For PostgreSQL + pgvector follow these steps.

1. If you selected PostgreSQL in step 3, import the host, port, database, user and password entered during this session. This is a one-time copy. Edits to the vector connection leave the business database unchanged. Re-enter a password retained on the server. Alternatively fill in a separate database.
2. TLS with certificate verification is the default. When every host is a private IPv4 or loopback address and TLS is unavailable, you may explicitly select unencrypted mode on an isolated trusted network. Traffic can be read or modified in transit. There is no automatic downgrade. Importing again restores the TLS default.
3. Use an existing schema such as `public` or `akstream_vectors`. Choose the index mode and run the read-only check. All HA members must reach the same writable database and schema. Verify `pg_hba.conf` for each member's observed source address. The advanced connection string is visible during setup. Hide it before sharing a screenshot.
4. Use the [pgvector checklist](https://github.com/chatop2020/AKStream.Next/wiki/en-US--deployment--pgvector) to verify the database, extension and permissions.

Step 3 only tests connectivity. Importing a pending database into step 8 can return `3D000`. A read-only probe cannot create it. With intelligent search off, valid settings allow installation to proceed. With external search enabled, the step 10 probe must pass before database creation. Choose the local disk index first or an existing vector database. Switch after the extension, schema and permissions are ready. A local index does not follow HA failover. Resetting the same database removes its vector data.

**Exact search** compares every vector after channel and time filtering. Start here for complete ranking. **HNSW approximate search** typically speeds up frequent queries on large collections. It can miss similar items and adds storage, memory and write costs. When too few candidates remain the search falls back to exact ranking.

### Completion check

Recording or HA requires at least one writable local recording root with a verified identity. Remote storage still needs local space for open segments. Verify administrator details for standalone and bootstrap.

From 1.0.0.179, an ordinary recording directory on the system filesystem needs no additional override or bind mount. Preflight reads disk identity without creating a new directory or binding; final application creates and binds new directories. Existing bindings are checked with the final node ID. If a bound recording disk disappears and the path falls back to eMMC, mount or identity changes still block access, and installation retries preserve the original binding.

### If you cannot continue

- Recording root rejected: check read-only mounts, duplicate physical filesystems, runtime-account permissions, and changes to a bound disk identity. Being on the system root filesystem is not a rejection condition.
- Administrator password mismatch: enter both values exactly and avoid leading/trailing copied whitespace.
- Longer log retention is not always better; match disk capacity and audit policy.

## Step 9: choose HTTPS entry and certificate

Steps 7 and 9 edit the same client URL. Use the same public entry on all HA members. For intranet HTTP with port 5800 exposed at the VIP, use `http://192.0.2.100:5800` with the real VIP substituted. If a proxy terminates HTTPS, use its client-facing HTTPS domain. Step 2 takes each member’s own direct API address. etcd does not assign a VIP.

A media VIP set in step 2 is synchronized with the RTC/SIP address in step 7. A ready primary opens the business entry automatically. Standby members display their role and reason. A lost probe shows an unknown state and retries.

![Actual step 9 upper section: access scenario and HTTPS entry](https://raw.githubusercontent.com/wiki/chatop2020/AKStream.Next/media/docs-media/first-run/real-step-09.png)

![Actual step 9 lower section: certificate source and operations notifications](https://raw.githubusercontent.com/wiki/chatop2020/AKStream.Next/media/docs-media/first-run/real-step-09-certificate.png)

| Reading order | What to choose or enter | Recommendation and meaning |
|---:|---|---|
| 1 | Network scenario and final client URL | Choose intranet, direct public domain, or NAT mapping; the URL must match the real entry |
| 2 | Local Nginx, separate Nginx, Kestrel, or no HTTPS | Production normally terminates 443 at Nginx; disabled is only for local or trusted-intranet testing |
| 3 | Let's Encrypt, existing certificate, or configure later | HTTP-01 requires correct DNS and public port 80 reaching this entry |
| 4 | Probe local Nginx and optionally configure SMTP | Nginx mode performs `nginx -t`, reload, and HTTPS checks; email is optional |

### Completion check

A public deployment has a domain, external IP, HTTPS entry, and certificate source. An intranet deployment still has an explicit access boundary. The running Nginx process, configuration, and site include have been identified.

### If you cannot continue

- Let's Encrypt unavailable: choose Nginx HTTPS entry first.
- HTTP-01 fails: check DNS, public port 80, firewall, and whether another site captures the challenge.
- Browser uses HTTPS but backend sees HTTP: the proxy must overwrite `X-Forwarded-Proto` correctly.
- RTC media ports are not automatically solved by a 443 HTTP reverse proxy.

## Step 10: run preflight and complete installation

![Actual step 10 upper section: configuration review summary](https://raw.githubusercontent.com/wiki/chatop2020/AKStream.Next/media/docs-media/first-run/real-step-10.png)

![Actual step 10 lower section: HTTPS, performance summary, and full preflight button](https://raw.githubusercontent.com/wiki/chatop2020/AKStream.Next/media/docs-media/first-run/real-step-10-review-mid.png)

| Reading order | What to do | Correct result |
|---:|---|---|
| 1 | Review cluster, database, modules, media, network, storage, and HTTPS summaries | Values match the first nine steps; passwords, secrets, and keys are not displayed |
| 2 | Select Run database, path, permission, port, and configuration preflight | Red blockers are zero; yellow advisories require review but may not block installation |
| 3 | Review firewall/security-group entries | Understand each port, protocol, source network, and purpose; open only what is needed |
| 4 | Confirm the mode and complete installation | Wait for restart. Standalone opens sign-in. HA members display local role and readiness |

### Completion check

Preflight is green with zero blockers and final confirmation is selected. After submission, wait for database initialization, configuration writes, Nginx/certificate work, and restart. Do not submit twice.

### If you cannot continue

- Red error: return to the named step, correct it, and rerun the full preflight.
- Automatic port adjustment: verify adjusted values are acceptable to devices and firewall rules; the final list uses adjusted ports.
- Connection closes during submit: service restart can interrupt the request. Let the page continue health checks instead of submitting again.
- Standalone reconfiguration also requires the exact confirmation `清空数据并重新配置`. Join keeps the shared database intact.

### The completion page shows a primary that is not ready

Automatic navigation to business login waits for a ready primary. A standby stays on the status page. Avoid resubmitting setup or deleting the installation lock. Query `/api/v2/ha/ready` at the direct member address and follow the [readiness troubleshooting guide](https://github.com/chatop2020/AKStream.Next/wiki/en-US--operations--ha-readiness).

## Check immediately after setup
1. For standalone, sign in as the new administrator. For HA check `/api/v2/ha/status` and `/api/v2/ha/ready` on each member, then sign in through the ready primary. Joined members reuse existing accounts.
1. When the sign-in page appears, use the administrator created in step 8.
2. Confirm that node and MediaServer status are healthy and version matches the package.
3. Open the client URL from the real user network and confirm HTTPS has no certificate or mixed-content error.
4. Follow [Connect the first video](https://github.com/chatop2020/AKStream.Next/wiki/en-US--start--first-value) to preview one real device or RTSP source.
5. If recording is enabled, make one manual recording and find a playable file in [Recording Center](https://github.com/chatop2020/AKStream.Next/wiki/en-US--video--recording).

## Reconfiguration is not ordinary editing

After go-live, change ports, recording, modules, or HTTPS from the corresponding System management page. Enter reconfiguration only when initial setup must run again and business data will be rebuilt.

Reconfiguration affects only the selected database. Confirmed removal clears all user tables and data. Physical recordings remain. Back up the database, configuration and signing material first.

## Next

- Service not installed: read [Choose an installation method](https://github.com/chatop2020/AKStream.Next/wiki/en-US--deployment--install).
- Wizard complete: [Connect the first video](https://github.com/chatop2020/AKStream.Next/wiki/en-US--start--first-value).
- Going to production: complete [Six security settings before go-live](https://github.com/chatop2020/AKStream.Next/wiki/en-US--operations--security).

## Preparing a standby

On a new installation choose to join an existing group or reinstall a member. To provision offline, export the member template and follow [member preparation](https://github.com/chatop2020/AKStream.Next/wiki/en-US--deployment--ha-database-writer) to supply shared secrets, media settings and storage. Never start a standalone writer against the active group database.

## Choose the application time zone

Select **Application time zone** beside the instance name and ID. The default is `Asia/Shanghai` (UTC+8). Linux uses the selected IANA zone for the application process and its managed MediaServer. The host zone, hardware clock and global database server settings remain unchanged. Install the corresponding tzdata on Linux. Native Windows processes use the Windows local zone. Check the running zone in the clock panel.

On an installed member search **System management → Global parameters** for `AkStream:TimeZoneId`. Preview, confirm and schedule an application and managed media restart. Upgrade both HA members before changing the zone. Join packages carry the group setting. A member may restart during takeover to recover the shared configuration. The header clock distinguishes the running zone from pending changes.

This affects new recording file times, calendar schedules and local retention windows. Existing files and historical timestamps without offsets are left unchanged. Review retention and cleanup policies before switching. The application does not synchronize the host or camera clock. Verify NTP separately. UTC timestamps and lease timing keep their original semantics.
