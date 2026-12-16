# 按现象定位问题

从最接近用户的现象进入。先确认影响范围，再沿依赖链找到第一处不一致。

```mermaid
flowchart LR
    A[用户看到什么] --> B{全部还是局部?}
    B --> C[锁定设备 / 节点 / 协议 / 网络]
    C --> D[从页面向后逐层核对]
    D --> E[第一处没有证据的层]
    E --> F[修复并回到用户路径验证]
```

## 快速入口

| 现象 | 先确认 | 进入 |
|---|---|---|
| 主节点却显示业务未就绪，或 VIP 能打开但登录报 503 | 各成员直连 `/api/v2/ha/ready` 的状态码与 `reasonCode` | [HA 就绪排障](https://github.com/chatop2020/AKStream.Next/wiki/zh-CN--operations--ha-readiness) |
| 业务已就绪但检索报 `feature_not_licensed` | 运行版本和当前成员的授权模块 | [授权核对](https://github.com/chatop2020/AKStream.Next/wiki/zh-CN--licensing--offline) |
| 运维已装 pgvector，向导仍提示安装 | 当前连接的库名、扩展状态和目标 Schema | [pgvector 只读检查](https://github.com/chatop2020/AKStream.Next/wiki/zh-CN--deployment--pgvector) |
| 同名组或实例 ID 无法继续 | 原组要保留还是退役，旧成员租约是否仍有效 | [第 2 步选择部署方式](https://github.com/chatop2020/AKStream.Next/wiki/zh-CN--deployment--first-run) |
| 时间轴有缺口或合成时长偏短 | 缺口两侧的源文件、录制状态、磁盘和计划 | [回放与合成](https://github.com/chatop2020/AKStream.Next/wiki/zh-CN--video--playback) |
| 页面打不开或登录失败 | DNS、HTTPS、服务 health、账号状态 | 本页“平台不可访问” |
| 设备离线、ONVIF 发现不到、GB 注册失败 | 网络方向、时间、凭据、SIP/发现日志 | [设备离线](https://github.com/chatop2020/AKStream.Next/wiki/zh-CN--operations--device-offline) |
| API 成功但没有画面 | MediaServer 是否有对应流 | [没有画面](https://github.com/chatop2020/AKStream.Next/wiki/zh-CN--operations--no-video) |
| 流能播但录像列表为空 | 会话、磁盘文件、索引哪层断开 | [录像缺失](https://github.com/chatop2020/AKStream.Next/wiki/zh-CN--operations--missing-recordings) |
| RTC 只在内网成功 | ICE candidate、TURN、防火墙 | [RTC 失败](https://github.com/chatop2020/AKStream.Next/wiki/zh-CN--operations--rtc-failure) |
| health 正常但业务不可用 | readiness、数据库、MediaServer、后台任务 | 本页“健康不等于业务可用” |
| 配置保存后不生效 | 生效版本、待重启、运行时回读 | 本页“配置不生效” |
| Agent 在线但主服务离线 | 宿主守护、Agent 职责、最近操作 | 本页“进程恢复” |
| 升级后异常 | 版本、Schema、配置迁移与回滚点 | [备份与升级](https://github.com/chatop2020/AKStream.Next/wiki/zh-CN--operations--backup-upgrade) |

## 平台不可访问

按顺序检查：

1. 域名是否解析到预期入口。
2. 443/5800 从用户网是否可达。
3. TLS 证书、链、域名与有效期。
4. Nginx/反向代理的上游和 WebSocket 配置。
5. AKStream.Next 宿主服务、进程与 `/health`。
6. 如果 health 成功，检查登录接口、数据库与账号状态。

在服务器本机可访问而用户网不可访问，优先排 DNS、防火墙、代理和路由，不要重建数据库。

## 健康不等于业务可用

liveness 只说明进程能响应。readiness 才会综合依赖项，但它也不能替代真实用户路径。按失败业务检查数据库、MediaServer、协议模块、录像根、授权额度和第三方服务。

## 配置不生效

1. 确认修改的是当前节点和环境。
2. 查看配置发布结果与有效版本。
3. 判断字段是热更新还是需要重启。
4. 检查待重启/配置漂移状态。
5. 从运行时状态回读最终值。
6. 查看应用或 NodeAgent 的应用失败原因。

直接修改磁盘 JSON 可能被已运行进程忽略，也可能在下一次平台保存时覆盖。

## 进程恢复

NodeAgent 在线不表示主服务一定在线。Linux 主服务使用 `Restart=no`，由 NodeAgent 独立保存期望状态并通过固定 systemd Provider 恢复；先检查 Agent 的期望状态、实际状态、恢复尝试和退避原因。其他平台以当前发布清单声明的唯一恢复所有者为准。

检查宿主服务定义、失败计数、启动账号、工作目录、端口占用和最近退出码。保存崩溃日志后再重启。

## 收集支持信息

最小故障包包括：

- 产品和组件版本、OS/架构、部署拓扑；
- 故障时间窗和时区；
- 受影响设备/通道/节点稳定 ID；
- 精确复现步骤、预期与实际；
- TraceId、命令/任务 ID、Call-ID 或流标识；
- 同一时间窗脱敏日志；
- 最近变更；
- 已做检查和每一步结果。

不要提交密码、Token、MediaServer secret、完整授权码、私钥或 Cookie。
