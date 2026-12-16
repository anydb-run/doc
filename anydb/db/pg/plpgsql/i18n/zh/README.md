# anydb_plpgsql

PostgreSQL 19 的 PL/pgSQL 编译器、解释器及异常子事务引擎。

它将 `CREATE FUNCTION`、`CREATE PROCEDURE` 及匿名 `DO` 块编译为索引化中间表示（IR），该 IR 运行于所属的 `hio` 反应器上；变量槽位在编译时编号，运行时通过 `Vec<OwnedDatum>` 直接按索引读取，无需名称查找。

## 用法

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

  // 每个核心一个缓存；命中时直接复用已编译的 IR。
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// 实际执行器将 prepare/execute 对接到 TiKV 事务和目录。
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

## 功能特性

- 参数与返回值：`IN`、`OUT`、`INOUT`、`VARIADIC`、`DEFAULT`、标量、`RETURNS TABLE`、`RETURNS SETOF`、`RETURN NEXT`、`RETURN QUERY`。
- 控制流：`DECLARE ... BEGIN ... END`、`IF/ELSIF/ELSE`、`CASE`、`LOOP`、`WHILE`、`FOR i IN ...`、`FOR rec IN SELECT ...`、`EXIT`/`CONTINUE`、`RAISE`、动态 `EXECUTE ... USING`。
- 异常处理：进入带有 `EXCEPTION` 的块时推送隐式保存点；捕获后，仅回滚该块内执行的写入操作和新悲观锁，局部变量得以保留，事务保持可用（不会进入 `25P02` 状态），并填充 `GET STACKED DIAGNOSTICS`。
- 事务控制：仅顶层非原子 `CALL procedure()` 允许 `COMMIT`/`ROLLBACK`；显式事务、普通函数、触发器和 `EXCEPTION` 块均返回 `2D000`。跨 `COMMIT` 的 `FOR rec IN SELECT` 游标在循环开始时物化。
- `LANGUAGE sql` 内联分析：`InlineEligibility` 检查易变性、重复求值、`STRICT` 对齐、`SECURITY DEFINER`、函数级 `SET` 以及递归调用环。

## 语义

- `DECLARE ... CONSTANT` 必须具有初始值；对常量的赋值在编译时被拒绝；向 `NOT NULL` 变量写入 `NULL` 会触发 `22004`。
- `GET CURRENT DIAGNOSTICS` 仅接受 `ROW_COUNT`；`GET STACKED DIAGNOSTICS` 接受异常字段，且当不存在活跃处理器时抛出 `0Z002`。
- `AND` / `OR` 遵循 SQL 三值逻辑进行短路求值，因此 `false AND expr` 不会对 `expr` 求值。
- 进入块时重置其声明的变量槽；循环内的 `DECLARE` 块在每次迭代开始时变量均为空。
- `END` 标签必须与其所在块或循环的标签匹配；嵌套块必须以分号结束。
- 带有 `OUT` 参数的 `RETURNS SETOF record` 函数通过 `RETURN NEXT;` 返回行；带有 `OUT` 参数的标量函数在执行到达末尾时返回输出行。

## 设计

`PlSqlHost` 是零开销的 `!Send` trait；调用方在单个核心内通过静态分派传递。解释器仅将 SQL 文本和参数传递给宿主，表达式中的函数调用和类型转换也经由宿主完成，因此该层不依赖目录或类型 I/O。

`LoweredRoutine` 是将编译输出降低至 `anydb_sql_vm` 后的冻结入口点：它存储例程名称和共享虚拟机的入口块，`run` 在调用核心上以 PostgreSQL 表达式语义执行。编译表示可以继续演进，而调用方仅依赖此单一签名。

`EXCEPTION` 的保存点深度通过 `PlSqlHost::savepoint_depth` 暴露；当深度大于零时，`TableStore` 延迟乐观 `kv_flush`，以避免使已持久化的键无法在本地弹出。

函数缓存按 OID 或源文本哈希索引，并通过侵入式链表维护 LRU 列表；查找、提升和逐出均为 `O(1)`。
