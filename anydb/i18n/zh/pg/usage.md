# 连接与日常使用

完成 [开通与权限](./provision.md) 后，即可通过标准 PostgreSQL 客户端或语言驱动接入数据库。

## 连接数据库

使用标准 `psql` 客户端连接单机开发实例：

```sh
PGPASSWORD=change-me-now psql -h 127.0.0.1 -p 5432 -U anydb -d anydb -c "SELECT version();"
```

`psycopg`、`pg`、`sqlx`、JDBC 等常见驱动直接按标准 PostgreSQL 连接串接入即可。

未安装 `psql` 时，可以直接使用自带的 `anydb shell` 执行交互式会话或单条 SQL：

```sh
PGPASSWORD=change-me-now anydb --host 127.0.0.1 --port 5432 --no-tls --user anydb --database anydb \
  shell -c "SELECT 1;"
```

`anydb` 命令行同时支持 `--format table`、`--format json`、`--format csv` 三种输出格式，也可以通过 `--config <路径>` 读取 NestedText 格式的客户端配置文件。

## 向量检索与全文检索示例

启用 `vector` 扩展后建表与检索：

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

在配置目录启用 `cron.nt` 后，可以直接通过 `cron` 模式（兼容 `pg_cron`）的函数与视图管理定时 SQL 任务：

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

- [对象存储开通与部署](../storage/provision.md)：在同一套底座上启用 S3 对象存储。
- [触发器调用函数](../fn/trigger.md)：在表变更后异步调用函数运行时。
- [配置文件参考](../deploy/config.md)：查看 `pg.nt`、`cron.nt` 与用量计量配置项。
