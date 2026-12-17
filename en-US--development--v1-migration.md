# Migrate v1 callers to v2

Legacy AKStreamWeb/Keeper controller paths and `/api/v1` return HTTP 410 `legacy_api_removed`; they do not execute or forward the old operation. Responses include `replacement` and `replacementMethod`. GET `/api/v2/system/legacy-api-coverage` lists all known mappings.

Update authentication, permissions, HTTP methods and request/response schemas. Old AccessKey credentials, raw physical paths and integer database IDs are not interchangeable with v2 identities. Recording actions use authorized file IDs; background operations return commands or tasks. Old `/CutMergeFile` URLs are replaced by indexed taskId-based media/download routes with Range and ticket authorization.

Backup moves use explicit migration jobs. Selecting a storage target never migrates history. S3 profile validation/selection replaces the Keeper backup mount operation; mount local/NFS filesystems with the operating system before configuring managed recording roots. Protocol-session stop workflows now own internal RTP cleanup; callers do not pass raw SIP dialogs between services.

| Legacy path | v2 method | v2 path |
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

## Caller migration sequence

Read GET /api/v2/system/legacy-api-coverage; do not merely replace v1 in a URL. Use a least-privilege API Token, update methods/fields/envelopes and stable channelId/fileId references, then follow asynchronous command/task completion. Keep authorized media URLs, Range and ticket semantics. Handle 401/403/409/410/503, including standby HA rejection, and verify one real end-to-end workflow. Upgrading the platform does not rewrite external Java or other client projects. Use the matching 703-operation public contract/Skill and [recent workflow guide](https://github.com/chatop2020/AKStream.Next/wiki/en-US--start--recent-updates).
