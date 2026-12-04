# anydb_plan

PostgreSQL 19 语义绑定与 TiKV 9 成本优化器。

它把解析器输出的 AST 绑定为类型完备的逻辑计划，再把逻辑计划拆成 TiKV 协处理器 DAG 与本地算子，并保证 Mode A 租户边界不被绕过。

## 使用

```rust
use anydb_base::{DatabaseId, RoleId, TenantId};
use anydb_plan::{BindContext, PlanNode, RoleContext, SchemaSnapshot, bind_sql};

fn main() -> Result<(), anydb_plan::Error> {
  let schema = SchemaSnapshot::from_ddl(
    "CREATE TABLE account (id int8 PRIMARY KEY, name text NOT NULL);",
  )?;
  let ctx = BindContext::new(
    TenantId::new(1),
    DatabaseId::new(1),
    "anydb",
    "alice",
  );
  let plan = bind_sql(
    &schema,
    ctx,
    RoleContext::role(RoleId::new(1)),
    "SELECT id, name FROM account WHERE id > $1",
  )?;
  assert_eq!(plan.output_li().len(), 2);
  Ok(())
}
```

## 命名解析

- 一段名先查 CTE 与子查询作用域，再查 `pg_catalog`，最后按 `search_path` 查找；`$user` 展开为当前用户名。
- 二段名 `schema.table`；`pg_catalog` 与 `information_schema` 路由到共享虚拟目录。
- 三段名 `db.schema.table` 仅接受当前库或系统目录；其他库需显式开启 `allow_cross_db`，并按目录中的 `db_id` 解析，未知库返回 SQLSTATE `3D000`。
- 每张表自动暴露 `tableoid`、`xmin`，并可从 `SELECT` 与 `WHERE` 引用。
- `pg_catalog` 与 `information_schema` 的全部 100 个虚拟关系都登记在 `virtual_relation`，列名、类型与可空性同扫描器逐列一致；`NOT NULL` 列同时生成 `contype = 'n'` 约束。计费视图固定 OID 9001–9005。
- 系统目录与计费视图只读：`INSERT`、`UPDATE`、`DELETE`、`MERGE`、`COPY FROM`、`ALTER`、`DROP`、`TRUNCATE`、`CREATE INDEX`、`FOR UPDATE`/`FOR SHARE` 一律返回 `42501`，超级用户也不例外；`COPY (SELECT ...) TO STDOUT` 保持可用。
- `RoleScope`（定义在 `anydb_base`）限制计量视图可见性：`DatabaseScoped` 读取 `pg_stat_tenant_usage` 返回 `42501`。

## DML 冲突

`INSERT ... ON CONFLICT` 绑定为 `OnConflictPlan`：仲裁列或约束名必须匹配唯一索引，`DO SELECT` 保留 `FOR UPDATE/NO KEY UPDATE/SHARE/KEY SHARE` 锁强度与 `WHERE`，并记录执行器需校验的 `INSERT + SELECT`（带锁时加 `UPDATE`）权限。

`RETURNING` 默认暴露 `old`/`new` 伪关系；`RETURNING WITH (OLD AS ..., NEW AS ...)` 把旧行与新行放入两段独立列槽，`explicit` 标记该形式；未限定列名与 `*` 按 PostgreSQL 语义读取 `NEW`，旧行只能经 `OLD` 别名访问。仅当带 `ON CONFLICT` 且目标表不叫 `excluded` 时，引用 `excluded` 伪关系返回 `42P01` 并附带 PostgreSQL 原文 DETAIL。目标表同名 `excluded` 或子查询内引用同名真实表时正常解析。找不到仲裁唯一索引返回 `42P10`，排除约束返回 `42809`；`ON CONFLICT ... DO SELECT` 缺少 `RETURNING` 返回 `42601`。

未被 `INSERT` 显式提供、且不在仲裁键中的 `IDENTITY`/`SERIAL` 列记入 `DeferredAutoIdCol`，供执行器先探测仲裁索引再分配 AutoID，冲突路径不产生空洞。

## 类型与重载

内置函数通过 `phf` 表解析，操作符表覆盖比较、算术、位运算与向量距离（`<->`、`<=>`、`<#>`、`<+>`）；全文检索 `@@` 绑定为 `FuncId::TsvectorMatch`，结果为 `bool`。

所有内置调用在计划中记为 `pg_catalog.<函数>`，避免 `search_path` 同名函数劫持系统视图。

重载顺序为精确匹配、二进制兼容、偏好隐式转换、`UNKNOWN` 字面量推导；失败返回 `42702`、`42703`、`42804` 或 `42883`。

## Mode A 边界

目录返回 `scope_id: Some(...)` 时，扫描、索引扫描、`INSERT`、`UPDATE`、`DELETE`、`MERGE` 与外键校验计划都强绑定同一 `scope_id`。

优化器再用 `[0x04 || u64_be(scope_id), 0x04 || u64_be(scope_id + 1))`（最大 scope 收束到 `0x05`）钳位所有键区间，并把虚拟 `SCOPE_COL_ID` 注册到句柄第 0 位，与 TiKV `DecodeCommonHandle` 对齐。区间边界按 `anydb_tuple` 的可比较 datum 编码，保证数值按大小而非字典序排序。

## 下推规则

- 扫描层：`TableScan`、`IndexScan`；索引含 `INCLUDE` 非键列时改走本地 `KvScan`。
- 过滤层：仅下推 `ExactPushable`，`GuardPushable` 同时保留本地复核，其余留在 `LocalFilter`。
- 聚合层：`AVG` 部分输出 `(count, sum)`，`VAR_POP`/`VAR_SAMP` 输出 `(count, sum, variance)`，本地 `FinalAgg` 处理 `count <= 1 => NULL`。
- 黑名单：`DISTINCT`、`FILTER`、带 `ORDER BY` 的 `STRING_AGG`/`ARRAY_AGG`、无界或精度大于 38 的 `NUMERIC`、未验证的浮点分组聚合。
- 分区 TopN：生成非空 `partition_by` 的 `TopN`，关闭分页并保留本地第二阶段 `WindowAgg`/`PartitionTopN`。
- 向量 TopN：无 HNSW 索引时下推距离函数与 `TopN(k)`，并使用 `paging_size = 0`。
- 红线：`Join`、`SetOp`、`Values`、表函数、完整窗口、无 `LIMIT` 的排序、`Exchange`、批量协处理器与 MPP 一律留在本地；跨越它们的算子不再下推。
- `GuardPushable` 仅在类型与精度证明守卫成立时下推，含可能为 `NaN` 的浮点表达式保留本地复核。
- 大静态 `IN`（至少 128 项）与哈希连接构建键生成 `RuntimeFilterHint`，用 `xor_filter::FastLocalBloom` 剪枝；含 `NULL`、`NOT IN` 或非二进制排序规则时禁用。

## 读取策略

`CopCache` 与 `StoreBatchTask` 互斥：启用缓存时强制单 Region 一元协处理器。只读语句可附加 `ReplicaRead`、`StaleRead`、`busy_threshold_ms` 与 `RcCheckTs` 路由提示。

`PushdownPlan` 同时输出请求元数据：`output_offset_li`、`out_field_li`（外层投影的列类型）、`primary_col_id_li`（索引句柄列）、`req_type` 与 `scan_route`。

`ScanNode` / `IndexScanNode` 携带目录中的 `tier_policy`。`ScanRoute::{HotTiKv, ColdSegment, HybridUnion}` 决定扫描来源：`Cold` 表产出空的 `range_li` 与 `exec_li`，不向 TiKV 发请求；`Hybrid` 附带 `cold_watermark_ts`。

## 统计与连接重排

`ANALYZE` 生成等高直方图与 Count-Min Sketch，存放在 `SYS_STATS`；`AnalyzePlan` 携带 `REQ_TYPE_ANALYZE`、采样参数与 `internal_stats` 资源策略，扫描不填充块缓存。连接枚举在 8 表以内使用自底向上动态规划，9 表起退化为贪心；等值连接按索引有序性选择 `MergeJoin`，否则选择 `HashJoin`，非等值退化为 `NestedLoopJoin`。

## 接口

- `SchemaSnapshot`：从 DDL 构建离线目录，与在线目录使用同一套 `anydb_catalog` 行模型。
- `Binder` 与 `bind_sql`：把一条 SQL 绑定为 `PlanIr`。
- `TiKvPushdownSplitter`：把逻辑计划拆成 `TiKvExec` 与 `LocalExec`。
- `prune_scan`、`scope_range`、`register_scope_col`：键区间裁剪与 Mode A 句柄对齐。
- `analyze_aggregate`、`detect_partition_top_n`、`detect_vector_top_n`：下推合法性判定。
- `Histogram`、`CountMinSketch`、`ColumnStat`、`TableStat`、`reorder`：基数估算与连接排序。
- `AnalyzePlan`：`REQ_TYPE_ANALYZE` 的列或索引统计请求元数据。

## 分组与行锁

`GROUP BY` 支持 `GROUPING SETS`、`ROLLUP`、`CUBE` 与 `GROUP BY DISTINCT`。绑定器把每个顶层元素展开为若干候选分组集并做笛卡尔积，去重后以 `AggregateNode.grouping_set_li` 记录每个集合在 `group_li` 中的位置；单一完整集合折叠为缺省语义；`GROUPING SETS ((a, b), (a))` 中的括号组合保持为一组，不会被拆成多个备选。

普通 `GROUP BY` 列与聚合仍走原有校验。`FOR UPDATE`、`FOR NO KEY UPDATE`、`FOR SHARE`、`FOR KEY SHARE` 连同 `NOWAIT`、`SKIP LOCKED` 绑定到具体基表扫描，记录在 `PlanIr` 的锁表中供执行器读取；系统目录与计费视图上的行锁请求仍返回 `42501`。

## 行级安全

绑定器按 `PolicyCmd`（`SELECT`/`INSERT`/`UPDATE`/`DELETE`/`ALL`）与角色名筛选策略。`PERMISSIVE` 谓词先 OR，`RESTRICTIVE` 谓词再 AND，两组最后 AND；没有任何 `PERMISSIVE` 策略时按默认拒绝处理。超级用户与 `BYPASSRLS` 角色跳过全部策略。

`MERGE` 的目标行先过 `UPDATE`/`DELETE` 的 `USING`，`UPDATE` 与 `INSERT` 动作各自携带 `WITH CHECK`。策略谓词与用户 `WHERE` 保持分层：下推到 TiKV 的用户表达式必须命中泄漏证明白名单，其余留在策略之上的本地过滤；键区间裁剪与运行时过滤器同样跳过非泄漏证明的用户谓词。
