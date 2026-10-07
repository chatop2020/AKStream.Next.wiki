# 授权与发布

AKStream.Next 可以在无公网连接的部署环境中完成设备申请、授权签发与导入。授权平台同时管理用户、设备、订单、产品版本、安装包和双语产品文档。

```mermaid
flowchart LR
    A[用户注册并登记部署设备] --> B[申请或购买授权]
    B --> C[在线激活或下载离线授权]
    C --> D[AKStream.Next 导入并验证]
    D --> E[按功能与额度运行]
```

## 用户入口

- 需要为一台部署实例申请授权：[申请与导入离线授权](https://github.com/chatop2020/AKStream.Next/wiki/zh-CN--licensing--offline)。
- 需要迁移或初始化帮助中心：[导入导出产品文档](https://github.com/chatop2020/AKStream.Next/wiki/zh-CN--licensing--documentation)。
- 需要下载、校验或升级安装包：[版本与安装包](https://github.com/chatop2020/AKStream.Next/wiki/zh-CN--licensing--releases)。
- 需要重置用户密码、查看授权设备或合并账号资产：[管理用户、设备与授权资产](https://github.com/chatop2020/AKStream.Next/wiki/zh-CN--licensing--user-management)。

## 授权模式

常见模式包括测试版、免费基础授权、专业基础授权，以及接入或录像扩容包。具体可用额度与功能以授权平台当前套餐和设备导入后的有效权益为准。

以实例的有效权益页面为准核对功能与额度。接近上限时及时调整业务规模或联系服务方；停止和清理仍可执行。

授权额度不等于服务器性能，生产并发、磁盘与网络须单独验收。

## 信任与安全

申请文件与授权文件属于客户资产，请通过受控途径保管和传递。

## 授权异常

先记录安装 ID、产品版本、授权 ID、错误码和时间。不要手工修改授权正文或签名，也不要复制整个配置目录试图把一台机器的授权迁移到另一台机器。按 [离线授权](https://github.com/chatop2020/AKStream.Next/wiki/zh-CN--licensing--offline) 重新生成申请或联系授权管理员。
