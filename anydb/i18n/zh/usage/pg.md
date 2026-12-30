# PostgreSQL 使用指南

AnyDB 默认在 `5432` 端口监听 PostgreSQL 线协议（由 `pg.nt` 控制），兼容标准 `psql` 与各类语言驱动。

在完成 [初始化与凭据管理](./init.md) 后，即可按本篇操作连接数据库、管理多组织资源并使用内置扩展。

## 连接数据库

使用标准 `psql` 客户端连接单机开发实例：

```sh
PGPASSWORD=change-me-now psql -h 127.0.0.1 -p 5432 -U anydb -d anydb -c "SELECT version();"
```

`psycopg`、`pg`、`sqlx`、JDBC 等常见驱动也直接按标准 PostgreSQL 连接串接入即可。

未安装 `psql` 时，可以直接使用自带的 `anydb shell` 执行交互式会话或单条 SQL：

```sh
PGPASSWORD=change-me-now anydb --host 127.0.0.1 --port 5432 --no-tls --user anydb --database anydb \
  shell -c "SELECT 1;"
```

`anydb` 命令行同时支持 `--format table`、`--format json`、`--format csv` 三种输出格式，也可以通过 `--config <路径>` 读取 NestedText 格式的客户端配置文件。

如需快速探测 PostgreSQL 协议栈是否就绪，运行诊断命令：

```sh
anydb --host 127.0.0.1 --port 5432 doctor --engine pg
```

## 多组织、多数据库与角色管理

AnyDB 采用三级逻辑隔离结构：组织（Org，对应独立租户边界）、数据库（Database）、表与角色（Role）。

可以通过 `anydb` 命令行完成常用管理操作（以下示例假设已通过环境变量设置 `PGPASSWORD`）。

管理组织与组织级超时、传输安全策略：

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

在指定组织内管理数据库：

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

在指定组织内管理角色（注意创建新角色密码使用 `--role-password`，与全局登录密码参数 `--password` 区分）：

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

## 向量检索、全文检索与内置扩展

AnyDB 用 Rust 重写了常用的 PostgreSQL 扩展并内置编译，无需额外安装 `.so` 文件，直接执行 `CREATE EXTENSION` 即可启用：

- `vector`（向量检索）
- `pg_trgm`（三元组相似匹配）
- `pgcrypto`（摘要与加解密函数）
- `uuid-ossp`（UUID 生成）
- `citext`（大小写不敏感文本）
- `hstore`（键值对类型）
- `unaccent`（去变音符号）
- `fuzzystrmatch`（模糊字符串匹配）

向量检索示例：

```sql
CREATE EXTENSION IF NOT EXISTS vector;

CREATE TABLE doc_chunk (
  id bigserial PRIMARY KEY,
  content text,
  embedding vector(3)
);

INSERT INTO doc_chunk (content, embedding)
VALUES ('AnyDB 向量检索', '[0.1, 0.2, 0.3]');

SELECT id, content, embedding <=> '[0.1, 0.2, 0.25]' AS distance
FROM doc_chunk
ORDER BY embedding <=> '[0.1, 0.2, 0.25]'
LIMIT 5;
```

三元组相似度与全文检索示例：

```sql
CREATE EXTENSION IF NOT EXISTS pg_trgm;

CREATE INDEX doc_chunk_fts_idx ON doc_chunk USING gin (to_tsvector('simple', content));

SELECT id, content
FROM doc_chunk
WHERE to_tsvector('simple', content) @@ to_tsquery('simple', 'AnyDB');
```

## 定时任务

在配置目录启用 `cron.nt` 后，可以直接通过兼容 `pg_cron` 的函数与视图管理定时 SQL 任务：

```sql
SELECT cron.schedule(
  'nightly-cleanup',
  '0 3 * * *',
  $$DELETE FROM logs WHERE created_at < now() - interval '30 days'$$
);

SELECT jobid, schedule, command, active FROM cron.job;

SELECT jobid, status, return_message, start_time, end_time FROM cron.job_run_details;
```

如需在指定数据库创建任务，使用 `cron.schedule_in_database`。

## 逻辑复制、用量与账单查询

查看逻辑复制状态与校验源端和目标端的数据一致性：

```sh
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.note --pk id --target-host 10.0.0.2 --target-port 5432
```

按组织、数据库或用户查看计量用量，以及查询和导出账单视图：

```sh
anydb usage org
anydb usage database
anydb usage user

anydb billing current
anydb billing hourly
anydb billing daily
anydb billing export --kind daily --out billing.csv
```

## 下一步

- [S3 对象存储使用指南](./s3.md)：在同一套底座上通过 S3 协议读写对象。
- [初始化与凭据管理](./init.md)：查看全引擎统一初始化与根凭据恢复流程。
- [触发器调用 Worker](./trigger.md)：了解如何用 SQL 触发器异步调用 Worker。
- [控制面分工与令牌](./control.md)：了解哪些服务通过数据库开通、哪些通过接口管理。
- [配置文件参考](../config.md)：查看 `pg.nt`、`cron.nt` 与用量计量配置项。
