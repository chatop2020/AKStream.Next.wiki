# Configuration Sources and Effective Rules

## Find common settings

The parameter workbench comes first. Database connections and video acceleration appear at the bottom of Global parameters. Select a GPS parameter card to open its field. Permissions still apply and navigation does not submit changes.

## Switching the business database and configuring vector storage

Sign in interactively as a super administrator and open **System management → Global parameters → Database connections**. The business database view distinguishes the running connection from a saved target pending restart. Passwords are not returned. See [step 3 of setup](https://github.com/chatop2020/AKStream.Next/wiki/en-US--deployment--first-run) for provider prerequisites.

1. Schedule maintenance and back up the database, configuration and security material. Operations must migrate the current schema, business records, instance identity and administrator accounts. Stop writes and reconcile the final changes before cutover. The UI does not copy data.
2. Enter the type, host or IP, port, database (schema for Dameng), username and password. SQLite requires an existing file. Enter the password again after changing the destination, user or TLS settings. If an environment variable, command line or deployment override supplies the connection, maintain it at that source.
3. Test the connection and identity. Read-only probes check required tables and columns, business ID, administrator identity and privileges, and any existing member identity. Verify row counts, indexes, constraints and data consistency separately. Empty, unrelated or incomplete targets cannot be selected.
4. Confirm in the same session within five minutes. The service rechecks the target, backs up the local file, saves the connection and disables automatic schema synchronization. Restart to use it. Check sign-in, channels and recording. In case of failure, stop writes and reconcile differences before restoring the local backup.
5. In HA this change applies to one member only. Update the startup configuration of all other members in the same maintenance window. Keep traffic stopped until every member points to the same migrated database.

Choose **Vector database** to configure pgvector, Qdrant or local storage. Enter pgvector connection details, TLS, schema and query mode, or a Qdrant base URL and API key. Run the read-only check before reviewing and saving. **AI capabilities → Recording search** continues to edit the same settings. Switching the business database does not change vector storage or migrate indexes. Use a separate supported vector service with KingbaseES, Vastbase or Dameng.

Configurations may originate from JSON files, environment variables, command-line arguments, database versions, and the setup wizard. Changes to disk files do not necessarily mean the runtime values have changed.

```mermaid
flowchart LR
    A[Design value / JSON] --> B[Environment or CLI override]
    B --> C[Database-published version]
    C --> D[Effective runtime value]
    D --> E{Hot update or restart required?}
```

## Priority and Effective Values

When the platform displays configurations, it should distinguish between:

- Design or disk values;
- External overrides via environment variables/command-line;
- Current effective runtime values;
- Planned release values;
- Whether a restart is required;
- Recent release and rollback versions.

External override fields cannot change the actual value by writing to the JSON. When troubleshooting configuration issues, first identify the source with the highest priority.

## Effective Levels

| Level | Meaning |
|---|---|
| `HotReload` | Can be updated directly at runtime |
| `ZlmReload` | Generates MediaServer differences and undergoes controlled reload |
| `ZlmRestart` | Requires draining and restarting the MediaServer |
| `AkStreamRestart` | Requires restarting the NodeAgent/host orchestration main service |

When a single change involves multiple fields, the level with the greatest impact takes precedence. Before releasing, preview the differences, scope of impact, and summaries of sensitive fields.

## Recommended Modification Workflow

1. Read the current effective values and version from the system.
2. Create a configuration plan and preview the differences.
3. Check for port conflicts, paths, permissions, dependencies, and restart levels.
4. Release during a maintenance window.
5. Wait for hot updates, reloads, or restarts to complete.
6. Read back the final values from the runtime.
7. Verify the actual user paths affected.

Do not include database passwords, MediaServer secrets, tokens, or device credentials in the difference logs.

## Configure media services in the management context

Starting with **1.0.0.187**, each AKStream.Next instance manages exactly one MediaServer in its own deployment. AKStream.Next owns its process lifecycle, and its API uses loopback or a local interface address. Independent remote ZLM attachment is unsupported. Docker must run both in the same managed runtime unit.

Open **System Management → Media Service**, read the current binding, and preview changes. Legacy `Cluster`, `Node`, and `MediaServer` API contexts remain compatible aliases for this instance's single managed service. Foreign instances, unknown IDs, and ambiguous registrations are rejected without falling back to the default service.

Upgrades retain the existing `NodeId`, `mediaServerId`, channel bindings, and recording references. `AkStream:Zlm:Nodes` remains an array for compatibility but allows only one entry, with `Managed.Enabled=true`. Before upgrading a multi-service configuration, back up configuration, database, and recording indexes; explicitly retain the local binding and migrate other services. No historical data is selected, merged, or removed automatically. Binding identities cannot be changed in the online raw editor; use local reconfiguration and restart.

**Media address settings:**

- **Advertised media address (Candidate)** is the receiving address sent to a GB28181 device. Enter one IP or hostname without a port. When blank, a standalone member uses the local MediaServer IPv4 or selects an active interface. A GB address assigned to a local interface helps identify the intended network. A gateway interface is normally preferred. Failed hostname resolution no longer inserts `127.0.0.1`.
- **MediaServer local IPv4** binds RTP on the host. Both fields may be blank on a standalone LAN. On a host with multiple interfaces you can pin the receiver to its real local address. Keep VIPs, public NAT addresses and loopback addresses out of this field. The MediaServer management `BaseUrl` can still use loopback.
- The form preserves the existing `Secret`, API `BaseUrl`, other node entries, and unknown newer parameters.

**RTC address selection**

Without conference mappings, a standalone member uses the RTC override, media Candidate, configured local IPv4 or automatically selected local IPv4, in that order. Choose **Let RTC follow the media address** to clear a separate override. For simultaneous LAN and public access, use separate [RTC / SFU entries](https://github.com/chatop2020/AKStream.Next/wiki/en-US--video--rtc).

**Standalone and HA**

Blank GB signaling addresses use the local address. With HA enabled and a valid `PublicAddress` set, GB signaling, the media Candidate and default RTC address advertise the VIP. An unset VIP cannot be inferred. Member listeners and internal API addresses remain local.

**Device registration works but there is no video**

Check the reported address and local IPv4 in **Media service → Media address**. Inspect `c=` and `m=video` in the INVITE SDP for the receiving address and port. Registration and keepalives only verify signaling. If an older installation reports loopback, set Candidate to an address reachable from the camera, wait for the heartbeat and check a new session.

The page distinguishes the RTC target address from the value in `config.ini`. After saving, use **Configuration synchronization** to preview and write `rtc.externIP`, then explicitly confirm a target MediaServer restart. Restarting interrupts that node's active media/RTC sessions; saving an address never restarts it automatically. New GB28181 sessions use the new advertised address without requiring a SIP-service restart.

Searching for `Candidate` or `IP` in parameter mode also exposes these node-address entries. They open the same editor with the current management context rather than replacing a node array through a controller-local scalar field.

Protocol outputs, stream policies, latency and ports, managed-service settings, and INI synchronization use the same context. Only explicitly edited fields enter the change set, and presets only fill the form without saving.

Preview the changes and confirm execution in this deployment. The managed service reports its result, backup, and reload/restart requirements. Retrying the same preview does not create duplicate write or restart commands.

Protocol-output and stream-policy overrides are stored in the corresponding `AkStream.Zlm.Nodes[]` entry. Local heartbeats report effective policies. Output changes affect newly published streams without forcibly interrupting existing playback. Native INI/process operations require the instance's default managed MediaServer; unsupported targets are rejected explicitly.

FFmpeg browsing and path validation run in the current deployment. RTSP accounts bind only to its managed MediaServer.

## Path Configuration

The server file picker reads the server-side file system. When selecting executable files, check the system/architecture and execution permissions; when selecting directories, use the actual runtime account as a write-access probe. Recording, clipping, configuration, and certificate paths must fall within the allowed range; symbolic link escapes are rejected.

## Handling Configuration Failures

- Summary Conflict: Re-read the latest version; do not overwrite changes made by others.
- Path Failure: Verify the target node, runtime account, and mounts.
- Port Conflict: Confirm the actual listening process, do not rely solely on the configuration.
- Application Failure: Check the plan, NodeAgent/MediaServer results, and rollback points.
- Page Displays Old Value: Check for pending restarts, cache, and external overrides.

## Complete Field Dictionary

The Complete Configuration Reference delivered with each version is automatically generated from the current configuration types and includes field paths, types, default values, and security guidance. Production changes should still be based on the current platform preview and read-back effective values.

## HA configuration lifecycle

System management → HA edits the local member. HA parameters are fixed at process startup: saving requires preparation and a controlled restart, not ordinary hot reload. See [HA setup](https://github.com/chatop2020/AKStream.Next/wiki/en-US--deployment--ha-database-writer) for fields, matching identities, coordinators, offline standby preparation and complete Linux units, and [HA networking](https://github.com/chatop2020/AKStream.Next/wiki/en-US--deployment--ha-network) for port changes.

## AI and remote storage parameters

Rule models/FPS/resource policies require save and apply; the service query default does not override applied models. [AI setup](https://github.com/chatop2020/AKStream.Next/wiki/en-US--video--ai-configuration) explains saved/active versions and throughput. Storage target selection, cache/total budgets and migration are distinct operations: see [storage scenarios](https://github.com/chatop2020/AKStream.Next/wiki/en-US--deployment--recording-storage).
