# 控制面分工与令牌

AnyDB 把管理操作拆成两条路径：

- 业务资源与租户自助配置走 PostgreSQL SQL，方便应用后端和函数运行时在同一个数据库连接里完成开户与配置。
- 代码制品上传与集群底层运维走 HTTP 管理接口，避免把代码包、裸盘操作和密文私钥塞进普通表写入。

## 统一身份与权限底座

AnyDB 在底层表和各协议前端之间提供统一的身份与授权模型，所有控制面身份共用同一套系统表：

- `anydb.db_user`：统一登录身份（用户、角色、服务账号与系统身份），按 `tenant_id` 隔离。
- `anydb.db_user_pg` 与 `anydb.db_user_member`：挂在 `db_user` 上的 PostgreSQL 属性投影与角色继承关系。
- `anydb.credential`：保存各协议凭证，`verifier` 字段在 SQL 中隐藏；不同协议保留各自握手所需的校验材料（PostgreSQL 使用 SCRAM-SHA-256，S3 使用 SigV4 密钥，HTTP 通用令牌使用 SHA-256 摘要）。
- `anydb.grant`：按 `(tenant_id, resource_id, db_user_id)` 记录能力位图权限。

邮件终端邮箱账号（`mail_account`）属于业务终端用户，继续与控制面身份解耦，不混入 `db_user`。

## 统一令牌模型

为消除历史多套令牌并存的问题，AnyDB 以统一的 `adb1` 自路由 Bearer 令牌取代旧版部署令牌与日常静态管理令牌，不保留向下兼容：

- 令牌格式为 `adb1.<tenant_id>.<key_id>.<secret>`，明文仅在签发响应中返回一次。
- 鉴权采用交集模型：每次请求实时取「所属 `db_user` 当前 `grant` 权限」与「令牌自身收窄范围」的交集；撤销授权、冻结账号、禁用凭证或超过过期时间后，令牌立即失效。
- 集群运维权限（存储池扩容、共识成员变更、统计重置等）并入根租户的 `CAP_CLUSTER_ADMIN` 权限位，日常运维不再依赖配置文件中的静态管理令牌；首次初始化与应急恢复统一走 `anydb init` 与本机 `0600` 管理套接字 `anydb recover-root`。
- 令牌生命周期将同时通过 SQL 扩展（`auth.create_token`、`auth.list_tokens`、`auth.revoke_token`）、HTTP 接口（`GET / POST / DELETE /api/v1/token`）以及 `anydb init` 初始签发提供。

## 当前已可通过数据库管理的能力

连接 PostgreSQL 后，当前版本已支持直接开通或配置以下服务：

- 组织、数据库、模式与角色：使用 `CREATE ORG`、`CREATE DATABASE`、`CREATE SCHEMA`、`CREATE ROLE`、`CREATE EXTENSION`。
- 权限与资源目录：按当前租户作用域受控写入 `anydb.db_user`、`anydb.db_user_member`、`anydb.grant`、`anydb.resource`。
- 定时任务：启用 `pg_cron` 扩展，通过 `cron.schedule`、`cron.schedule_in_database`、`cron.alter_job`、`cron.unschedule` 或受控表 `anydb.cron_job` 管理任务。
- 触发器规则：通过 `CREATE TRIGGER ... EXECUTE FUNCTION anydb.invoke('/函数名/子路径')` 或受控表 `anydb.trigger_rule` 配置事件回调；失败记录从只读表 `anydb.trigger_error` 查询。
- 邮件服务：使用内置 `anydb_mail` 扩展提供的 `mail.enable_service`、`mail.bind_domain`、`mail.verify_domain`、`mail.set_domain_mode`、`mail.add_forward_dest`、`mail.verify_forward_dest`、`mail.resend_forward_verify`、`mail.remove_forward_dest`、`mail.set_route`、`mail.upsert_quota_group`、`mail.assign_quota_group`、`mail.upsert_account` 完成开通与日常配置，并从邮件只读视图查看域名、路由、配额、流量与投递日志。
- 权威域名解析：启用 `dns` 特性后，可通过 `anydb.dns_zone` 与 `anydb.dns_record` 管理区域与解析记录。

## 只读系统表与敏感字段

以下系统表在 PostgreSQL 中仅支持只读查询，确保凭证哈希与信封加密不绕过服务端校验：

- `anydb.tenant`：租户生命周期通过 `CREATE ORG` 等语句或控制面操作。
- `anydb.credential`：隐藏密钥验证字段，禁止在 SQL 层直接写入明文凭证。
- `anydb.worker_secret`：保存信封加密后的函数密钥。
- `anydb.tls_cert_store`：保存加密后的 TLS 证书与私钥。
- 运行态与计量表：如 `anydb.usage_*`、`anydb.outbox`、`anydb.cron_run`、`anydb.trigger_error`、`anydb.dns_alloc`。

## 通过 HTTP 接口管理的能力

管理端口按调用场景分为两类路径：

- 租户部署与开发路径（供网站控制台、命令行工具或持续集成流水线调用）：
  - `POST /api/v1/worker/deploy`：上传并发布函数代码与绑定配置。
  - `GET / POST / DELETE /api/v1/worker/secret`：读写与删除信封加密的函数密钥。
  - `GET / POST / PATCH / DELETE /api/v1/trigger/rule`、`GET /api/v1/trigger/error`、`POST /api/v1/trigger/emit`、`POST /api/v1/trigger/replay`：触发器规则管理、测试发送与失败重放。
- 集群运维路径（仅限根租户运维权限调用，建议仅在内网或管理网开放）：
  - `POST /api/v1/obj/pool/expand/preflight`、`expand`、`weight`、`drain`、`drive`：对象存储池预检、在线热扩容、权重引流、排空与盘状态管理。
  - `GET /api/v1/witness/status`、`POST /api/v1/witness/add-candidate`、`begin-reconfig`：共识成员状态查询与变更。
  - `POST /api/v1/tls-cert/upsert`：写入并热加载 TLS 证书。
  - `POST /api/v1/mail/dkim/ensure`：确保域名的 DKIM 密钥并获取需要配置的 DNS TXT 记录。
  - `POST /api/v1/point-stats/reset`：重置采样统计。

上述路径统一校验 `adb1` 令牌与对应权限位，不再接受旧令牌格式或匿名重置请求；令牌由 `anydb init`、`anydb recover-root` 或 `auth.*` 入口签发。

上述管理 HTTP 接口已提供 `anydb` 命令行子命令入口，包括 `anydb worker deploy`、`anydb pool {status,weight,drain,drive,expand}`、`anydb witness {status,add-candidate,begin-reconfig}` 与 `anydb token {create,list,revoke}`，命令行用法、令牌来源与接口约定见 [运维命令行与接口说明](./ops.md)。

## 后续补齐内容

以下能力将在后续版本陆续上线，同步更新本文档前请按上文当前方式调用：

- 在 SQL 侧通过内置加密与控制函数补齐租户级 S3 访问密钥签发与吊销、`mail.ensure_dkim`、TLS 证书写入、函数密钥管理以及触发器发送与重放。
- 为 `anydb.dns_zone` 与 `anydb.dns_record` 补齐受控 DML 的领域校验规则。

## 下一步

- [初始化与凭据管理](./init.md)：查看全引擎初始化与根凭据恢复流程。
- [运维命令行与接口说明](./ops.md)：查看 Worker 部署、存储池运维、见证节点共识变更与令牌管理的命令用法。
- [PostgreSQL 开通与权限](../pg/provision.md)：创建组织、数据库与角色。
- [对象存储在线扩容与运维](../storage/ops.md)：了解存储池管理接口。
- [函数运行时开通与部署](../fn/provision.md)：发布函数与管理密钥。
- [触发器调用函数](../fn/trigger.md)：了解 `anydb.invoke`、事件载荷与错误排查。
