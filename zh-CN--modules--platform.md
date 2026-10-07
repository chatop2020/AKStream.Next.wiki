# 系统管理：节点、配置、任务与权限

系统管理负责让视频业务稳定运行。摄像头接入与播放可以在同一台机器上完成，但管理员仍须分别核对主服务、媒体节点、数据库、存储和终端网络。

| 需要处理的事 | 到哪里 | 完成时核对 |
|---|---|---|
| 确认系统与媒体节点在线 | **系统管理 → 运行状态** | 主服务、NodeAgent、MediaServer 与健康检查一致 |
| 调整运行参数 | **系统管理 → 配置** | 预览差异、确认目标、部署后回读生效值 |
| 查看定时或后台任务 | **系统管理 → 后台任务** | 任务注册、实际执行结果及最近错误分别可见 |
| 创建用户或分配权限 | **用户权限** | 用目标账号重新登录并验证实际可操作范围 |
| 排查告警与日志 | **实时日志、系统管理** | 保存同一时间窗口的应用、节点和媒体日志 |

```mermaid
flowchart TB
    A["用户操作或后台任务"] --> B["AKStream.Next 检查权限与配置"]
    B --> C["MediaServer / 协议设备"]
    B --> D["数据库与持久文件"]
    E["NodeAgent"] --> B
    C --> F["状态、告警与日志"]
    D --> F
```

改配置时先找出要调整的是平台地址、媒体节点参数，还是设备自身参数。平台配置成功不代表摄像机已接受修改；需要结合运行状态或画面读回。某个后台任务显示“已注册”也不代表该轮业务执行成功。

首次上线先按[安全设置](https://github.com/chatop2020/AKStream.Next/wiki/zh-CN--operations--security)、[监控与告警](https://github.com/chatop2020/AKStream.Next/wiki/zh-CN--operations--monitoring)和[备份与升级](https://github.com/chatop2020/AKStream.Next/wiki/zh-CN--operations--backup-upgrade)建立基线。集成程序需要读这些状态时，从[系统和运维 API](https://github.com/chatop2020/AKStream.Next/wiki/zh-CN--development--local-run)进入，不要解析网页文字。
