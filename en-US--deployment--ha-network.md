# HA ports and VIP: separate AKStream.Next from MediaServer

For 211. **The application Web/API listener and MediaServer listener are different services.** Each HA member includes its own application and one locally managed MediaServer. Moving only the webpage entry does not switch every video protocol.

Prefer separate hosts with consistent public port numbers. All ports below are examples, not automatic edits. Read actual values in System management → Overview → Required ports and MediaServer core settings/configuration synchronization. Effective configuration, INI, container publishing and firewall rules must agree.

## Separate five addresses

| Address/configuration | Example | Consumer |
| --- | --- | --- |
| Ha.InternalApiBaseUrl | http://192.0.2.11:5800 | Direct member access and probes; distinct, not VIP |
| Http.PublicBaseUrl | https://video.example.com | Users, business HTTP APIs and WSS; normally shared |
| Ha.PublicAddress | 192.0.2.100 | Shared media/protocol advertised IPv4, no scheme or port |
| Zlm.Nodes[0].BaseUrl | http://127.0.0.1:18080 | Application controls its own MediaServer; neither application 5800 nor another member |
| Zlm.Managed.HookPublicBaseUrl | http://127.0.0.1:5800 | Local MediaServer callbacks to its own application, without crossing the VIP |

PublicAddress configures advertisement, not VIP ownership, routing, firewall or port translation. Keep database, S3, coordinator and vector endpoints separate from the business VIP.

## Recommended two-host example

A=192.0.2.11, B=192.0.2.12, VIP=192.0.2.100. Different hosts can use the same ports.

| Service | Transport | A | B | Access |
| --- | --- | --- | --- | --- |
| Application API/Web/WSS | TCP | 5800 | 5800 | VIP or HTTPS proxy to the primary; direct member API for ready probes |
| Optional HTTPS proxy | TCP | 443 | 443 | Public hostname and matching certificate; proxy may also be separate infrastructure |
| MediaServer HTTP | TCP | 18080 | 18080 | Keep management private; expose only required playback paths through a controlled media entry |
| MediaServer RTSP | TCP | 8554 | 8554 | Forward VIP:8554 when used; example uses interleaved TCP |
| MediaServer RTMP | TCP | 1935 | 1935 | Expose when used |
| GB28181 server SIP | UDP and/or TCP | 5060 | 5060 | Registration, heartbeat and INVITE; match configured Transport |
| Upstream client local SIP | UDP and/or TCP | 5061 | 5061 | Upstream callbacks and replies when enabled |
| Fixed RTP proxy | Mode-dependent UDP/TCP | 10000 | 10000 | FixedOnly/Hybrid; also verify adjacent UDP RTCP 10001 |
| RTP receive pool | Session-dependent UDP/TCP | 30000–31249 | 30000–31249 | Actual allocated reception and RTCP ports |
| RTP send pool | Sending-mode dependent | 35000–35087 | 35000–35087 | Sending/cascade/talkback directions and replies |
| WebRTC media | UDP/TCP | 8000 | 8000 | Reachable ICE media, not a WebSocket port |
| STUN/TURN listener | Configured UDP/TCP | 3478 | 3478 | IcePort/IceTcpPort, separate from 8000 |
| TURN relay pool | Configured UDP | 40000–40799 | 40000–40799 | All allocated relay ports must be reachable when TURN is enabled |
| SRT/native media TLS/optional signaling | As configured | Effective values | Consistent plan | Disabled features need no exposure; avoid duplicate TCP 443 listeners |

Class defaults, first-run-generated pools and existing installation values may differ. Do not overwrite capacity planning with this example. RTSP over UDP requires its negotiated media ports too; a GB receive pool does not prove every RTSP UDP path.

TCP 443 and UDP 443 may coexist. Two services cannot bind the same address, transport and port without a supported sharing/isolation mechanism.

## Where to change each setting

| Setting | Location | Keep consistent |
| --- | --- | --- |
| Application listener | Global AkStream:Http:Port | InternalApiBaseUrl, HookPublicBaseUrl, service arguments, proxy and firewall; controlled restart |
| MediaServer HTTP/API | MediaServer core settings, INI [http].port | Zlm.Nodes[0].BaseUrl port, controlled synchronization/restart |
| RTSP/RTMP/media HTTPS/SRT | MediaServer core settings and actual INI | Public playback entry, container publishing and firewall |
| SIP | GB28181 Server.Port / Client.LocalPort | Transport, bind address, PublicPort and peer settings |
| Fixed/dynamic RTP | Managed.FixedRtpPort, RtpPortRange, SendRtpPortRange and ingress mode | Actual INI, UDP/TCP, adjacent RTCP, advertised and forwarded ranges |
| RTC/STUN/TURN | RTC/SFU and media settings | UdpPort, TcpPort, IcePort, IceTcpPort, EnableTurn, relay range and selected candidates |
| Public HTTP URL | HTTPS/certificates or Http.PublicBaseUrl | DNS, certificate, proxy headers and WebSocket |
| Public media IP | HA PublicAddress | Advertises the IP when HA is enabled; does not translate ports |

Changing Candidate, ExternalIp, PublicAddress or SIP PublicPort does not create a listener or firewall rule. Preview effects, synchronize and restart in a maintenance window where required.

## LVS/Keepalived backend selection

1. Probe each member's direct /api/v2/ha/ready. Admit only 200. Standby and recovering members return 503.
2. All Web, SIP, RTSP, RTP, ICE and TURN virtual services must select the same primary.
3. TCP 5800 reachability, /health and /ha/live are insufficient readiness checks.
4. HTTP/WSS reverse proxying on 443 does not automatically forward SIP UDP, RTP, RTSP or TURN relay ports.
5. Native connections may drop. Configure appropriate transport state/timeouts and reconnect; do not promise seamless transfer of old sessions.

VIP/VRRP availability and LVS real-server selection are distinct from application qualification in etcd/Consul. Whether using a directly floating VIP or separate directors, the selected destination must agree with application ready status. [LVS/Keepalived overview](https://www.linuxvirtualserver.org/docs/ha/keepalived.html)

DR forwarding does not provide arbitrary destination-port translation; consistent backend ports simplify the two-host plan. NAT can translate destination address and port, but protocol advertisements, return paths and media ranges still need matching configuration. [DR](https://www.linuxvirtualserver.org/VS-DRouting.html), [NAT](https://www.linuxvirtualserver.org/VS-NAT.html)

## Same-host members

This tests process failover, not survival of host failure. Prefer independently isolated network namespaces/identities and then use the two-host plan. Docker host networking still shares the host's listeners.

For two native processes sharing one host IP/network namespace, plan distinct listeners and pools. The following is a non-conflicting local example, **not an automatically configured fixed-public-port solution**.

| Setting | A | B |
| --- | --- | --- |
| Application API | 5800 | 15800 |
| Internal API | http://HOST:5800 | http://HOST:15800 |
| MediaServer HTTP | 18080 | 28080 |
| Local media API | http://127.0.0.1:18080 | http://127.0.0.1:28080 |
| Local hook URL | http://127.0.0.1:5800 | http://127.0.0.1:15800 |
| RTSP / RTMP | 8554 / 1935 | 18554 / 11935 |
| SIP server / local client | 5060 / 5061 | 15060 / 15061 |
| Fixed RTP base, when used | 10000 plus adjacent RTCP | 20000 plus adjacent RTCP |
| RTP receive pool | 30000–31249 | 32000–33249 |
| RTP send pool | 35000–35087 | 36000–36087 |
| RTC media UDP/TCP | 8000 | 18000 |
| STUN/TURN UDP/TCP | 3478 | 13478 |
| TURN relay | 40000–40799 | 42000–42799 |
| Local Qdrant REST (when selected) | 16333 | 26333 |
| Lightweight local vectors (when selected) | 16334 | 26334 |
| Program/Config/data/service/IPC | Independent A | Independent B |

DR cannot turn different target ports into identical ports. Fixed public ports require suitable protocol-aware mapping/proxying, NAT, or isolated network spaces, plus matching advertisements and playback URLs.

PublicAddress changes only the advertised IP. **The HA page does not automatically translate all of B's different ports into A's public port set.** Keep advertised ports and forwarding consistent, or have operations explicitly map and verify SIP, SDP, URLs and dynamic ranges. A successful VIP:5800 request alone is not media failover acceptance.

## Firewall directions

| Source → destination | Permit |
| --- | --- |
| Users/business services → public entry | Required HTTPS/WSS and media paths, not internal management APIs |
| Cameras/upstream peers → primary entry | Enabled SIP, media and RTP/RTCP, restricted by source networks |
| Members → coordinator | Client APIs, not public coordinator management |
| Members → shared database/S3/vector service | Infrastructure-provided business endpoints |
| Member ↔ member direct API | Direct internal API ports for original-file recovery, without VIP |
| Local application ↔ local MediaServer | Correct private API and callback endpoints |

## Port acceptance sequence

1. Compare actual listeners, for example Linux ss -lntup, with configuration.
2. Verify each application's own media API and callback destination without exposing API secrets in logs.
3. Probe direct member ready from the LVS/monitor network.
4. Test SIP/INVITE/RTP from the camera network, and HTTPS/playback/Range/RTC from the user network.
5. Separately test Web, RTSP/RTMP, GB, direct WebRTC and required TURN paths, recording IP/transport/port/direction.
6. Stop the primary, verify every entry selects the replacement, then record, archive, play and download a new segment.

Web works but video fails: inspect media forwarding and advertisement. Registered but no GB picture: RTP/RTCP and transport. LAN works but public fails: NAT/ICE and return routing. Web recovers but devices do not: SIP entry. TURN-only failure: STUN/TURN listener and relay pool.

With Keepalived/VRRP, operations must also permit its director control traffic and VIP address announcements. These are not application Web/API ports. Accept director availability, application ready selection and media forwarding separately.

## Keepalived on each AKStream.Next machine

Choose one entry design. When two LVS directors own the VIP, Keepalived runs on those directors. When the VIP moves directly between AKStream.Next machines, Keepalived on each candidate follows its local /api/v2/ha/ready and only a 200 response qualifies it to hold the VIP. The direct design can omit an extra LVS layer for the current primary/standby topology when the network supports VIP movement.

The application obtains exclusive execution eligibility from etcd/Consul; Keepalived follows readiness to manage the address. A failed health check must withdraw VIP eligibility, rather than merely lowering priority while leaving an unready member eligible. Bind application/media listeners to physical or wildcard addresses and advertise the VIP externally. Keep callbacks and member-internal APIs direct. Expect brief reconnection and validate HTTP, SIP, RTP and RTC paths.

One VIP uses one explicit ownership design; do not independently compete for the same VIP on directors and application hosts. Multiple instances on one host still share a host failure domain. PostgreSQL vectors use a separate writable service endpoint/candidate list supplied by the database team; coordinator endpoints also remain independent of the application VIP. See [Keepalived tracking scripts](https://www.keepalived.org/documentation/keepalived-conf/).
