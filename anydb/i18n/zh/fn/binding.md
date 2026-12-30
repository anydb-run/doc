# 访问数据库与对象存储

函数运行时与数据库、对象存储运行在同一个进程内。函数访问数据和对象时直接走进程内绑定，无需绕经 `5432` PostgreSQL 端口或 `9000` S3 HTTP 网关，从而省去连接建立、协议序列化与环回网络开销。

## 声明绑定

在 [开通与部署](./provision.md) 中的 `manifest` 里声明所需绑定后，运行时会把对应句柄直接注入函数的 `env` 对象：

- `binding_li`（数据库绑定）：每项指定 `binding`（`env` 上的属性名，如 `DB`）、`db_name`（目标数据库名）以及是否 `read_only`。
- `bucket_li`（对象存储绑定）：每项指定 `binding`（如 `STORAGE`）、`prefix`（绑定的存储桶或前缀）以及是否 `read_only`。

通过绑定写入时仍受当前租户隔离与只读限制保护，无需在函数环境变量里硬编码数据库密码或 S3 密钥。

## 为新注册用户开通隔离资源

在多租户业务中，当你的注册函数收到新用户请求时，推荐按以下路径开通独立资源：

- 组织、数据库与角色：在注册流程中通过已绑定的管理数据库连接直接执行 `CREATE ORG`、`CREATE DATABASE`、`CREATE ROLE` 与 `GRANT`、`REVOKE`，把新用户与现有租户彻底隔离；管理员角色可使用预定义角色 `anydb_tenant_admin`，`anydb_cluster_admin` 仅根租户可用，账号停用与恢复使用 `ALTER ROLE ... NOLOGIN` 与 `ALTER ROLE ... LOGIN`。
- 定时任务与事件规则：如新租户需要周期任务或回调，可直接在同连接中调用 `cron.schedule`（`cron` 模式兼容 `pg_cron`）、`CREATE TRIGGER ... anydb.invoke(...)` 或 `anydb.trigger_rule_set`。
- 邮件域名与账号：如需为新租户开通邮件服务，可直接调用 `anydb_mail` 扩展提供的 `anydb.mail_enable`、`anydb.mail_domain_bind`、`anydb.mail_account_set` 等函数。
- 独立对象存储空间：
  - 函数内部读写用户文件时，可以直接在绑定的对象存储句柄下按租户/用户前缀隔离读写，无需额外签发 S3 密钥。
  - 若需要把独立的 S3 `Access Key ID` 下发给终端用户或外部客户端，可直接调用 `anydb.s3_key_new`（支持 2 参数非限域与 6 参数限域重载）与 `anydb.s3_key_revoke`。

全部 `anydb.*` 系统表对 SQL 严格只读，仅支持 `SELECT`；上述配置写入统一走原生 DDL 或 `anydb.*` 控制面函数。

## 下一步

- [开通与部署](./provision.md)：了解函数清单、部署接口与密钥管理。
- [触发器调用函数](./trigger.md)：了解如何用数据库变更异步驱动函数执行。
- [架构总览](../arch/overview.md)：查看函数运行时、数据库与对象存储同进程直连的分层图。
