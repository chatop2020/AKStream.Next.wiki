# 下载、校验与升级产品版本

产品版本记录将安装包、目标系统、说明、校验值和发布状态绑定在一起。不要只凭文件名判断版本。

```mermaid
flowchart LR
    A[选择版本与目标系统] --> B[下载安装包]
    B --> C[核对 SHA-256 与签名]
    C --> D[备份并升级]
    D --> E[按生产清单验收]
```

## 选择安装包

标准目标包括：

| 系统 | x64 | ARM64 |
|---|---|---|
| Linux | `linux-x64` | `linux-arm64` |
| Windows | `win-x64` | `win-arm64` |
| macOS | `osx-x64` | `osx-arm64` |

确认操作系统、CPU 架构、是否自包含、MediaServer/FFmpeg 依赖与版本说明。业务程序和媒体依赖必须使用兼容架构。

## 下载后校验

1. 从授权平台正式版本页下载，不使用来源不明的转载。
2. 核对四段产品版本和目标 RID。
3. 计算 SHA-256，与发布记录比较。
4. 检查包内 `VERSION`、程序信息和保护说明。
5. 解压到新目录，不直接覆盖当前运行目录。

稳定版应具备计划支持的完整 RID 集合。发布后同一版本/RID 工件不可被静默覆盖；有变化应发布新版本。

## 发布说明怎样读

重点关注：

- 数据库或配置迁移；
- API 契约与权限变化；
- 设备协议兼容修复；
- MediaServer 固定版本与 WebRTC 能力；
- 已知限制与需要重新验收的场景；
- 回滚边界。

“构建成功”不是目标现场生产证据。目标 OS、设备、浏览器、NAT 和并发仍需实测。

## 升级

按照 [备份、恢复、升级与回滚](https://github.com/chatop2020/AKStream.Next/wiki/zh-CN--operations--backup-upgrade) 执行。升级前保存当前包、配置、安全目录、数据库和校验值；先在预生产做真实设备回归，再分批上线。

## 版本问题反馈

提供产品版本、commit/发布标识、RID、组件版本、包 SHA-256、部署方式和复现证据。不要只说“最新版”，因为不同环境可能已缓存或镜像了不同工件。

## 官网版本查询 API

`GET /api/public/releases/latest?channel=stable&runtimeId=linux-arm64&currentVersion=1.0.0.182` 返回 `latestRelease`（最新四段正式版本及系统覆盖）、`compatibleRelease`（当前平台最高可用版本）、`artifact`（下载地址、大小与 SHA-256）和 `updateAvailable`。按四段数字比较版本，不以发布时间替代版本排序；只考虑已上架版本和启用安装包。没有发布或没有该平台包时对应字段为 `null`，不会提示可安装。省略平台可查询整体版本覆盖，省略当前版本时不判断是否可升级。预发布标记版本继续通过版本列表查询，不参与自动升级。

`GET /api/public/releases?channel=stable` 保留完整版本列表。安装包下载地址由返回值 `downloadUrl` 提供，并相对于官网根地址解析。
