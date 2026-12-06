# anydb_exec

PostgreSQL 19 在 TiKV 9 上的向量化拉取执行器。

它把绑定后的计划变成单核流水线：TiKV DAG 与点查输出行批次，本地算子负责连接、聚合、窗口、递归 CTE、写入、`COPY` 与落盘，每个批次边界都检查取消与语句/事务截止时间。

## 使用

```rust
use hio::MockRuntime;
use anydb_base::{OwnedDatum, SqlType, TimeoutBudget};
use anydb_exec::{ExecContext, PhysExec, ValuesExec};

fn main() -> Result<(), Box<dyn std::error::Error>> {
  let rt = MockRuntime::new()?;
  rt.block_on(async {
    let mut exec = PhysExec::Values(ValuesExec::new(
      vec![SqlType::Int8],
      vec![vec![OwnedDatum::Int8(1)]],
    ));
    let mut ctx = ExecContext::new(TimeoutBudget::empty());
    let chunk = exec.next_chunk(&mut ctx).await?.expect("批次");
    assert_eq!(chunk.row_len(), 1);
    Ok::<(), Box<dyn std::error::Error>>(())
  })?;
  Ok(())
}
```

## 算子

- 只有根节点调用 `PhysExec::pull_portal` 时才会应用扩展协议的 `max_row`；父子算子之间的 `next_chunk` 始终拉取完整批次。
- 哈希连接使用静态 `xor_filter` 运行时过滤器：负命中跳过精确桶查找，正命中仍做等值核对。构建端超过 `work_mem` 时切换到 Grace 哈希分区，分区不再收缩时改用块嵌套循环，避免无限递归落盘。
- 排序与落盘段用带 CRC32 的 `anydb_fory` 帧；校验失败的过滤器直接丢弃，改为无过滤扫描。有序段保持调用方的 `SortKeySpec` 顺序，降序键会禁用 memcomparable 摘要。
- `SpillManager` 使用 `hio_buf::AlignedBuf` 写入，丢弃段时删除对应的 `spill-{id}.run` 文件，并在 `Drop` 时释放全部段。
- `InsertExec` 支持 `ON CONFLICT DO NOTHING / DO UPDATE / DO SELECT`、`RETURNING WITH (OLD, NEW)`、主键与二级唯一索引冲突探测、`DO SELECT` 的精确锁强度，以及仲裁探测未命中后才分配 AutoID。未提供的列交给目录默认值补齐。
- `UpdateExec` 与 `InsertExec` 逐块拉取输入并流式输出 `RETURNING WITH (OLD, NEW)`；唯一索引表达式在构造时编译一次，主键或二级唯一键改动的行统一走 `replace_row` 搬移，并沿用同一冲突探测。
- `UpdateExec`、`DeleteExec` 与 `MergeExec` 通过 `TableStore` 维护主键、唯一与二级索引，并拒绝只读层上的写入。
- `MergeExec` 按顺序执行 PG 19 的 `MERGE` 子句，等值连接目标走哈希索引探测，同一目标行被多个源行匹配时返回 `21000`。目标行先过策略 `USING`，`UPDATE`/`INSERT` 产生的新行再过 `WITH CHECK`，失败返回 `42501`。
- `InsertExec` 的 `DO UPDATE` 在 `旧行 || 新行` 上求值，`EXCLUDED` 列读取待插入行；新行同样经过 `WITH CHECK`。
- `IndexLookUpExec` 把有序去重的索引页流入有界 `batch_get`，动态增大页大小并应用残余选择。
- `TableSampleExec` 先把 `LocalRegionCache` 边界与表区间求交，再剥离 keyspace 前缀：`REGIONS()` 每 Region 取一行，`BERNOULLI` 与 `SYSTEM` 分别按行或整 Region 采样。
- `AnalyzeExec` 构造原生 `REQ_TYPE_ANALYZE` 请求，使用 `internal_stats` 计量与 `not_fill_cache`，把直方图、FM-Sketch 与 MCV 统计写入 `SYS_STATS`。索引统计在本地回退路径直接采样二级索引前缀，按索引键列计算 NDV、MCV 与直方图。
- `CopyFromExec` 增量解析文本与 CSV 行，支持带引号的多行字段与双引号转义；仅在乐观、无锁且无保存点的事务里使用流水线刷写。

## 边界

- `NULL` 不进入等值连接过滤器；构建端含 `NULL` 时禁用 `NOT IN` 短路。合并连接的 `(NULL, NULL)` 永不相等；空构建端仍为 `Left`、`Full` 与 `Anti` 保留 `NULL` 探测行。
- 绝不用 `xor_filter` 做精确去重。
- `PointGet` 与 `IndexLookUp` 始终保留残余选择、Mode A 作用域前缀与悲观锁；每次 TiKV、KV 与等锁等待都与取消和截止时间竞速。

## 编译与热路径

`compile::compile` 把 `PlanIr` 降为 `PhysExec`：过滤、投影、限制、去重、排序、聚合（含分组集与 `HAVING`）、窗口（含 `QUALIFY`）、哈希连接、集合运算、CTE 引用、相关 `LATERAL` 与递归 CTE 由编译器直接生成；TiKV DAG、点查、索引回表、系统目录、DML 与 `ANALYZE` 等需要存储句柄的叶子通过 `LeafBuilder` 静态契约注入。`LeafBuilder` 由编译器和执行器共享：相关 `LATERAL` 按左行重建右子树，递归 CTE 按工作表迭代重建递归步。

- 复合 `ON` 谓词拆成两侧列等值键与残余谓词：键进哈希桶，残余在 `左行 || 右行` 上校验，`INNER`/`OUTER`/`SEMI`/`ANTI` 语义一致。
- 标量、`EXISTS` 与常量左值的 `IN` 子查询在首次拉取前执行一次，结果写入各表达式共享的槽位；需要外层行的相关子查询暂未按行求值。
- `HAVING`、`QUALIFY` 与聚合/窗口之上的投影通过槽位通道读取算子追加的结果列。

- `EvalScratch` 挂在 `ScalarExpr::Bound` 上复用字面量槽，并用 `SmallVec` 复用列与参数通道，逐行求值不再分配。
- `SUM` 以 `i128` 或 `BigDecimal` 累加，滑窗回退与溢出切换保持对称；`sum(int2/int4)` 按 PG 规则加宽为 `int8`，`sum(int8)` 与 128 位输入返回 `numeric`，不饱和截断。
- `SortedExec::with_limit` 用 `BinaryHeap` 保留最小的 N 行，超过上限的行立即淘汰。
- 唯一冲突探测会编译并求值表达式键与部分索引谓词，只检查实际进入索引的行。
