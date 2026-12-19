# HA ports and VIP: separate AKStream.Next from MediaServer

**[Illustrated HA guide · From first install to handover](https://github.com/chatop2020/AKStream.Next/wiki/en-US--deployment--ha-quickstart)** Follow role-specific steps for setup, joining, traffic routing, testing and sign-off.

For 1.0.1.8. **The application Web/API listener and MediaServer listener are different services.** Each HA member includes its own application and one locally managed MediaServer. Moving only the webpage entry does not switch every video protocol.

Prefer separate hosts with consistent public port numbers. All ports below are examples, not automatic edits. Read actual values in System management → Overview → Required ports and MediaServer core settings/configuration synchronization. Effective configuration, INI, container publishing and firewall rules must agree.


## Registered GB28181 device with no video

Advertise a reachable service VIP. Dynamic live and playback receivers on the local HA member listen on all IPv4 interfaces by default, unless a local address is explicitly requested. Never advertise `0.0.0.0`. Correlate the SDP destination, allocated port, actual TCP or UDP listener and publication for the same call. Registration, 200 OK and ACK alone do not confirm media arrival. Limit port access to the necessary networks.

With local Keepalived, the current holder receives traffic for the VIP. SIP, RTC and ICE UDP replies need the correct source address. Preserve loopback for a same-host proxy upstream and internal relays. Check publishing, subscription, direct media and TURN relay separately.

## Find the VIP during setup

Ask operations for the assigned business entry, ports and advertised media address. Keepalived may bind a floating IP alongside the fixed address of one host. On Linux, compare `ip -br -4 addr` with the network plan. Interface order, detected outbound IP and etcd addresses cannot identify the VIP. With a separate LVS entry the member may never hold it.

A member’s fixed IP still serves public probes. A valid primary can accept logins after initialization. A standby rejects normal business login. Direct users to the shared entry so they can follow failover. See [readiness and routing checks](https://github.com/chatop2020/AKStream.Next/wiki/en-US--operations--ha-readiness).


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


## Keepalived on each application host: a complete two-host VIP example

Use this procedure when the VIP floats directly between AKStream.Next hosts, without separate LVS directors. Both application processes remain running. etcd/Consul grants the application writer role; after recovery the primary becomes ready, and Keepalived follows that readiness. Do not use notify_master to start the application instead of application election.

### 1. Replace the example addresses and interface

| Setting | Host A | Host B |
| --- | --- | --- |
| Physical address | 192.0.2.11 | 192.0.2.12 |
| Example interface | eth0 | eth0 |
| Shared VIP | 192.0.2.100/24 | 192.0.2.100/24 |
| Local API | 127.0.0.1:5800 | 127.0.0.1:5800 |
| VRRP router ID | 66 | 66 |
| Priority | 150 | 100 |

192.0.2.* are documentation placeholders. Obtain the real VIP from operations and use `ip -br -4 addr` on each host to identify its address, interface and subnet. The network must support moving that VIP; it must not already belong to another device. Choose a router ID distinct from other VRRP groups in the network. Unicast VRRP still uses IP protocol 112, not UDP port 112. Different subnets or cloud networks may require a different entry design. Two processes on one host do not provide host failure recovery.

### 2. Configure application HA first

Follow the [HA configuration guide](https://github.com/chatop2020/AKStream.Next/wiki/en-US--deployment--ha-database-writer): same-version members, shared business database/S3, etcd or Consul, unique member identities, models and verified fencing. Preserve the original bootstrap member and service media identity. A shared vector service is optional; local SQLite-Vector/Qdrant indexes do not move across hosts.

| Application setting | A | B |
| --- | --- | --- |
| HA PublicAddress | 192.0.2.100, without scheme/port | Same |
| InternalApiBaseUrl | http://192.0.2.11:5800 | http://192.0.2.12:5800 |
| Http.PublicBaseUrl | For example https://video.example.com, DNS to VIP | Same |
| Zlm BaseUrl | Its own private MediaServer API, e.g. http://127.0.0.1:18080 | B's own API |
| HookPublicBaseUrl | Its own callback API, e.g. http://127.0.0.1:5800 | B's own callback |

Across hosts, prefer matching public ports. Listeners must start on available local/wildcard addresses before the VIP arrives. PublicAddress changes advertised IPs; it does not create port translations. Configure HTTP(S), RTSP/RTMP, SIP, RTP/RTCP, RTC/TURN and relay paths as required, using the port plan above. Testing only 5800 covers the console entry.

Enable HA and perform the required controlled restart before enabling VIP ownership. Exactly one member must report role Primary, servingReady true and HTTP 200 from /api/v2/ha/ready. Standbys return 503; standalone mode must fail the following script too. Saving the HA form does not immediately change the running role.

### 3. Install the same health script on both hosts

Existing Keepalived installations do not need reinstallation. Check keepalived, curl and python3 versions. Save this as /usr/local/libexec/akstream-check-ready.sh:


```sh
#!/bin/sh
set -eu
ready_url="${1:-http://127.0.0.1:5800/api/v2/ha/ready}"
result=$(mktemp /tmp/akstream-ready.XXXXXX) || exit 1
trap 'rm -f "$result"' EXIT HUP INT TERM
status=$(curl --noproxy '*' --silent --connect-timeout 1 --max-time 2 \
  --output "$result" --write-out '%{http_code}' "$ready_url") || exit 1
[ "$status" = 200 ] || exit 1
python3 - "$result" <<'PY'
import json, sys
try:
    with open(sys.argv[1], encoding='utf-8') as source:
        state = json.load(source)
    okay = (state.get('enabled') is True
            and state.get('role') == 'Primary'
            and state.get('servingReady') is True)
except (OSError, ValueError, TypeError, AttributeError):
    okay = False
sys.exit(0 if okay else 1)
PY
```



Set root ownership and permissions:


```sh
sudo install -d -o root -g root -m 0755 /usr/local/libexec
sudo chown root:root /usr/local/libexec/akstream-check-ready.sh
sudo chmod 0755 /usr/local/libexec/akstream-check-ready.sh
sudo /usr/local/libexec/akstream-check-ready.sh; echo $?
```



The last command returns 0 on a ready HA primary and nonzero on a standby, standalone instance, timeout or malformed response. It reads only local readiness, never the business database. Process existence, /health, a working login page or NPU activity do not establish the primary role.

### 4. Configure Keepalived on host A

Back up the existing /etc/keepalived/keepalived.conf and check whether it serves other VIPs. Merge this instance instead of overwriting unrelated configuration. Replace the example interface and addresses:


```conf
global_defs {
    router_id AKSTREAM_A
    script_user root
    enable_script_security
}

vrrp_script akstream_primary_ready {
    script "/usr/local/libexec/akstream-check-ready.sh"
    interval 2
    timeout 4
    fall 1
    rise 2
    weight 0
    init_fail
}

vrrp_instance AKSTREAM_VIP {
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
    track_script {
        akstream_primary_ready
    }
}
```



With weight 0 a failed health check places the instance in FAULT rather than merely reducing priority. init_fail prevents initial VIP ownership before checks pass. Both instances start in BACKUP; nopreempt avoids a recovered higher-priority host reclaiming a healthy entry. Application leadership remains coordinated separately. [Official Keepalived script and instance parameters](https://www.keepalived.org/documentation/keepalived-conf/)

### 5. Adjust host B

| Field | B value |
| --- | --- |
| router_id | AKSTREAM_B |
| interface and VIP dev | B's real interface |
| priority | 100 |
| unicast_src_ip | 192.0.2.12 |
| unicast_peer | 192.0.2.11 |

Keep the VIP, virtual_router_id, script, state BACKUP, nopreempt and track_script aligned. If B's API uses 15800, its script line must include http://127.0.0.1:15800/api/v2/ha/ready as the script argument. Complete all required public-port translations; equal cross-host public ports are simpler.

### 6. Validate and start the entry


```sh
sudo keepalived --config-test --use-file=/etc/keepalived/keepalived.conf
sudo systemctl enable --now keepalived
sudo systemctl status keepalived --no-pager
sudo journalctl -u keepalived -n 60 --no-pager
ip -br -4 addr
```



Resolve validation errors before proceeding. Reload an existing shared Keepalived installation under its operations procedure. Exactly the ready application primary must own the VIP. From another client test the VIP console/public HTTPS address, then playback, download, GB and RTC.

### 7. Test failover and the Keepalived failure case

During maintenance, stop the current primary's actual AKStream.Next systemd service, or power down that host using the operations procedure. Observe old readiness fail and VIP withdrawal, old executor fencing, standby leadership/recovery, readiness HTTP 200, then VIP ownership on the new primary. Recovery includes leases/fencing, media startup, health checks and VRRP; advert_int 1 is not a one-second recovery promise. The recovered former primary should stay standby.

Check new recording/upload, old S3 playback/download, shared vector queries when selected, device registration/RTP and RTC reconnection. A successful ping is insufficient.

Stopping only Keepalived does not release the application's coordination lease. A standby may correctly refuse the VIP while the old application is still primary. To cover sustained Keepalived failure in this direct-host-VIP design, operations can bind the application's systemd lifecycle using BindsTo=keepalived.service and After=keepalived.service and configure daemon failure restart. Validate daemon crashes and host loss separately, including member service recovery after repair. Do not apply this dependency to applications behind independent LVS directors; verify stop propagation and restart behavior as a complete unit dependency design.

Operations must supply real peer addresses, NICs, VIP and coordination service details. These examples allocate no VIP and do not enable HA on a standalone installation.


### Optional: include sustained Keepalived failure in application shutdown

Use this only for direct VIP ownership on application hosts and verify it together with the required fenced HA service unit. Find the actual member service name with systemctl status. The example akstream-next-ha-member-a.service is a placeholder; B must use its own name. Preserve existing KillMode, fencing and startup arguments.

Add through sudo systemctl edit akstream-next-ha-member-a.service:

```ini
[Unit]
BindsTo=keepalived.service
After=keepalived.service
PartOf=keepalived.service
```

Merge through sudo systemctl edit keepalived.service:

```ini
[Unit]
Wants=akstream-next-ha-member-a.service

[Service]
Restart=on-failure
RestartSec=2s
```

BindsTo/After stops this application when Keepalived becomes unavailable; PartOf propagates explicit stop/restart operations, and Wants pulls the member into the Keepalived startup transaction. Wants is not continuous process supervision. Check existing dependencies for cycles and match the local systemd version. [systemd unit dependency semantics](https://www.freedesktop.org/software/systemd/man/latest/systemd.unit.html)

During maintenance reload systemd, then start Keepalived and the member in order. An intentional stop does not automatically trigger Restart=on-failure; explicitly start Keepalived for recovery and verify Wants started the member. Resolve any application start-limit failure before reset-failed/start. Test unexpected daemon exit, explicit stop/restart, application failure and host power loss, verifying one business primary/one VIP and a recovered standby.

Health checks must use this member's loopback/direct address, never the VIP or a public name that could resolve to another member. For HTTPS-only local APIs, use a locally routed endpoint with the correct certificate/trust settings; do not disable certificate verification or check the VIP instead. The HTTP example requires that local HTTP port to be enabled.
