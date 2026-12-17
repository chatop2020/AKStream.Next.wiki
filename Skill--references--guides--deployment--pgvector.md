# PostgreSQL 与 pgvector 配置及连接排障

适用 1.0.0.194。**服务器装好 pgvector 后，还要在向量连接指向的数据库里启用 `vector`。** 同一台服务器上的业务库和测试库可以有不同的扩展状态。先核对库名，再核对 Schema。

## 第 8 步能不能继续

| 你的情况 | 操作 |
| --- | --- |
| 第 3 步计划创建业务库，第 8 步又导入这个库 | 此时库可能尚未创建。已开启检索时，先选“先用轻量本机索引”完成安装，或改用已准备好的向量库 |
| 暂时不启用录像智能检索 | 向量参数格式正确就可以继续。准备好扩展和 Schema 后再启用。启用前确认授权 |
| 已启用检索并选择外部服务 | 第 8 步可以继续填写后面的内容。第 10 步必须通过向量检查，检查顺序早于新业务库的创建 |
| 业务库已有用户表，向量库也指向它 | 如果需要保留旧向量，返回第 3 步另选业务库。清表范围包括同库其他 Schema 内的用户表，单改向量 Schema 无法保护数据 |
| 加入已有 HA 组 | 业务库按加入模式只读核对。要沿用共享向量，各成员应连接相同服务、数据库、Schema 和集合前缀 |

![190 安装向导使用示例数据，提示目标业务库尚未创建](https://raw.githubusercontent.com/wiki/chatop2020/AKStream.Next/SKILL/akstream-next-integration/references/media/docs-media/first-run/v190-pending-database.png)

“检查已有向量服务（只读）”不会建库、安装扩展、创建 Schema 或清表。第 3 步和第 8 步都可以连接同一数据库。是否允许清空已有用户表请按[首次配置](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--guides--deployment--first-run)判断。安装后从 **系统管理 → AI 能力配置 → 录像智能检索 → 检索模型与服务设置** 切换。切换不会自动把旧的本机向量搬到远端。

## 分项填写连接信息

1. 选择“已有高可用向量服务（共享索引）”和“PostgreSQL + pgvector”。第 3 步选的是 PostgreSQL 时，可点“从第 3 步导入数据库信息”。它会复制这一刻的连接字段。以后修改第 3 步需要重新导入，重新导入会覆盖手动输入并恢复 TLS 默认值。
2. 主机和端口分别填写。示例主机为 `vectors.example.org`，端口 `5432`，数据库 `video_search`。应用自动组装连接串。多个候选主机用逗号分隔，最多 16 个，运行时需要可写主库。
3. 填应用账号和密码。服务器保留的密码不会取回浏览器，必要时重新输入。密码框的圆点只影响显示，传输加密由 TLS 选项控制。默认验证服务器证书。只有所有地址都是受信的私有 IPv4 或回环地址时才能显式选择“内网不加密”，并需接受链路窃听和篡改风险。
4. 向量 Schema 填目标库中已经存在且账号有 `USAGE` 和 `CREATE` 权限的名称。可以使用已授权的 `public`。若选择 `akstream_vectors`，须先准备这个 Schema。扩展所在 Schema 和向量表的目标 Schema 可以不同。
5. 先用“精确查询”建立对照。它比较筛选范围内的全部向量。向量多且查询频繁时，可测试“HNSW 近似查询”。它以额外的存储、内存和写入开销换取查询速度，可能漏掉相似项，候选不足时会回退到精确查询。这项设置不改变录像大小或保存位置。

![190 分项填写示例，导入后单独修改向量库字段，使用默认 TLS](https://raw.githubusercontent.com/wiki/chatop2020/AKStream.Next/SKILL/akstream-next-integration/references/media/docs-media/first-run/v190-pgvector-fields.png)

## 给数据库管理员的只读核对

请从实际应用成员可用的网络路径，使用向导中的应用账号连接**目标向量库**。最后一条 SQL 中的 `public` 换成实际填写的 Schema。不要把密码或完整连接串贴到日志里。

```sql
SELECT current_database() AS database_name,
       current_user AS login_role,
       pg_is_in_recovery() AS standby,
       current_setting('transaction_read_only') AS read_only;

SELECT name, default_version, installed_version
FROM pg_catalog.pg_available_extensions
WHERE name = 'vector';

SELECT e.extversion, n.nspname AS extension_schema
FROM pg_catalog.pg_extension e
JOIN pg_catalog.pg_namespace n ON n.oid = e.extnamespace
WHERE e.extname = 'vector';

SELECT nspname AS target_schema,
       has_schema_privilege(current_user, oid, 'USAGE') AS can_use,
       has_schema_privilege(current_user, oid, 'CREATE') AS can_create
FROM pg_catalog.pg_namespace
WHERE nspname = 'public';
```

| 查询结果 | 下一步 |
| --- | --- |
| 数据库名称与预期不同，或报 `3D000` | 检查实际库名、大小写、地址和建库时机。同名大小写差异也应核对 |
| `standby` 为真或 `read_only` 为 `on` | 核对是否手动开启了只读事务。若普通会话也只读，请数据库团队确认可写入口和候选主库 |
| 有 `default_version`，但 `installed_version` 为空，第三条没有结果 | 服务器可提供扩展，当前库还没有启用。请有权限的管理员先确认目标库，再在该库执行 `CREATE EXTENSION IF NOT EXISTS vector;` |
| 可用扩展与已启用扩展都查不到 | 核对实际连接的数据库服务器和 PostgreSQL 版本，由数据库团队在相应节点准备扩展文件 |
| 第三条有结果，但最后一条没有结果或权限为假 | 先准备目标 Schema 或修正账号权限。无需重建业务库 |
| `28000`、`28P01` 或 TLS 握手失败 | 分别核对各应用成员来源地址的访问规则、账号密码、服务器 TLS 支持与证书信任。应用不会自动退回明文 |

程序实际查询当前库的 `pg_extension`。界面的“请由数据库团队在向量数据库中安装 pgvector 扩展”表示本次连接没有读到该库的 `vector` 记录。上面的 `pg_available_extensions` 是给运维追加的核对步骤。

## 最后怎样验收

返回页面重新执行只读检查。在已授权环境中，确认模型就绪，用一条在线来源建立新索引，执行文字查询并回放命中的录像。HA 还需在另一成员接管后复查相同检索条件。连接、授权、已建立索引和可回放是四项独立检查。详见[智能检索](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--guides--video--intelligent-search)和[主备就绪排障](https://github.com/chatop2020/AKStream.Next/wiki/Skill--references--guides--operations--ha-readiness)。
