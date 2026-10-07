# 功能使用：按要做的事选模块

完成[安装与首次配置](https://github.com/chatop2020/AKStream.Next/wiki/zh-CN--deployment--home)并能登录后，从这里找你想做的事。每个功能页先告诉你去哪点、成功时看到什么，再说明权限和故障去向；需要写程序时跳到[API 对接](https://github.com/chatop2020/AKStream.Next/wiki/zh-CN--development--home)。

```mermaid
flowchart LR
    A["接入设备或地址"] --> B["形成视频通道"]
    B --> C["看实时画面 / 视频墙"]
    C --> D["截图或录像"]
    D --> E["检索与回放"]
    B --> F["视频会议：人员与媒体"]
    G["系统管理：用户、节点、配置"] --> A
    G --> C
    G --> F
```

| 你要完成的工作 | 功能入口 | 读这组文档 |
|---|---|---|
| 添加 ONVIF、GB28181、RTSP 摄像机或 NVR | **接入管理** | [设备与通道](https://github.com/chatop2020/AKStream.Next/wiki/zh-CN--devices--home) |
| 预览、多画面、截图、录像和回放 | **资产详情、视频墙、录像中心** | [观看与录像](https://github.com/chatop2020/AKStream.Next/wiki/zh-CN--video--home) |
| 开会、管理成员、共享屏幕、聊天和白板 | **RTC**（开发分支显示“视频会议”） | [视频会议操作](https://github.com/chatop2020/AKStream.Next/wiki/zh-CN--video--rtc) |
| 管理节点、权限、配置、任务和告警 | **系统管理、用户权限** | [系统与管理功能](https://github.com/chatop2020/AKStream.Next/wiki/zh-CN--modules--platform) |
| 查看故障、备份、升级和恢复 | **系统管理** | [运维与排障](https://github.com/chatop2020/AKStream.Next/wiki/zh-CN--operations--home) |

如果还分不清设备、通道和在线流，先花两分钟读[基本原理](https://github.com/chatop2020/AKStream.Next/wiki/zh-CN--principles--home)。录像和会议录制是不同的业务入口，不会因为点击直播就自动生成录像。
