# anydb_gen

PostgreSQL 19 的 SQL 生成器：把解析后的 AST 与执行计划反解析为合法 SQL，并输出客户端可用的 `EXPLAIN`。

它解决两件事：系统函数与 `pg_dump` 需要稳定、可重新解析的定义文本；pgAdmin 4 的可视化执行计划需要严格的 PostgreSQL JSON 字段。

## 反解析

`deparse_sql` 解析并规范化一条语句，`deparse_expr_sql` 处理单个表达式。输出完整括号化、标识符按需加引号，内置函数补全 `pg_catalog.`，因此更换 `search_path` 后语义不变。数组子查询输出 `ARRAY(SELECT ...)`，`VALUES` 作为 FROM 项时加括号，`ON CONFLICT ... WHERE`、`DO SELECT FOR ...`、`RETURNING WITH (OLD AS ..., NEW AS ...)`、`WITH`、目标别名与 `FOR UPDATE/SHARE` 等子句都会保留。

```rust
use anydb_gen::deparse_sql;

fn main() -> Result<(), anydb_gen::Error> {
  let sql = deparse_sql(
    "CREATE VIEW public.v AS SELECT a, b + 1 AS c FROM public.t WHERE a IS NOT NULL",
  )?;
  assert!(sql.contains("public"));
  Ok(())
}
```

目录与约束等定义由目录元数据生成：

- `pg_get_expr`、`pg_get_viewdef`：解析存储表达式后重新输出。
- `pg_get_indexdef`：支持整条索引或单列。
- `pg_get_constraintdef`：覆盖 `CHECK`、`NOT NULL` 与 `NOT ENFORCED`。
- `pg_get_triggerdef`、`pg_get_functiondef`、`pg_get_ruledef`。
- `pg_get_partkeydef`、`pg_get_partbounddef`。
- `quote_ident`、`quote_literal`、`format_type`。

## 执行计划

`explain` 接受 `PlanRef`、选项、名称表与统计表，输出 Text 或 JSON。JSON 字段与 PostgreSQL 19 一致，包括 `"Plan"`、`"Node Type"`、`"Actual Total Time"`、`"Shared Hit Blocks"` 与 `"Plans"`，pgAdmin 4 直接发送 `FORMAT JSON, ANALYZE` 即可绘图。

`ON CONFLICT` 节点输出真实的 `"Conflict Resolution"`（`NOTHING`、`UPDATE`、`SELECT` 或 `SELECT FOR ...`）；指定锁强度时另附 `"Conflict Lock Strength"`。

`MEMORY` 输出节点内存与规划内存，`SERIALIZE` 输出序列化开销，`TIKV` 在计划节点附加 `TiKvCoprocessorDAG`：算子链、Mode A 钳位 KeyRange、Region/Bucket 数、`CopCache`、`ReplicaRead`、`RcCheckTs`、`Paging`、`ScanDetailV2`、`LockResolver` 与 `ExecDetailsV2`。

不支持的组合返回 SQLSTATE `0A000`，不会静默忽略；`FORMAT XML` 与 `FORMAT YAML` 目前同样返回 `0A000`。

```rust
use anydb_gen::{ExplainOption, explain};
use anydb_sql_dialect::PgDialect;

fn run(plan: &anydb_plan::PlanRef) -> Result<String, anydb_gen::Error> {
  let option_li = [
    (String::from("analyze"), String::from("true")),
    (String::from("format"), String::from("json")),
  ];
  let option = ExplainOption::from_option_li(&option_li)?;
  explain::<PgDialect>(plan, &option, &(), &(), None)
}
```
