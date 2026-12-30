# 开通与权限

在完成 [初始化与凭据管理](../deploy/init.md) 后，可以通过配置 `pg.nt` 启用 PostgreSQL 协议监听（默认端口 `5432`），并按「组织 → 数据库 → 角色」的层级为业务或租户开通数据库资源。PostgreSQL 自定义模式仅保留两个：`cron`（兼容 `pg_cron`）与 `anydb`。

## 启用 PostgreSQL 服务

在配置目录（默认 `/etc/anydb`）下确保存在 `pg.nt`：

```nt
enabled: true
listen: 0.0.0.0:5432
```

如需独立配置数据库 TLS 证书、超时或连接上限，详见 [配置文件参考](../deploy/config.md)。

启动后可通过诊断命令确认协议栈就绪：

```sh
anydb --host 127.0.0.1 --port 5432 doctor --engine pg
```

## 管理组织

组织（Org）对应独立的租户隔离边界，每个组织可独立配置语句超时、事务空闲超时与传输安全策略。

以下示例假设已通过环境变量设置 `PGPASSWORD`：

```sh
# 创建组织并限制单条语句最长执行时间
anydb --host 127.0.0.1 --port 5432 --no-tls --user anydb --database anydb \
  org create acme --if-not-exists --statement-timeout 30s

# 查看组织列表
anydb --host 127.0.0.1 --port 5432 --no-tls --user anydb --database anydb \
  org list

# 调整超时上限或强制启用 TLS
anydb --host 127.0.0.1 --port 5432 --no-tls --user anydb --database anydb \
  org set-timeout acme --statement-timeout 15s --idle-in-transaction-timeout 60s

anydb --host 127.0.0.1 --port 5432 --no-tls --user anydb --database anydb \
  org set-tls acme require

# 删除组织及其下属资源
anydb --host 127.0.0.1 --port 5432 --no-tls --user anydb --database anydb \
  org drop acme --cascade
```

在 SQL 会话中也可以直接使用 `CREATE ORG`、`ALTER ORG`、`DROP ORG` 管理组织。

## 创建数据库

在指定组织内创建与调整数据库：

```sh
# 创建数据库
anydb --host 127.0.0.1 --port 5432 --no-tls --user anydb --org acme \
  database create app_db --max-conn 50 --statement-timeout 10s

# 列出数据库
anydb --host 127.0.0.1 --port 5432 --no-tls --user anydb --org acme \
  database list

# 修改连接上限
anydb --host 127.0.0.1 --port 5432 --no-tls --user anydb --org acme \
  database alter app_db --max-conn 100
```

## 创建角色与登录授权

在指定组织内创建可登录角色时，注意新角色口令参数为 `--role-password`，与全局登录口令参数 `--password` 区分：

```sh
# 创建可登录角色
anydb --host 127.0.0.1 --port 5432 --no-tls --user anydb --org acme \
  role create app_user --login --role-password 'user-pass' --conn-limit 20

# 查看与删除角色
anydb --host 127.0.0.1 --port 5432 --no-tls --user anydb --org acme \
  role list

anydb --host 127.0.0.1 --port 5432 --no-tls --user anydb --org acme \
  role drop app_user
```

租户角色登录时，在用户名中使用 `role@org` 格式指定所属组织：

```sh
PGPASSWORD='user-pass' psql -h 127.0.0.1 -p 5432 -U 'app_user@acme' -d app_db
```

身份与授权统一复用 PostgreSQL 原生语句，账号停用与恢复使用 `ALTER ROLE <role> NOLOGIN` 与 `ALTER ROLE <role> LOGIN`：

```sql
-- 创建角色并授予租户管理员预定义角色
CREATE ROLE app_user LOGIN PASSWORD 'user-pass';
GRANT anydb_tenant_admin TO app_user;

-- 停用与恢复登录
ALTER ROLE app_user NOLOGIN;
ALTER ROLE app_user LOGIN;
```

预定义系统管理员角色为 `anydb_tenant_admin` 与 `anydb_cluster_admin`，其中 `anydb_cluster_admin` 仅根租户可用，且两者禁止 `ALTER ROLE` 与 `DROP ROLE`。全部 `anydb.*` 系统表对 SQL 严格只读，仅支持 `SELECT`；`anydb.db_user`、`anydb.db_user_pg`、`anydb.db_user_member` 与 `anydb.grant` 等表由原生角色语句与 `anydb.*` 控制面函数维护，不再支持直接 `INSERT`、`UPDATE` 或 `DELETE`。

## 启用内置扩展

AnyDB 用 Rust 重写了常用的 PostgreSQL 扩展并内置编译，无需额外安装 `.so` 文件，直接执行 `CREATE EXTENSION` 即可启用：

- `vector`：向量检索
- `pg_trgm`：三元组相似匹配
- `pgcrypto`：摘要与加解密函数
- `uuid-ossp`：UUID 生成
- `citext`：大小写不敏感文本
- `hstore`：键值对类型
- `unaccent`：去变音符号
- `fuzzystrmatch`：模糊字符串匹配

如需启用定时任务，在配置目录开启 `cron.nt` 后即可使用 `cron` 模式（兼容 `pg_cron`）的函数与视图。

## 下一步

- [连接与日常使用](./usage.md)：使用 `psql`、语言驱动、向量检索、定时任务与账单查询。
- [Valkey 开通与授权](../valkey/provision.md) 使用现有账号配置逻辑库和键前缀。
- [触发器调用函数](../fn/trigger.md)：在表变更后异步调用函数运行时。
- [控制面分工与令牌](../deploy/control.md)：了解数据库与 HTTP 接口分工。
