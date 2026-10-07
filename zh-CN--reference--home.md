# 参考资料

本组页面用于快速查表，不承担第一次学习路径。需要完成一个业务目标时，优先从“开始使用、设备接入、观看与录像”进入。

```mermaid
flowchart LR
    A[遇到一个具体名词或参数] --> B[选择参考类型]
    B --> C[端口 · 配置 · API · 兼容性 · 术语]
```

## 可查内容

- [端口与防火墙](https://github.com/chatop2020/AKStream.Next/wiki/zh-CN--reference--ports)：各协议的默认端口、方向与暴露范围。
- [配置与生效规则](https://github.com/chatop2020/AKStream.Next/wiki/zh-CN--reference--config)：配置来源、优先级、热更新、重启和敏感字段。
- [API 与模型索引](https://github.com/chatop2020/AKStream.Next/wiki/zh-CN--reference--api)：版本化 OpenAPI、Swagger 与完整索引入口。
- [能力与兼容边界](https://github.com/chatop2020/AKStream.Next/wiki/zh-CN--reference--compatibility)：当前明确能力、限制和投产证据等级。
- [术语与状态](https://github.com/chatop2020/AKStream.Next/wiki/zh-CN--reference--glossary)：设备、通道、节点、命令和删除语义。

## 参考数据来源

本帮助中心只保留用户需要快速查找的稳定信息。完整公开 API、请求/响应模型和权限由随版第三方 Skill 提供，并在发布时核对完整性。

如果帮助中心与目标部署的接口或配置不一致，以目标版本随包交付的 OpenAPI、有效运行配置和系统回读为准，并提交文档问题。

## 如何报告文档问题

提供文档标题、语言、产品版本、问题段落、预期行为、实际代码或页面证据。不要只发送过时截图；尽量附目标版本 OpenAPI、错误 TraceId 或配置字段路径。涉及密钥和设备凭据时先脱敏。
