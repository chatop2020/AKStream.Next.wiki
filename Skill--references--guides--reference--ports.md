# 端口与防火墙参考

以下是常见值和规划示例，不是所有安装的统一默认。先从“系统管理 → 运行总览 → 当前配置需要开放的端口”读取有效值，再与 MediaServer INI、服务监听、容器映射和防火墙核对。类型默认值、首次向导规划及已安装配置可以不同。

**配置主备前请先看 [AKStream.Next / MediaServer / VIP 两套端口示例](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--guides--deployment--ha-network)。** 应用 API、媒体 API、SIP、RTP、WebRTC 和 TURN 不是同一个端口。

| 服务 | 常见值或示例 | 协议 | 对外规则 |
| --- | --- | --- | --- |
| AKStream.Next Web/API/WSS | 5800 | TCP | 管理网或 HTTPS 代理；HA 内部 API 使用成员直接地址 |
| HTTPS 反向代理 | 443 | TCP | 公共 Web/WSS；证书覆盖域名 |
| MediaServer HTTP/FLV/HLS/API | 80，安装也常改用 18080 | TCP | 管理 API 私有；播放只暴露需要的受控路径 |
| RTSP | 554，非特权端口常用 8554 | TCP；UDP 模式另查媒体协商 | 播放/设备网络，核对实际传输 |
| RTMP | 1935 | TCP | 使用时开放 |
| GB28181 Server SIP | 5060 | 实际 Transport 的 UDP/TCP | 设备/下级平台 |
| GB28181 Client 本地 SIP | 5061 | 实际 Transport 的 UDP/TCP | 上级回访与回包 |
| WebRTC 媒体 | 8000 | UDP/TCP | 浏览器实际可达的媒体入口 |
| STUN/TURN 监听 | 3478 | 按 IcePort / IceTcpPort | 与 WebRTC 8000 分别核对 |
| 固定 RTP proxy | 10000，UDP RTCP 相邻 10001 | 按实际 UDP/TCP | FixedOnly/Hybrid 使用；PerStream 不依赖固定入口 |
| 动态 RTP 接收池 | 按 RtpPortRange，如 30000–31249 | 按 UDP/TCP 会话 | RTP 和必要 RTCP，范围容量匹配并发 |
| RTP 发送池 | 按 SendRtpPortRange，如 35000–35087 | 按发送方式 | 级联、媒体发送或对讲需要的方向和回包 |
| TURN relay 池 | 按配置，如 40000–40799 | 按运行模式 | EnableTurn 时完整开放实际 relay 范围 |
| SRT/原生媒体 TLS/额外信令 | 从有效配置读取 | 按启用项 | 不使用就不额外开放，不与已有 TCP 443 冲突 |
| 数据库 | MySQL 常见 3306；PostgreSQL 常见 5432 | TCP | 仅应用/数据库内部网络，非业务 VIP |
| 协调服务 | etcd 客户端常见 2379；Consul HTTP(S) 常见 8500/8501 | TCP | 成员到运维提供的客户端 API |
| 本机 Qdrant | 16333（可配） | TCP 回环 | 每成员独立；不映射到 VIP |
| 轻量本机向量服务 | 16334（可配） | TCP 回环 | 每成员独立；同机成员不能冲突，不对外开放 |
| 外部向量服务 | Qdrant REST 常见 6333 | TCP | 仅成员/向量服务网络，使用实际配置 |
| PostgreSQL + pgvector | 常见 5432，按运维提供的入口 | TCP/TLS | 仅成员/向量服务网络；与业务数据库入口独立配置 |
| 对象存储 | 按目标 S3 API 地址 | TCP | 成员访问；控制台端口/登录路径不能当 S3 API |

这些额外依赖由各自运维提供，不是 AKStream.Next 应该直接向用户开放的端口。端口可以被代理或宿主映射改变，以最终服务配置为准。

## 方向与公告必须一致

- 摄像机通常先注册或被平台访问，点播后还要到正确 RTP 入口传视频；SIP 在线不证明媒体可达。
- MediaServer 的私有 API 地址和回调地址指向本成员，不能通过 VIP 绕到别的成员。
- PublicAddress/Candidate/ExternalIp 只是对外公告，不会自动建监听、做 NAT 或开放防火墙。
- SIP PublicPort 不改变本地 Port/LocalPort；媒体分段/上传参数也不会改变网络监听。
- HA 下只让当前 ready=200 主承接业务；所有候选媒体路径须在接管后可达，但不同时执行业务。

## RTP 模式

PerStream 使用逐路分配的接收端口；Hybrid 同时需要逐路端口与固定入口；FixedOnly 使用固定入口。范围要容纳实际并发、RTCP 及释放余量。不能只放开 10000 就认为 PerStream 全部可用，也不能把 TCP RTP 设备仅按 UDP 防火墙处理。

## 同机、跨机与 HTTPS

跨机器可以采用相同端口。同机同 IP/网络空间需要隔离所有监听与池，或使用独立网络空间；只改 AKStream.Next 的 5800 不够。DR 不负责把不同后端端口变成同一公共端口，NAT/代理还需匹配协议公告。[详细示例](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--guides--deployment--ha-network)

HTTPS/WSS 常用 443/TCP；HTTP-01 申请证书需要 80/TCP，DNS-01 不要求开放 80。443 不能替代 SIP、RTP、RTSP 或 TURN。HTTPS 页面也不能任意加载不安全 HTTP/WS 媒体。

从摄像机、LVS 和用户真实网段分别测试监听、协议、回包及切换，不能只凭端口表或 VIP 能 ping 通完成验收。

依赖服务端口参考：[etcd 客户端配置](https://etcd.io/docs/v3.6/op-guide/configuration/)、[Consul 端口](https://docs.hashicorp.com/consul/docs/reference/architecture/ports)、[Qdrant REST/gRPC](https://qdrant.tech/documentation/quickstart/)。平台向量客户端使用 REST 地址，不把 6334 gRPC 或 dashboard 路径当作 REST 根地址。

## GB28181 接收与发送端口范围

以下三个入口打开同一个“GB28181 / RTP 端口范围”窗口，保存到同一成员的同一配置。

1. **系统管理 → 协议服务**，选择标题旁的端口范围按钮。
2. **系统管理 → 流媒体服务**，在托管流媒体配置下方打开。
3. **系统管理 → 全局参数 → 智能向导 → 网络与端口规划**，在“GB28181 / RTP 接收端口怎么分配”旁打开。

全局参数的参数模式仍可搜索 `RtpPortRange` 和 `SendRtpPortRange`。窗口独立保存端口，不提交向导其他字段。逐路动态或混合模式下，先核对逐路接收范围，至少预留 36 个连续端口。只用固定端口时，保留动态范围供之后使用。上级级联的发送范围与动态接收、固定 RTP/RTCP 和 TURN 中继范围不能重叠。设备 SIP 注册通常使用 5060，与媒体范围分别配置。

预览并确认后回读已保存的参数。选择维护窗口重启本机托管 MediaServer，重新打开窗口核对端口检查的来源及范围。已有直播和录像可能中断。主备成员需分别核对本机参数、容器映射与防火墙。接入设备应注册到稳定入口，切主后还需等待设备心跳或重注册，旧连接不会迁移。主备组媒体服务 ID 与本机 `config.ini` 的原生 ID 可以不同，勿手工统一两台的原生 ID。
