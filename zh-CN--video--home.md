# 实时预览、录像和回放从哪里开始

先在 **资产详情** 选中一个已经激活的通道。要看当前画面就打开预览；要保存视频就进入 **录像中心**。实时流和录像文件是两件不同的事。

## 选择你要做的事

| 目标 | 页面入口 | 继续阅读 |
|---|---|---|
| 看一路实时画面 | **资产详情 → 选择通道 → 实时预览** | [实时预览与播放协议](https://github.com/chatop2020/AKStream.Next/wiki/zh-CN--video--live) |
| 看通道最近截图或下载图片 | **资产详情 → 通道概览 → 周期截图** | [通道周期截图](https://github.com/chatop2020/AKStream.Next/wiki/zh-CN--video--snapshots) |
| 同时看多路画面 | 顶部 **视频墙** | [独立视频墙与节目编排](https://github.com/chatop2020/AKStream.Next/wiki/zh-CN--video--display-wall) |
| 手工录一段或设置自动录像 | 顶部 **录像中心** | [配置手工录像与自动录像计划](https://github.com/chatop2020/AKStream.Next/wiki/zh-CN--video--recording) |
| 查找、播放、下载或裁剪文件 | **录像中心 → 文件** | [检索、回放、下载与裁剪](https://github.com/chatop2020/AKStream.Next/wiki/zh-CN--video--playback) |
| 按画面内容找录像时刻 | **录像中心 → 图文搜视频** | [录像智能检索](https://github.com/chatop2020/AKStream.Next/wiki/zh-CN--video--intelligent-search) |
| 使用浏览器会议或低延迟发布订阅 | 顶部 **RTC** | [浏览器 RTC](https://github.com/chatop2020/AKStream.Next/wiki/zh-CN--video--rtc) |

## 实时流和录像文件的关系

```mermaid
flowchart LR
    C["视频通道"] --> S["当前在线流"]
    S --> L["实时预览"]
    S --> R["录像会话"]
    R --> F["磁盘录像文件"]
    F --> I["数据库索引"]
    I --> P["检索和回放"]
```

有流不代表正在录像；录像会话成功也不代表文件已经能检索。出现问题时，从图中第一处断开的步骤开始检查。

## 第一次验证的正确顺序

1. 先让一个通道在浏览器稳定播放 5 分钟。
2. 开始一次手工录像，并等待超过一个分片周期。
3. 停止录像，等会话结束。
4. 在 **录像中心**按通道和时间查找文件。
5. 播放或下载文件，确认内容和时长。
6. 手工流程成功后，再创建自动录像计划。

## 播放协议怎么选

- **HLS**：兼容性最好，延迟通常较高，适合先确认“能不能播”。
- **HTTP-FLV**：桌面浏览器延迟较低，适合日常监看。
- **WebRTC/WHEP**：延迟最低，但需要 HTTPS、ICE，公网可能还需要 TURN。
- **RTSP**：适合 VLC、NVR 和 SDK；浏览器不能直接播放。

不要只看协议名称决定。先确认用户网络、浏览器和代理真正支持，再优化延迟。

## 成功标准

- 通道实时预览连续播放，没有持续重连。
- 关闭页面后，按需流和观看者按策略释放。
- 手工录像能产生可播放文件，并在录像中心查到。
- 自动录像计划能在明确时间窗口开始和停止。
- 普通用户不能播放或下载没有权限的通道和文件。

## 出错怎么办

- 有通道但没有画面：进入 [没有画面或播放失败](https://github.com/chatop2020/AKStream.Next/wiki/zh-CN--operations--no-video)。
- 录像显示成功但找不到文件：进入 [录像文件找不到](https://github.com/chatop2020/AKStream.Next/wiki/zh-CN--operations--missing-recordings)。
- WebRTC 连接失败：进入 [RTC 或浏览器连接失败](https://github.com/chatop2020/AKStream.Next/wiki/zh-CN--operations--rtc-failure)。

- [三款图文检索模型的效果、性能与硬件选型](https://github.com/chatop2020/AKStream.Next/wiki/zh-CN--video--recording-search-models)

## AI 与录像存储配置

先按[AI 配置操作指南](https://github.com/chatop2020/AKStream.Next/wiki/zh-CN--video--ai-configuration)建立规则、选择模型和算力，再用[图文搜视频](https://github.com/chatop2020/AKStream.Next/wiki/zh-CN--video--intelligent-search)验证查询。录像目标、缓存与迁移见[存储指南](https://github.com/chatop2020/AKStream.Next/wiki/zh-CN--deployment--recording-storage)；实时推理和是否正在录像分开管理。
