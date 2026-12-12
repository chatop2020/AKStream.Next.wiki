# 添加摄像机、NVR 或视频地址

所有接入都从顶部的 **接入管理** 开始。第一次只选 RTSP、ONVIF、GB28181 中的一种，让一个通道进入 **资产详情** 并能预览。

![RTSP、ONVIF、GB28181、资源树和对象检查器的编号总览](https://raw.githubusercontent.com/wiki/chatop2020/AKStream.Next/media/docs-media/guides/onboarding-overview.png)

这张编号图来自较早的管理台版本，用于认清入口之间的关系；当前页面的名称和位置以你安装的版本为准。

图中：① 手工添加 RTSP；② 发现 ONVIF 摄像机；③ 等待 GB28181 设备注册；④ 接入后的设备与通道会出现在资源树；⑤ 选中对象后在右侧核对真实映射和状态。

## 先选一种方式

| 现场条件 | 选什么 | 最适合的目标 |
|---|---|---|
| 已知 `rtsp://...` 地址 | RTSP | 最快看到视频，不需要发现和设备控制 |
| 摄像机在同一局域网，需要发现、PTZ 或图像参数 | ONVIF | 管理设备能力和多个 Profile |
| 国标摄像机、NVR 或上下级平台 | GB28181 | 设备主动注册、目录同步和国标点播 |

不确定时看 [ONVIF、GB28181 还是 RTSP](https://github.com/chatop2020/AKStream.Next/wiki/zh-CN--devices--choose-protocol)。

## 接入后资源会经过这些状态

```mermaid
flowchart LR
    A["添加地址 / 发现设备 / 等待注册"] --> B["设备或协议通道出现"]
    B --> C["生成待激活通道"]
    C --> D["确认当前托管服务和策略"]
    D --> E["激活为统一视频通道"]
    E --> F["进入资产详情播放和录像"]
```

**待激活通道**表示平台已经发现视频资源，但尚未完成正式激活及运行策略设置；当前唯一托管媒体服务由平台自动确定。激活后，它才会成为可播放、可录像、可授权的正式通道。

## 三个入口分别怎么用

- **手工 RTSP 通道**：一行粘贴一个地址，使用当前唯一托管媒体服务创建。
- **ONVIF 设备接入**：搜索或填写设备地址，输入 ONVIF 账号，点击 **完成接入并加入资产**。
- **GB28181 设备接入**：把页面显示的 SIP 信息填入设备，等待注册和目录，再激活通道。

详细步骤分别见 [RTSP](https://github.com/chatop2020/AKStream.Next/wiki/zh-CN--devices--rtsp)、[ONVIF](https://github.com/chatop2020/AKStream.Next/wiki/zh-CN--devices--onvif) 和 [GB28181](https://github.com/chatop2020/AKStream.Next/wiki/zh-CN--devices--gb28181)。

## 接入完成标准

- 设备或地址已经通过认证，不只是“保存成功”。
- 至少一个通道出现在 **资产详情**，不再停留在待激活列表。
- 选中通道能启动真实流并在浏览器出现画面。
- 刷新或重启后，设备和通道不会重复创建。
- 没有持续的密码错误、注册超时或目录同步失败。

## 出错怎么办

| 现象 | 下一步 |
|---|---|
| 找不到设备或设备离线 | [设备离线或发现不到](https://github.com/chatop2020/AKStream.Next/wiki/zh-CN--operations--device-offline) |
| 已保存 ONVIF 账号但没有通道 | 读取 Services、Profiles 和 StreamUri，再执行“加入资产” |
| GB28181 已注册但没有通道 | 检查 Catalog 是否返回，设备编码是否匹配 |
| 通道存在但没有画面 | [没有画面或播放失败](https://github.com/chatop2020/AKStream.Next/wiki/zh-CN--operations--no-video) |

## 下一步

通道进入资产后，继续 [接入第一路视频](https://github.com/chatop2020/AKStream.Next/wiki/zh-CN--start--first-value)。需要 PTZ、图像参数或对讲时再看 [控制设备](https://github.com/chatop2020/AKStream.Next/wiki/zh-CN--devices--control)。
