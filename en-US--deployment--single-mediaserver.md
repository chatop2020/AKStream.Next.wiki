# One instance and one managed MediaServer

From 1.0.0.187, each AKStream.Next instance manages one MediaServer in its deployment. Version 1.0.0.188 completes the UI cleanup and validation of legacy API parameters. Page banners remain visible; configuration targets are selected automatically for the current instance.

## Supported topology

AKStream.Next directly manages the MediaServer process on the same machine or within the same runtime unit. The media API uses loopback or a local interface address. Independent remote ZLM attachment is unsupported. Keep stable instance/media identities and separate configuration/data paths. This constraint is separate from application failover: S3 arrived in 191, primary/standby in 209 and its WebUI in 211. Each candidate still manages one local MediaServer. Follow the [HA guide](https://github.com/chatop2020/AKStream.Next/wiki/en-US--deployment--ha-database-writer); native media connections are not migrated losslessly.

## Compatible APIs and identities

Existing `/api/v2/nodes`, `/api/v2/media-servers`, and `/api/v2/zlm/nodes` paths and list response structures remain compatible. They no longer select or balance multiple media services. `nodeId`, `zlmNodeId`, and `mediaServerId` identify the application instance, connection configuration, and actual MediaServer respectively; do not interchange them or hard-code default values.

Legacy `scopeType=Cluster/Node/Zlm` values remain valid configuration aliases for the current instance. Omitted targets are resolved by the service. Explicit unknown scopes or foreign identities are rejected without falling back to the local default. Continue polling deployment/command completion after a successful response.

| Situation | Result and action |
|---|---|
| Unknown ZLM ID in version/API/capability queries | 404; read the current binding instead of retrying the default |
| Invalid scope, foreign heartbeat, or command target | 400; correct the identity without rewriting history |
| Media identity already owned by another instance | 409; complete an explicit migration first |
| Managed media connection failure or timeout | 502/504; inspect the service and operation result before retrying |
| Missing authentication or permission | Follow the operation's 401/403 contract; never bypass it with internal credentials |

Heartbeat, pending-command retrieval, and result-reporting routes are internal service interfaces. Third parties must use public management APIs with least-privilege tokens, without impersonating a node or writing the database.

Complete parameter catalogs and raw configuration may retain compatibility fields such as `ClusterId` and `zlm.cluster.*`. Hidden UI controls do not authorize deleting identities or enabling native media-cluster fallback.

## Migrating an older multi-media configuration

1. Back up configuration, database, keys, and recording indexes; record the original identities and file locations.
2. Explicitly retain the local managed service and move other services into their own deployments. Removing array entries does not migrate channels or recordings.
3. Retain the existing IDs. Keep one `Zlm.Nodes` entry, enable management, and retain control/media roles. Multi-entry configurations fail startup instead of silently selecting, merging, or deleting history.
4. Verify identity and channel bindings, existing recording queries, stream startup, actual playback, complete new recordings, replay/download, and required device control. Report automated, packaged-runtime, and physical-device evidence separately.

Historical rows do not make foreign media executable by this instance. To access another deployment, connect explicitly to its AKStream.Next address.
