# anydb_plpgsql

PostgreSQL 19 的 PL/pgSQL 编译器、解释器与异常子事务引擎。

它把 `CREATE FUNCTION`、`CREATE PROCEDURE` 与匿名 `DO` 块编译成带索引的 IR，在所属 `hio` 反应堆上执行；变量槽在编译期编号，运行时直接用 `Vec<OwnedDatum>` 下标读取，不做名字查找。

## 使用

```rust
use std::rc::Rc;

use anydb_base::OwnedDatum;
use anydb_plpgsql::{
  CallCfg, FnCache, PlSqlHost, Result, RetKind, SqlOutcome, compile_create, invoke, key_for_oid,
};

fn main() -> Result<()> {
  let src = r#"
    CREATE FUNCTION add(a int, b int) RETURNS int LANGUAGE plpgsql AS $$
    BEGIN
      RETURN a + b;
    END;
    $$;
  "#;
  let func = compile_create(src)?;
  assert_eq!(func.ret, RetKind::Scalar);

  // 每核一个缓存；命中后直接复用已编译 IR。
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// 真实执行器把 prepare/execute 接到 TiKV 事务与目录上。
struct MyHost;

impl PlSqlHost for MyHost {
  type Plan = u32;

  fn prepare(&mut self, _sql: &str) -> Result<u32> { Ok(0) }
  fn execute(&mut self, _plan: u32, _param_li: &[OwnedDatum]) -> Result<SqlOutcome> {
    Ok(SqlOutcome::tagged("OK"))
  }
  fn eval_expr(&mut self, _sql: &str, _param_li: &[OwnedDatum]) -> Result<OwnedDatum> {
    Ok(OwnedDatum::Null)
  }
  fn push_savepoint(&mut self) -> Result<()> { Ok(()) }
  fn release_savepoint(&mut self) -> Result<()> { Ok(()) }
  fn rollback_savepoint(&mut self) -> Result<()> { Ok(()) }
  fn savepoint_depth(&self) -> u32 { 0 }
  fn commit(&mut self) -> Result<()> { Ok(()) }
  fn rollback_txn(&mut self) -> Result<()> { Ok(()) }
}
```

## 能力

- 参数与返回：`IN`、`OUT`、`INOUT`、`VARIADIC`、`DEFAULT`，标量、`RETURNS TABLE`、`RETURNS SETOF`、`RETURN NEXT`、`RETURN QUERY`。
- 控制流：`DECLARE ... BEGIN ... END`、`IF/ELSIF/ELSE`、`CASE`、`LOOP`、`WHILE`、`FOR i IN ...`、`FOR rec IN SELECT ...`、`EXIT`/`CONTINUE`、`RAISE`、动态 `EXECUTE ... USING`。
- 异常：进入带 `EXCEPTION` 的块时压入隐式保存点；捕获后只回滚本块写入与新悲观锁，局部变量保留，事务恢复可用（不进入 `25P02`），并填充 `GET STACKED DIAGNOSTICS`。
- 事务控制：仅顶层非原子 `CALL procedure()` 允许 `COMMIT`/`ROLLBACK`；显式事务、普通函数、触发器与 `EXCEPTION` 块内返回 `2D000`。跨 `COMMIT` 的 `FOR rec IN SELECT` 游标在进入循环时已物化。
- `LANGUAGE sql` 内联分析：`InlineEligibility` 检查易变性、重复求值、`STRICT` 对齐、`SECURITY DEFINER`、函数级 `SET` 与递归调用环。

## 语义

- `DECLARE ... CONSTANT` 必须带初始值；对常量的赋值在编译期拒绝；向 `NOT NULL` 变量写入 `NULL` 时报 `22004`。
- `GET CURRENT DIAGNOSTICS` 只接受 `ROW_COUNT`；`GET STACKED DIAGNOSTICS` 接受异常字段，且在没有活动处理器时报 `0Z002`。
- `AND` / `OR` 按 SQL 三值逻辑短路，因此 `false AND expr` 不会求值 `expr`。
- 进入块时重置该块声明的槽位，循环内的 `DECLARE` 块每次迭代都从空变量开始。
- `END` 标签必须与块或循环标签一致，嵌套块必须以分号结束。
- 带 `OUT` 参数的 `RETURNS SETOF record` 函数用 `RETURN NEXT;` 返回行；带 `OUT` 参数的标量函数在执行到结尾时返回输出行。

## 设计

`PlSqlHost` 是零开销的 `!Send` trait，调用方在单核内以静态分发传入。解释器只把 SQL 文本与参数交给宿主，表达式中的函数调用与类型转换也走宿主，因此这里不依赖目录与类型 I/O。

`LoweredRoutine` 是编译产物降维到 `anydb_sql_vm` 的冻结入口：它保存例程名与共享虚拟机的入口块，`run` 以 PostgreSQL 表达式语义在调用核上执行。编译表示可继续演进，调用方只依赖这一处签名。

`EXCEPTION` 的保存点深度通过 `PlSqlHost::savepoint_depth` 暴露；`TableStore` 在深度大于零时推迟乐观 `kv_flush`，避免已落盘键无法本地弹出。

函数缓存按 OID 或源文本哈希索引，使用侵入式链表维护 LRU，查找、提升与淘汰均为 `O(1)`。
