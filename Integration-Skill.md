# AI 对接 Skill / AI integration Skill

[官网 / Website](https://softnvr.com/) · [公开 API 与 RTC 对接说明 / Public API and RTC guide](https://github.com/chatop2020/AKStream.Next/wiki/Skill--SKILL)

## 中文

对接 Skill 与产品文档一起提供，覆盖公开 API、首次配置和 RTC SDK 接入。下载对应版本 Release 后，将包内 `Documentation/SKILL/akstream-next-integration` 整个目录复制到 AI 工具的 skills 目录，并从 `SKILL.md` 开始。使用时核对服务版本与公开契约；写操作先在测试环境验证。

## English

The integration Skill ships with the product documentation and covers public APIs, initial setup, and RTC SDK integration. After downloading the matching Release, copy the entire `Documentation/SKILL/akstream-next-integration` directory into your AI tool's skills directory and start with `SKILL.md`. Match the service version to the public contract and verify write operations in a test environment first.

## Skill 目录 / Skill directory

| 文档 / Document | 用途 / Purpose |
| --- | --- |
| [SKILL.md](https://github.com/chatop2020/AKStream.Next/wiki/Skill--SKILL) | 使用入口 / Start here |
| [references/architecture.md](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--architecture) | 对接关系 / Integration architecture |
| [references/api.md](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--api) | 公开 API / Public API |
| [references/rtc.md](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--rtc) | RTC SDK 接入 / RTC SDK integration |
| [references/recipes.md](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--recipes) | 接入示例 / Integration recipes |
| [references/api-operations.md](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--api-operations) | 全部 API 操作 / API operation index |
| [references/openapi.json](https://raw.githubusercontent.com/wiki/chatop2020/AKStream.Next/data/SKILL/akstream-next-integration/references/openapi.json) | OpenAPI 契约 / OpenAPI contract |
| [references/contract.json](https://raw.githubusercontent.com/wiki/chatop2020/AKStream.Next/data/SKILL/akstream-next-integration/references/contract.json) | 版本与摘要 / Version and checksums |
| [references/postman-collection.json](https://raw.githubusercontent.com/wiki/chatop2020/AKStream.Next/data/SKILL/akstream-next-integration/references/postman-collection.json) | Postman 请求集合 / Postman collection |
| [references/postman-environment.json](https://raw.githubusercontent.com/wiki/chatop2020/AKStream.Next/data/SKILL/akstream-next-integration/references/postman-environment.json) | Postman 环境模板 / Postman environment |

## 专题指南 / Topic guides

| 指南 / Guide | 中文 / Chinese | English |
| --- | --- | --- |
| 首次安装的 10 个步骤与确认事项 | [阅读](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--guides--deployment--first-run) | [Read](https://github.com/chatop2020/AKStream.Next/wiki/en-US--deployment--first-run) |
| 一主多备：从填写页面到自动接管 | [阅读](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--guides--deployment--ha-database-writer) | [Read](https://github.com/chatop2020/AKStream.Next/wiki/en-US--deployment--ha-database-writer) |
| 主备端口与 VIP：AKStream.Next 和 MediaServer 分开规划 | [阅读](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--guides--deployment--ha-network) | [Read](https://github.com/chatop2020/AKStream.Next/wiki/en-US--deployment--ha-network) |
| 安装与首次配置：从安装包走到第一路画面 | [阅读](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--guides--deployment--home) | [Read](https://github.com/chatop2020/AKStream.Next/wiki/en-US--deployment--home) |
| 配置端口、域名、HTTPS 与 NAT | [阅读](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--guides--deployment--network) | [Read](https://github.com/chatop2020/AKStream.Next/wiki/en-US--deployment--network) |
| 在线升级：`akn upgrade` 与页面升级完整指南 | [阅读](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--guides--deployment--online-upgrade) | [Read](https://github.com/chatop2020/AKStream.Next/wiki/en-US--deployment--online-upgrade) |
| PostgreSQL 与 pgvector 配置及连接排障 | [阅读](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--guides--deployment--pgvector) | [Read](https://github.com/chatop2020/AKStream.Next/wiki/en-US--deployment--pgvector) |
| 切换录像存储与迁移历史文件 | [阅读](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--guides--deployment--recording-storage) | [Read](https://github.com/chatop2020/AKStream.Next/wiki/en-US--deployment--recording-storage) |
| 单实例与唯一托管 MediaServer | [阅读](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--guides--deployment--single-mediaserver) | [Read](https://github.com/chatop2020/AKStream.Next/wiki/en-US--deployment--single-mediaserver) |
| GB28181 接口 | [阅读](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--guides--development--add-module) | [Read](https://github.com/chatop2020/AKStream.Next/wiki/en-US--development--add-module) |
| 按模块查 API：需要时再进接口目录 | [阅读](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--guides--development--api-index) | [Read](https://github.com/chatop2020/AKStream.Next/wiki/en-US--development--api-index) |
| RTC API 对接：持续录制、档案、播放与下载 | [阅读](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--guides--development--api-rtc-archive) | [Read](https://github.com/chatop2020/AKStream.Next/wiki/en-US--development--api-rtc-archive) |
| RTC API 对接：建会、入会、媒体与会议控制 | [阅读](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--guides--development--api-rtc) | [Read](https://github.com/chatop2020/AKStream.Next/wiki/en-US--development--api-rtc) |
| API 认证、权限与错误处理 | [阅读](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--guides--development--api-security) | [Read](https://github.com/chatop2020/AKStream.Next/wiki/en-US--development--api-security) |
| 第三方业务 API：27 个接口怎么接 | [阅读](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--guides--development--api-third-party-contract) | [Read](https://github.com/chatop2020/AKStream.Next/wiki/en-US--development--api-third-party-contract) |
| API 分层与调用边界 | [阅读](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--guides--development--architecture) | [Read](https://github.com/chatop2020/AKStream.Next/wiki/en-US--development--architecture) |
| OpenAPI、Postman 与客户端资产 | [阅读](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--guides--development--assets) | [Read](https://github.com/chatop2020/AKStream.Next/wiki/en-US--development--assets) |
| 异步命令、事件与状态收敛 | [阅读](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--guides--development--async) | [Read](https://github.com/chatop2020/AKStream.Next/wiki/en-US--development--async) |
| 录像、文件、裁剪与磁盘接口 | [阅读](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--guides--development--database) | [Read](https://github.com/chatop2020/AKStream.Next/wiki/en-US--development--database) |
| RTC、SFU 会议与协作接口 | [阅读](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--guides--development--first-integration) | [Read](https://github.com/chatop2020/AKStream.Next/wiki/en-US--development--first-integration) |
| API 对接：先完成一个真实用例 | [阅读](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--guides--development--home) | [Read](https://github.com/chatop2020/AKStream.Next/wiki/en-US--development--home) |
| 系统、运维与节点接口 | [阅读](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--guides--development--local-run) | [Read](https://github.com/chatop2020/AKStream.Next/wiki/en-US--development--local-run) |
| 登录、账号、安全与授权接口 | [阅读](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--guides--development--repository) | [Read](https://github.com/chatop2020/AKStream.Next/wiki/en-US--development--repository) |
| ONVIF 接口 | [阅读](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--guides--development--testing-release) | [Read](https://github.com/chatop2020/AKStream.Next/wiki/en-US--development--testing-release) |
| 第三方 API：直播播放 | [阅读](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--guides--development--third-party-live) | [Read](https://github.com/chatop2020/AKStream.Next/wiki/en-US--development--third-party-live) |
| 第三方 API：录像、裁剪和删除 | [阅读](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--guides--development--third-party-recording) | [Read](https://github.com/chatop2020/AKStream.Next/wiki/en-US--development--third-party-recording) |
| 第三方 API 分类速查 | [阅读](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--guides--development--third-party-reference) | [Read](https://github.com/chatop2020/AKStream.Next/wiki/en-US--development--third-party-reference) |
| 第三方 API：RTC 接入 | [阅读](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--guides--development--third-party-rtc) | [Read](https://github.com/chatop2020/AKStream.Next/wiki/en-US--development--third-party-rtc) |
| 第三方 API：5 分钟跑通 | [阅读](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--guides--development--third-party-start) | [Read](https://github.com/chatop2020/AKStream.Next/wiki/en-US--development--third-party-start) |
| 从 v1 迁移到 v2 | [阅读](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--guides--development--v1-migration) | [Read](https://github.com/chatop2020/AKStream.Next/wiki/en-US--development--v1-migration) |
| 设备、通道、流与统一资源接口 | [阅读](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--guides--development--webui) | [Read](https://github.com/chatop2020/AKStream.Next/wiki/en-US--development--webui) |
| 通道怎么同步、停用和删除 | [阅读](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--guides--devices--channels) | [Read](https://github.com/chatop2020/AKStream.Next/wiki/en-US--devices--channels) |
| 控制云台、预置位、图像参数和对讲 | [阅读](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--guides--devices--control) | [Read](https://github.com/chatop2020/AKStream.Next/wiki/en-US--devices--control) |
| 接入 GB28181 设备或下级平台 | [阅读](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--guides--devices--gb28181) | [Read](https://github.com/chatop2020/AKStream.Next/wiki/en-US--devices--gb28181) |
| HA 主节点为什么未就绪，什么时候可以接流量 | [阅读](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--guides--operations--ha-readiness) | [Read](https://github.com/chatop2020/AKStream.Next/wiki/en-US--operations--ha-readiness) |
| 录像会话成功但文件找不到 | [阅读](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--guides--operations--missing-recordings) | [Read](https://github.com/chatop2020/AKStream.Next/wiki/en-US--operations--missing-recordings) |
| 用第三方 Webhook 接收 AKStream.Next 重要事件 | [阅读](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--guides--operations--outbound-webhook) | [Read](https://github.com/chatop2020/AKStream.Next/wiki/en-US--operations--outbound-webhook) |
| 配置来源与生效规则 | [阅读](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--guides--reference--config) | [Read](https://github.com/chatop2020/AKStream.Next/wiki/en-US--reference--config) |
| 端口与防火墙参考 | [阅读](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--guides--reference--ports) | [Read](https://github.com/chatop2020/AKStream.Next/wiki/en-US--reference--ports) |
| 录像智能检索 API | [阅读](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--guides--reference--recording-search-api) | [Read](https://github.com/chatop2020/AKStream.Next/wiki/en-US--reference--recording-search-api) |
| RTC SDK 上线前逐端验收 | [阅读](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--guides--sdk--acceptance) | [Read](https://github.com/chatop2020/AKStream.Next/wiki/en-US--sdk--acceptance) |
| Android 原生 RTC SDK 函数参考 | [阅读](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--guides--sdk--android-api) | [Read](https://github.com/chatop2020/AKStream.Next/wiki/en-US--sdk--android-api) |
| Android 原生接入 RTC | [阅读](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--guides--sdk--android) | [Read](https://github.com/chatop2020/AKStream.Next/wiki/en-US--sdk--android) |
| 会议档案 SDK 函数与数据参考 | [阅读](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--guides--sdk--archive-api) | [Read](https://github.com/chatop2020/AKStream.Next/wiki/en-US--sdk--archive-api) |
| RTC SDK 接入：先跑通一场两人会议 | [阅读](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--guides--sdk--home) | [Read](https://github.com/chatop2020/AKStream.Next/wiki/en-US--sdk--home) |
| 业务后端怎样让用户安全入会 | [阅读](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--guides--sdk--identity) | [Read](https://github.com/chatop2020/AKStream.Next/wiki/en-US--sdk--identity) |
| iOS 原生 RTC SDK 函数参考 | [阅读](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--guides--sdk--ios-api) | [Read](https://github.com/chatop2020/AKStream.Next/wiki/en-US--sdk--ios-api) |
| iOS 原生接入 RTC | [阅读](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--guides--sdk--ios) | [Read](https://github.com/chatop2020/AKStream.Next/wiki/en-US--sdk--ios) |
| 微信小程序 SDK API 参考 | [阅读](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--guides--sdk--mini-program-api) | [Read](https://github.com/chatop2020/AKStream.Next/wiki/en-US--sdk--mini-program-api) |
| 微信小程序：从只看入会到真实音视频 | [阅读](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--guides--sdk--mini-program) | [Read](https://github.com/chatop2020/AKStream.Next/wiki/en-US--sdk--mini-program) |
| RTC SDK 录制与会议回放 | [阅读](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--guides--sdk--recording) | [Read](https://github.com/chatop2020/AKStream.Next/wiki/en-US--sdk--recording) |
| RTC SDK 会议控制动作参考 | [阅读](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--guides--sdk--room-actions) | [Read](https://github.com/chatop2020/AKStream.Next/wiki/en-US--sdk--room-actions) |
| WebRTC 的自动、UDP 与 TCP 接入 | [阅读](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--guides--sdk--transports) | [Read](https://github.com/chatop2020/AKStream.Next/wiki/en-US--sdk--transports) |
| UniApp RTC SDK 函数参考 | [阅读](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--guides--sdk--uniapp-api) | [Read](https://github.com/chatop2020/AKStream.Next/wiki/en-US--sdk--uniapp-api) |
| UniApp 与 uni-app x 接入 RTC | [阅读](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--guides--sdk--uniapp) | [Read](https://github.com/chatop2020/AKStream.Next/wiki/en-US--sdk--uniapp) |
| Web/H5 RTC SDK 函数参考 | [阅读](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--guides--sdk--web-api) | [Read](https://github.com/chatop2020/AKStream.Next/wiki/en-US--sdk--web-api) |
| Web、H5 与 WebView 使用 RTC SDK | [阅读](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--guides--sdk--web) | [Read](https://github.com/chatop2020/AKStream.Next/wiki/en-US--sdk--web) |
| 1.0.1.9 配置与使用导航 | [阅读](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--guides--start--recent-updates) | [Read](https://github.com/chatop2020/AKStream.Next/wiki/en-US--start--recent-updates) |
| AI 配置：规则、模型、算力和运行状态 | [阅读](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--guides--video--ai-configuration) | [Read](https://github.com/chatop2020/AKStream.Next/wiki/en-US--video--ai-configuration) |
| 用图片或文字查找录像中的画面 | [阅读](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--guides--video--intelligent-search) | [Read](https://github.com/chatop2020/AKStream.Next/wiki/en-US--video--intelligent-search) |
| 查询、回放、下载和裁剪录像 | [阅读](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--guides--video--playback) | [Read](https://github.com/chatop2020/AKStream.Next/wiki/en-US--video--playback) |
| Chinese-CLIP 与 SigLIP2：录像检索模型的效果、性能和硬件选型 | [阅读](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--guides--video--recording-search-models) | [Read](https://github.com/chatop2020/AKStream.Next/wiki/en-US--video--recording-search-models) |
| 让录像真正生成并能回放 | [阅读](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--guides--video--recording) | [Read](https://github.com/chatop2020/AKStream.Next/wiki/en-US--video--recording) |
