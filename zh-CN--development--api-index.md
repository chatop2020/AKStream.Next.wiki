# 按模块查 API：需要时再进接口目录

这页是查找入口，不是入门教程。先按[API 对接路线](https://github.com/chatop2020/AKStream.Next/wiki/zh-CN--development--home)跑通一个用户动作；写到具体接口时，再进入相应目录并使用**已部署服务同版本**的 OpenAPI 核对参数、响应、权限和状态码。

| 想找的接口 | 先看业务路径 | 具体接口目录 |
|---|---|---|
| 登录、API Token、用户与授权 | [认证与错误](https://github.com/chatop2020/AKStream.Next/wiki/zh-CN--development--api-security) | [账号与权限](https://github.com/chatop2020/AKStream.Next/wiki/zh-CN--development--repository) |
| 主服务、节点、配置、任务与日志 | [系统管理](https://github.com/chatop2020/AKStream.Next/wiki/zh-CN--modules--platform) | [系统与节点](https://github.com/chatop2020/AKStream.Next/wiki/zh-CN--development--local-run) |
| 设备、通道、在线流与控制 | [接入设备](https://github.com/chatop2020/AKStream.Next/wiki/zh-CN--devices--home) | [统一资源](https://github.com/chatop2020/AKStream.Next/wiki/zh-CN--development--webui) |
| GB28181 注册、目录和点播 | [国标接入](https://github.com/chatop2020/AKStream.Next/wiki/zh-CN--devices--gb28181) | [国标接口](https://github.com/chatop2020/AKStream.Next/wiki/zh-CN--development--add-module) |
| ONVIF 发现、Profile、PTZ | [ONVIF 接入](https://github.com/chatop2020/AKStream.Next/wiki/zh-CN--devices--onvif) | [ONVIF 接口](https://github.com/chatop2020/AKStream.Next/wiki/zh-CN--development--testing-release) |
| 录像计划、文件、裁剪与磁盘 | [录像操作](https://github.com/chatop2020/AKStream.Next/wiki/zh-CN--video--recording) | [录像接口](https://github.com/chatop2020/AKStream.Next/wiki/zh-CN--development--database) |
| 会中控制、WHIP/WHEP 和协作 | [会议操作](https://github.com/chatop2020/AKStream.Next/wiki/zh-CN--video--rtc) | [RTC 入会/媒体/主持接口](https://github.com/chatop2020/AKStream.Next/wiki/zh-CN--development--api-rtc) |
| 持续录制、档案票据和回放 | [录制与回放](https://github.com/chatop2020/AKStream.Next/wiki/zh-CN--sdk--recording) | [RTC 档案接口](https://github.com/chatop2020/AKStream.Next/wiki/zh-CN--development--api-rtc-archive) |
| 只给第三方业务后端的入口 | [五分钟跑通](https://github.com/chatop2020/AKStream.Next/wiki/zh-CN--development--third-party-start) | [27 个第三方接口的字段和错误](https://github.com/chatop2020/AKStream.Next/wiki/zh-CN--development--api-third-party-contract) |

当前随版第三方 Skill 提供 1.0.0.195 的公开契约，共 707 个公开操作，覆盖完整业务及管理 API；精确字段和权限请读取同版资产并核对部署版本。RTC SDK 函数以同批交付类型和源码为准。
