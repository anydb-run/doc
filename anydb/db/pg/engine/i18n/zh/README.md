# anydb_pg_engine

嵌入式 PostgreSQL 19 引擎。它将目录、会话、DDL、DML、例程、二级状态和逻辑复制整合为一个由线协议服务器驱动的静态模块。

## 更新统计

`ANALYZE` 按物理表采样，优化器按逻辑表查找统计。列级采样可以单独更新，删除或截断表时按旧物理表前缀清理。

加载器批量读取未命中缓存的表，再批量补齐缺失列。两个批次都按请求顺序关联返回值，条数不符、记录损坏或快照关闭失败时返回错误。补列时还会核对物理表编号和请求的列编号。只有整批解析成功且读取期间缓存未失效，才写入缓存。若缓存已失效，本次查询仍使用自己的快照，后续查询重新读取。

`SYS_STATS` 只接受 `PST0` 第五版。升级已有数据库时，先清除旧表级与列级统计和缓存，再对整表执行 `ANALYZE`。旧格式或损坏记录会使计划生成失败，仅重采部分列可能遗留旧记录。

统计缓存用 `wsieve` 同时限制条目数和总字节数。按组织、数据库和物理表编号查找，命中时无需构造存储键。单表失效直接删除对应项。

缓存用量同时计入原始载荷和恢复后的列数据。稀疏存储的数值计数表恢复后每列占用 32 KiB。超过整核缓存预算的单表统计只服务当前查询。可在统计失效后执行 `EXPLAIN`，比较高频表之外的等值、前缀和范围条件的估计行数与真实行数。

## 解决的问题

PostgreSQL 的执行栈远比线协议本身庞大。将引擎与协议服务器混入同一个应用层 crate，会迫使其他引擎也必须链接此解析器和执行器，导致应用层不断膨胀、难以审计。

本 crate 仅保留 PostgreSQL 引擎部分：

- 目录持久化、组织目录与描述符缓存
- 会话执行：完整的 `parser -> plan -> exec -> sysview -> gen` 流水线
- DDL、DML、分区、索引、触发器及 PL/pgSQL 例程
- 二级状态（HNSW、GIN、全文搜索、溢写）
- 双向逻辑复制与插件扩展宿主

协议无关的 Keyspace、目录变更订阅、GC 及配置来自 [`anydb_runtime`](https://crates.io/crates/anydb_runtime)；线协议服务器来自 `anydb_pg_server`。

## 用法

```rust
use anydb_engine_spi::EngineModuleSpi;
use anydb_pg_engine::PgModule;

assert_eq!(PgModule::KIND, anydb_base::EngineKind::Pg);
```

`PgModule` 接入真实的组织认证、入站复制、`pgoutput` 出站及线协议服务器类型；应用层可直接注册——无需占位桩代码。

## 特性

- 未启用任何特性：引擎核心
- `mock`：启用嵌入式 TiKV/PD 模拟器，用于测试与单节点调试
- `pg_abi`：链接原生 C 扩展宿主
- `builtin_all` 及各独立扩展特性（`pg_trgm`、`pgcrypto`、`uuid_ossp`、`citext`、`unaccent`、`fuzzystrmatch`、`pgvector`、`hstore`）：启用内置扩展

`mock` 在发布构建中被排除。
