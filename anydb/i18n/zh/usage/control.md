# 控制面分工与接口

AnyDB 把管理操作拆成两条路径：与租户业务强相关的资源配置直接通过 PostgreSQL SQL 完成；代码包上传和集群底层运维通过 HTTP 管理接口完成。

这样划分可以让应用后端或 Worker 在同一个数据库连接里完成开户与配置，同时避免把代码制品、裸盘操作和密文私钥直接暴露成普通表写入。

## 通过数据库管理的能力

连接 PostgreSQL 后，当前版本已支持直接开通或配置以下服务：

- 组织、数据库、模式与角色：使用 `CREATE ORG`、`CREATE DATABASE`、`CREATE SCHEMA`、`CREATE ROLE`、`CREATE EXTENSION`。
- 权限与资源目录：按当前租户作用域受控写入 `anydb.db_user`、`anydb.db_user_member`、`anydb.grant`、`anydb.resource`。
- 定时任务：启用 `pg_cron` 扩展，通过 `cron.schedule`、`cron.schedule_in_database`、`cron.alter_job`、`cron.unschedule` 或受控表 `anydb.cron_job` 管理任务。
- 触发器规则：通过 `CREATE TRIGGER ... EXECUTE FUNCTION anydb.invoke('/worker/path')` 或受控表 `anydb.trigger_rule` 配置事件回调；失败记录从只读表 `anydb.trigger_error` 查询。
- 邮件服务：使用内置 `anydb_mail` 扩展提供的 `mail.enable_service`、`mail.bind_domain`、`mail.verify_domain`、`mail.set_domain_mode`、`mail.add_forward_dest`、`mail.verify_forward_dest`、`mail.resend_forward_verify`、`mail.remove_forward_dest`、`mail.set_route`、`mail.upsert_quota_group`、`mail.assign_quota_group`、`mail.upsert_account` 完成开通与日常配置，并从邮件只读视图查看域名、路由、配额、流量与投递日志。
- 权威域名解析：启用 `dns` 特性后，可通过 `anydb.dns_zone` 与 `anydb.dns_record` 管理区域与解析记录。

## 只读系统表与敏感字段

以下系统表在 PostgreSQL 里仅支持只读查询，用于保证凭证哈希与信封加密不绕过服务端校验：

- `anydb.tenant`：租户生命周期通过 `CREATE ORG` 等语句或控制面操作。
- `anydb.credential`：隐藏密钥验证字段，避免在 SQL 层直接写入明文凭证。
- `anydb.worker_secret`：保存信封加密后的 Worker 密钥。
- `anydb.tls_cert_store`：保存加密后的 TLS 证书与私钥。
- 运行态与计量表：如 `anydb.usage_*`、`anydb.outbox`、`anydb.cron_run`、`anydb.trigger_error`、`anydb.dns_alloc`。

## 通过 HTTP 接口管理的能力

管理端口按鉴权范围分为两类路径：

- 租户部署路径（使用租户部署凭证，供网站控制台、命令行工具或持续集成流水线调用）：
  - `POST /api/v1/worker/deploy`：上传并发布 Worker 代码与路由绑定。
  - `GET / POST / DELETE /api/v1/worker/secret`：读写与删除信封加密的 Worker 密钥。
  - `GET / POST / PATCH / DELETE /api/v1/trigger/rule`、`GET /api/v1/trigger/error`、`POST /api/v1/trigger/emit`、`POST /api/v1/trigger/replay`：触发器规则管理、测试发送与失败重放。
- 集群运维路径（使用集群管理员令牌，仅建议在内网或管理网开放）：
  - `POST /api/v1/obj/pool/expand/preflight`、`expand`、`weight`、`drain`、`drive`：对象存储池预检、在线热扩容、权重引流、排空与盘状态管理。
  - `GET /api/v1/witness/status`、`POST /api/v1/witness/add-candidate`、`begin-reconfig`：共识成员状态查询与变更。
  - `POST /api/v1/tls-cert/upsert`：写入并热加载 TLS 证书。
  - `POST /api/v1/mail/dkim/ensure`：确保域名的 DKIM 密钥并获取需要配置的 DNS TXT 记录。

## 后续补齐计划

以下能力将在后续版本中继续打通，在文档同步更新前请按上文现有方式调用：

- 在 SQL 侧通过内置加密与控制函数补齐租户级 S3 访问密钥签发与吊销、`mail.ensure_dkim`、TLS 证书写入、Worker 密钥管理以及触发器发送与重放。
- 为 `anydb.dns_zone` 与 `anydb.dns_record` 补齐受控 DML 的领域校验规则。
- 为 Worker 部署、存储池运维与共识变更补充统一的命令行子命令包装。

## 下一步

- [初始化与凭据管理](./init.md)：查看全引擎初始化与根凭据恢复流程。
- [PostgreSQL 使用指南](./pg.md)：查看数据库连接、组织管理与常用扩展用法。
- [S3 对象存储使用指南](./s3.md)：查看 S3 网关接入方式。
