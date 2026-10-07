# AI 辅助对接与二次开发

正式安装包的 `Documentation/SKILL/akstream-next-integration` 提供面向 AI 的开发 Skill。它覆盖完整公开 API 和 RTC SDK 接入规则，帮助 AI 在自己的业务项目中查接口、实现功能和验证结果。

## 在线浏览与下载

本版提供[在线阅读完整 Skill](https://softnvr.com/api/public/developer-skills/1.0.0.169/read)、[下载完整 Skill ZIP](https://softnvr.com/api/public/developer-skills/1.0.0.169/download)和[查看已发布版本及文件目录](https://softnvr.com/api/public/developer-skills)。在线阅读页面支持浏览参考文件、查看 Markdown 原文和下载，JSON 契约可直接打开。

这些入口使用官网导入保存的公开 Skill 文件。维护方需先更新支持该功能的官网程序，再导入同版文档 ZIP；仅导入旧程序的文章不会自动建立下载文件。选择与目标实例及 SDK 匹配的版本，安装时下载完整目录，不能只保存网页正文。

## 安装

将整个 `akstream-next-integration` 文件夹复制到所用 AI 开发工具的 skills 目录，不要只复制 `SKILL.md`。支持显式调用的工具可使用 `$akstream-next-integration`；其他工具可以把 `SKILL.md` 作为任务入口，并按它指向的参考文件加载内容。

## 获取完整 Skill

从[对应版本的正式安装包](https://github.com/chatop2020/AKStream.Next/wiki/zh-CN--licensing--releases)取得 `Documentation/SKILL/akstream-next-integration` 整个目录。也可使用服务方提供的同版本独立 Skill ZIP。不要只复制入口文件；必须保留 OpenAPI、接口目录、版本信息、任务指南和图片。本文是开发者使用说明，真正交给 AI 的入口是该目录的 `SKILL.md`。

## 让 AI 使用全部公开文档

允许 AI 根据任务检索、阅读整个 `Documentation` 的公开内容，不限于 Skill 的参考目录。发布包中的 Skill 从自身目录向上两级即可找到文档根目录；先查看 `Home.md`、`_Sidebar.md`、`catalog.json`，再按功能、接口路径、字段、错误码或 SDK 方法检索相关文章和图片。按需阅读，不必一次加载所有内容。

Skill 单独安装后，需把完整 `Documentation` 目录的位置告知 AI；没有该目录时使用自带参考，资料不足再提供同版文档。阅读范围仅限公开交付资料，不包含私有源码或运行凭据。

## 向 AI 提供的信息

说明目标服务的版本和 HTTPS 地址、业务功能、RTC 客户端平台，以及允许测试的环境与资源。API Token 通过受控运行配置提供，不在聊天、源码或截图中粘贴真实值。正式业务需由自己的后端判断用户与资源访问权限。

## Skill 内容

| 文件 | 用途 |
|---|---|
| `SKILL.md` | 任务路线、产品边界、API 与 SDK 责任及完成判断 |
| `references/architecture.md` | 面向第三方的产品结构和可修改范围 |
| `references/api.md` | 完整 WebUI 功能的 API 查找与开发规则 |
| `references/rtc.md` | 会议身份、SDK、宿主和跨端验收规则 |
| `references/recipes.md` | 直播、录像、正式会议与多平台接入配方 |
| `references/api-operations.md` | 全部公开方法、路径和权限目录 |
| `references/openapi.json` | 请求字段、模型、类型和约束 |
| `references/contract.json` | 契约版本、摘要与数量 |
| `references/postman-collection.json` | 与公开契约一致的联调请求集合 |
| `references/guides/` | 由本帮助中心同版原文导出的任务指南 |

## 使用示例

向 AI 说明：“使用 AKStream.Next 对接 Skill，为我们的后台实现通道管理、实时播放和录像查询。先核对目标服务版本，通过业务后端调用 API，浏览器仅获取获准的短时播放地址。验收应包含无权限、过期票据和异步任务失败。”

RTC 任务应额外说明 Web、Android、iOS 或 UniApp，要求使用同批官方 SDK，并分别报告编译、运行和真实设备验证。

## 信息和交付边界

Skill 只提供公开调用契约和 SDK 使用方法，不提供服务端源码、授权实现、内部业务流程或核心技术细节。WebUI、SDK 和 Demo 可在交付源码范围内定制；平台扩展通过公开 API。缺少目标版本能力时联系服务方，不直接改动平台数据或伪造成功。

文档覆盖和静态校验不代表现场全部功能已实测；部署版本、账号权限、额度、设备能力和平台配置仍需逐项核对。
