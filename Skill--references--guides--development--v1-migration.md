# 从 v1 迁移到 v2

旧 AKStreamWeb、Keeper 控制器地址和 `/api/v1` 已禁用，返回 HTTP 410 `legacy_api_removed`，不会兼容执行或自动转发。响应包含 `replacement`、`replacementMethod` 与迁移说明；也可通过 `GET /api/v2/system/legacy-api-coverage` 读取清单。

必须按 v2 权限、请求方法、字段和响应模型改造。旧 AccessKey、物理路径或整数数据库 ID 不能直接套用：录像操作使用授权 fileId，后台操作通常返回异步命令或任务。旧 `/CutMergeFile` 地址改为基于 taskId 的 v2 media/download 入口，保持 Range 和票据鉴权。

备份文件移动改为显式录像迁移，目标选择不触发历史迁移。Keeper 的系统挂载入口由存储目标连接验证和选择替代；本地/NFS 等系统盘先由操作系统挂载，再配置受管录像根目录。内部 RTP 停流接力已并入协议会话状态流程，第三方无需也不能传递原始 SIP dialog。

| 旧地址 | v2 方法 | v2 地址 |
| --- | --- | --- |
| `/AKStreamKeeper/AddFFmpegTemplate` | POST | `/api/v2/node/ffmpeg-templates` |
| `/AKStreamKeeper/CheckMediaServerRunning` | GET | `/api/v2/node/zlm/process` |
| `/AKStreamKeeper/CleanUpEmptyDir` | POST | `/api/v2/recording/disk/cleanup-empty-directories` |
| `/AKStreamKeeper/DeleteFile` | POST | `/api/v2/recording/files/delete` |
| `/AKStreamKeeper/DeleteFileList` | POST | `/api/v2/recording/files/delete` |
| `/AKStreamKeeper/DelFFmpegTemplate` | DELETE | `/api/v2/node/ffmpeg-templates/{templateName}` |
| `/AKStreamKeeper/FileExists` | GET | `/api/v2/recording/files/{fileId}/availability` |
| `/AKStreamKeeper/GetFFmpegTemplateList` | GET | `/api/v2/node/ffmpeg-templates` |
| `/AKStreamKeeper/GetVersion` | GET | `/api/v2/system/version` |
| `/AKStreamKeeper/GuessAnRtpPort` | POST | `/api/v2/node/rtp/leases` |
| `/AKStreamKeeper/GuessAnRtpPortForSender` | POST | `/api/v2/node/rtp/leases` |
| `/AKStreamKeeper/KeeperHealth` | GET | `/api/v2/system/readiness` |
| `/AKStreamKeeper/ModifyFFmpegTemplate` | PUT | `/api/v2/node/ffmpeg-templates/{templateName}` |
| `/AKStreamKeeper/ReleaseRtpPort` | POST | `/api/v2/node/rtp/ports/{port}/release` |
| `/AKStreamKeeper/ReleaseRtpPortForSender` | POST | `/api/v2/node/rtp/ports/{port}/release` |
| `/AKStreamKeeper/ReloadMediaServer` | POST | `/api/v2/node/zlm/process/reload` |
| `/AKStreamKeeper/RestartMediaServer` | POST | `/api/v2/node/zlm/process/restart` |
| `/AKStreamKeeper/ShutdownMediaServer` | POST | `/api/v2/node/zlm/process/stop` |
| `/AKStreamKeeper/StartMediaServer` | POST | `/api/v2/node/zlm/process/start` |
| `/ApiService/AddFFmpegTemplate` | POST | `/api/v2/node/ffmpeg-templates` |
| `/ApiService/CheckDiskWriteable` | POST | `/api/v2/recording/disk/probe-root` |
| `/ApiService/CheckMediaServerRunning` | GET | `/api/v2/node/zlm/process` |
| `/ApiService/CleanUpEmptyDir` | POST | `/api/v2/recording/disk/cleanup-empty-directories` |
| `/ApiService/CompleteRtpPortStop` | POST | `/api/v2/gb28181/live/stop` |
| `/ApiService/DeleteFile` | POST | `/api/v2/recording/files/delete` |
| `/ApiService/DeleteFileList` | POST | `/api/v2/recording/files/delete` |
| `/ApiService/DelFFmpegTemplate` | DELETE | `/api/v2/node/ffmpeg-templates/{templateName}` |
| `/ApiService/FileExists` | GET | `/api/v2/recording/files/{fileId}/availability` |
| `/ApiService/GetAKStreamKeeperVersion` | GET | `/api/v2/system/version` |
| `/ApiService/GetFFmpegTemplateList` | GET | `/api/v2/node/ffmpeg-templates` |
| `/ApiService/GetLoggerLevel` | GET | `/api/v2/logging/level` |
| `/ApiService/GetPendingRtpPortStops` | GET | `/api/v2/protocols/sessions` |
| `/ApiService/GetRtpPortInfoList` | GET | `/api/v2/node/rtp/leases` |
| `/ApiService/GuessAnRtpPort` | POST | `/api/v2/node/rtp/leases` |
| `/ApiService/GuessAnRtpPortForSender` | POST | `/api/v2/node/rtp/leases` |
| `/ApiService/HoldRtpPortStop` | POST | `/api/v2/gb28181/live/stop` |
| `/ApiService/ModifyFFmpegTemplate` | PUT | `/api/v2/node/ffmpeg-templates/{templateName}` |
| `/ApiService/MountBackStorage` | PUT | `/api/v2/recording/storage/selection` |
| `/ApiService/MoveFile2BackStorage` | POST | `/api/v2/recording/storage/migrations` |
| `/ApiService/MoveFileList2BackStorage` | POST | `/api/v2/recording/storage/migrations` |
| `/ApiService/ReleaseRtpPort` | POST | `/api/v2/node/rtp/ports/{port}/release` |
| `/ApiService/ReleaseRtpPortForSender` | POST | `/api/v2/node/rtp/ports/{port}/release` |
| `/ApiService/ReloadMediaServer` | POST | `/api/v2/node/zlm/process/reload` |
| `/ApiService/RestartMediaServer` | POST | `/api/v2/node/zlm/process/restart` |
| `/ApiService/ShutdownMediaServer` | POST | `/api/v2/node/zlm/process/stop` |
| `/ApiService/StartMediaServer` | POST | `/api/v2/node/zlm/process/start` |
| `/ApiService/WebApiHealth` | GET | `/api/v2/system/readiness` |
| `/CutMergeService/AddCutOrMergeTask` | POST | `/api/v2/recording/cut-merge/tasks` |
| `/CutMergeService/GetBacklogTaskList` | GET | `/api/v2/recording/cut-merge/backlog` |
| `/CutMergeService/GetMergeTaskStatus` | GET | `/api/v2/recording/cut-merge/tasks/{taskId}/status` |
| `/MediaServer/ActiveVideoChannel` | POST | `/api/v2/channels/{channelId}/activate` |
| `/MediaServer/AddFFmpegStreamProxy` | POST | `/api/v2/streams/start-proxy` |
| `/MediaServer/AddRtspAuthData` | POST | `/api/v2/security/rtsp-auth` |
| `/MediaServer/AddStreamProxy` | POST | `/api/v2/streams/start-proxy` |
| `/MediaServer/AddVideoChannel` | POST | `/api/v2/channels` |
| `/MediaServer/CutOrMergeVideoFile` | POST | `/api/v2/recording/cut-merge/tasks` |
| `/MediaServer/DeleteRecordFile` | POST | `/api/v2/recording/files/delete` |
| `/MediaServer/DeleteRecordFileList` | POST | `/api/v2/recording/files/delete` |
| `/MediaServer/DeleteRtspAuthData` | DELETE | `/api/v2/security/rtsp-auth` |
| `/MediaServer/DeleteVideoChannel` | DELETE | `/api/v2/channels/{channelId}` |
| `/MediaServer/GetBacklogTaskList` | GET | `/api/v2/recording/cut-merge/backlog` |
| `/MediaServer/GetMediaServerByMediaServerId` | GET | `/api/v2/media-servers` |
| `/MediaServer/GetMediaServerList` | GET | `/api/v2/media-servers` |
| `/MediaServer/GetMergeTaskStatus` | GET | `/api/v2/recording/cut-merge/tasks/{taskId}/status` |
| `/MediaServer/GetOnlineStreamInfoList` | GET | `/api/v2/streams/sessions?pageSize=200&state=Online` |
| `/MediaServer/GetRecordFileList` | GET | `/api/v2/recording/files?pageSize=200` |
| `/MediaServer/GetRtspAuthData` | GET | `/api/v2/security/rtsp-auth` |
| `/MediaServer/GetStreamSnap` | GET | `/api/v2/channels/{channelId}/snapshots` |
| `/MediaServer/GetVideoChannelList` | GET | `/api/v2/channels?pageSize=200` |
| `/MediaServer/GetWaitForActiveVideoChannelList` | GET | `/api/v2/channels/pending-activation?pageSize=200` |
| `/MediaServer/ListRtpServer` | GET | `/api/v2/zlm/nodes/{nodeId}/rtp-servers` |
| `/MediaServer/MediaServerOpenRtpPort` | POST | `/api/v2/zlm/nodes/{nodeId}/rtp-servers` |
| `/MediaServer/ModifyVideoChannel` | PUT | `/api/v2/channels/{channelId}` |
| `/MediaServer/RestoreSoftDeleteRecordFile` | POST | `/api/v2/recording/files/restore` |
| `/MediaServer/SoftDeleteRecordFile` | POST | `/api/v2/recording/files/soft-delete` |
| `/MediaServer/SoftDeleteRecordFileList` | POST | `/api/v2/recording/files/soft-delete` |
| `/MediaServer/StartRecord` | POST | `/api/v2/recording/start` |
| `/MediaServer/StopRecord` | POST | `/api/v2/recording/stop` |
| `/MediaServer/StreamLive` | POST | `/api/v2/channels/{channelId}/start` |
| `/MediaServer/StreamStop` | POST | `/api/v2/streams/stop-proxy` |
| `/MediaServer/WebHook/MediaServerKeepAlive` | POST | `/api/v2/zlm/webhooks/on_server_keepalive` |
| `/MediaServer/WebHook/OnFlowReport` | POST | `/api/v2/zlm/webhooks/on_flow_report` |
| `/MediaServer/WebHook/OnPlay` | POST | `/api/v2/zlm/webhooks/on_play` |
| `/MediaServer/WebHook/OnPublish` | POST | `/api/v2/zlm/webhooks/on_publish` |
| `/MediaServer/WebHook/OnRecordMp4` | POST | `/api/v2/zlm/webhooks/on_record_mp4` |
| `/MediaServer/WebHook/OnRecordTs` | POST | `/api/v2/zlm/webhooks/on_record_ts` |
| `/MediaServer/WebHook/OnRtspAuth` | POST | `/api/v2/zlm/webhooks/on_rtsp_auth` |
| `/MediaServer/WebHook/OnRtspRealm` | POST | `/api/v2/zlm/webhooks/on_rtsp_realm` |
| `/MediaServer/WebHook/OnStreamChanged` | POST | `/api/v2/zlm/webhooks/on_stream_changed` |
| `/MediaServer/WebHook/OnStreamNoneReader` | POST | `/api/v2/zlm/webhooks/on_stream_none_reader` |
| `/RecordPlan/CreateRecordPlan` | POST | `/api/v2/recording/plans` |
| `/RecordPlan/DeleteRecordPlanByName` | DELETE | `/api/v2/recording/plans/{planId}` |
| `/RecordPlan/GetRecordPlanList` | GET | `/api/v2/recording/plans` |
| `/RecordPlan/OnOrOffRecordPlanByName` | POST | `/api/v2/recording/plans/{planId}/enabled` |
| `/RecordPlan/SetRecordPlanByName` | PUT | `/api/v2/recording/plans/{planId}` |
| `/SipClient/GetShareChannelList` | GET | `/api/v2/channels?pageSize=200&isShareChannel=true` |
| `/SipClient/GuessAnRtpPortForSender` | POST | `/api/v2/node/rtp/leases` |
| `/SipClient/ReleaseRtpPortForSender` | POST | `/api/v2/node/rtp/ports/{port}/release` |
| `/SipClient/ShareChannelSumCount` | GET | `/api/v2/channels?pageSize=200&isShareChannel=true` |
| `/SipGate/GetHistroyRecordFileList` | POST | `/api/v2/gb28181/records/query` |
| `/SipGate/GetHistroyRecordFileStatus` | GET | `/api/v2/gb28181/records/query/{taskId}` |
| `/SipGate/GetSipChannelById` | GET | `/api/v2/protocols/{protocol}/devices/{deviceId}/channels` |
| `/SipGate/GetSipDeviceList` | GET | `/api/v2/protocols/devices?pageSize=200&protocol=GB28181` |
| `/SipGate/GetSipDeviceListByDeviceId` | GET | `/api/v2/protocols/{protocol}/devices/{deviceId}` |
| `/SipGate/HistroyStopVideo` | POST | `/api/v2/gb28181/playback/stop` |
| `/SipGate/HistroyVideo` | POST | `/api/v2/gb28181/playback/invite` |
| `/SipGate/HistroyVideoPosition` | POST | `/api/v2/gb28181/playback/seek` |
| `/SipGate/IsLiveVideo` | GET | `/api/v2/gb28181/live/{deviceId}/{channelId}` |
| `/SipGate/LiveVideo` | POST | `/api/v2/gb28181/live/invite` |
| `/SipGate/PtzCtrl` | POST | `/api/v2/channels/{channelId}/ptz` |
| `/SipGate/StopLiveVideo` | POST | `/api/v2/gb28181/live/stop` |
| `/SystemApi/GetDeptartmentInfoList` | GET | `/api/v2/channels/departments` |
| `/SystemApi/GetLoggerLevel` | GET | `/api/v2/logging/level` |
| `/SystemApi/GetSystemPerformanceInfo` | GET | `/api/v2/cluster/monitoring/local-runtime` |
| `/SystemApi/GetVersion` | GET | `/api/v2/system/version` |
| `/SystemApi/GetVersions` | GET | `/api/v2/system/version` |

## 按这条顺序迁移调用方

1. 用 GET /api/v2/system/legacy-api-coverage 或下表找到真实 v2 方法与地址；不要只把 URL 中的 v1 改成 v2。
2. 使用平台提供的最小权限 API Token；已有管理员网页 Cookie、旧 AccessKey、内部 MediaServer secret 不能互相替代。
3. 按同版 OpenAPI/Postman 改请求字段与响应解析：通道用 channelId，文件用 fileId，异步动作用返回的 command/task 标识跟踪终态。
4. 回放和下载使用平台授权地址并保留 Range/短时票据语义；不直接访问服务器路径或拼接 S3 密钥 URL。
5. 处理 401/403、409、410 和 503，确认幂等重试及权限边界。HA 备用的 503 是未取得主业务资格，不应靠重启旧 v1 入口绕过。
6. 验证一条真实业务链和对应最终结果，再逐步替换调用方；平台升级不会修改外部 Java/其他项目的客户端代码。

操作说明和覆盖 689 个公开操作的同版契约/Skill 配合使用；近期配置路线见[更新导航](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--guides--start--recent-updates)。
