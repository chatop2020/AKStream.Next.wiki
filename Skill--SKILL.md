---
name: akstream-next-integration
description: 对接 AKStream.Next 1.0.1.11 的公开 API、WebUI 和 RTC SDK。适用于首次安装、HA、通道与设备接入、直播与录像、MinIO/RustFS、AI 检索、向量服务、Webhook、视频会议及 Web、Android、iOS、UniApp、微信小程序的开发与故障排查。
---

# AKStream.Next 第三方对接与二次开发

先确定调用方、目标版本、要完成的动作和验收条件。使用交付的 WebUI、RTC SDK、Demo 和公开协议扩展业务。服务端按运行制品接入，不直接写平台库。只处理公开调用、权限和客户端集成，避免推断内部实现或授权机制。

部署或排障前先区分安装环境和已运行实例。创建新组、加入已有组和清理停用组是三个独立选择。默认保留现有组和业务数据。清理旧组与清空数据库需要各自的明确确认。禁止根据检测结果、登录失败、超时或用户重装意图自动执行删除。

当前 192 支持[加密加入包与维护](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--guides--deployment--ha-database-writer)。主备都要使用包含这些入口的构建。只有当前主节点的超级管理员会话能导出加入包和切换成员维护状态。使用安装码在备用端导入。不要把加入包、传输口令、临时凭据或原密钥粘贴给 AI。

## 开始前核对版本和身份

1. 读取 [契约清单](https://raw.githubusercontent.com/wiki/chatop2020/AKStream.Next/data/SKILL/akstream-next-integration/references/contract.json)，核对 `productVersion`、`operationCount` 和 `openapiSha256`。本版为 **1.0.1.11**，含 **748 个公开操作**。安装时保留整个目录。若文件不完整，先取得同版完整 Skill。
2. 已安装实例通过 `GET /api/v2/system/version` 和 `GET /api/v2/third-party/capabilities` 分别核对版本、当前身份的能力。版本不匹配时取得现场对应契约。首次安装和 HA 备用有独立入口限制，见下表。
3. 在 [操作目录](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--api-operations) 按动作找出完整方法和路径，再查 [OpenAPI](https://raw.githubusercontent.com/wiki/chatop2020/AKStream.Next/data/SKILL/akstream-next-integration/references/openapi.json) 的参数位置、类型、必填项、请求媒体类型、响应及权限。不要从路径前缀推测权限或把所有请求当成 JSON。对照 [API 规则](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--api) 和 [可运行配方](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--recipes) 选用通用或 third-party 接口。
4. 使用本地秘密存储提供凭据。业务后端持有最小权限 API Token，WebUI 使用登录会话与 CSRF。播放器只接收短期媒体授权，参会端只接收该会议的票据或参会令牌。日志与示例隐藏凭据及带票据的 URL。

HA 统一升级需超级管理员登录就绪主节点。从 `GET /api/v2/system/upgrades/ha` 获取成员、平台和任期。手工上传沿用 `POST /api/v2/system/upgrades/packages`，补充平台包使用 `forStandby=true`。在 `/api/v2/system/upgrades/ha/plan` 指定 Online、Upload 或仅同步备用的 Sync。请用户核对计划、平台、摘要和维护窗口，明确授权后才可向 `/api/v2/system/upgrades/ha/start` 提交计划 ID 和 UPGRADE。如需停止后续任务，向 `/api/v2/system/upgrades/ha/stop` 提交计划 ID 和 STOP。用同一批次的状态核验结果，切主时不得重发。详情见[升级指南](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--guides--deployment--online-upgrade)。

业务库切换与远程向量服务的统一入口见[数据库连接](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--api)。切换前要核对迁移后的原业务身份、当前管理员及目标表字段，仅限交互式超级管理员会话。不得代替运维自动搬迁或清除数据。

## 根据任务选读

| 任务 | 先读 | 要核对的结果 |
|---|---|---|
| 部署边界、控制台操作 | [产品结构](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--architecture) · [更新导航](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--guides--start--recent-updates) | 当前实例和本机托管的唯一 MediaServer，保留资源 ID |
| 首次安装 | [安装步骤](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--guides--deployment--first-run) · [pgvector 核对](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--guides--deployment--pgvector) | 只有 `GET /api/v2/setup/status` 免安装码，其他安装操作需要 `X-AK-Setup-Token` |
| 一主多备、VIP、Keepalived | [成员准备](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--guides--deployment--ha-database-writer) · [端口与探针](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--guides--deployment--ha-network) · [主备就绪排障](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--guides--operations--ha-readiness) | 仅在启用 HA 的组内使用 `GET /api/v2/ha/ready` 分流，只接收 200 |
| 通道、直播、GB28181、ONVIF | [首次联调](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--guides--development--third-party-start) · [直播](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--guides--development--third-party-live) · [功能路线](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--api) | 区分已受理、流在线和播放器实际出画，长播按约续租 |
| 播放、裁剪、删除、归档 | [录像接口](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--guides--development--third-party-recording) · [存储与迁移](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--guides--deployment--recording-storage) | 分别核对原录像、合成任务、传输核验和回放结果 |
| 实时推理、规则、向量服务 | [AI 规则](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--guides--video--ai-configuration) · [向量与检索](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--guides--video--intelligent-search) · [检索请求](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--guides--reference--recording-search-api) | 按来源与模型核对已应用版本、实际帧率和可回放覆盖范围 |
| 事件、异步命令、Webhook | [异步处理](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--guides--development--async) · [对外通知](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--guides--operations--outbound-webhook) | 校验签名，按事件去重，断线后重新读取资源 |
| 视频会议与回放 | [RTC 规则](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--rtc) · [会议接口](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--guides--development--third-party-rtc) | 票据入会、实际收发、断线恢复、权限撤销、录制与档案播放分别验收 |

需要 SDK 方法时按平台查 `references/guides/sdk/`，同时对照同批 SDK 的类型声明。微信小程序使用 AkRtcMiniClient。正式项目保留 SDK 负责的会话与媒体生命周期，宿主负责业务登录、授权和页面呈现。

通道回收站操作先读取 [通道管理](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--guides--devices--channels)。核对预览的 `pendingDuplicateCount`、录像数量和影响范围。提交服务端返回的完整确认内容。核对逐条失败和实际录像删除结果，预览变化后重新确认。恢复后按 `restoredChannelIds` 定位成功项，保留原配置，不自动启用。

## 联调与交付

- 按 [联调资产说明](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--guides--development--assets) 导入 [Postman 集合](https://raw.githubusercontent.com/wiki/chatop2020/AKStream.Next/data/SKILL/akstream-next-integration/references/postman-collection.json) 和 [环境](https://raw.githubusercontent.com/wiki/chatop2020/AKStream.Next/data/SKILL/akstream-next-integration/references/postman-environment.json)。选定单个请求填写参数和请求体，禁止整批执行包含删除、清理、安装的集合。
- 失败时保留脱敏状态码、错误码、traceId、目标资源与时间。写入超时先查现状。收到 401 检查凭据类型和过期时间，403 核对权限及资源范围，409 重新读取版本和状态，503 区分备用、依赖异常和恢复中。
- 对异步操作保存任务标识，查询终态并验证实际业务效果。逐项检查批量失败。只清理本次创建且获准删除的测试资源。
- 给出可复现步骤和通过条件，区分已验证、静态推断与未实测。不要把契约覆盖率当成真机验收结论。

完整客户文档随安装包提供。从本文件向上两级可查 `Documentation/Home.md`、`_Sidebar.md`、`catalog.json` 及中英文图文。独立安装时优先使用自带指南，缺少主题再读取同版公开资料。
