# 主备端口与 VIP：AKStream.Next 和 MediaServer 分开规划

**[HA 集群图文实操 · 从第一台安装到切换验收](https://github.com/chatop2020/AKStream.Next/wiki/zh-CN--deployment--ha-quickstart)**　按角色查看建组、备用机加入、VIP 配置、演练与交接清单。

适用 1.0.1.9。**AKStream.Next 的 Web/API 端口与 MediaServer 的媒体/API 端口是两个监听。** 一个 HA 成员包含一个 AKStream.Next 和它独立托管的一个 MediaServer。切换时由新主恢复本成员的媒体服务，不能只漂移网页地址就认为所有媒体已经切换。

正式方案优先使用不同机器、同一套对外端口。以下端口均为示例，不会自动改写现有配置。当前实际值从“系统管理 → 运行总览 → 当前配置需要开放的端口”和“流媒体服务 → 核心参数/配置同步”读取；INI、向导生成值、容器映射和有效运行值也要一致。


## 已注册但没有国标图像

设备使用可达的业务 VIP。动态 RTP 实时与回放默认在本机 HA 成员监听全部 IPv4 地址，显式指定本地监听地址时优先使用该值。不要向设备公告 `0.0.0.0`。对照同一次点播的 SDP 地址、实际分配的端口、TCP 或 UDP 监听和媒体发布。SIP 注册成功、200 OK 和 ACK 都不能单独证明已经收到视频。只向需要的网络放行相应业务端口。

本机 Keepalived 模式下，VIP 由当前持有成员接收。SIP、RTC 和 ICE 的 UDP 回包需要正确的源地址。不要将所有服务统一改成通配监听。同机代理的上游和内部中继保留回环。会议排查应分别检查发布、订阅、直接连接和 TURN 中继。

## 安装时从哪里取得 VIP

先向运维确认已经分配的业务入口、端口和媒体地址。Keepalived 可以把浮动地址绑定到当前主机的网卡，同一台机器因此可能显示固定 IP 和 VIP。Linux 可用 `ip -br -4 addr` 查看本机地址清单，再与运维提供的配置核对。网卡排列顺序、外网出口探测结果和 etcd 地址都不能确定哪个是 VIP。使用外部 LVS 时，成员网卡可能根本看不到 VIP。

浏览器直接访问成员固定 IP 仍可查看公开探针。已初始化的有效主节点可接受登录，备用会拒绝普通业务登录。终端日常访问统一入口，避免主备切换后仍指向原机器。详见[主备就绪与流量检查](https://github.com/chatop2020/AKStream.Next/wiki/zh-CN--operations--ha-readiness)。


## 五个地址先分清

| 地址或配置 | 示例 | 给谁用 |
| --- | --- | --- |
| 成员内部 API：Ha.InternalApiBaseUrl | http://192.0.2.11:5800 | 成员间访问、直接状态检查；每成员不同，不填 VIP |
| Web 公共地址：Http.PublicBaseUrl | https://video.example.com | 用户、第三方 HTTP API、WSS；通常所有成员相同 |
| 对外 VIP：Ha.PublicAddress | 192.0.2.100 | 媒体与协议的对外地址公告；仅 IPv4，不含端口 |
| 本机媒体 API：Zlm.Nodes[0].BaseUrl | http://127.0.0.1:18080 | AKStream.Next 控制自己的 MediaServer；不能填 AKStream.Next 5800，也不填其他成员 |
| 本机回调：Zlm.Managed.HookPublicBaseUrl | http://127.0.0.1:5800 | 本机 MediaServer 回调自己的 AKStream.Next；不能绕到 VIP 后误回调另一成员 |

设置 VIP 只影响对外公告，不创建 VIP、不配置路由、防火墙或端口转发。把本机媒体 API 改成 VIP 会破坏“一实例一托管媒体”关系。数据库、S3、协调服务、外部向量服务地址保持各自基础设施入口，不套用业务 VIP。

## 跨机器主备：推荐的端口示例

A=192.0.2.11、B=192.0.2.12、业务 VIP=192.0.2.100。两台不同机器可以使用相同端口。

| 服务 | 协议 | A 本机 | B 本机 | 对外/访问规则 |
| --- | --- | --- | --- | --- |
| AKStream.Next API/Web/WSS | TCP | 5800 | 5800 | VIP 或 HTTPS 代理转到当前主；ready 探针访问每成员直接 API |
| HTTPS 入口（如启用代理） | TCP | 443 | 443 | 客户端访问公共域名，证书覆盖该域名；也可独立部署代理 |
| MediaServer HTTP | TCP | 18080 | 18080 | 本机管理 API 保持内网/回环；HLS/FLV 等播放经受控媒体入口，只放行需要的路径 |
| MediaServer RTSP | TCP | 8554 | 8554 | 使用 RTSP 时为 VIP:8554 配置转发；示例采用 TCP 交错传输 |
| MediaServer RTMP | TCP | 1935 | 1935 | 仅使用时开放 |
| GB28181 Server SIP | UDP 和/或 TCP | 5060 | 5060 | 设备注册、心跳、INVITE 信令到当前主；按实际 Transport 开放 |
| GB28181 Client 本地 SIP | UDP 和/或 TCP | 5061 | 5061 | 启用上级级联时规划上级回访和回包 |
| 固定 RTP proxy | UDP/TCP，按模式 | 10000 | 10000 | FixedOnly/Hybrid 才使用固定入口；UDP RTCP 还检查相邻 10001 |
| 动态 RTP 接收池 | 按 UDP/TCP 会话 | 30000–31249 | 30000–31249 | 逐路接收、回放等实际分配范围；UDP RTP/RTCP 要完整映射 |
| RTP 发送池 | 按实际发送模式 | 35000–35087 | 35000–35087 | 启用媒体发送、级联/对讲等时核对方向及回包 |
| WebRTC 媒体 | UDP/TCP | 8000 | 8000 | 浏览器须到达新主的 ICE 媒体，不是 WebSocket 端口 |
| STUN/TURN 监听 | UDP/TCP，按配置 | 3478 | 3478 | 核对 IcePort/IceTcpPort，不与 8000 混为一项 |
| TURN relay 池 | UDP，按运行配置 | 40000–40799 | 40000–40799 | 启用 TURN 才开放；每个 relay 分配端口都要可达 |
| SRT / 原生媒体 TLS / 可选信令 | 按启用项 | 从有效配置读取 | 同步规划 | 示例未开启时无需额外暴露；不要把所有原生 TLS 都绑在已占用的 443 |

RTP、TURN 的类型默认值、首次向导生成值与既有安装值可能不同。表中范围是一套示例，不能直接拿来覆盖已有容量规划。RTSP 使用 UDP 时另行核对协商的媒体端口，不能假设 GB 的 RTP 池自动涵盖 RTSP 的所有 UDP 行为。

同一个数字在不同协议下可共存，例如 TCP 443 与 UDP 443；同一 IP、同一协议的相同监听不能由两个服务重复占用。

## 去哪里改端口，哪些必须一起改

| 要改的内容 | 页面/配置入口 | 必须联动核对 |
| --- | --- | --- |
| AKStream.Next 监听 | 全局参数：AkStream:Http:Port | Ha.InternalApiBaseUrl、HookPublicBaseUrl、服务参数、防火墙和代理后端；受控重启 |
| MediaServer HTTP/API | 流媒体服务核心参数；INI [http].port | Zlm.Nodes[0].BaseUrl 的端口一致，受控同步/重启 |
| 媒体 RTSP/RTMP/HTTPS/SRT | 流媒体服务核心参数与真实 INI | 公共播放入口、容器映射和防火墙；别与 Web HTTPS 冲突 |
| SIP 监听 | 协议服务 GB28181 Server.Port / Client.LocalPort | Transport、监听地址与对外 PublicPort、上级/设备配置 |
| 固定/动态 RTP | 流媒体服务 RTP 模式与 AkStream.Zlm.Managed.FixedRtpPort / RtpPortRange / SendRtpPortRange | INI 实际值、设备协商端口、TCP/UDP、RTCP 相邻端口及转发池 |
| RTC 媒体与 STUN/TURN | RTC/SFU、流媒体服务对应参数 | UdpPort、TcpPort、IcePort、IceTcpPort、EnableTurn、TurnPortStart/End 和实际候选 |
| 公共 HTTP URL | HTTPS/证书或全局参数 Http.PublicBaseUrl | 域名、证书、代理协议头、WebSocket；不是改变 Kestrel 的监听地址 |
| 公共媒体 IP | HA 页 PublicAddress | 在 HA 启用时用于对外公告；不会替你映射每个协议的端口 |

HA 页没有自动生成 LVS 或 NAT 规则。只改 ExternalIp、PublicAddress、Candidate 或 SIP PublicPort，不会开放防火墙，也不会新增本机监听。先修改配置、检查差异与生效级别，再在维护窗口同步并验证。

## LVS/Keepalived 应怎样选择后端

1. 每个成员用自己的内部 API 检查 /api/v2/ha/ready。只有 200 可以加入业务后端；503 的备用或恢复中成员不能接业务。
2. 让所有 Web、SIP、RTSP、RTP、ICE 和 TURN 虚拟服务采用同一有效主，不能让它们各自随机选择不同成员。
3. 应用进程存活、TCP 5800 可连接、/health 或 /ha/live 返回 200，都不能替代 HA ready。
4. HTTP 443 的反向代理只能处理 HTTP/WSS；它不能自动代理 SIP UDP、RTP、RTSP 或 TURN relay 池。
5. 主备切换后长连接可能断开。配置合理的 UDP/TCP 会话超时并重新建立媒体连接，不能承诺旧连接或旧 NAT 状态无缝搬迁。

Keepalived 的 VIP/VRRP 故障切换和 LVS 后端健康选择是两个层次：前者让入口本身高可用，后者决定流量进入哪个应用成员。应用的主资格由 etcd/Consul 决定。运维可以只漂移 VIP，也可以部署独立 LVS director，但必须让“持有入口/被选后端”和应用 ready 的当前主一致。[LVS/Keepalived 官方说明](https://www.linuxvirtualserver.org/docs/ha/keepalived.html)

DR 模式转发二层帧，不做任意目标端口重写；使用相同业务端口的跨机器方案更容易保持一致。NAT 模式可以做地址和目标端口改写，但协议公告、回程路由和媒体端口池仍须匹配。不要把一份 Web NAT 规则照搬成完整视频接管。[DR 工作方式](https://www.linuxvirtualserver.org/VS-DRouting.html)、[NAT 工作方式](https://www.linuxvirtualserver.org/VS-NAT.html)

## 同机双实例怎么配置

同机适合验证进程故障接管；宿主宕机时两个成员会一起离线。优先用具有独立网络命名空间/网络身份的部署单元，再按跨机器方案规划。Docker 的 host 网络仍共享宿主端口，不能当成隔离网络。

如果使用同一宿主 IP、同一个网络空间的两个原生实例，必须为 API、媒体、SIP、RTC 和端口池分别规划。以下只是一套不冲突的本机规划，**不是安装后就自动具备固定公共端口映射的承诺**。

| 项目 | A | B |
| --- | --- | --- |
| API 端口 | 5800 | 15800 |
| 内部 API | http://HOST:5800 | http://HOST:15800 |
| MediaServer HTTP | 18080 | 28080 |
| Zlm BaseUrl | http://127.0.0.1:18080 | http://127.0.0.1:28080 |
| HookPublicBaseUrl | http://127.0.0.1:5800 | http://127.0.0.1:15800 |
| 媒体 RTSP / RTMP | 8554 / 1935 | 18554 / 11935 |
| SIP Server / Client 本地 | 5060 / 5061 | 15060 / 15061 |
| 固定 RTP 基端口（使用时） | 10000，含相邻 RTCP | 20000，含相邻 RTCP |
| RTP 接收池 | 30000–31249 | 32000–33249 |
| RTP 发送池 | 35000–35087 | 36000–36087 |
| RTC 媒体 UDP/TCP | 8000 | 18000 |
| STUN/TURN UDP/TCP | 3478 | 13478 |
| TURN relay 池 | 40000–40799 | 42000–42799 |
| 本机 Qdrant REST（选择时） | 16333 | 26333 |
| 轻量本机向量（选择时） | 16334 | 26334 |
| Config/程序/数据/服务/IPC | A 独立目录和身份 | B 独立目录和身份 |

不同端口不能用 DR 模式假装成相同目标端口。需要固定公共端口时，应采用支持相应协议的 NAT/代理映射或独立网络空间，并同步维护协议公告和返回的播放地址。

尤其是动态 RTP 和 WebRTC：PublicAddress 只改 IP，**当前 HA 页面不会自动把 B 的所有不同端口翻译成 A 的公共端口**。优先保持对外公告端口与转发端口一致，或由运维对实际使用端口/池做完整映射并验证 SDP、SIP 和播放 URL。只验证 VIP:5800 可用不能当作同机媒体容灾验收。

## 防火墙分层

| 来源 → 目标 | 放行内容 |
| --- | --- |
| 用户/业务系统 → 公共入口 | 实际 HTTP(S)/WSS 和需要的媒体入口；不放行内部管理 API |
| 摄像机/上级平台 → 当前主媒体与 SIP 入口 | 已启用的 SIP、RTP/RTCP、媒体端口，按来源网段限制 |
| 成员 → 协调服务 | etcd/Consul 客户端 API，不把协调服务管理面开放给用户 |
| 成员 → 共享数据库/S3/向量服务 | 各基础设施提供的业务接口 |
| 成员 ↔ 成员直接 API | 配置的内部 API 端口，用于内部原件恢复等；不绕 VIP |
| 本机 AKStream.Next ↔ 本机 MediaServer | 私有 API 与回调，使用本机地址及正确端口 |

## 按这个顺序验收端口

1. 两个成员分别确认本机监听：Linux 可用 ss -lntup；把实际监听与配置清单逐项对照。
2. 在每个成员确认其本机媒体 API 能访问、回调确实回到本成员；不把 API secret 放进命令输出或截图。
3. 从 LVS/监控所在网络访问每成员的 /api/v2/ha/ready，而不只在本机测试。
4. 从摄像机网段验证注册、INVITE 和实际 RTP，从用户网段验证 HTTPS、播放、Range 拖动与 RTC。
5. 分别验证 Web、RTSP/RTMP、GB、WebRTC 直连和需要的 TURN 路径。记录 IP、协议、端口、方向和新主收到的真实流量。
6. 停主后核对所有入口选择新主，并重新录一段、归档、回放和下载。不要只看 VIP 能 ping 通。

常见症状：页面正常无画面看媒体端口/公告地址；注册在线但无视频看 RTP/RTCP 与 TCP/UDP；本机可播公网不行看 NAT/ICE/回程；切主网页恢复而设备不注册看 SIP 入口；只有 TURN 失败看 3478 和 relay 池。

采用 Keepalived/VRRP 时，还须按运维方案允许入口节点间的 VRRP 控制报文及 VIP 地址通告；这不属于 AKStream.Next 的 Web/API 端口。director 高可用、应用 ready 检查和媒体转发分别验收，不能只测试其中一层。

## 每台 AKStream.Next 都装 Keepalived 是否有用

两种入口方案择一规划：VIP 由两台 LVS 入口维护时，Keepalived 运行在入口节点；VIP 直接在 AKStream.Next 机器之间漂移时，每台候选机器的 Keepalived 跟踪本机 /api/v2/ha/ready，只有 200 才有资格持有 VIP。后一种方式适用于当前一主多备、网络支持 VIP 漂移的部署，可省去额外 LVS 入口。

应用通过 etcd/Consul 取得唯一执行资格，Keepalived 跟随就绪状态管理地址。健康失败应退出 VIP 持有资格，不能仅调低优先级后仍让未就绪成员接流量。应用及媒体服务监听本机或通配地址，对外公告 VIP；本机管理回调和成员内部 API 保持直接地址。故障切换允许短暂重连，需要验证 HTTP、SIP、RTP、RTC 全部路径。

一组 VIP 由一套明确的入口方案维护；不在 LVS 和应用机器上分别争用同一 VIP。同机多实例仍是一个宿主故障域，不通过安装多份 Keepalived 获得机器容灾。PostgreSQL 向量服务使用数据库团队提供的独立可写入口或候选地址，协调服务地址也不绕应用 VIP。参考 [Keepalived 跟踪脚本](https://www.keepalived.org/documentation/keepalived-conf/)。

## 本机 Keepalived 直接漂移 VIP：完整双机示例

这节对应“每台 AKStream.Next 机器上已有 Keepalived”的部署，不需要额外 LVS。AKStream.Next 和 Keepalived 均常驻：应用通过 etcd/Consul 取得唯一主资格，业务恢复就绪后 ready 才返回 200；Keepalived 根据这一结果持有或撤销 VIP。不能用 notify_master 启动业务来代替应用选主，否则会形成互相等待。

### 第一步：换成你的地址和网卡

| 项目 | 成员 A | 成员 B |
| --- | --- | --- |
| 物理 IP（示例） | 192.0.2.11 | 192.0.2.12 |
| Linux 网卡（示例） | eth0 | eth0 |
| 共同 VIP（示例） | 192.0.2.100/24 | 192.0.2.100/24 |
| 本机 AK API | 127.0.0.1:5800 | 127.0.0.1:5800 |
| VRRP router ID | 66 | 66 |
| Keepalived 优先级 | 150 | 100 |

以上 192.0.2.* 均为文档占位地址；不是 66.99 的真实备用机或可直接使用的 VIP。在每台机器用 `ip -br -4 addr` 确认网卡、固定 IP 和网段；VIP 须由运维分配、未被其他设备占用，且网络允许在候选主机之间漂移。两台物理 IP 不相同，VIP 相同。同一网络内 virtual_router_id 不与其他 VRRP 组重复。单播同样使用 IP 协议 112，不能只开放 UDP 112。

两台分属不同子网、不同云网络且不支持此 VIP 漂移时，应由运维提供可用的入口方案，不能直接套用本节 ARP/VRRP 示例。同机两个进程不提供宿主故障容灾；单机一份 Keepalived 也无法把 VIP 漂到另一进程的不同端口。

### 第二步：先把应用主备配置好

先按 [主备配置指南](https://github.com/chatop2020/AKStream.Next/wiki/zh-CN--deployment--ha-database-writer) 准备两个同版成员、共享业务库/S3、etcd 或 Consul、独立成员身份、模型和隔离条件。初始化成员沿用原业务成员 ID，稳定媒体服务 ID 沿用原媒体身份。高可用向量服务是可选项；选择本机 SQLite-Vector/Qdrant 时，向量不随跨机器接管搬迁。

页面与入口的对应关系：

| 配置 | A | B |
| --- | --- | --- |
| 高可用与主备 → 对外 VIP 地址 | 192.0.2.100，不写端口或 http | 相同 |
| 高可用与主备 → 本成员内部 API | http://192.0.2.11:5800 | http://192.0.2.12:5800 |
| Web 公共地址 | 例如 https://video.example.com，由 DNS 指向 VIP | 相同 |
| 本机 Zlm BaseUrl | 本机 MediaServer 的私有地址，例如 http://127.0.0.1:18080 | B 自己的本机地址 |
| HookPublicBaseUrl | 本成员直接可达的 API 地址；例如 http://127.0.0.1:5800 | B 自己的回调地址 |

跨机器建议两边使用一致的对外端口；各机器 API/媒体监听通配或本机可用地址，不要求应用启动时 VIP 已在本机。PublicAddress 负责对外公告 IP，不会自动改端口或搭建端口转发。HTTP(S)、RTSP/RTMP、SIP、RTP/RTCP、RTC/TURN 和 relay 端口按本文前面的实际使用清单放行并保持公告一致。只配置 5800 只能验证控制台入口。

先启用并重启应用主备，确认 A/B 中恰好一个 `role=Primary` 且 `servingReady=true`，其 `/api/v2/ha/ready` 为 200；备用应为 503。未启用 HA 的单机状态也不允许持有本节的业务 VIP。保存 HA 表单后仍显示“单机运行”，应先核对是否已按保存结果受控重启，不能靠 Keepalived 改变应用角色。

### 第三步：两边安装相同的健康检查脚本

已安装 Keepalived 的机器无须重装；确认 `keepalived --version`、`curl --version` 和 `python3 --version` 可运行。脚本存为 `/usr/local/libexec/akstream-check-ready.sh`：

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

创建父目录并设置脚本所属者/权限，防止检查逻辑被普通账号改写：

```sh
sudo install -d -o root -g root -m 0755 /usr/local/libexec
sudo chown root:root /usr/local/libexec/akstream-check-ready.sh
sudo chmod 0755 /usr/local/libexec/akstream-check-ready.sh
sudo /usr/local/libexec/akstream-check-ready.sh; echo $?
```

最后一条在已就绪主成员应输出 0，备用、单机模式、超时和无效响应均输出非零；脚本只读本机就绪接口，不访问业务数据库。它同时检查 HTTP 和 JSON，不能把网页能打开、/health 为 200、进程存在或 NPU 有负载当作主资格。

### 第四步：成员 A 的 Keepalived 配置

由运维先备份机器上原 `/etc/keepalived/keepalived.conf`，确认该守护进程是否还承载其他 VIP；不要直接覆盖其他业务配置。将下面实例合入配置，并替换占位网卡/IP：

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

`weight 0` 让检查失败的成员进入 FAULT、失去 VIP 持有资格；使用负权重仅降低优先级，不能达到同样的门禁效果。`init_fail` 保证检查未成功前不先拿 VIP。两边初态为 BACKUP，配合 `nopreempt` 避免恢复的高优先级成员抢回入口；应用主资格仍以协调服务为准。[Keepalived 官方脚本与实例参数](https://www.keepalived.org/documentation/keepalived-conf/)

### 第五步：成员 B 只改本机相关值

复制 A 的实例结构，在 B 上替换：

| 字段 | B 的值 |
| --- | --- |
| router_id | AKSTREAM_B |
| interface / VIP 的 dev | B 的真实网卡名 |
| priority | 100 |
| unicast_src_ip | 192.0.2.12 |
| unicast_peer | 192.0.2.11 |

共同 VIP、virtual_router_id、检查脚本、state BACKUP、nopreempt、track_script 保持一致。若 B 的本机 API 端口不是 5800，应在 B 的 script 行显式增加检查 URL，例如 `script "/usr/local/libexec/akstream-check-ready.sh http://127.0.0.1:15800/api/v2/ha/ready"`，并完成所有公共端口映射。此示例建议跨机器两边同端口，减少配置错误。

### 第六步：检查配置，再启动入口

```sh
sudo keepalived --config-test --use-file=/etc/keepalived/keepalived.conf
sudo systemctl enable --now keepalived
sudo systemctl status keepalived --no-pager
sudo journalctl -u keepalived -n 60 --no-pager
ip -br -4 addr
```

检查工具报错时先修正，不直接跳过。原来已经运行的 Keepalived 按该机器运维流程 reload，避免影响已有其他 VIP。确认仅当前应用主成员网卡出现 VIP，备用不出现。从另一台业务客户端访问 `http://192.0.2.100:5800`（或实际 HTTPS 公共地址），再测播放、下载、GB 和 RTC。

### 第七步：故障验证与 Keepalived 自身故障

在维护窗口停止当前主的 AKStream.Next 服务（使用该成员实际 systemd 服务名），或按运维流程关闭主机器。依次观察：旧主 ready 失效并撤销 VIP；旧执行器被隔离；备用取得主资格，恢复业务后 ready 为 200；VIP 到新主。接管时间包含租约/隔离、媒体恢复、健康检查和 VRRP 等待，不是 advert_int 的 1 秒。原主恢复后应待命，不抢占健康新主。

同时检查新录像落盘/上传、旧 S3 播放下载、已选共享向量查询，以及设备注册/RTP/RTC 重连。仅 ping 通 VIP 不算完成。

**单独停止 Keepalived 不会让应用自动放弃协调租约。** 因此备用仍可能是 Standby、拒绝接 VIP；这是两个层次的区别。若希望 Keepalived 持续故障也触发本机业务退出，由运维在这一“VIP 直接落应用机器”部署中绑定 systemd 生命周期：应用 unit 的覆盖层可采用 `BindsTo=keepalived.service` 和 `After=keepalived.service`，并为 Keepalived 配置失败重启。随后分别验证“守护进程崩溃”和“整机断电”；修复后明确恢复该成员服务。不要把此依赖套到 VIP 位于独立 LVS director 的方案。`BindsTo` 的停止传播和重新启动行为须按本机服务依赖一起验收，不能只增加一行就宣称守护进程故障完整接管。

正式 VIP、备用地址、网卡和协调服务由运维确认后再启用。本节示例不会替你分配 VIP，也不会把当前未启用 HA 的单机自动变成主备。


### 可选：把 Keepalived 持续故障纳入业务退出条件

只用于 VIP 直接落在应用机器的方案，并与本指南要求的受控 HA unit 一起验收。先用 `systemctl status` 确认本成员真实服务名；下面以 `akstream-next-ha-member-a.service` 为占位，B 替换为自己的服务名。不要改已有 KillMode、隔离清理和启动参数。

通过 `sudo systemctl edit akstream-next-ha-member-a.service` 添加：

```ini
[Unit]
BindsTo=keepalived.service
After=keepalived.service
PartOf=keepalived.service
```

通过 `sudo systemctl edit keepalived.service` 合入本成员对应关系：

```ini
[Unit]
Wants=akstream-next-ha-member-a.service

[Service]
Restart=on-failure
RestartSec=2s
```

BindsTo/After 用于在 Keepalived 不可用时停止本成员业务，PartOf 传播显式停止/重启，Wants 让 Keepalived 启动事务拉起本成员；Wants 本身不是持续存活监控。按本机 systemd 版本和已有依赖检查是否存在循环。[systemd unit 依赖语义](https://www.freedesktop.org/software/systemd/man/latest/systemd.unit.html)

在维护窗口执行 daemon-reload，再按顺序启动 Keepalived 和该成员业务。人工停止 Keepalived 后，业务按绑定关系停止，不应期待手工 stop 自动触发 Restart=on-failure；恢复时显式启动 Keepalived，并核对该成员业务已被 Wants 拉起。若成员达到自身启动限额，先查失败原因，修复后再按运维流程 reset-failed/start。测试守护进程异常退出、显式停止/重启、应用崩溃和整机断电，逐项核对没有两个业务主、没有重复VIP，恢复成员保持待命。

健康检查始终请求本成员的回环/直接地址，**不能填 VIP 或会解析到另一成员的公共域名**。若本机 API 只提供 HTTPS，按该机器证书和信任配置使用本机 HTTPS 检查入口，不能靠忽略证书错误或改查 VIP 来绕过问题。当前示例的 HTTP 回环地址适用于实际开启该本机端口的部署。
