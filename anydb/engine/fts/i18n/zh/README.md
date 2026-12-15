# anydb_fts

anydb 的三项二级能力：全文检索、行级安全与集群事件通知。

三个子系统彼此独立，都按单核所有权设计：会话、计划缓存和存储句柄不跨线程共享，跨核只通过 `hio_mesh` 传递消息。

## 全文检索

`TsVector` 保存按词典序排列的词元、位置和权重；`TsQuery` 支持 `&`、`|`、`!` 与 `<->` 位置短语。

```rust
use anydb_fts_core::{TsConfig, TsQuery, TsVector};

let vector = TsVector::from_text("the quick brown fox", TsConfig::English);
assert_eq!(vector.position_li("quick"), [2]);

let query = TsQuery::parse("'quick' <-> 'brown'").unwrap();
assert!(query.matches(&vector));
```

英语配置丢弃停用词，但位置计数照常前进，因此跨停用词的短语间距与 PostgreSQL 一致。分词只做 ASCII 小写折叠；多字节字符按原字节保留。

倒排索引不把一整条 posting list 放进一个键。所有行共享 `t{phys}_i{idx}{scope}` 前缀，`ShardedGin::with_prefix` 允许非 SQL 引擎换成 `v{org}{db}V{ver}` 逻辑前缀：

- `\x00 || 词元 || \x01 || u48 分片`：压缩分片，值为 `roaring::RoaringBitmap`，每片最多 `2^16` 个文档偏移。
- `\x02 || doc_id`：文档到句柄的紧凑行；`\x03 || 类型 || 句柄`：句柄到文档编号。
- `\x04 || 词元 || \x01 || doc_id`：在线写入的 `+1` / `-1` 增量。
- `\x06 || doc_id`：完整 `tsvector`，只在短语或排序精确校验时读取。
- `\x07 || doc_id`：BM25 统计行，编码文档长度与每个词元的词频，排序不必重读完整向量。

文档编号由 `anydb_autoid` 的 `GinDoc` 序列分配，重启、删除和压缩都不会回退。

布尔求值先把查询编译成后缀程序，再迭代执行，不为每个节点创建装箱 future。`Not` 用流式补集扫描文档行，不再先物化全部文档；`And` 的负项直接从前项结果中扣除。短语取反与带权取反仍需按位置或权重精确校验，因此保留全集候选，由回表校验收窄。回表校验按 `SCAN_PAGE` 分页读取向量与句柄，宽查询不会同时驻留全部向量。

```rust
use anydb_base::IndexId;
use anydb_fts::gin::{GinConfig, ShardedGin};

let cfg = GinConfig::new(1024, IndexId::new(7), None);
let gin = ShardedGin::new(cfg).unwrap();
```

生产环境用 `TiKvGinStore` 把 `GinStore` 绑定到当前 `SqlTxn`；每个读写方法都先检查并应用调用方的 `TimeoutBudget`，过期预算在发出批量请求前返回 `Error::Timeout`。`GinStore` 的其余实现可用于嵌入与测试。

## 行级安全

`RlsPolicy` 对应一行 `pg_policy`。`RlsPlanner::compile` 把一个 `RlsRequest` 编译成 `using`、`check`、安全屏障和计划缓存键。

```rust
use anydb_base::RoleId;
use anydb_fts::rls::{Cmd, PolicyCmd, RlsExpr, RlsPlanner, RlsPolicy, RlsRequest, RlsRow};

let policies = vec![
  RlsPolicy::permissive(1, 100, PolicyCmd::Select).with_using(RlsExpr::pred("owner", true)),
  RlsPolicy::restrictive(2, 100, PolicyCmd::Select).with_using(RlsExpr::pred("region", true)),
];
let request = RlsRequest::new(100, RoleId(7), Cmd::Select, &policies);
let plan = RlsPlanner::compile(&request).unwrap();
let row = RlsRow::new().with_pred("owner", true).with_pred("region", true);
assert!(plan.visible(&row).unwrap());
```

组合规则与 PostgreSQL 一致：`PERMISSIVE` 策略先做 `OR`，`RESTRICTIVE` 策略再做 `AND`，两组之间 `AND`。没有任何 applicable 的宽松策略时默认拒绝。策略的 `role_li` 为空表示 `PUBLIC`。

`WITH CHECK` 覆盖 `INSERT`、`UPDATE`、`INSERT ... ON CONFLICT DO UPDATE`、`MERGE` 与 `COPY FROM`。更新语句未写 `WITH CHECK` 时回退到 `USING`。校验失败返回 `Error::RlsViolation`，SQLSTATE 为 `42501`；错误报告第一个真正贡献了 `WITH CHECK` 表达式的策略，而不是仅参与 `USING` 或仅用于 `SELECT` 的策略。

`LEAKPROOF` 屏障把策略谓词拆成两部分：

- `barrier.pushdown` 只含 leakproof 表达式，可安全下推到存储或索引；
- `barrier.local` 含其余表达式，必须在屏障之上求值。

用户提供的非 leakproof 条件永远不会先于策略谓词执行，`1 / (secret - 10)` 看不到被策略隐藏的行。`AND` 逐项拆分，只要 `OR` 中有一个非 leakproof 分支，整个 `OR` 留在本地。

模式 A 的 `_scope_id` 谓词始终加入 `using` 和 `check`，且位于 `BYPASSRLS` 之下。超级用户只跨同库行，不能跨组织。

计划缓存键 `PlanCacheKey { role_id, bypass_rls, policy_version, mode_a_scope }` 包含视图安全上下文解析后的有效角色，以及固化进谓词的模式 A 作用域。`SECURITY DEFINER` 视图按属主角色匹配策略，并通过 `SecurityMode::definer` 显式携带属主的 `bypass_rls`/`is_owner` 标志，因此具备 `BYPASSRLS` 或表属主身份的调用者也无法提升该函数权限；`SECURITY INVOKER` 使用调用者自身的标志。

`INSERT ... ON CONFLICT DO UPDATE` 与 `MERGE` 一条语句可能走多个分支。`RlsPlan::branch_check_li` 与 `branch_using_li` 为每个动作保留独立谓词；`enforce_branch` 与 `visible_branch` 只校验实际执行的分支，`enforce` 则保留所有分支的保守 `AND`。

`FilterPlan::barrier` 表示策略谓词与用户条件合并后是否仍需要屏障；即使策略全部 leakproof，只要用户条件不 leakproof，该标志仍为真。

## 集群通知

`NotifyBuffer` 在事务内暂存 `NOTIFY`：

- 载荷上限 8000 字节，频道名上限 63 字节；
- 同一事务内 `(频道, 载荷)` 去重；
- `SAVEPOINT` 记录深度，`RELEASE` 把内层通知合并到父层，`ROLLBACK TO` 只丢弃内层；
- 只有调用方 `COMMIT` 时 `commit_buffer` 才会把存活通知写入同一事务的 `MutationOverlay`。

`SYS_NOTIFY_LOG` 的键为：

```text
t{10}_r {org_id} {database_id} {time_bucket} {start_ts} {seq}
```

所有扫描和 GC 都从 `(org_id, database_id)` 前缀开始，跨组织不可见。时间桶按 TSO 物理毫秒每 60 秒切分，GC 只删除整桶，不触碰当前桶。

```rust
use anydb_base::{DatabaseId, OrgId};
use anydb_fts::notify::{MemNotifyLog, NotifyBuffer, commit_buffer};

let mut log = MemNotifyLog::new();
let mut buffer = NotifyBuffer::new();
buffer.notify("orders", "created").unwrap();
commit_buffer(&mut buffer, &mut log, OrgId(1), DatabaseId(2), 1 << 18).unwrap();
```

`NotifyHub` 在构造时接收启动 `now_tso`，从该时间戳开始订阅，不回放更早历史。`poll` 每次都从该水位重扫，并按持久化键去重：键按 `start_ts` 排序，但事务按提交顺序可见，若用键序做水位，晚提交的长事务会被永久跳过。去重集合就是这个正确性的代价；`advance_since_ts` 把水位推进到 GC 安全提交界，并清理界下所有键，使长期订阅下集合大小保持有界。

`poll` 把 `'A'` 帧放入目标会话队列，再通过 `WakeMatrix` 的 `CoreWakeGate` 唤醒对应 Worker Core；运行中的核不会产生系统调用，只有睡眠边沿才真正唤醒。`drain_core_frame_li` 把一个核的全部待发帧交给 Infra Core，由它经 mesh 发送；最终 `SessionNotifyQueue` 由 Worker Core 自己持有，并调用 `ready_for_query` 释放。

每个会话的帧只在 `ReadyForQuery('I')` 边界发出。`T` 或 `E` 边界继续缓存，因此通知不会插进多行 `DataRow` 中间。

```rust
use hio_mesh::WakeMatrix;
use anydb_fts::notify::{NotifyHub, ReadyTag, SessionId};
```

## 使用约束

- 一个索引、一个频道订阅集合由一个核拥有；写者不共享内存，跨核通过 `hio_mesh` 交付。
- 文档位置使用 `u16`，单文档可表示 16383 个词元位置。
- 分词只折叠 ASCII 大小写；分词器不做词干化，`english` 配置只过滤停用词。
- 位置短语的操作数必须是词元或短语链；布尔子表达式参与 `<->` 时无法给出位置区间。
- `NotifyHub` 按 Hub 级水位订阅，靠键去重保证晚提交事务不丢；持久化日志本身不是提交序队列。
- `drain_core_frame_li` 是跨核交接点：帧离开 Hub 映射，经 mesh 到达拥有该会话的 Worker。
- GC 以整时间桶为单位，当前桶不会提前清理。

## 测试

`engine/fts/tests/` 覆盖：

- 跨分片高频词交集与压缩归并。测试从分片边界前开始分配文档编号，验证自动归并、手动清空增量以及归并前后的命中集合一致；
- 短语 `<->` 与距离 `<N>`、墓碑与重建；
- RLS 宽松/严格组合、默认拒绝、`WITH CHECK` 的 `42501`、ON CONFLICT/`MERGE` 分支校验、`LEAKPROOF` 屏障、模式 A 作用域与计划缓存键；
- 通知去重、`SAVEPOINT` 回滚、提交/回滚写日志、组织与库隔离、启动历史不回放、晚提交事务、跨核帧交接、睡眠核唤醒、`ReadyForQuery('I')` 帧边界。
