# anydb

`anydb` 是 anydb 的嵌入式引擎 crate：在进程内组装「一个 Infra/CDC/GC 核 + N 个 SQL 工作核」，直接调用 catalog、执行器与 TiKV 客户端，跳过 PostgreSQL Wire 编解码。

它解决两类问题：

- 应用或测试需要在同一进程里运行真实的多租户 SQL 引擎，不引入网络与协议开销；
- 守护进程 `anydbd` 需要一块可复用的运行时底座：选核、绑定、跨核失效广播、计费汇聚与优雅关停都集中在这里。

## 快速开始

```rust
use anydb::{AnyDbConfig, AnyDbInstance};

# async fn demo() -> Result<(), Box<dyn core::error::Error>> {
let mut cfg = AnyDbConfig::default();
cfg.worker_core_cnt = 2; // 再加 1 个 Infra 核，共 3 核
let mut instance = AnyDbInstance::new(cfg).await?;

let mut session = instance.session()?;
let out = session.execute("SELECT 1 AS one").await?;
assert_eq!(out.row_li[0][0].as_deref(), Some(b"1".as_slice()));

instance.shutdown().await?;
# Ok(())
# }
```

`AnyDbInstance` 在当前线程只有一个实例槽位。重复创建会返回 `Error::DuplicateInstance`，首实例析构后可以重新创建。

## 核心类型

- `AnyDbInstance`：拥有 Infra 核与 `worker_core_cnt` 个工作核；负责选核、有序 CDC 失效广播、计费与控制队列。
- `SessionHandle`：`!Send` 的嵌入式 SQL 句柄，绑定当前 reactor。语句经 `anydb_parser -> anydb_plan -> anydb_exec` 执行，虚拟表由 `anydb_sysview` 合成，`EXPLAIN` 由 `anydb_gen` 渲染；支持多表 JOIN、`WHERE`、聚合、窗口函数、`ORDER BY`、`MERGE`、`COPY ... TO`、`UPDATE`、`DELETE`、`ON CONFLICT`、显式事务与扩展协议参数。
- `PgTenantAuth`：基于 `TenantPlane` 的登录解析与连接准入，按 TLS SNI、`tenant` 参数、`user@tenant`、默认租户的顺序路由，并通过 `SYS_CONN_LEASE` 在租户/库/角色三层执行连接数上限。
- `EmbedSqlSession`：实现 `SqlSessionSpi`，供 `pg/server` 在 PG Wire 连接上直接驱动。
- `EmbedReplBackend`：实现 `pg/repl` 的 `ReplBackend`；槽位与快照水位通过乐观 Percolator 事务做原子 compare-and-put，变更流来自同一 keyspace 的 CDC。
- `UsageFlushMsg`：`Copy` 计费切片，经 `hio::chan` 从工作核送往 Infra 核。

## 特性门控

`pg` 特性启用完整的 SQL 执行链、Tier-2、全文检索与分区能力，并拉取 `sql/*`、`anydb_fts`、`anydb_partition` 等依赖；`mariadb`、`oracle`、`valkey` 目前只注册各自的 `EngineModuleSpi` 描述符，不引入 SQL 栈。

仅需非 PostgreSQL 引擎时可使用 `--no-default-features --features valkey`（或 `mariadb`、`oracle`）：嵌入层只暴露配置、模块描述、运行时指标与计费切片，`AnyDbInstance`、`EmbedSqlSession` 等 SQL 类型不参与编译。

## 配置

`AnyDbConfig` 覆盖 keyspace、选核、work_mem、TiKV 9 调优、gRPC 压缩、AutoID 缓存、TLS、计费刷写与冷层占位。`pd_endpoint_li` 为空时使用进程内确定性 mock 集群；非空时连接 PD、解析或创建 keyspace、发现 store 并建立真实 TiKV 客户端。

`tls_mode_explicit` 记录模式是否由操作者显式给出：只有推断出的模式会在证书齐全时提升为 `allow`，显式 `disabled` 保持不变。`auto_create_keyspace` 控制 keyspace 缺失时是否创建。

关键约束：

- `default_tenant_timeout` 只是 `CREATE TENANT` 的创建期模板，默认 `0` 表示不限；运行期没有任何全局超时硬上限。
- 会话超时按租户、库、角色、会话四层取非零最小值，`SET ... = 0` 或超大值都无法突破上层非零上限。
- `autoid` 默认 `max_entry = 65536`、`ttl_ms = 60000`、`min_step = 8`、`max_step = 32768`、`max_step_i32 = 4096`。
- `cold_store` 默认 `None`。

## 语句执行语义

- 一条 `SimpleQuery` 可以包含多条语句：`execute_simple` 按解析器给出的语句边界逐条执行，返回每条语句的输出，并在第一条失败处停止。显式事务中的失败会回滚当前事务并进入 `Failed` 状态。`SAVEPOINT`/`RELEASE SAVEPOINT`/`ROLLBACK TO SAVEPOINT` 在当前事务内维护保存点深度，事务外使用返回 `25P01`；`BEGIN ISOLATION LEVEL ...` 按请求的隔离级别开启事务，串行化事务的写偏斜在提交时由谓词校验拒绝并返回 `40001`。
- 挂起的 Portal 在首次 `Execute` 时物化全部行并缓存；后续 `Execute` 只按偏移切片，不会重放 DML。超时在绑定之前检查。
- 数据修改型 CTE 先执行 `WITH ... AS (INSERT/UPDATE/DELETE ... RETURNING ...)`，把返回行物化为 `VALUES` 关系后再执行主语句；不支持没有 `RETURNING` 的修改型 CTE。隐式事务下整个语句在同一事务内提交。
- SQL 游标由 `DECLARE ... CURSOR FOR` 在事务内物化，`FETCH`/`MOVE` 支持 `NEXT`、`PRIOR`、`FIRST`、`LAST`、`ALL`、`FORWARD` 与 `BACKWARD`，`CLOSE` 关闭单个或全部游标；提交或回滚时关闭非持有游标，`WITH HOLD` 返回 `0A000`。
- `now()`、`current_timestamp` 等语句时间在同一语句的所有行与表达式之间保持一致。
- 非 `RETURNING` 的 DML 仍按实际影响行数生成 `INSERT 0 N`、`UPDATE N`、`DELETE N`。
- `ON CONFLICT DO UPDATE` 从冲突行出发只覆盖 `SET` 列，`EXCLUDED` 与目标表列可同时参与表达式；开启 `anydb.on_conflict_defer_autoid` 时，先探测主键与唯一索引冲突，再分配 AutoID，写入失败会回退最后一次分配。同一命令内第二次命中同一冲突目标返回 `21000`，`DO UPDATE`、`DO SELECT` 与 `MERGE` 各自携带 PostgreSQL 原文提示。

## Tier-2 能力

`SessionHandle` 在 planner 之前处理一组扩展语句：

- `DO $$ ... $$`、`CREATE [OR REPLACE] FUNCTION / PROCEDURE ... LANGUAGE plpgsql`、`DROP [FUNCTION|PROCEDURE] [IF EXISTS]`、`CALL` 与无参数的 `SELECT func()` 由 `anydb_plpgsql` 编译执行。当前宿主只执行控制流、赋值、`RAISE` 与表达式，函数体里内嵌 SQL 会返回 `0A000`。
- `CREATE TRIGGER` / `DROP TRIGGER` 登记 `anydb_trigger` 的描述符，`INSERT`/`UPDATE`/`DELETE` 前后按事件各触发一次语句级 `BEFORE`/`AFTER` 触发器；简单查询与扩展查询协议走同一条触发路径，行级与 transition table 触发仍需要执行器行流水线。
- `CREATE TABLE ... PARTITION BY HASH (...) PARTITIONS n` 建立 `anydb_partition` 目录，`partition_for(table, key)` 返回命中的物理分区。
- `to_tsvector(...) @@ to_tsquery(...)` 直接由 `anydb_fts` 求值，参数按顶层逗号切分，字符串内的逗号不会拆开；`LISTEN`/`UNLISTEN`/`NOTIFY` 经引擎内的会话监听表分发，`take_notification_li()` 取出投递。`NOTIFY` 只在事务提交时投递，回滚或语句失败会丢弃暂存项。`rls_visible(table, cmd, ...)` 用 `RlsPolicy`/`RlsPlan` 判定行可见性。

## 拓扑与关停

`new()` 通过 `hio::topo::select_core_li(worker_core_cnt + 1, Placement)` 选核；`pin_cpu_li` 非空时使用 `Placement::PinList`。受限容器拒绝绑定 CPU 时保留所选核并记录一次明确告警。

`run_topology()` 使用 `hio::run_each` 启动真实的 `N + 1` 个绑定线程：每个线程内部调用 `pin_verify`，Infra 核收集各工作核的 `CoreState`，把 `ChangeWatcher` 拆出的接收端点交给对应工作核，压实计费切片，并在真实集群上推进 GC 安全点。工作核各自建立引擎并运行调用方提供的工作循环。

Infra 核独占有序 catalog CDC 流水线、GC 协调与计费压实；工作核之间不共享可写业务状态。`CdcPipeline` 把已提交变更投影为紧凑的 `InvalidationKey`，`ChangeWatcher` 按提交顺序投递到每个工作核的 catalog、租户、AutoID 与分区失效处理器；工作核环形队列满时合并为一次全量失效，恢复后再投递，不静默丢包。嵌入式单线程装配与 `run_topology` 使用同一套 `ChangeWatcher` 端点。

单例槽位是进程级原子标记：同进程的第二个实例返回 `Error::DuplicateInstance`，首个实例析构后释放。`shutdown()` 停止接收工作并释放该标记；不产生残留句柄。
