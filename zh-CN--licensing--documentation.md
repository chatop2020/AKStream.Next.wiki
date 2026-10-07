# 在线与离线阅读产品文档

官网帮助中心和安装包文档使用同一套产品说明。阅读前核对目标 AKStream.Next 版本；网站最新文档不代表旧部署已经具备所有功能。

## 在线阅读

按任务选择新手入门、安装配置、设备接入、视频与会议、运维、API 或 SDK。开发任务先看[API 对接路线](https://github.com/chatop2020/AKStream.Next/wiki/zh-CN--development--home)，使用同版接口和模型。

## 离线阅读

打开安装包的 `Documentation/Home.md`，按目录选择语言和章节。保留完整文档目录及图片文件，不只复制单篇正文。没有网络时，仍可查看随版公开契约和任务指南。

## 使用 AI 开发

安装包提供独立 `SKILL/akstream-next-integration` 目录。按[AI Skill 使用说明](https://github.com/chatop2020/AKStream.Next/wiki/zh-CN--development--ai-skill)将完整文件夹交给 AI 工具，说明目标版本、平台和允许测试的范围。

## 文档与部署不一致

先核对文档版本、部署版本、权限和实际响应。接口字段以目标版本随包的公开 OpenAPI 为准；不能直接把较新示例复制到旧服务器。

## 报告文档问题

提供文章标题、语言、产品版本、问题段落、预期结果和实际错误。日志保留 TraceId，移除真实 Token、票据、设备密码和客户信息。安装包选择参见[版本与安装包](https://github.com/chatop2020/AKStream.Next/wiki/zh-CN--licensing--releases)。
