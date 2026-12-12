# 服务、节点与数据的分工

当前每个 AKStream.Next 实例只托管本部署的一个 MediaServer，NodeAgent 负责本成员生命周期。数据库、S3、协调服务和外部向量服务可以独立部署；应用不接入其他机器上的独立 ZLM 来做媒体集群。

```mermaid
flowchart TB
    U["用户浏览器 / 第三方程序"] --> A["AKStream.Next：网页、API、权限、任务"]
    A --> DB["数据库：设备、通道、配置、索引"]
    A --> M["MediaServer：媒体流、协议输出"]
    M --> FS["录像磁盘：实际音视频文件"]
    N["NodeAgent：受控启停与恢复"] --> A
```

| 组件 | 主要工作 | 发生问题时先看什么 |
|---|---|---|
| AKStream.Next | 提供 WebUI/API，管理身份、通道、命令和状态 | `/health`、应用日志、目标 API 结果 |
| NodeAgent | 按平台允许的动作管理主服务生命周期 | Agent 状态、系统服务日志 |
| MediaServer | 收发视频并提供播放出口 | 节点进程、目标流、对应协议端口 |
| 数据库 | 保存业务对象与文件索引 | 连接测试、迁移和查询结果 |
| 录像磁盘 | 保存实际文件 | 挂载、可写、空间与文件路径 |

数据库中有录像索引，不代表主存储中的文件一定仍可读；S3 文件没有本地缓存也不表示已丢失。MediaServer 有在线流，不代表浏览器一定能解码。运维时从用户看到的结果倒推，找到第一处不一致。

普通单机是一套应用及其唯一托管媒体。209–211 的应用主备是在多个这样的独立部署之间接管，同一业务组只有有效主执行。S3 提供共享文件位置，etcd/Consul 协调资格，数据库服务仍由其团队维护；媒体会话允许短暂重连。详细准备见[主备指南](https://github.com/chatop2020/AKStream.Next/wiki/zh-CN--deployment--ha-database-writer)和[端口规划](https://github.com/chatop2020/AKStream.Next/wiki/zh-CN--deployment--ha-network)。

准备部署时先看[安装与首次配置](https://github.com/chatop2020/AKStream.Next/wiki/zh-CN--deployment--home)；上线后按[日常巡检](https://github.com/chatop2020/AKStream.Next/wiki/zh-CN--operations--daily)保存基线。
