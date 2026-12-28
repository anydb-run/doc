# anydb_exec

PostgreSQL 19 在统一 KV 存储接口上的向量化拉取执行器。

它把绑定后的计划变成单核流水线：存储扫描与点查输出行批次，本地算子负责连接、聚合、窗口、递归 CTE、写入、`COPY` 与落盘，每个批次边界都检查取消与语句/事务截止时间。

## 收集列统计

`ANALYZE` 按列统计空值、不同值数和出现次数最多的八个键。数值范围使用等深直方图。对浮点列和不超过四字节的整型列，若数值样本全部有限、存在重复且频次表无法完整保留，执行器复用已排序的数值游程，按次数更新 [freq_sketch](https://crates.io/crates/freq_sketch)。快照只写入非零计数和定位所需的位图。

对文本、宽整数、时间戳和十进制等保序键，先选出原始高频键，再用 [ord_histogram](https://crates.io/crates/ord_histogram) 将相邻键的权重合并到代表键。每列代表键及其长度和计数合计最多 32 KiB，无法容纳两个端点时省略这份分布。合并分区时先按键合计权重，再压缩并累计误差上界。缺少完整分布的分区不能当作零行。

## 导入与导出

`CopyParser` 通过 [record_boundary](https://crates.io/crates/record_boundary) 识别跨块记录。文本中的转义换行和引号内的换行属于字段。输入完成后，`next_row_final` 接受没有换行的末行，未闭合的引号仍会报错。单独一行的 `\.` 结束输入。格式枚举从 `anydb_plan::ir` 导入。

二进制字段的外层转义只解一次，带十六进制前缀的内容再交给 [pg_bytea](https://crates.io/crates/pg_bytea) 解码。文本和分隔格式导出时每行生成一个完整帧，接收端无需重新按换行拆分。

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
- 哈希连接使用静态 `xor_filter` 运行时过滤器：负命中跳过精确桶查找，正命中仍做等值核对。构建端超过 `work_mem` 时，先把全部驻留批次依次交给分区器，再写入触发溢出的批次。本地和并行路径使用相同的分区规则，空键单独存放。分区不再收缩时改用块嵌套循环。
- 外部排序用 `loser_tree` 归并有序段。每取出一行，只更新该段到树根的比较路径。排序键相同时按原段顺序输出。只取前几行时，仍用有界堆保留候选行。
- 排序与落盘段用带 CRC32 的 `lz4_frame` 帧；校验失败的过滤器直接丢弃，改为无过滤扫描。有序段保持调用方的 `SortKeySpec` 顺序，降序键会禁用 memcomparable 摘要。
- `SpillManager` 使用 `hio_buf::AlignedBuf` 写入，丢弃段时删除对应的 `spill-{id}.run` 文件，并在 `Drop` 时释放全部段。
- 插件内部查询通过 `SysViewHostSpi::exec_spi` 调用。结果类型从 `anydb_engine_spi` 导入。未绑定会话时返回 `0A000`。
- `DmlHostSpi::fk_enabled()` 表示本次写入需要执行外键逻辑。宿主根据连接策略和目标表的引用关系决定返回值。关闭时，公共执行器跳过批量预取、逐行验证及级联，继续执行普通约束和触发器。
- `DmlHostSpi` 是协议无关的写入宿主契约。`InsertExec` 在非延迟路径先分配标识、跑 `before_row` 与生成列、核对分区，再探测仲裁；延迟路径先探测，未命中才分配并复查。`UpdateExec`、`DeleteExec` 与 `MergeExec` 依次调用 `before_stmt`、`before_row`、生成列、`CHECK`、分区改投、外键，自定义索引一律在存储写入成功后维护，随后才是 `after_row` 与 `after_stmt`。路由在锁定与探测之前完成：写子分区前先设置 schema fence，`UPDATE` 与 `DELETE` 会用 `target.projection` 重映射句柄；主键或分区键变化时先删旧行再插新行，并在目标子分区重新探测唯一键。默认实现只校验空值并编码主键，带触发器的方言覆盖对应钩子。
- `defer_auto_id` 与 `defer_default` 在 `DmlHostSpi` 上通过 `target_meta`、`has_before_insert_trigger` 与 `has_partition_key` 统一求值，外层宿主重写这些方法后不会被内层 `DmlHost` 静默覆盖。只有存在显式非空仲裁、冲突表达式不读取 `EXCLUDED.<列名>`，且该列不是 `BEFORE INSERT` 触发器、`CHECK`、分区键、生成列或任何唯一键的一部分时才延迟。省略列的 `DEFAULT nextval(...)` 同样可以等待仲裁探测，冲突命中时不消费序列值；同一行兼有可延迟与不可延迟默认列时，不可延迟列在首轮探测前求值，可延迟列保留空占位并在探测未命中后求值，即使没有自治列也遵循同一顺序。
- `SysViewHostSpi` 用 `open_scan`、`next_batch`、`close_scan` 句柄逐批输出系统视图；`SysScanExec` 首次拉取时打开句柄，批次耗尽后关闭。`LIMIT` 提前截断、父算子报错或取消时，`Drop` 通过冷路径关闭未读完的句柄。`PgSysViewProvider` 用 `VecDeque` 从队首逐批弹出，避免重复切片复制。
- `DataChunk` 每列一条强类型紧凑车道：定宽标量用连续原生数组，文本、字节与 `jsonb` 用连续字节缓冲加 `u32` 偏移表，空值位图随列存放。过滤只改写 `SelVec` 选择，不复制列数据；`CoprBatch` 一次投影即接入这些车道。
- `InsertExec` 支持 `ON CONFLICT DO NOTHING / DO UPDATE / DO SELECT`、`RETURNING WITH (OLD, NEW)`、主键与二级唯一索引冲突探测、`DO SELECT` 的精确锁强度，以及仲裁探测未命中后才分配 AutoID。仲裁索引先于其他唯一约束探测：表达式仲裁只接受绑定的索引，普通列仲裁只匹配同列集合的普通索引，目标为空时任意主键或唯一键都可命中；只有仲裁未命中时才把其余约束冲突报告为 `23505`。`NULLS DISTINCT` 降级为普通记录的条目既不加锁也不参与冲突探测。`DO UPDATE` 改写分区键时把行从旧分区搬到新分区，同一语句已插入的行再次被改写返回 `21000`。未提供的列交给目录默认值补齐。
- `UpdateExec` 与 `InsertExec` 逐块拉取输入并流式输出 `RETURNING WITH (OLD, NEW)`；唯一索引表达式在构造时编译一次，主键或二级唯一键改动的行统一走 `replace_row` 搬移，并沿用同一冲突探测。`UPDATE ... FROM` 在锁定行、通过 `WHERE` 与 `BEFORE` 之后才登记已改写句柄，后到的重复匹配直接跳过，不会误报 `21000`；无主键表跨分区移动时由宿主分配新句柄。
- `UpdateExec`、`DeleteExec` 与 `MergeExec` 通过 `TableStore` 维护主键、唯一与二级索引，自定义索引只在存储写入成功后更新，删除未命中时不触碰索引；跨分区 `UPDATE` 除目标分区主键外还校验目标分区的维护二级唯一索引，并拒绝只读层上的写入。目标子分区的唯一探测用子表的完整投影编译，行值与列标识一并重映射。
- `MergeExec` 按顺序执行 PG 19 的 `MERGE` 子句，等值连接目标走哈希索引探测，同一目标行被多个源行匹配时返回 `21000`。目标行先过策略 `USING`，`UPDATE`/`INSERT` 产生的新行再过 `WITH CHECK`，失败返回 `42501`。所有谓词与赋值都经异步求值，`nextval`/`currval` 可在语句内重新取值；`UPDATE` 支持分区搬移，`INSERT` 为无主键表分配句柄并按子分区重编译唯一探测，省略列的易变默认值由宿主求值。并发删除使锁定行消失时，`DELETE` 分支不触发 `AFTER` 触发器也不输出 `RETURNING`。
- `InsertExec` 的 `DO UPDATE` 在 `旧行 || 新行` 上求值，`EXCLUDED` 列读取待插入行；新行同样经过 `WITH CHECK`。
- `IndexLookUpExec` 把有序去重的索引页流入有界 `batch_get`，动态增大页大小并应用残余选择。
- `TableSampleExec` 按表存储的物理键范围采样：`BERNOULLI` 按行键哈希过滤，`SYSTEM` 对整段范围的起始键哈希，未命中的范围不发任何存储扫描，`REGIONS()` 每段范围取一行。范围由 `TableSampleExec::with_range_li` 注入，没有范围元数据时整张表存储视为一段范围。
- `AnalyzeExec` 本地采样并写入 `SYS_STATS`。复合索引按前导列逐列统计，排除行句柄，空值单独计数。普通字节键直接借用输入，选出高频值后才复制。不同值数由 `sampled_ndv` 估计，`equi_depth` 线性归并有序桶。与计划器共用 [ord_histogram](https://crates.io/crates/ord_histogram) 选出高频键，同频按键升序排列。分区只汇报局部候选，合并排名可能漏掉未上报的全局高频值。
- `CopyFromExec` 增量解析文本与 CSV 行，支持带引号的多行字段与双引号转义；仅在乐观、无锁且无保存点的事务里使用流水线刷写。悲观路径先锁定主键与全部唯一探测键，行策略 `WITH CHECK` 通过异步谓词求值。`CopyToExec` 按输入批次逐块格式化，CSV 遵循 RFC 4180 的引号、双引号与换行规则，并区分 `NULL` 标记与同名字面量；每块格式化结果都计入 `work_mem`。

## 边界

- `NULL` 不进入等值连接过滤器；构建端含 `NULL` 时禁用 `NOT IN` 短路。合并连接的 `(NULL, NULL)` 永不相等；空构建端仍为 `Left`、`Full` 与 `Anti` 保留 `NULL` 探测行。
- 绝不用 `xor_filter` 做精确去重。
- `PointGet` 与 `IndexLookUp` 始终保留残余选择、Mode A 作用域前缀与悲观锁；每次 KV 与等锁等待都与取消和截止时间竞速。

## 编译与热路径

`compile::compile` 把 `PlanIr` 降为 `PhysExec`：过滤、投影、限制、去重、排序、聚合（含分组集与 `HAVING`）、窗口（含 `QUALIFY`）、哈希连接、集合运算、CTE 引用、相关 `LATERAL` 与递归 CTE 由编译器直接生成；表扫描、点查、索引回表、系统目录、DML 与 `ANALYZE` 等需要存储句柄的叶子通过 `LeafBuilder` 静态契约注入。`LeafBuilder` 由编译器和执行器共享：相关 `LATERAL` 按左行重建右子树，递归 CTE 按工作表迭代重建递归步。

- 复合 `ON` 谓词拆成两侧列等值键与残余谓词：键进哈希桶，残余在 `左行 || 右行` 上校验，`INNER`/`OUTER`/`SEMI`/`ANTI` 语义一致。
- 标量、`EXISTS` 与常量左值的 `IN` 子查询在首次拉取前执行一次，结果写入各表达式共享的槽位；需要外层行的相关子查询按行求值。查询侧由 `CorrelatedSubqueryExec` 重放子计划；DML 内的相关子查询由 `DmlCorrelatedSubquery` 在锁定当前行后刷新共享槽位，`wrap_subquery` 会把这些引用排除出一次性预求值。
- `HAVING`、`QUALIFY` 与聚合/窗口之上的投影通过槽位通道读取算子追加的结果列。

- `EvalScratch` 挂在 `ScalarExpr::Bound` 上复用字面量槽，并用 `SmallVec` 复用列与参数通道，逐行求值不再分配。
- `SUM` 以 `i128` 或 `BigDecimal` 累加，滑窗回退与溢出切换保持对称；`sum(int2/int4)` 按 PG 规则加宽为 `int8`，`sum(int8)` 与 128 位输入返回 `numeric`，不饱和截断。
- `HierarchyExec` 把 `CONNECT BY` 的等值合取拆成 `PRIOR` 列与子行列对，一次扫描建立父键邻接索引；深度优先走查用活跃路径集合判环，`SYS_CONNECT_BY_PATH` 由可回退长度的路径缓冲区增量拼接，整体为线性扫描加输出规模。
- `AggregateExec` 在接收输入时直接折叠哈希表并按字节计量 `work_mem`，计量同时覆盖分组键堆内存、`DISTINCT` 集合与 `string_agg`、`array_agg`、`jsonb_agg` 等可变状态；超限后按分组哈希刷新到溢写分区。输出未溢写时从内存表分页；已溢写时逐个分区装载，若单个分区折叠后仍超过 `work_mem`，按递增深度与独立盐值再次哈希为子分区并逐子分区流式排出，倾斜数据也不会整片驻留；既无递归溢写设备也无溢写目录时，单个分区超出 `work_mem` 直接返回内存超限错误，不会无界驻留。多分组集同样受 `work_mem` 或溢写目录约束。
- 跨核调度位于 `parallel` 模块：拓扑为每个 SQL 工作核建立一个有界 `hio::chan::mpmc` 请求队列与一条 `hio_mesh::inbox_channel` 取消和回复通道，协调核持有 `ParallelClient`，工作核运行常驻 `ParallelWorker` 服务。`HashAgg` 在输入批次达到 `PARALLEL_MIN_ROWS` 且存在对端核时，只对可合并聚合（`COUNT`、`SUM`、`AVG`、`MIN`、`MAX`、布尔与位聚合、方差）和纯参数表达式启用并行：按分组键哈希分区后把列式批次发往对端，对端重建表达式计划与槽位并折叠本地分组，协调核汇合各端局部状态；每核预算为 `work_mem / worker_cnt`，工作核超限时回复溢出标记，协调核合并局部状态后回退本核继续执行；取消令牌通过取消通道级联清理各端作业。批次低于阈值、含 `DISTINCT`、`FILTER`、有序聚合或非纯表达式时保持本地单核直通。
- `SequenceExec` 按每个序列独立的 `SequenceMeta` 步进 `START`、`INCREMENT`、`MIN`、`MAX` 与 `CYCLE`，用 `checked_add` 处理 `i64::MAX` 与 `i64::MIN` 边界。配置分布式 `AutoIdCache` 时，任意合法元数据都从跨节点持久单调 tick 确定性映射到对应值，越过边界按 `CYCLE` 精确回绕或报告耗尽；没有缓存时使用本地游标。
- `SortedExec::with_limit` 用 `BinaryHeap` 保留最小的 N 行，超过上限的行立即淘汰。
- 唯一冲突探测会编译并求值表达式键与部分索引谓词，只检查实际进入索引的行。
