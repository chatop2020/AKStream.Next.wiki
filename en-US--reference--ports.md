# Ports and firewall reference

Values below are common choices/examples, not universal defaults. Read effective required ports in System management → Overview, then compare actual INI, service listeners, container mappings and firewall rules. Class defaults, first-run plans and existing installations can differ.

For HA use the [application/media/VIP planning tables](https://github.com/chatop2020/AKStream.Next/wiki/en-US--deployment--ha-network). Web API, media API, SIP, RTP, WebRTC and TURN are separate entries.

| Service | Common/example value | Transport | Exposure |
| --- | --- | --- | --- |
| Application Web/API/WSS | 5800 | TCP | Management network/HTTPS proxy; direct member API internally |
| HTTPS proxy | 443 | TCP | Public Web/WSS with matching certificate |
| MediaServer HTTP/FLV/HLS/API | 80, often changed to 18080 | TCP | Private management; controlled playback paths only |
| RTSP | 554 or 8554 | TCP; UDP playback needs negotiated media paths | Device/player networks |
| RTMP | 1935 | TCP | When used |
| GB server SIP | 5060 | Configured UDP/TCP | Devices/downstream peers |
| Upstream client's local SIP | 5061 | Configured UDP/TCP | Upstream callbacks/replies |
| WebRTC media | 8000 | UDP/TCP | Reachable browser media path |
| STUN/TURN listener | 3478 | IcePort/IceTcpPort | Separate from 8000 |
| Fixed RTP proxy | 10000, adjacent UDP RTCP 10001 | Mode-dependent | FixedOnly/Hybrid |
| Dynamic receive pool | RtpPortRange, e.g. 30000–31249 | Session-dependent UDP/TCP | Required RTP/RTCP and concurrency |
| Send pool | SendRtpPortRange, e.g. 35000–35087 | Sending-mode dependent | Cascade/send/talkback paths |
| TURN relay | Configured range, e.g. 40000–40799 | Runtime-dependent | Complete relay range when enabled |
| SRT/native media TLS/extra signaling | Effective values | As enabled | Avoid duplicate TCP 443 listeners |
| Database | Common MySQL 3306 / PostgreSQL 5432 | TCP | Private application/database network |
| Coordinator | Common etcd client 2379 / Consul HTTP(S) 8500/8501 | TCP | Operator-provided client APIs |
| Local Qdrant | 16333 (configurable) | Loopback TCP | Member-local; do not map to VIP |
| Lightweight local vectors | 16334 (configurable) | Loopback TCP | Unique per same-host member; no public exposure |
| External vectors | Common Qdrant REST 6333 | TCP | Member/vector network |
| PostgreSQL + pgvector | 5432 or operator endpoint | TCP/TLS | Member/vector-service network; separate from the business DB endpoint |
| Object storage | Actual S3 API endpoint | TCP | Member access, not console login URLs |

Dependency ports are not public application ports. Proxies or host mappings may change all example values.

## Direction and advertisement

Registration does not prove RTP delivery. Keep media management and callbacks local to the member. PublicAddress/Candidate/ExternalIp advertise addresses without creating listeners, NAT or firewall rules. SIP PublicPort does not change bind Port/LocalPort. Upload/segment settings do not change network listeners.

HA selects only ready=200; candidate paths must work after takeover, not execute business simultaneously.

## RTP modes

PerStream uses allocated reception ports. Hybrid also needs the fixed entry. FixedOnly uses the shared entry. Include RTCP, capacity and release headroom. Opening only 10000 is insufficient for PerStream, and UDP-only rules are insufficient for TCP RTP devices.

## Host layout and HTTPS

Separate hosts can share port numbers. Same-IP/network-namespace members need distinct listeners/pools or network isolation. Changing only application 5800 is insufficient. DR does not translate arbitrary backend ports; NAT/proxy mappings must agree with protocol advertisements. See [examples](https://github.com/chatop2020/AKStream.Next/wiki/en-US--deployment--ha-network).

HTTPS/WSS commonly uses TCP 443; HTTP-01 certificate validation needs TCP 80, unlike DNS-01. Neither replaces SIP/RTP/RTSP/TURN. HTTPS pages must also satisfy browser mixed-content restrictions.

Validate listeners, transport, replies and takeover from real camera, LVS and user networks. A port list or successful VIP ping is not acceptance.

Infrastructure references: [etcd client configuration](https://etcd.io/docs/v3.6/op-guide/configuration/), [Consul ports](https://docs.hashicorp.com/consul/docs/reference/architecture/ports), [Qdrant REST/gRPC](https://qdrant.tech/documentation/quickstart/). Configure the vector client's REST root, not gRPC 6334 or a dashboard path.

## GB28181 receive and send port ranges

These three shortcuts open the same **GB28181 / RTP port ranges** editor and save the same settings on the same member.

1. **System management → Protocol services**, next to the section heading.
2. **System management → Media service**, below the managed media configuration heading.
3. **System management → Global parameters → Guided setup → Network and port planning**, beside the RTP allocation modes.

Parameter mode still supports searches for `RtpPortRange` and `SendRtpPortRange`. The editor saves independently of the remaining wizard fields. In dynamic and hybrid modes allow at least 36 consecutive receive ports. Fixed-only mode retains the range for later use. Keep the outgoing cascade pool separate from the dynamic receive pool, fixed RTP/RTCP pair and TURN relay range. SIP registration typically uses port 5060 independently of media.

Preview and confirm, then check the saved values. Restart the local managed MediaServer during a maintenance window and verify the reported source and range. Live streams and recording can be interrupted. Check both HA members, container mappings and firewall rules separately. Devices should register to a stable service address. Handover requires new heartbeats or registration and does not migrate existing connections. The group media ID may differ from the native ID in `config.ini`. Preserve each member's native ID.
