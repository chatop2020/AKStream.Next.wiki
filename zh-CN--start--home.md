# 第一次使用 AKStream.Next

**[HA 集群图文实操 · 从第一台安装到切换验收](https://github.com/chatop2020/AKStream.Next/wiki/zh-CN--deployment--ha-quickstart)**　按角色查看建组、备用机加入、VIP 配置、演练与交接清单。

**1.0.1.11** · [本版操作导航](https://github.com/chatop2020/AKStream.Next/wiki/zh-CN--start--recent-updates) · [首次安装](https://github.com/chatop2020/AKStream.Next/wiki/zh-CN--deployment--first-run) · [主备与 VIP](https://github.com/chatop2020/AKStream.Next/wiki/zh-CN--deployment--ha-network) · [录像存储](https://github.com/chatop2020/AKStream.Next/wiki/zh-CN--deployment--recording-storage) · [AI 检索](https://github.com/chatop2020/AKStream.Next/wiki/zh-CN--video--intelligent-search) · [对接 Skill](https://github.com/chatop2020/AKStream.Next/wiki/zh-CN--development--ai-skill)

刚拿到安装包时，不用先读完整套文档。按“选对包 → 安装 → 首次配置 → 登录 → 接入一路视频”走完一次，再选择自己需要的模块。

## 先选你现在处在哪一步

| 你现在的情况 | 先看哪一篇 | 做完后能看到什么 |
|---|---|---|
| 还没有安装 | [选择安装方式](https://github.com/chatop2020/AKStream.Next/wiki/zh-CN--deployment--install) | 服务运行，浏览器能打开首次配置页 |
| 已打开首次配置页 | [跟着向导完成首次配置](https://github.com/chatop2020/AKStream.Next/wiki/zh-CN--deployment--first-run) | 能用管理员账号登录控制台 |
| 已经可以登录 | [接入第一路视频](https://github.com/chatop2020/AKStream.Next/wiki/zh-CN--start--first-value) | 资产列表出现通道，页面能播放画面 |
| 已经上线但遇到问题 | [按看到的现象排查](https://github.com/chatop2020/AKStream.Next/wiki/zh-CN--operations--problem-finder) | 知道问题在设备、网络、媒体服务还是浏览器 |
| 要写业务接口 | [API 对接](https://github.com/chatop2020/AKStream.Next/wiki/zh-CN--development--home) | 用业务后端完成一条受权的调用链 |
| 要在 App 或网页内开视频会议 | [RTC SDK 接入](https://github.com/chatop2020/AKStream.Next/wiki/zh-CN--sdk--home) | 两个设备真正互相看到和听到 |

## 第一次使用只走这条路线

```mermaid
flowchart LR
    A["安装程序"] --> B["完成首次配置"]
    B --> C["登录控制台"]
    C --> D["添加一台设备或 RTSP 地址"]
    D --> E["激活一个视频通道"]
    E --> F["打开实时预览"]
    F --> G["录制并回放一段视频"]
```

先让一条路线完整成功，再添加更多设备、录像计划、视频墙、GB28181 级联或 RTC。第一次就同时开启所有模块，会让排错变得困难。

![登录页中用户名、密码和登录按钮的编号位置](https://raw.githubusercontent.com/wiki/chatop2020/AKStream.Next/media/docs-media/guides/login.png)

按图操作：① 填写首次向导创建的管理员用户名；② 填写管理员密码；③ 点击“安全登录”。进入控制台并看到顶部节点状态，才算登录成功。

## 每一步完成后看什么

| 步骤 | 成功时你应看到 | 失败时去哪里 |
|---|---|---|
| 安装 | `status` 显示主服务和 NodeAgent 正常，`/health` 有响应 | [对应系统的安装指南](https://github.com/chatop2020/AKStream.Next/wiki/zh-CN--deployment--install) |
| 首次配置 | 页面提示配置完成，服务重启后出现登录页 | [首次配置常见问题](https://github.com/chatop2020/AKStream.Next/wiki/zh-CN--deployment--first-run) |
| 登录 | 进入 AKStream.Next 控制台，顶部显示节点状态 | [安全与账号检查](https://github.com/chatop2020/AKStream.Next/wiki/zh-CN--operations--security) |
| 接入设备 | **接入管理**里出现设备或待激活通道 | [设备离线或发现不到](https://github.com/chatop2020/AKStream.Next/wiki/zh-CN--operations--device-offline) |
| 实时预览 | **资产详情**中选中通道后出现连续画面 | [没有画面或播放失败](https://github.com/chatop2020/AKStream.Next/wiki/zh-CN--operations--no-video) |
| 录像回放 | **录像中心**能按时间查到文件并播放 | [录像文件找不到](https://github.com/chatop2020/AKStream.Next/wiki/zh-CN--operations--missing-recordings) |

## 只需要先记住三个名字

- **设备**：一台摄像机、NVR 或下级平台。
- **通道**：设备中的一路画面。用户播放和录像时选的是通道。
- **流**：通道此刻正在传输的视频数据。通道可以存在，但设备离线时不会有流。

想看图理解它们的关系，先读[设备、通道和流](https://github.com/chatop2020/AKStream.Next/wiki/zh-CN--start--concepts)，再进[基本原理](https://github.com/chatop2020/AKStream.Next/wiki/zh-CN--principles--home)。

## 下一步

- 第一次安装：进入 [选择安装方式](https://github.com/chatop2020/AKStream.Next/wiki/zh-CN--deployment--install)。
- 已完成安装：进入 [跟着向导完成首次配置](https://github.com/chatop2020/AKStream.Next/wiki/zh-CN--deployment--first-run)。
- 已能登录：直接 [接入第一路视频](https://github.com/chatop2020/AKStream.Next/wiki/zh-CN--start--first-value)。
- 要按具体业务找功能：进入[功能使用](https://github.com/chatop2020/AKStream.Next/wiki/zh-CN--modules--home)。

## 已升级到近期版本

配置主备、远端录像存储或 AI 规则前，先看[近期版本配置与使用导航](https://github.com/chatop2020/AKStream.Next/wiki/zh-CN--start--recent-updates)，再进入对应的逐字段指南。端口与 VIP 的两套部署示例在[主备网络规划](https://github.com/chatop2020/AKStream.Next/wiki/zh-CN--deployment--ha-network)。
