# 1.0.1.9 配置与使用导航

VIP 间歇中断时，按[高可用就绪检查](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--guides--operations--ha-readiness)对照主节点任期、共享存储、AI 规则和入口时间线。

恢复后到[通道列表](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--guides--devices--channels)核对通道和流 ID，选择启用或激活。备用维护台的授权导入与手工升级支持长文件名和窄屏。

在[通道回收站](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--guides--devices--channels)恢复或永久删除国标通道时，先核对同源待激活记录。勾选删除录像后，按新预览确认文件数量和容量。

在[高可用与主备](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--guides--deployment--ha-database-writer)查看组配置版本，按需指定下一台主节点。升级中断时先核对各成员安装回执和当前维护状态。

主备切换后上传停在 0 KB 时，先在[文件上传与校验状态](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--guides--deployment--recording-storage)核对原节点、执行节点和重试计划。

在日志文件按主备成员、日期和文件名筛选，搜索同一 Trace ID 或按日打包。切主后刷新列表，按来源核对已同步副本和升级前归档。

在[数据库连接](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--guides--reference--config)管理已迁移的业务库和向量库。新增金仓、海量及达梦接入选项，部署条件见[首次配置](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--guides--deployment--first-run)。

配置 [HTTPS 入口](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--guides--deployment--network)时先区分同机和异机。单机入组前请在主备部署指南中核对本机就绪探针、VIP 归属和历史录像范围。

主备两端均支持 1.0.1.2 的分发功能后，超级管理员可在主节点[统一升级或单独同步备用节点](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--guides--deployment--online-upgrade)。手工上传时，每种系统与架构各准备一份同版本正式包。

**HA 集群图文实操 · 从第一台安装到切换验收**　按角色查看建组、备用机加入、VIP 配置、演练与交接清单。

单机改为备用成员前，先阅读全新加入与不可逆清理说明第 08 节。

本文介绍 1.0.1.9 的常用操作、配置入口及升级后的核对步骤。完整变更见从 1.0.0.186 升级的完整说明。

备用机版本以成员进程上报为准。恢复参选时，先核实“可参选”数量，再对主节点执行维护。详见[升级后成员核对](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--guides--deployment--ha-database-writer)。

系统管理在刷新按钮旁显示上次成功刷新时间。打开页面、切换标签和后台读取成功时不弹窗。部分区域读取失败时，展开提示查看失败的接口。保存操作仍需核对结果和实际生效值。

## 备用机管理和操作反馈

备用机可直连办理本机授权。升级与退组的操作范围见[备用机管理说明](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--guides--deployment--ha-database-writer)。AI 配置顶部操作栏随滚动保持可见。视频墙可在场景列表末尾再次保存多场景节目。结果离操作较远时，页面还会在按钮附近提示。关闭普通提示仍会保留警告和错误。

## 从 1.0.0.186 或后续版本升级

| 遇到的事情 | 在 1.0.1.9 中怎样做 |
| --- | --- |
| 添加备用节点 | 从当前主节点[导出加入包](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--guides--deployment--ha-database-writer)，在备用机第 2 步导入，直接测试共享库和外部向量服务。传输口令至少 6 位，可用纯数字 |
| 已有 HA 成员想升级 | 先按成员维护和回退保留原身份和共享库。仅有一个成员时先约定停机窗口 |
| 初始化或重装 | 第 2 步区分加入和新建。第 3 步核对清表范围。第 8 步选择向量服务。详见[首次安装](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--guides--deployment--first-run) |
| 需要数据库团队协助 | 给对方[向量库检查清单](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--guides--deployment--pgvector)，提供库名和目标 Schema，避免传递密码 |
| 查看主备、授权和流量状态 | 打开系统管理的运行总览。按[就绪诊断表](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--guides--operations--ha-readiness)区分主资格、检索告警和真正的依赖故障 |


## 在控制台快速完成操作

- 选择顶部“找功能”或按 Ctrl / ⌘ + K，输入“RustFS”“录像计划”“AI”或“etcd”。只列出当前账号可访问的入口。按 Esc 退出。
- 查看录像时先选择通道和时间，播放、下载或打开回收站。永久删除前核对文件和范围。批量操作若有部分失败，展开“查看结果详情”，只重试失败项。
- 在“系统管理 → 全局参数”中搜索参数，填值后点“检查并应用这项修改”，核对差异和生效方式后确认。要一起更改多个参数，先加入同一批次，再检查并确认该批次。单独提交不会顺带保存其他暂存项。预览后参数或版本变化时需重新检查。
- “任务已提交”表示后台仍在处理。遇到“等待重启”时，先检查活动会话，再在维护窗口重启并复核运行状态。确认失败时先核对服务端结果，避免重复提交。
- 重新配置时，更换数据库、邮件服务器、协调服务或外部向量库地址，请重新填写对应凭据。新地址不需要凭据时，按页面提示取消保留或选择清除。先验证新地址，再保存。

## 先找你现在要做的事

| 要做什么 | 入口与指南 | 做完后验证什么 |
| --- | --- | --- |
| 配置一主多备自动接管 | 系统管理 → 高可用与主备；[逐字段 HA 指南](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--guides--deployment--ha-database-writer) | 一个 Primary、其他 Standby，只有当前主 ready=200 |
| 规划 AKStream.Next/MediaServer 端口和 VIP | [主备网络与端口表](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--guides--deployment--ha-network)、[端口参考](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--guides--reference--ports) | Web、SIP、RTP、ICE/TURN 都到当前主，不只网页能打开 |
| 从多 MediaServer 改成一个托管服务 | [单实例与唯一媒体服务](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--guides--deployment--single-mediaserver) | 保留原身份与引用，当前部署只有一个托管服务 |
| 配置 MinIO/RustFS 或切回本地 | 系统管理 → 录像与存储；[S3、缓存与迁移](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--guides--deployment--recording-storage) | 新分段去新目标，旧录像仍能读写删除 |
| 限制本地录像占用、上传后即清 | [预算与缓存场景](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--guides--deployment--recording-storage#参数怎么配三个常见场景) | 区分总占用与可回收缓存，未上传原件不被误删 |
| 清理旧视频或空间不足停录 | [录像计划与生命周期](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--guides--video--recording)、存储指南 | DeleteOldestFile/StopRecord 按原计划执行，恢复条件明确 |
| 建立图文检索规则、多模型和目标 FPS | 系统管理 → AI 能力配置；[AI 配置操作指南](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--guides--video--ai-configuration) | 点“保存并应用”，确认状态为已生效，再看推理与索引 |
| 理解 NPU 未满、目标高而实际低、待关联向量 | [算力与运行态](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--guides--video--ai-configuration#目标当前调度实际速率怎样看) | 离线不分配，同模型重叠不重复推理，容量不足不堆旧帧 |
| 文字/图片搜录像与手工补推理 | [智能检索使用](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--guides--video--intelligent-search)、[模型选择](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--guides--video--recording-search-models) | 查询模型空间一致，命中能回放；在线无录像仍推理但不积压 |
| 降低向量进程内存、选择本机或高可用服务 | [向量存储与 HA 选择](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--guides--video--intelligent-search) | 看实际 RSS；迁移读回核验完成后切换；本机不随接管迁移 |
| 将旧 v1 调用迁到 v2 | [v1 迁移清单](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--guides--development--v1-migration)、[第三方接入](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--guides--development--first-integration) | 请求方法、权限、标识及异步终态均正确，旧接口 410 |
| 国标重复播放、目录查询、Agent 版本、用户角色 | [国标设备](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--guides--devices--gb28181)、日常巡检 | 复用直播不重复开流，目录完成聚合，升级后版本来自运行进程 |
| 裁剪录像、下载、拖动和软删除恢复 | [录像](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--guides--video--recording)、[第三方录像 API](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--guides--development--third-party-recording) | 以 fileId/channelId 调用，Range 正常，软删可按状态恢复 |

## 现有单机升级后的推荐检查顺序

1. 先看版本、Agent、唯一托管 MediaServer 和通道是否正常；保留原 NodeId、媒体 ID、录像引用。
2. 检查录像计划、新封口文件、当前存储目标，以及一段旧录像的播放、下载和删除流程。
3. 使用远端存储时，看上传和读回核验进度、本地总占用分类及是否存在手动保留的副本。
4. 检查 AI 的配置版本和生效版本、启用规则来源、模型、资源策略和实际吞吐，做一次真实查询。
5. 对接方检查 v1 的 410 调用并按 v2 改造，不通过重新启用老接口恢复调用。
6. HA 是单独的部署步骤。未确定协调服务、共享依赖和端口时保持关闭，不因程序升级自动开启。
7. HA 先准备协调服务、共享业务库、S3 和各成员本地暂存。按启用的业务准备模型。要求主备共用检索结果时，再准备共享向量服务。

## 当前仍需现场验收的边界

代码接入、依赖检测、模型装载和真实业务验收是不同步骤。某一种 GPU/NPU 的成功不代表所有加速后端、驱动和模型都已实机通过。模型中心未准备或当前授权不支持的能力，不会因页面可见就变为可运行。

HA 允许短暂重连和未归档末段少量损失；S3 本身不复制媒体连接。数据库、协调服务、对象存储、外部向量服务的容灾和备份由各自运维负责。完整配置方法分别以上述指南为准。
