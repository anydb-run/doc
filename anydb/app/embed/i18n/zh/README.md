# anydb

`anydb` 是 anydb 的嵌入式引擎 crate：它在进程内组装"一个 Infra/CDC/GC 核心 + N 个 SQL 工作核心"，直接调用目录、执行器和 TiKV 客户端，绕过 PostgreSQL Wire 的编码/解码。

它解决两类问题：

- 应用或测试需要在同一进程中运行一个真实的多租户 SQL 引擎，且无需承担网络或协议开销；
- `anydbd` 守护进程需要一个可复用的运行时基座：核心选择、绑定、跨核心失效广播、计费聚合以及优雅关机均集中于此。

## 快速入门

```rust
use anydb::{AnyDbConfig, AnyDbInstance};

# async fn demo() -> Result<(), Box<dyn core::error::Error>> {
let mut cfg = AnyDbConfig::default();
cfg.worker_core_cnt = 2; // 增加 1 个 Infra 核心，共 3 个核心
let mut instance = AnyDbInstance::new(cfg).await?;

let mut session = instance.session()?;
let out = session.execute("SELECT 1 AS one").await?;
assert_eq!(out.row_li[0][0].as_deref(), Some(b"1".as_slice()));

instance.shutdown().await?;
# Ok(())
# }
```

`AnyDbInstance` 每个线程仅有一个实例槽位。重复创建将返回 `Error::DuplicateInstance`；首个实例被释放后方可重新创建。

## 核心类型

- `AnyDbInstance`：拥有 Infra 核心和 `worker_core_cnt` 个工作核心；负责核心选择、有序 CDC 失效广播、计费及控制队列。
- `SessionHandle`：绑定到当前 Reactor 的 `!Send` 嵌入式 SQL 句柄。语句通过 `anydb_parser -> anydb_plan -> anydb_exec` 执行；虚拟表由 `anydb_sysview` 合成，`EXPLAIN` 由 `anydb_gen` 渲染。支持多表 JOIN、`WHERE`、聚合、窗口函数、`ORDER BY`、`MERGE`、`COPY ... TO`、`UPDATE`、`DELETE`、`ON CONFLICT`、显式事务及扩展协议参数。
- `PgOrgAuth`：基于 `OrgPlane` 的登录解析与连接准入，按 TLS SNI、`org` 参数、`user@org`、默认租户的顺序路由，并通过 `SYS_CONN_LEASE` 在租户/数据库/角色级别强制执行连接限制。
- `EmbedSqlSession`：实现 `SqlSessionSpi`，使 `pg/server` 可直接通过 PG Wire 连接驱动。
- `EmbedReplBackend`：实现 `pg/repl` 中的 `ReplBackend`；槽位与快照水位线使用乐观 Percolator 事务实现原子的比较并置（CAS），变更流源自同一键空间的 CDC。
- `UsageFlushMsg`：由工作核心通过 `hio::chan` 发送至 Infra 核心的 `Copy` 计费切片。

## 功能开关

`pg` 功能可启用完整的 SQL 执行链、Tier-2、全文搜索和分区功能，并引入 `sql/*`、`anydb_fts` 和 `anydb_partition` 等依赖项；而 `mariadb`、`oracle` 和 `valkey` 目前仅注册其各自的 `EngineModuleSpi` 描述符，不会引入 SQL 栈。

当仅需非 PostgreSQL 引擎时，请使用 `--no-default-features --features valkey`（或 `mariadb`、`oracle`）：此时嵌入式层仅暴露配置、模块描述符、运行时指标和计费切片，而 `AnyDbInstance` 和 `EmbedSqlSession` 等 SQL 类型则不会被编译进来。

## 配置

`AnyDbConfig` 涵盖键空间、核心选择、工作内存、TiKV 9 调优、gRPC 压缩、AutoID 缓存、TLS、计费刷写以及冷存储占位符。当 `pd_endpoint_li` 为空时，将使用进程内的确定性模拟集群；当非空时，则会连接 PD、解析或创建键空间、发现存储节点并建立真实的 TiKV 客户端。

`tls_mode_explicit` 用于记录该模式是否由操作员显式指定：当证书可用时，仅推断出的模式会被提升为 `allow`，而显式指定的 `disabled` 则保持不变。`auto_create_keyspace` 用于控制是否在键空间缺失时自动创建。

键约束：

- `default_org_timeout` 仅作为 `CREATE ORG` 创建时的模板；默认的 `0` 表示无限制。运行时不存在全局超时硬上限。
- 会话超时由组织、数据库、角色和会话各层级中非零的最小值决定；`SET ... = 0` 或过大的值无法覆盖非零的上级层级上限。
- `autoid` 默认值：`max_entry = 65536`、`ttl_ms = 60000`、`min_step = 8`、`max_step = 32768`、`max_step_i32 = 4096`。
- `cold_store` 默认为 `None`。

## 语句执行语义

- `SimpleQuery` 可包含多条语句：`execute_simple` 按解析器提供的边界逐条执行这些语句，返回每条语句的输出，并在首个失败处停止。显式事务内的失败将回滚当前事务并进入 `Failed` 状态。`SAVEPOINT`/`RELEASE SAVEPOINT`/`ROLLBACK TO SAVEPOINT` 在当前事务内维护保存点深度；在事务外使用它们将返回 `25P01`。`BEGIN ISOLATION LEVEL ...` 以请求的隔离级别开启事务；可串行化事务中的写偏差在提交时通过谓词校验被拒绝，并返回 `40001`。
- 待处理的 Portal 在首次 `Execute` 时物化并缓存所有行；后续 `Execute` 调用仅按偏移量截取结果，不重放 DML。超时在绑定前进行检查。
- 数据修改 CTE 先执行 `WITH ... AS (INSERT/UPDATE/DELETE ... RETURNING ...)`，将返回的行物化为 `VALUES` 关系，然后执行主语句；不含 `RETURNING` 的修改型 CTE 不受支持。在隐式事务下，整条语句在同一事务中提交。
- SQL 游标通过 `DECLARE ... CURSOR FOR` 在事务内物化。`FETCH`/`MOVE` 支持 `NEXT`、`PRIOR`、`FIRST`、`LAST`、`ALL`、`FORWARD` 和 `BACKWARD`。`CLOSE` 关闭单个游标或所有游标。非持有游标在提交或回滚时关闭。`WITH HOLD` 返回 `0A000`。
- 语句时间戳（如 `now()` 和 `current_timestamp`）在同一语句内的所有行和表达式之间保持一致。
- 不含 `RETURNING` 的 DML 仍会根据实际影响的行数生成 `INSERT 0 N`、`UPDATE N` 和 `DELETE N`。
- `ON CONFLICT DO UPDATE` 仅用冲突行的值覆盖 `SET` 子句中的列。`EXCLUDED` 和目标表的列均可参与表达式计算。启用 `anydb.on_conflict_defer_autoid` 时，先检测主键和唯一索引冲突，再分配 AutoID。写入失败将回滚最近一次 AutoID 分配。同一命令内对相同冲突目标的第二次命中返回 `21000`。`DO UPDATE`、`DO SELECT` 和 `MERGE` 各自携带 PostgreSQL 原生的错误消息。

## 二级能力

`SessionHandle` 在规划器之前处理一组扩展语句：

- `DO $$ ... $$`、`CREATE [OR REPLACE] FUNCTION / PROCEDURE ... LANGUAGE plpgsql`、`DROP [FUNCTION|PROCEDURE] [IF EXISTS]`、`CALL` 以及无参 `SELECT func()` 由 `anydb_plpgsql` 编译并执行。当前宿主仅执行控制流、赋值、`RAISE` 及表达式。函数体中嵌入的 SQL 将返回 `0A000`。
- `CREATE TRIGGER`/`DROP TRIGGER` 为 `anydb_trigger` 注册描述符。在 `INSERT`/`UPDATE`/`DELETE` 之前和之后，语句级 `BEFORE`/`AFTER` 触发器每次事件触发一次。简单查询协议和扩展查询协议共享相同的触发器路径。行级触发器和过渡表触发器仍需执行器的行流水线支持。
- `CREATE TABLE ... PARTITION BY HASH (...) PARTITIONS n` 会创建一个 `anydb_partition` 目录。`partition_for(table, key)` 返回匹配的物理分区。
- `to_tsvector(...) @@ to_tsquery(...)` 由 `anydb_fts` 直接求值。参数按顶层逗号分隔，字符串内的逗号不作分割。`LISTEN`/`UNLISTEN`/`NOTIFY` 通过引擎的会话监听表进行分发。`take_notification_li()` 检索并投递通知。`NOTIFY` 仅在事务提交时投递。回滚或语句失败时丢弃待处理项。`rls_visible(table, cmd, ...)` 使用 `RlsPolicy`/`RlsPlan` 判定行可见性。

## 拓扑与关闭

`new()` 通过 `hio::topo::select_core_li(worker_core_cnt + 1, Placement)` 选择核心。当 `pin_cpu_li` 非空时，使用 `Placement::PinList`。若在受限容器中 CPU 绑定被拒绝，则保留所选核心并记录一条明确的警告日志。

`run_topology()` 使用 `hio::run_each` 启动实际的 `N + 1` 个绑定线程。每个线程内部调用 `pin_verify`。Infra 核心从所有工作核心收集 `CoreState`，将 `ChangeWatcher` 拆分出的接收端点交给对应的工作核心，完成计费切片，并在真实集群上推进 GC 安全点。每个工作核心构建自己的引擎并运行调用方提供的工作循环。

Infra 核心独占有序目录 CDC 管道、GC 协调及账单结算。工作核心之间不共享可写入的业务状态。`CdcPipeline` 将已提交的变更投影为紧凑的 `InvalidationKey` 条目。`ChangeWatcher` 按提交顺序将条目分发给各工作核心的目录、组织、AutoID 及分区失效处理器。当某工作核心的环形队列满时，更新会被合并为一次全量失效通知，并在恢复后交付，不会静默丢失。嵌入式单线程汇编与 `run_topology` 共享相同的 `ChangeWatcher` 端点。

单例插槽为进程级原子标志。同一进程中创建第二个实例时将返回 `Error::DuplicateInstance`。第一个实例被释放后，该标志随之解除。`shutdown()` 停止接收任务并释放该标志，不会产生任何残留句柄。
