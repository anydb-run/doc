# anydb_trigger

anydb 的 SQL 触发器引擎：按名分派、行改写后重校验、转换表落盘、复制角色过滤与递归保护。

触发器定义按 `tgname` 字典序排定，同一 `(时机, 粒度, 事件)` 相位共用一次分派。没有触发器的普通表只做一次位与，批量写入不会为触发器付出额外遍历。

`BEFORE` 行触发器改写 `NEW` 后，引擎依次重算生成列、复查 `NOT NULL` 与 `CHECK`、重建二级索引键、汇报分区路由；返回 `NULL` 得到 `Action::Skip`，整行被丢弃。

执行器的 `DmlHostSpi` 与这条链路一一对应：`before_row` 负责改写并返回 `Keep` 或 `Skip`，随后是生成列、`CHECK`、分区改投、外键与自定义索引，最后由 `after_row` 收尾。

转换表在 `work_mem` 内驻留，超出后由 `anydb_frame` 的 `Frame` 封段交给宿主的 `TransitionSpill`：小段原样保存，较大段附加 CRC32 并按需 LZ4 压缩。回放逐段解码，峰值内存约为两个封段（编码与解码各一份）加驻留尾部，与转换表总行数无关。

所有宿主接口都是 `!Send`，触发器链始终留在拥有该会话的 `hio` 核上。

## 范围

转换表同时服务 `AFTER ... FOR EACH STATEMENT` 与 `AFTER ... FOR EACH ROW` 触发器。行级转换表在分区或继承子表上的限制属于 DDL 层校验，本 crate 的 `TableMeta` 不携带该信息。

`AFTER ROW` 事件由执行器排队，在所有行修改完成、转换表收集完毕后、`AFTER STATEMENT` 之前按行序调用 `after_row`。`WHEN` 在该调用时求值，因此含易变函数的 `WHEN` 与 PostgreSQL 的行时求值存在差异。

## 使用

```rust
// 表定义、宿主与落盘实现省略，完整代码见 examples/fire.rs。
use anydb_trigger::{
  ColId, Event, ReplRole, RowImage, StackGuard, TriggerRunner,
};

fn bump(
  meta: &TableMeta,
  set: &TriggerSet,
  host: &mut DemoHost,
  spill: &mut MemorySpill,
) -> Result<RowAction, Error<DemoError>> {
  let guard = StackGuard::new(64);
  let mut runner = TriggerRunner::new(meta, set, host, spill, &guard, ReplRole::Origin);

  let old = RowImage::new(vec![
    OwnedDatum::Int4(1),
    OwnedDatum::Int4(2),
    OwnedDatum::Int8(4),
  ]);
  let new = RowImage::new(vec![
    OwnedDatum::Int4(1),
    OwnedDatum::Int4(3),
    OwnedDatum::Int8(4),
  ]);

  // BEFORE UPDATE 链结束后，生成列、约束与索引键已经重新校验。
  runner.before_row(Event::Update, Some(&old), new, &[ColId::new(2)])
}
```

## 分派与掩码

`TriggerSet::new` 校验全部描述，按 `tgname` 排序并建立 24 个相位索引，同时生成 `TriggerMask`。执行器把掩码缓存在表元数据旁：

```rust
let need = TriggerMask::of(Timing::Before, Level::Row, Event::Insert);
if !table_mask.intersects(need) {
  // 没有该相位触发器，直接走普通写入路径。
}
```

`TriggerSet` 的索引严格按名字升序，同相位的 `BEFORE`、`AFTER`、`INSTEAD OF` 各自独立。

`UPDATE OF col_li` 只匹配执行器给出的 `SET` 目标列，多个事件用 `OR` 组合时也只约束其中的 `UPDATE` 事件。`WHEN (...)` 在调用触发器函数之前求值；语句级触发器的 `WHEN` 不接触行值。

建表阶段的非法组合会带 SQLSTATE 错误码拒绝：

| 情况 | SQLSTATE |
| --- | --- |
| 重名触发器 | `42710` |
| 空触发器名、空事件、空函数名 | `42601` |
| 行级 `TRUNCATE`、语句级 `INSTEAD OF`、`INSTEAD OF` 带 `WHEN` | `0A000` |
| `UPDATE OF` 用于非 `UPDATE` 事件 | `42601` |
| `UPDATE OF` 重复列 | `42701` |
| 转换表用于非 `AFTER` | `42P17` |
| 转换表用于多事件、`TRUNCATE` 或列清单 | `0A000` |
| `OLD TABLE` 用于 `INSERT`、`NEW TABLE` 用于 `DELETE` | `42P17` |
| `OLD TABLE` 与 `NEW TABLE` 同名 | `42P17` |
| 转换表别名为空 | `42601` |

## 行级改写

`before_row` 只接受 `INSERT` 与 `UPDATE`。链上的触发器按名执行，`WHEN` 为假就跳过；函数返回 `NULL` 立即得到 `RowAction::action = Action::Skip`，不执行后续重校验。

存活的行继续经过：

1. 生成列重算，存储列与虚拟列都覆盖；
2. `NOT NULL` 复查，列标志与一等 `NOT NULL` 约束都覆盖，失败报 `23502`；
3. `CHECK` 复查，失败报 `23514`；
4. 二级索引键重建，表达式索引与部分索引在任意列变化时都重算，`DeleteOnly` 索引只删旧键；
5. 分区路由，返回新的 `TableId` 时执行器负责改投。

`RowAction::changed_col_li` 是维护列集合（`SET` 目标列加触发器实际改写列），供生成列与索引维护使用，不能回传给 `UPDATE OF` 判定。`index_li` 给出 `old_key`/`new_key`；`DELETE` 用 `before_delete`，返回 `Action::Skip` 时删除被拦截。

`INSTEAD OF` 用 `instead_of_row`，返回 `Action`：触发器返回 `NULL` 立即得到 `Action::Skip` 并停止后续链；`INSERT`/`UPDATE` 的改写行会传给下一个 `INSTEAD OF` 触发器，并作为 `Action::Proceed(row)` 回传给执行器，供后续触发器与 `RETURNING` 观察；`DELETE` 没有可改写的新行，返回 `Action::Continue`。三个行入口都会校验事件与 `OLD`/`NEW` 镜像的对应关系（`INSERT` 仅 `NEW`、`UPDATE` 两者、`DELETE` 仅 `OLD`），不匹配时报告 `42804`，事件本身不支持行级触发时报告 `XX000`。

## 转换表

```rust
let (need_old, need_new) = set.capture_needed(Event::Insert, role);
let mut capture = TransitionCapture::new(need_old, need_new, work_mem);
for row in new_row_li {
  runner.capture_row(&mut capture, None, Some(row))?;
}
runner.fire_statement(Timing::After, Event::Insert, &[], Some(&mut capture))?;
capture.clear(&mut spill)?;
```

`capture_needed` 只统计当前复制角色会真正触发的 `AFTER` 触发器（语句级与行级），避免白收集。`TransitionTable` 暴露 `old_alias`、`new_alias`、`old_row_iter` 与 `new_row_iter`，回放可以重复进行，封存的段在 `clear` 前一直有效。`capture_row` 接收行所有权，批量路径不必逐行克隆。

行级触发器声明 `REFERENCING` 时，执行器先在语句过程中完成收集，再在语句末调用：

```rust
runner.after_row(Event::Update, Some(&old), Some(&new), &target_col_li, Some(&mut capture))?;
```

引擎通过 `invoke_row` 的 `transition` 参数把完整的 `TransitionTable` 交给宿主。

按 Issue 37 的策略，`INSERT ... ON CONFLICT DO UPDATE` 不携带转换表。规划阶段调用：

```rust
set.check_on_conflict_update()?; // SQLSTATE 0A000
```

该检查与 `session_replication_role` 无关。

## 复制与命令号

`session_replication_role` 直接参与触发判断：

| 角色 | 触发的启用状态 |
| --- | --- |
| `origin`、`local` | `ENABLE ORIGIN`、`ENABLE ALWAYS` |
| `replica` | `ENABLE REPLICA`、`ENABLE ALWAYS` |

`pg/repl` 的入站写入因此不会盲目绕过触发器，也不会误跑只属于本地写入的触发器。

`CommandId` 采用严格小于规则：写入命令号小于读命令号才可见。插入与更新版本因此不会出现在本语句的扫描里，`INSERT INTO t SELECT ... FROM t` 不会形成 Halloween 循环。删除墓碑同样只在写入命令号更小时生效，本命令删除的行对本命令仍然可见。触发器函数沿用外层命令号，`CommandTracker` 只在顶层语句之间推进。

触发链每层调用 `StackGuard::enter`，嵌套次数超过限制返回 `54001`，令牌 `Drop` 时自动回退深度。PostgreSQL 的 `max_stack_depth` 以字节计，执行器需换算成嵌套次数。

## 接口

`TriggerHost` 承担所有需要执行器的动作：

- `eval_when` 求值 `WHEN`，语句级调用时两个行镜像都为空；
- `invoke_row` 调用行触发器，统一接收 `&TableMeta`、`RowView` 与可选的 `&TransitionTable`；
- `invoke_statement` 调用语句触发器，同样接收 `&TableMeta` 与可选的 `&TransitionTable`；
- `recompute_generated` 重算生成列；
- `check_expr` 求值 `CHECK`；
- `index_entry` 生成索引条目，部分索引返回 `None`；
- `route_partition` 决定分区改投；
- `checkpoint` 协作响应取消与超时。

`TriggerRunner::with_abort` 接入取消令牌；`TriggerSet::for_dialect::<D>` 按方言的 `TRIGGER_ORDER` 决定同名相位内的触发顺序。

`TransitionSpill` 只搬运已封段的字节：

- `write(Vec<u8>)` 落一段并返回 `SpillHandle`；
- `read` 读回一段；
- `discard` 回收一段。

两个 trait 的错误经 `HostFailure` 携带 SQLSTATE 原样穿透；引擎自身错误由 `EngineError` 给出，`Error::sqlstate()` 统一查询。
