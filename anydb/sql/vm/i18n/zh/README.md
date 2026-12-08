# anydb_sql_vm

PL/pgSQL、MariaDB PSM 与 Oracle PL/SQL 共用的过程控制流与异常处理虚拟机。

变量帧、游标、带标签的循环、`EXIT`、`CONTINUE`、`RETURN` 与异常捕获都由本 crate 负责；真正执行 SQL、开启事务与访问存储的动作留在宿主机。因此本 crate 不依赖 `db/*` 与 `pg/*`。

## 解决的问题

三种过程语言的语法不同，控制流与异常语义却大体一致。把公共部分抽成虚拟机后，各语言前端只需把源码编译成同一组语句，不再各自实现作用域、循环标签和异常匹配。

## 接口

- `RoutineHostSpi`：静态宿主机契约，负责预编译与执行计划、执行 SQL、打开与关闭游标、求值宿主操作、保存点与事务控制、通知投递与协作检查点。`eval_host_op` 接收已求值参数的强类型 `HostOp` 并返回一个标量；`exec_host_op` 供带 `OUT` 参数或批量集合结果的语句返回多个值。
- `HostOp`：宿主操作的强类型枚举，覆盖 SQL 表达式、例程调用、`LIKE`、拼接、消息格式化、记录字段读写、集合读写与计数、批量收集与触发器事件。操作种类不再编码进 SQL 文本。
- `HostExpr`：由 `HostOp` 与参数表达式组成；虚拟机先用迭代式求值栈算完参数，再调用宿主，深嵌套不会消耗原生栈。
- `RoutineCursorSpi`：提供列名、只向前读取一行并报告已读行数，由宿主机实现。
- `VarScope` 与 `VarValue`：词法作用域按由内到外查找变量，支持帧嵌套、常量、`NOT NULL`、同名遮蔽，以及标量、记录与数组三类值；记录按声明的字段名寻址，数组下标从 1 开始；`RoutinePlace` 表示变量、字段与下标组成的目标。
- `DeclareStmt`：声明名、`VarKind`（标量、记录、数组）、初始值、常量与 `NOT NULL` 标记。
- `RoutineVm`：解释器，执行语句树并维护最近一次读取是否命中、影响行数与已打开游标。
- `RoutineBlock`：语句体加异常处理器列表。
- `RoutineStmt`：声明、赋值、条件、三类循环、循环控制、返回与多列 `RETURN NEXT`、抛出与读取诊断、执行 SQL、强类型宿主操作、游标操作与事务控制。
- `RoutineOutput`：例程输出，包括无返回值、标量、记录、行集合，以及触发器返回的 `TriggerNew` 与 `TriggerOld`。触发器返回不再借用特殊文本。
- `ExceptionWhen`：按 SQLSTATE 精确匹配、按两位错误类匹配、`AnyOf` 多条件匹配，或捕获其余条件。
- `Diagnostic`：SQLSTATE、消息与八项结构化字段，统一装箱以保持错误体积。
- `RoutineExpr`：驱动控制流所需的常量、变量、宿主表达式、算术、比较与三值逻辑。
- `TriggerEventKind`：触发器事件谓词，分为 `Inserting`、`Updating` 与 `Deleting`；`UPDATING(column)` 通过 `HostOp::TriggerEvent` 的参数携带列名。

## 诊断

`GET STACKED DIAGNOSTICS` 在活动处理器之外返回 `0Z002`；`SELECT ... INTO` 命中多行返回 `P0003`；`RAISE ... USING` 在运行时求值消息、详情、提示与对象字段，并覆盖静态条件。

## 运行模型

异常处理器在所在块的变量帧仍然有效时执行，因此可以读取块内局部变量。

循环按标签消费 `EXIT` 与 `CONTINUE`：无标签时只作用于最内层循环，带标签时逐层向外传递，直到找到同名循环。未被任何循环消费的控制流会报告标签未定义或循环外控制错误。

游标读取严格匹配目标变量个数，长度不符直接报错，不会截断或补空。
