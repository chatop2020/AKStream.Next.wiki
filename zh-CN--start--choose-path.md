# 按你的工作选择文档

不需要按目录从上往下读。先找到与你当前工作最接近的一行，只完成这一条路线。

## 六条常用路线

| 你是谁 | 先完成什么 | 按这个顺序看 |
|---|---|---|
| 第一次安装或现场实施 | 让一台设备在浏览器出画面 | [选择安装方式](https://github.com/chatop2020/AKStream.Next/wiki/zh-CN--deployment--install) → [首次配置](https://github.com/chatop2020/AKStream.Next/wiki/zh-CN--deployment--first-run) → [第一路视频](https://github.com/chatop2020/AKStream.Next/wiki/zh-CN--start--first-value) |
| 刚接触视频系统 | 理解设备、通道、流和录像 | [基本原理](https://github.com/chatop2020/AKStream.Next/wiki/zh-CN--principles--home) → [功能使用](https://github.com/chatop2020/AKStream.Next/wiki/zh-CN--modules--home) |
| 系统管理员或运维 | 让系统安全、可监控、可恢复 | [运行总览与巡检](https://github.com/chatop2020/AKStream.Next/wiki/zh-CN--operations--daily) → [6 项安全设置](https://github.com/chatop2020/AKStream.Next/wiki/zh-CN--operations--security) → [备份与回滚](https://github.com/chatop2020/AKStream.Next/wiki/zh-CN--operations--backup-upgrade) |
| 视频业务使用者 | 看实时画面，查录像，控制设备 | [设备接入](https://github.com/chatop2020/AKStream.Next/wiki/zh-CN--devices--home) → [实时预览](https://github.com/chatop2020/AKStream.Next/wiki/zh-CN--video--live) → [录像与回放](https://github.com/chatop2020/AKStream.Next/wiki/zh-CN--video--recording) |
| API 集成开发者 | 用自己的业务系统调用平台 | [API 对接](https://github.com/chatop2020/AKStream.Next/wiki/zh-CN--development--home) → [五分钟跑通](https://github.com/chatop2020/AKStream.Next/wiki/zh-CN--development--third-party-start) → [按模块查接口](https://github.com/chatop2020/AKStream.Next/wiki/zh-CN--development--api-index) |
| 会议客户端开发者 | 把 RTC 会议接入 Web、Android、iOS 或 UniApp | [RTC SDK 接入](https://github.com/chatop2020/AKStream.Next/wiki/zh-CN--sdk--home) → [业务后端签票](https://github.com/chatop2020/AKStream.Next/wiki/zh-CN--sdk--identity) → [端侧验收](https://github.com/chatop2020/AKStream.Next/wiki/zh-CN--sdk--acceptance) |

## 第一次实施不要同时做这些事

- 不要为同一摄像机同时创建 ONVIF、GB28181 和 RTSP 三套资源。
- 不要在第一路视频还没稳定时就配置录像、视频墙和 RTC。
- 不要把所有端口开放到公网后再研究用途。
- 不要把一次 HTTP 成功当成设备、流或录像已经可用。

## 不知道自己属于哪条路线

先回答三个问题：

1. 你现在最想看到的结果是什么：登录、画面、录像，还是 API 返回数据？
2. 失败时你能操作哪些东西：服务器、摄像机、网络，还是业务代码？
3. 这只是测试，还是准备长期上线？

仍不确定时，直接从 [第一路视频](https://github.com/chatop2020/AKStream.Next/wiki/zh-CN--start--first-value) 开始。它会把安装、设备、通道、流和浏览器连接在一起。
