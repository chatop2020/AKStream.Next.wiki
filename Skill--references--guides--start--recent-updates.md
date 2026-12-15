# 近期版本配置与使用导航（187–225）

本文按当前 1.0.0.225 的行为组织操作路线。要配置功能，进入下面的使用指南；要查某一版修复了什么，再看 逐版更新说明。早期版本的阶段状态不替代当前指南，尤其不要按 208 的阶段说明配置数据库选主。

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
| 建立图文检索规则、多模型和目标 FPS | 系统管理 → AI 能力配置；[AI 配置操作指南](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--guides--video--ai-configuration) | 保存后检查并应用，查看实际后端/调度/吞吐 |
| 理解 NPU 未满、目标高而实际低、待关联向量 | [算力与运行态](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--guides--video--ai-configuration#目标当前调度实际速率怎样看) | 离线不分配，同模型重叠不重复推理，容量不足不堆旧帧 |
| 文字/图片搜录像与手工补推理 | [智能检索使用](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--guides--video--intelligent-search)、[模型选择](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--guides--video--recording-search-models) | 查询模型空间一致，命中能回放；在线无录像仍推理但不积压 |
| 降低向量进程内存、选择本机或高可用服务 | [向量存储与 HA 选择](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--guides--video--intelligent-search) | 看实际 RSS；迁移读回核验完成后切换；本机不随接管迁移 |
| 将旧 v1 调用迁到 v2 | [v1 迁移清单](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--guides--development--v1-migration)、[第三方接入](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--guides--development--first-integration) | 请求方法、权限、标识及异步终态均正确，旧接口 410 |
| 国标重复播放、目录查询、Agent 版本、用户角色 | 国标设备、日常巡检 | 复用直播不重复开流，目录完成聚合，升级后版本来自运行进程 |
| 裁剪录像、下载、拖动和软删除恢复 | [录像](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--guides--video--recording)、[第三方录像 API](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--guides--development--third-party-recording) | 以 fileId/channelId 调用，Range 正常，软删可按状态恢复 |

## 现有单机升级后的推荐检查顺序

1. 先看版本、Agent、唯一托管 MediaServer 和通道是否正常；保留原 NodeId、媒体 ID、录像引用。
2. 检查录像计划、新封口文件、当前存储目标，以及一段旧录像的播放、下载和删除流程。
3. 使用远端存储时，看上传和读回核验进度、本地总占用分类及是否存在手动保留的副本。
4. 检查 AI 的配置版本和生效版本、启用规则来源、模型、资源策略和实际吞吐，做一次真实查询。
5. 对接方检查 v1 的 410 调用并按 v2 改造，不通过重新启用老接口恢复调用。
6. HA 是单独的部署步骤。未确定协调服务、共享依赖和端口时保持关闭，不因程序升级自动开启。
7. HA 改造前先让数据库、S3、外部向量服务和每成员模型准备就绪，再按 HA 指南离线准备备用。

## 这段时间的变化对照

| 版本 | 对使用方式的影响 |
| --- | --- |
| 187–188 | 一实例一托管 MediaServer；界面不再选择媒体集群或其他执行节点，banner 保留，原标识不改 |
| 189–190 | 参与检索移入 AI 规则；新建、保存、应用分开；旧无效来源需显式重新绑定，不阻塞正常规则 |
| 191 | 接入本地/MinIO/RustFS，先落盘再核验归档；手动迁移、统一文件访问；覆盖的旧 v1 入口禁用 |
| 192–193 | 每规则目标 FPS；明确目标/调度/实际速率；去掉未使用的同类重复策略，保留引用与设置 |
| 194–201 | 全局在线来源动态平衡、多核与吞吐反馈、最新帧和有界缓冲；这些是持续改进，不要求用户重新填写目标 FPS |
| 202 | 修复发行存储组件加载；出现组件加载错误先修程序，不当成存储账号错误 |
| 203 | 周期性能诊断改为 Debug；正常 Info 不再刷屏输出详细性能明细 |
| 204 | 补齐切换与迁移、共享副本和扫描；增加本地录像总预算，远端仍执行原录像计划的容量/保留策略 |
| 205 | 每规则独立模型、多模型并行；实时 Broker 取帧不要求正在录像，无录像不积压待关联索引 |
| 206 | 移除服务设置中重复的图文计算设备；资源归算力策略，默认查询模型不覆盖规则模型 |
| 207 | 提前回收可释放缓存，给分段留工作空间，减少小预算下因安全缓存导致的反复停录 |
| 208 | 历史阶段版本；其中数据库相关主备方向已被 209 的独立协调方案替代，不作为当前部署步骤 |
| 209 | 一主多备、etcd/Consul 仲裁、旧执行器隔离、媒体/录像/AI 恢复与 ready；数据库服务由数据库团队负责 |
| 210 | 修复 GB 重复点播、目录/录像查询分包竞争、角色绑定残留、Agent 运行版本；裁剪可仅用稳定 channelId |
| 211 | HA WebUI：逐字段配置、只读协调检查、角色/就绪、保存待重启及无秘密备用模板 |
| 212–215 | 主备端口与接管检查、轻量本机和共享向量服务、停用 AI 后的后台清理 |
| 216–217 | AI 规则可仅保存或保存并应用，保留未提交编辑并检查服务版本 |
| 218–220 | 首次安装配置主备、对象存储和向量服务，区分录像配额与缓存，历史迁移工具移至末尾 |
| 221 | 快速查找功能、单项和批量分开提交、保留多时间段、独立设置本地和缓存上限 |
| 222 | 取消未使用的信令读取，启动时复核录像状态，改进长连接退出与权限复核 |
| 223–224 | 合成文件时长校验、按原范围重试。224 起录像额度和合成工作盘分开计算。 |
| 225 | 窄屏下资产标签换行，合成任务完整显示错误与重试操作。 |

## 当前仍需现场验收的边界

代码接入、依赖检测、模型装载和真实业务验收是不同步骤。某一种 GPU/NPU 的成功不代表所有加速后端、驱动和模型都已实机通过。模型中心未准备或当前授权不支持的能力，不会因页面可见就变为可运行。

HA 允许短暂重连和未归档末段少量损失；S3 本身不复制媒体连接。数据库、协调服务、对象存储、外部向量服务的容灾和备份由各自运维负责。完整配置方法分别以上述指南为准。
