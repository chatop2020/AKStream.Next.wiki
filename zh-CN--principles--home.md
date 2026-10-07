# 先理解 AKStream.Next 怎样工作

看懂 AKStream.Next，只需先分清四件事：**设备在哪里、哪一路是通道、视频是否正在传、谁有权观看**。安装和第一次接入可以先照步骤做；要添加更多设备、部署多台服务器或编写程序时，再回来读这一组原理。

```mermaid
flowchart LR
    D["摄像机 / NVR / 国标平台"] --> C["AKStream.Next 管理设备与通道"]
    C --> M["MediaServer 收发音视频"]
    M --> P["浏览器 / App 播放"]
    C --> R["录像任务与文件索引"]
    C --> A["身份、权限与短时票据"]
    A --> P
```

AKStream.Next 负责身份、通道、任务和 API；MediaServer 负责媒体连接与协议输出；NodeAgent 管理指定服务的生命周期；数据库保存配置、状态和索引。它们各自正常，用户仍可能因为设备离线或网络不可达而看不到画面。

## 按你遇到的问题阅读

| 你想弄明白什么 | 从哪篇开始 |
|---|---|
| 有设备却没画面，“通道”和“流”差在哪 | [设备、通道、流和媒体节点](https://github.com/chatop2020/AKStream.Next/wiki/zh-CN--principles--objects) |
| 浏览器点播放后，视频走过哪些组件 | [一次播放和录像的路径](https://github.com/chatop2020/AKStream.Next/wiki/zh-CN--principles--media-flow) |
| 单机与多节点怎么分工，故障时查哪一层 | [服务、节点与数据的分工](https://github.com/chatop2020/AKStream.Next/wiki/zh-CN--principles--architecture) |
| 用户账号、API Token、播放票据为什么不能互换 | [身份、权限与短时票据](https://github.com/chatop2020/AKStream.Next/wiki/zh-CN--principles--identity) |
| 截图、直播、普通录像、会议录制有什么区别 | [不同视频产物与保存边界](https://github.com/chatop2020/AKStream.Next/wiki/zh-CN--principles--recording) |

这组文章解释因果关系，不要求先记下所有接口或配置字段。已经可以登录的读者可接着按任务看[功能使用](https://github.com/chatop2020/AKStream.Next/wiki/zh-CN--modules--home)；程序员可进入[API 对接](https://github.com/chatop2020/AKStream.Next/wiki/zh-CN--development--home)或[RTC SDK 接入](https://github.com/chatop2020/AKStream.Next/wiki/zh-CN--sdk--home)。
