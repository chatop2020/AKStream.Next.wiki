# 主备端口与 VIP：AKStream.Next 和 MediaServer 分开规划

适用 211。**AKStream.Next 的 Web/API 端口与 MediaServer 的媒体/API 端口是两个监听。** 一个 HA 成员包含一个 AKStream.Next 和它独立托管的一个 MediaServer。切换时由新主恢复本成员的媒体服务，不能只漂移网页地址就认为所有媒体已经切换。

正式方案优先使用不同机器、同一套对外端口。以下端口均为示例，不会自动改写现有配置。当前实际值从“系统管理 → 运行总览 → 当前配置需要开放的端口”和“流媒体服务 → 核心参数/配置同步”读取；INI、向导生成值、容器映射和有效运行值也要一致。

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
