# anydb_pg_plpgsql

PostgreSQL 19 的 PL/pgSQL 编译器、解释器及异常子事务引擎。

它将 `CREATE FUNCTION`、`CREATE PROCEDURE` 及匿名 `DO` 块编译为索引化中间表示（IR），该 IR 运行于所属的 `hio` 反应器上；变量槽位在编译时编号，运行时通过 `Vec<OwnedDatum>` 直接按索引读取，无需名称查找。

## 用法

```rust
use anydb_base::OwnedDatum;
use anydb_pg_plpgsql::{CallCfg, compile_create, invoke_async, RetKind};
use anydb_sql_vm::RoutineHostSpi;

async fn run_example<H: RoutineHostSpi>(host: &mut H) -> Result<(), Box<dyn std::error::Error>> {
  let src = r#"
    CREATE FUNCTION add(a int, b int) RETURNS int LANGUAGE plpgsql AS $$
    BEGIN
      RETURN a + b;
    END;
    $$;
  "#;
  let func = compile_create(src)?;
  assert_eq!(func.ret, RetKind::Scalar);

  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke_async(&func, host, &args, CallCfg::nested()).await?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}
```

`RoutineHostSpi` 通过 `eval_host_op` 和 `exec_host_op` 接收预处理语句、游标、保存点边界以及类型化的 `HostOp` 操作；示例中的宿主对应实际执行器，由它把这些操作接到存储与目录层。

## 功能特性

- 参数与返回值：`IN`、`OUT`、`INOUT`、`VARIADIC`、`DEFAULT`、标量、`RETURNS TABLE`、`RETURNS SETOF`、`RETURN NEXT`、`RETURN QUERY`。
- 控制流：`DECLARE ... BEGIN ... END`、`IF/ELSIF/ELSE`、`CASE`、`LOOP`、`WHILE`、`FOR i IN ...`、`FOR rec IN SELECT ...`、`EXIT`/`CONTINUE`、`RAISE`、动态 `EXECUTE ... USING`。
- 异常处理：进入带有 `EXCEPTION` 的块时推送隐式保存点；捕获后，仅回滚该块内执行的写入操作和新悲观锁，局部变量得以保留，事务保持可用（不会进入 `25P02` 状态），并填充 `GET STACKED DIAGNOSTICS`。
- 事务控制：仅顶层非原子 `CALL procedure()` 允许 `COMMIT`/`ROLLBACK`；显式事务、普通函数、触发器和 `EXCEPTION` 块均返回 `2D000`。跨 `COMMIT` 的 `FOR rec IN SELECT` 游标在循环开始时物化。
- 例程入口：`invoke_async`、`invoke_do_async` 和 `invoke_trigger_async` 会先绑定参数、触发器记录与 `CallCfg` 事务模式，再运行共享虚拟机。

## 语义

- `DECLARE ... CONSTANT` 必须具有初始值；对常量的赋值在编译时被拒绝；向 `NOT NULL` 变量写入 `NULL` 会触发 `22004`。
- `GET CURRENT DIAGNOSTICS` 仅接受 `ROW_COUNT`；`GET STACKED DIAGNOSTICS` 接受异常字段，且当不存在活跃处理器时抛出 `0Z002`。
- `AND` / `OR` 遵循 SQL 三值逻辑进行短路求值，因此 `false AND expr` 不会对 `expr` 求值。
- 进入块时重置其声明的变量槽；循环内的 `DECLARE` 块在每次迭代开始时变量均为空。
- `END` 标签必须与其所在块或循环的标签匹配；嵌套块必须以分号结束。
- 带有 `OUT` 参数的 `RETURNS SETOF record` 函数通过 `RETURN NEXT;` 返回行；带有 `OUT` 参数的标量函数在执行到达末尾时返回输出行。

## 设计

执行过程通过 `anydb_sql_vm::RoutineVm` 与 `RoutineHostSpi` 异步委派；`RoutineHostSpi` 是 `!Send` 的 RPITIT trait，在单个 `hio` 核心内静态分派。宿主通过 `eval_host_op` 和 `exec_host_op` 实现类型化的 `HostOp` 操作，并持有语句、游标与保存点状态，因此该层不依赖目录或类型 I/O。

`CompiledFunction` 是不可变入口：它保存声明的参数、结果形态以及降低后的 `RoutineBlock`。`invoke_async` 绑定参数与 `CallCfg`，在调用核心上以 PostgreSQL 表达式语义运行块，并把虚拟机输出投影为 `CallResult`。

调用方可以按核心自行保留编译结果并反复调用；该 crate 本身不再持有函数缓存。
