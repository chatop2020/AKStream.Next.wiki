# 直播、截图、普通录像与会议回放

四种内容都来自视频，但用途和保存方式不同。选错入口会出现“能看直播却找不到录像”或“截图是一张旧图却以为视频卡住”。

| 内容 | 解决的问题 | 生成条件 | 从哪里看 |
|---|---|---|---|
| 实时流 | 此刻发生什么 | 设备推流或媒体节点拉流成功 | 通道的**实时**页 |
| 周期截图 | 不打开播放器时看最近画面 | 已启用截图、通道在线且到达周期 | [通道周期截图](https://github.com/chatop2020/AKStream.Next/wiki/zh-CN--video--snapshots) |
| 普通录像 | 保存某通道一段连续视频 | 录像计划或人工录像任务运行并落盘 | **录像中心** |
| 会议录制 | 回看成员、屏幕和会议事件 | 房间允许录制且主持人或授权 API 启动 | **会议回放**，依录制任务查询 |

```mermaid
flowchart LR
    S["在线媒体流"] --> Live["实时预览"]
    S --> Shot["周期 JPEG"]
    S --> File["通道录像文件"]
    Meeting["会议：多位成员与协作事件"] --> Archive["成员轨道 + 事件时间线"]
    Archive --> Export["按需整场视频导出"]
```

周期截图最多保留设定数量，循环覆盖；离线只保留最后几张。普通录像按文件与索引管理，停录后仍要等文件封口和索引。会议录制还有成员身份、聊天、白板、举手和主持变化；交互回放与按需生成的整场 MP4 是两种观看方式。持续会议录制和档案 API 已包含在 1.0.0.187，本地旧服务或旧手机包仍须按实际安装版本判断。

先学[录像如何生成](https://github.com/chatop2020/AKStream.Next/wiki/zh-CN--video--recording)和[怎样回放](https://github.com/chatop2020/AKStream.Next/wiki/zh-CN--video--playback)；要在应用中展示会议回放，再看[RTC SDK 录制与回放](https://github.com/chatop2020/AKStream.Next/wiki/zh-CN--sdk--recording)。
