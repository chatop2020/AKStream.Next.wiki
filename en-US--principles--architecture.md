# Services, nodes, and data

Each current AKStream.Next instance manages one MediaServer in its own deployment, with its member-specific Agent. Database, S3, coordinator and external vectors may be separate infrastructure. An instance does not attach independent remote ZLM servers as a media cluster.

```mermaid
flowchart TB
    U["Browser / business application"] --> A["AKStream.Next: UI, API, permissions, jobs"]
    A --> DB["Database: devices, channels, settings, indexes"]
    A --> M["MediaServer: streams and protocol outputs"]
    M --> FS["Recording disk: actual media files"]
    N["NodeAgent: limited service lifecycle actions"] --> A
```

| Component | Main responsibility | First place to inspect |
|---|---|---|
| AKStream.Next | WebUI/API, identity, channels, commands, and state | `/health`, application log, target API response |
| NodeAgent | Manage the allowed service lifecycle actions | Agent state and OS service log |
| MediaServer | Receive video and provide playback outputs | Node process, target stream, protocol port |
| Database | Store business objects and file indexes | Connection test, migrations, query result |
| Recording disk | Hold actual media bytes | Mount, permissions, free space, file path |

A file-index row does not prove the primary storage object is readable; absent local cache does not mean an S3 recording is lost. An online media stream does not prove a browser can decode it. Troubleshoot backwards from the user's result to the first disagreement.

Versions 209–211 provide takeover among independent application/media units, with only the qualified primary executing business. S3 provides shared file locations, etcd/Consul coordinates qualification, and database infrastructure remains separately operated. Media sessions may reconnect. See [HA setup](https://github.com/chatop2020/AKStream.Next/wiki/en-US--deployment--ha-database-writer) and [port planning](https://github.com/chatop2020/AKStream.Next/wiki/en-US--deployment--ha-network).

For deployment, start at [Install and first setup](https://github.com/chatop2020/AKStream.Next/wiki/en-US--deployment--home). After go-live, save a baseline with [Daily checks](https://github.com/chatop2020/AKStream.Next/wiki/en-US--operations--daily).
