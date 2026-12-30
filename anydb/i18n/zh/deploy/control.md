# 控制面分工与令牌

AnyDB 把管理操作拆成两条路径：

- 业务资源与租户自助配置走 PostgreSQL SQL，方便应用后端和函数运行时在同一个数据库连接里完成开户与配置。
- 代码制品上传与集群底层运维走 HTTP 管理接口，避免把代码包、裸盘操作和密文私钥塞进普通表写入。

## 单轨边界与统一身份

为避免历史上多模式与多套鉴权并存，AnyDB 已收口为单轨控制面：

- PostgreSQL 自定义模式仅保留两个：`cron`（兼容 `pg_cron`）与 `anydb`。全部 SQL 控制面函数统一位于 `anydb` 模式，不再提供其他自定义模式。
- 身份与授权复用 PostgreSQL 原生语句：`CREATE ROLE`、`ALTER ROLE`、`DROP ROLE` 与 `GRANT`、`REVOKE`。账号停用与恢复使用 `ALTER ROLE <role> NOLOGIN` 与 `ALTER ROLE <role> LOGIN`。
- 预定义系统管理员角色为 `anydb_tenant_admin` 与 `anydb_cluster_admin`，其中 `anydb_cluster_admin` 仅根租户可用。通过 `GRANT anydb_tenant_admin TO <role>` 等原生授权语句赋权，预定义角色禁止 `ALTER ROLE` 与 `DROP ROLE`。
- 全部 `anydb.*` 系统表对 PostgreSQL SQL 严格只读，仅支持 `SELECT`。任何写入都必须走原生 DDL 或 `anydb.*` 控制面函数，不存在直接写表通道。

底层身份与授权表对所有 SQL 会话只读，统一由原生角色语句与控制面函数维护：

- `anydb.db_user`：统一登录身份（用户、角色、服务账号与系统身份），按 `tenant_id` 隔离。
- `anydb.db_user_pg` 与 `anydb.db_user_member`：挂在 `db_user` 上的 PostgreSQL 属性投影与角色继承关系。
- `anydb.credential`：保存各协议凭证，`verifier` 字段在 SQL 中隐藏；不同协议保留各自握手所需的校验材料（PostgreSQL 使用 SCRAM-SHA-256，S3 使用 SigV4 密钥，HTTP 通用令牌使用 SHA-256 摘要）。
- `anydb.grant`：按 `(tenant_id, resource_id, db_user_id)` 记录能力位图权限。

邮件终端邮箱账号（`mail_account`）属于业务终端用户，继续与控制面身份解耦，不混入 `db_user`。

## 统一令牌模型

AnyDB 以统一的 `adb1` 自路由 Bearer 令牌承载租户与集群运维凭据，不保留旧令牌格式：

- 令牌格式为 `adb1.<tenant_id>.<key_id>.<secret>`，明文仅在签发响应中返回一次。
- 验证令牌时取账号当前授权与令牌范围的交集。Valkey 还会检查资源、逻辑库和键前缀，已建立的连接定期复核授权。
- 集群运维权限（存储池扩容、共识成员变更、统计重置等）并入根租户的 `CAP_CLUSTER_ADMIN` 权限位，日常运维不再依赖配置文件中的静态管理令牌；首次初始化与应急恢复统一走 `anydb init` 与本机 `0600` 管理套接字 `anydb recover-root`。
- 令牌生命周期统一通过 SQL 函数 `anydb.token_new`、`anydb.token_ls` 与 `anydb.token_revoke` 管理，命令行入口为直连 PostgreSQL 的 `anydb token {new,ls,revoke}`。
- `anydb.token_revoke` 吊销凭据并保留审计轨迹，便于追溯历史签发与使用记录，不等同于删除配置的 `rm` 操作（如 `trigger_rule_rm`、`dns_zone_rm`、`mail_forward_dest_rm`）。

## 当前已可通过数据库管理的能力

连接 PostgreSQL 后，可通过原生 DDL 与 `anydb.*` 控制面函数完成以下配置：

- 组织、数据库、模式与角色：使用 `CREATE ORG`、`CREATE DATABASE`、`CREATE SCHEMA`、`CREATE ROLE`、`ALTER ROLE`、`DROP ROLE`、`GRANT`、`REVOKE` 与 `CREATE EXTENSION`，并可用预定义角色 `anydb_tenant_admin`、`anydb_cluster_admin` 完成管理员授权。
- 权限与资源目录：通过原生角色授权与 `anydb.*` 控制面函数维护，`anydb.db_user`、`anydb.db_user_member`、`anydb.grant` 等系统表仅支持只读查询。
- 定时任务：使用 `cron` 模式（兼容 `pg_cron`），通过 `cron.schedule`、`cron.schedule_in_database`、`cron.alter_job`、`cron.unschedule` 管理任务。
- 触发器规则：通过 `CREATE TRIGGER ... EXECUTE FUNCTION anydb.invoke('/函数名/子路径')` 配置表级回调，通过 `anydb.trigger_rule_set` 与 `anydb.trigger_rule_rm` 维护事件订阅规则，通过 `anydb.trigger_emit` 测试发送事件，通过 `anydb.trigger_replay` 重放失败事件；失败记录从只读表 `anydb.trigger_error` 查询。
- 令牌：使用 `anydb.token_new`、`anydb.token_ls`、`anydb.token_revoke` 签发、查询与吊销 `adb1` 令牌。
- [Valkey](../valkey/provision.md) 使用 `anydb.valkey_enable` 开通资源，使用 `anydb.valkey_acl_set` 和 `anydb.valkey_acl_rm` 维护账号权限。通过 `anydb.valkey_replica_set` 和 `anydb.valkey_replica_rm` 设置或移除[复制上游](../valkey/replica.md)。
- S3 访问密钥：使用 `anydb.s3_key_new`（支持 2 参数非限域与 6 参数限域两种重载）与 `anydb.s3_key_revoke` 签发与吊销。
- TLS 证书：使用 `anydb.tls_cert_set` 写入并热加载证书与私钥。
- 邮件服务：使用内置 `anydb_mail` 扩展提供的 `anydb.mail_enable`、`anydb.mail_domain_bind`、`anydb.mail_domain_verify`、`anydb.mail_domain_mode_set`、`anydb.mail_forward_dest_set`、`anydb.mail_forward_dest_verify`、`anydb.mail_forward_dest_resend`、`anydb.mail_forward_dest_rm`、`anydb.mail_route_set`、`anydb.mail_quota_group_set`、`anydb.mail_quota_group_assign`、`anydb.mail_account_set`、`anydb.mail_dkim_ensure` 完成开通与日常配置，并从邮件只读视图查看域名、路由、转发目标、配额、流量与投递日志。
- 权威域名解析：使用 `anydb.dns_zone_set`、`anydb.dns_zone_rm`、`anydb.dns_record_set`、`anydb.dns_record_rm` 管理区域与解析记录。
- 函数密钥：`anydb.worker_secret` 对标 Cloudflare Workers 的环境密钥注入，不提供 SQL 管理函数，仅保留底层只读表、运行时注入与 HTTP `/api/v1/worker/secret`。

## 只读系统表与敏感字段

全部 `anydb.*` 系统表对 PostgreSQL SQL 严格只读，仅支持 `SELECT`，确保凭证哈希与信封加密不绕过服务端校验：

- `anydb.tenant`：租户生命周期通过 `CREATE ORG` 等语句或控制面操作。
- `anydb.db_user`、`anydb.db_user_pg`、`anydb.db_user_member`、`anydb.grant`：身份与授权通过原生角色语句及控制面函数维护。
- `anydb.credential`：隐藏密钥验证字段，禁止在 SQL 层直接写入明文凭证。
- `anydb.valkey_acl` 和 `anydb.valkey_replica` 分别显示账号访问范围和上游地址。
- `anydb.worker_secret`：保存信封加密后的函数密钥，仅可通过 `/api/v1/worker/secret` 写入或删除。
- `anydb.tls_cert_store`：保存加密后的 TLS 证书与私钥，仅可通过 `anydb.tls_cert_set` 写入。
- `anydb.trigger_rule`、`anydb.dns_zone`、`anydb.dns_record`：只能通过对应的 `anydb.*` 控制面函数写入。
- 运行态与计量表：如 `anydb.usage_*`、`anydb.outbox`、`anydb.cron_run`、`anydb.trigger_error`、`anydb.dns_alloc`。

## 通过 HTTP 接口管理的能力

管理 HTTP 仅保留以下路径，其余与 SQL 重复的管理路由均已删除：

- 租户部署与开发路径（仅限目标租户且持 `CAP_TENANT_ADMIN` 的 `adb1` 令牌）：
  - `POST /api/v1/worker/deploy`：上传并发布函数代码与绑定配置。
  - `GET / POST / DELETE /api/v1/worker/secret`：列出、写入与删除信封加密的函数密钥。
- 集群运维路径（仅限根租户且持 `CAP_CLUSTER_ADMIN` 的 `adb1` 令牌，建议仅在内网或管理网开放）：
  - `POST /api/v1/obj/pool/expand/preflight`、`expand`、`weight`、`drain`、`drive`：对象存储池预检、在线热扩容、权重引流、排空与盘状态管理。
  - `GET /api/v1/witness/status`、`POST /api/v1/witness/add-candidate`、`begin-reconfig`：共识成员状态查询与变更；纯见证节点仅挂载本机 `0600` 权限的 `admin.sock`，不暴露对外管理 HTTP。
  - `POST /api/v1/point-stats/reset`：重置采样统计。
- 探针与监控路径：`/metrics`、`/healthz`、`/livez`。

令牌签发与查询、触发器管理、TLS 证书写入与邮件 DKIM 生成均已收敛到 `anydb.*` SQL 函数，函数密钥由 `/api/v1/worker/secret` 管理并向运行时注入，不再保留与 SQL 重复的管理 HTTP 路径。

## 命令行口径

- `anydb token {new,ls,revoke}` 直连 PostgreSQL 执行 `anydb.token_new`、`anydb.token_ls` 与 `anydb.token_revoke`。
- `anydb worker secret {set,ls,rm}` 调用 `/api/v1/worker/secret`，密钥值仅允许从标准输入或 `0600` 文件读取。
- `anydb worker deploy` 调用 `/api/v1/worker/deploy`，`anydb pool ...` 与 `anydb witness ...` 调用对应集群运维接口。
- 纯见证节点的初始化、恢复与本地排障通过本机 `0600` 权限的 `admin.sock` 完成。

命令行用法、令牌来源与接口约定见 [运维命令行与接口说明](./ops.md)。

## 下一步

- [初始化与凭据管理](./init.md)：查看全引擎初始化与根凭据恢复流程。
- [运维命令行与接口说明](./ops.md)：查看 Worker 部署、密钥管理、存储池运维、见证节点共识变更与令牌管理的命令用法。
- [PostgreSQL 开通与权限](../pg/provision.md)：创建组织、数据库与角色。
- [对象存储在线扩容与运维](../storage/ops.md)：了解存储池管理接口。
- [函数运行时开通与部署](../fn/provision.md)：发布函数与管理密钥。
- [触发器调用函数](../fn/trigger.md)：了解 `anydb.invoke`、事件载荷与错误排查。
