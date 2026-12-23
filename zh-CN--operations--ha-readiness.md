# HA 主节点为什么未就绪，什么时候可以接流量

## 核对备用成员

在高可用与主备页查看集群成员的当前角色、直连地址、架构、版本、进程监管和维护状态。在线成员未必可接管。若显示离线、未上报或待确认，请先看采样时间，刷新成员并检查协调服务和网络。

在“节点与维护状态”查看当前主节点的连续任期。计时从本次取得主资格开始，按应用时区的自然月及剩余天、小时、分、秒显示。续租或刷新页面不会重置，重新当选会开始新任期。备用节点或旧版未提供时长时显示短横线。租约确认时间仅表示采样确认成员在线的时间。

**[HA 集群图文实操 · 从第一台安装到切换验收](https://github.com/chatop2020/AKStream.Next/wiki/zh-CN--deployment--ha-quickstart)**　按角色查看建组、备用机加入、VIP 配置、演练与交接清单。

适用 1.0.1.9。先用成员的固定地址检查 `GET /api/v2/ha/ready`。**只有返回 HTTP 200 的 HA 成员才应接收业务流量。** 页面能打开、etcd 可读取、Keepalived 在运行或网卡持有 VIP，都不足以单独决定是否放行。

总览的协调地址读数只代表该次只读查询。`0 / 3` 表示这次未读到成员信息，不能据此断定三个 etcd 成员都已离线。重启交接时查看本机 `/api/v2/ha/status` 的角色和任期，再用 `/api/v2/ha/ready` 确认能否接流量。监控报错期间，上次采样的在线状态只能作为历史参考。

备用节点可以直连办理本机授权，升级前需先进入维护。主备两端都要支持 1.0.0.193 的[备用机 WebUI](https://github.com/chatop2020/AKStream.Next/wiki/zh-CN--deployment--ha-database-writer)。旧版备用首次更新请在本机用命令行升级。

备用机版本以成员进程上报为准。恢复参选时，先核实“可参选”数量，再对主节点执行维护。详见[升级后成员核对](https://github.com/chatop2020/AKStream.Next/wiki/zh-CN--deployment--ha-database-writer)。

## 先读运行总览

用有系统配置查看权限的账号进入 **系统管理 → 运行总览 → 高可用与主备**。这块区域只在运行中的实例已启用 HA 时显示。展开“查看成员、协调地址与租约”可看本机直连地址、成员和各协调地址的读取结果。页面每 20 秒刷新，依赖探测结果可缓存 15 秒。排查刚发生的切换时，请直接查各成员的就绪探针。

![1.0.0.190 测试界面，主节点可接流量，录像智能检索单独提示未授权](https://raw.githubusercontent.com/wiki/chatop2020/AKStream.Next/media/docs-media/first-run/v190-primary-with-warning.png)

图中使用示例数据。`primary` 已就绪，`secondary` 持有成员租约。黄色条说明录像智能检索暂停。此时无需重建业务组、修改数据库或切换主机。

| 看到的结果 | 说明和下一步 |
| --- | --- |
| 主节点、可写、业务未就绪 | 已当选，媒体、存储等依赖仍在恢复或检查失败。先读 `reasonCode`，暂不引流 |
| 主节点、业务就绪，另有未授权提醒 | 已授权业务可以运行。需要检索时再核对各成员授权、模型和向量服务 |
| 备用成员登录返回 503 | 备用待命期间会拒绝普通登录和业务 API。通过统一业务入口访问就绪主节点 |
| 协调地址 3/3 可读取，备用成员 0 | 读到了三个协调地址。当前没有登记其他应用成员，主机故障时没有备机接管 |
| 读取失败、成员名单未知 | 先核对协调服务、网络、证书和权限，不能据此认定没有其他成员 |
| VIP 本机持有，Keepalived 运行中 | 只说明本机网卡和服务状态。若本机 `ready` 返回 503，请核对健康检查是否指向正确端口和路径。使用独立负载均衡时 VIP 可在入口机上 |

## 登录不了时，直接检查两台成员

下面使用示例地址。把地址、协议和端口换成各自的成员直连地址。不要把两个地址都写成 VIP。只有一个应用实例时，只查该实例。

```bash
for member in http://192.0.2.11:5800 http://192.0.2.12:5800
do
  echo "$member"
  curl -sS --max-time 5 -w '\nHTTP %{http_code}\n' "$member/api/v2/ha/ready"
done
```

1. 看 `groupId` 和 `nodeId`，确认访问的是同组不同成员。同一台主机的固定 IP 和 VIP 可能返回完全相同的实例。
2. 正常时应有一个 `Primary` 返回 200，其余备用返回 503。没有 200 时暂停向该组引流。多台同时返回 200 时先核对是否重复访问同一节点，若确为不同成员则停止分流并核查协调集群与隔离配置。
3. `/api/v2/ha/live` 和 `/api/v2/ha/status` 用于检查进程、角色和任期。单机的 HA 就绪探针也返回 503，单机请用 `/health` 和业务检查。
4. 登录后可用 `GET /api/v2/ha/overview` 查看 `runtime`、`observation` 与 `warnings`，需要 `system.config.view`。公开探针不包含授权详情。程序应按 HTTP 状态和稳定字段判断，避免匹配中文提示。

## 按原因排查

| 原因码 | 优先检查 |
| --- | --- |
| `ha_member_maintenance` | 该成员已暂停参选。回到当前主节点的运行总览，确认维护结束后点击“恢复参选” |
| `ha_other_primary_active` | 已有其他主节点。检查入口是否把请求转给了备用 |
| `ha_previous_owner_isolation_required` | 系统正在确认上一任主进程已安全停止。单成员重启时也要等待。页面每 3 秒复查本机状态，确认后自动继续选主，不要删除主键或撤销租约 |
| `ha_duplicate_node_id` | 同名实例仍有租约。新成员换独立实例 ID。重装先停旧进程并等待租约失效 |
| `ha_execution_supervision_required` | 检查本机进程监管或外部隔离服务，按[主备配置指南](https://github.com/chatop2020/AKStream.Next/wiki/zh-CN--deployment--ha-database-writer)核对服务模板 |
| `ha_coordination_unavailable` | 检查协调地址、集群身份、证书和本组键权限。逐键授权的 etcd 还需覆盖 `last-grant` |
| `ha_readiness_probe_stale`、`ha_core_dependencies_unavailable` | 检查是否存在服务超时。旧版本可能只显示汇总原因，结合同时段的存储传输、数据库连接和媒体服务日志判断 |
| `ha_database_not_ready` | 核对共享业务库是否重启、连接是否被断开、查询是否超时 |
| `ha_managed_media_not_ready`、`ha_managed_media_identity_not_ready`、`ha_rtc_recovery_not_ready` | 核对本机媒体服务进程、实例 ID 和 RTC 恢复状态 |
| `ha_ai_scheduler_not_ready`、`ha_video_ai_not_ready`、`ha_search_not_ready` | 核对生效规则、模型与本机算力策略。由规则管理且未启用录像检索任务时，仍核验配置的外部向量服务，无需为此新增规则 |
| `ha_recovering_services`、`ha_media_heartbeat_not_ready` | 检查本机托管媒体进程、原生媒体 ID、当前成员的心跳和归属 |
| `ha_protocol_listener_not_ready` | 检查启用的 GB28181 服务端监听地址和端口。向上级平台的客户端级联状态单独排查 |
| `ha_local_recording_root_not_ready` | 检查本机暂存盘挂载、硬盘身份和写权限，确认是原盘后再处理绑定 |
| `ha_shared_recording_storage_required`、`ha_recording_storage_not_ready` | 检查共享录像目标是否已启用和选中，再测试上传、读回、Range 与删除权限 |
| `ha_configured_feature_unavailable` | 先查运行版本和授权详情。190 仍会阻止基础录像授权或授权服务异常。不要把所有授权异常都当成检索未授权 |
| `ha_required_model_not_installed`、`ha_vector_service_not_ready`、`ha_vector_space_not_ready` | 对已授权且启用的检索，检查各成员模型文件、资源、向量连接和空间维度。参见 [pgvector 排障](https://github.com/chatop2020/AKStream.Next/wiki/zh-CN--deployment--pgvector) |

**从 189 排查反复重启**。如果启用了外部向量服务、试用授权不含录像智能检索，189 可能在取得主资格后一直未就绪，直到启动恢复超时退出。190 将这项未授权单列为告警，保留配置和规则，暂停检索与索引。此时文字检索可返回 `409 feature_not_licensed`。不要靠加长超时或清库处理。先备份，再按 [HA 成员维护步骤](https://github.com/chatop2020/AKStream.Next/wiki/zh-CN--operations--backup-upgrade)升级。

## VIP 反复中断时怎么判断

1. 通过各成员固定地址记录时间、`nodeId`、`epoch`、`servingReady`、`reasonCode` 和 `/api/v2/ha/ready` 的 HTTP 状态。运行总览会在主节点未就绪时每 3 秒复查。协调地址均可读只说明当次访问有效。
2. 对照各机 `journalctl -u keepalived` 的状态变化和 `ip -br addr`。同一主机和任期内出现 FAULT 后又进入 MASTER，说明入口曾短暂撤下。若任期变化，分别记录新主当选、就绪和网卡取得 VIP 的时间。主机已当选但未就绪时，统一入口可能暂时没有可转发的目标。
3. 比对数据库、对象存储和应用日志的时间与时区。多台成员同时出现存储服务不可用时，优先核对共享目标的可写状态和延迟。保持就绪检查与写入保护开启。确认恢复时核实最新分片已转存并可读回。
4. 本机 Keepalived 使用 UDP 公告 VIP 时，信令监听先启动，恢复邀请等待地址就位。摄像机注册成功后，还要核对 INVITE 应答、RTP 到达、在线流和新录像分片。协议诊断的时间窗口包含历史失败，缩短窗口并按设备与命令核对最新结果。

## 切换多久，原主回来会怎样

默认租约 15 秒、轮询与续租间隔 3 秒、隔离清理时限 5 秒。在 etcd 和原生 Linux 进程监管有效、已有健康备机且及时观察到最后一次确认的情况下，可按 **约 20～23 秒取得主资格** 估算。备机刚启动、错过最后一次确认、网络异常或使用其他隔离方式时，耗时可能更长。启动恢复超时默认 180 秒，已就绪后持续异常的宽限默认 20 秒，这两个值并非切换倒计时。

新主接任后，恢复的原主保持待命。若还没有新主，原主也能参与竞争。初始化成员 ID 不代表永久主节点。入口漂移和业务恢复还要另计时间。用[网络与入口指南](https://github.com/chatop2020/AKStream.Next/wiki/zh-CN--deployment--ha-network)核对后端，再从终端验证登录、播放、新录像封口和一段旧录像回放。
