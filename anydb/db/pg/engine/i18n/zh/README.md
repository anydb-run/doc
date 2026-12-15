# anydb_pg_engine

进程内 PostgreSQL 19 引擎。它把目录、会话、DDL、DML、例程、二层状态与逻辑复制组装成可被线协议服务器驱动的静态模块。

## 它解决什么问题

PostgreSQL 的执行栈远大于线协议本身。把引擎与协议服务器混在一个应用层包里，会让其他引擎被迫链接这套解析器与执行器，也让应用层膨胀到难以审查。

本 crate 只保留 PostgreSQL 引擎部分：

- 目录持久化、组织目录与描述符缓存
- 会话执行 `parser -> plan -> exec -> sysview -> gen` 全链路
- DDL、DML、分区、索引、触发器与 PL/pgSQL 例程
- 二层状态（HNSW、GIN、全文检索、溢写）
- 双向逻辑复制与插件扩展宿主

协议无关的 Keyspace、目录变更订阅、GC 与配置来自 [`anydb_runtime`](https://crates.io/crates/anydb_runtime)；线协议服务器来自 `anydb_pg_server`。

## 使用方式

```rust
use anydb_engine_spi::EngineModuleSpi;
use anydb_pg_engine::PgModule;

assert_eq!(PgModule::KIND, anydb_base::EngineKind::Pg);
```

`PgModule` 绑定真实的组织认证、入站复制、`pgoutput` 出站与线协议服务器类型，应用层直接注册，无需占位实现。

## 语句限时与归属

简单查询逐条计量，嵌入式批量输入的切分开销归首条语句。扩展协议分别计量解析和绑定，同一游标分次取数共用执行预算。等待客户端继续取数的时间不计入 CPU。

计算组取自认证时绑定的用户，执行 `SET ROLE` 不改变预算。诊断用量仍按登录角色汇总。远端 TiKV CPU 单独记录。执行器检测到组限时耗尽时返回 `57014`，显式事务需要回滚。协议层预切分和分块导入导出的完整计量仍在接入。

PL/pgSQL 外层函数调用 SQL 函数时共用本次预算。普通调用与定义者权限调用都先验证宽松预算下能成功执行，再验证低预算下返回 CPU 超限。两层 PL/pgSQL 函数直接嵌套时仍可能出现找不到函数的错误。

`COPY` 的未知格式值按[PostgreSQL 19](https://github.com/postgres/postgres/blob/REL_19_STABLE/src/backend/commands/copy.c#L586-L587) 返回 `22023`。无法识别的选项名返回 `42601`。

## 特性

- 空特性：引擎本体
- `mock`：启用进程内 TiKV/PD 模拟器，供测试与单机调试
- `pg_abi`：链接原生 C 扩展宿主
- `builtin_all` 与单项扩展特性（`pg_trgm`、`pgcrypto`、`uuid_ossp`、`citext`、`unaccent`、`fuzzystrmatch`、`pgvector`、`hstore`）：启用内置扩展

`mock` 不会进入发布构建。
