# anydb_base

anydb 各层共用的基础类型：组织与对象标识、权限位、键区间、版本戳、PostgreSQL 数值、零拷贝 `Datum`、列式微批与统一错误。

上层用它描述组织隔离、键空间边界、线上类型与失败语义。

`OwnedDatum`、`SqlDecimal` 与时间戳类型同时被 SQL 引擎、`core/tuple` 行编码和 `kv/tikv` 解码路径使用，因此高精度十进制与时间依赖保持在 crate 级共享，不按 SQL 方言拆分特性。

## 使用

```rust
use std::str::FromStr;

use anydb_base::{BatchChunk, Datum, Error, KeyRange, PgNumeric, SqlType, OrgId};

fn main() -> Result<(), Error> {
  // Zero is reserved for the system catalog.
  let org = OrgId::new(7).check_user()?;
  assert_eq!(org.get(), 7);

  // 半开区间 [prefix, strinc(prefix))；全 0xFF 前缀延伸到键空间末尾。
  let range = KeyRange::prefix_range(b"user:");
  assert!(range.contains(b"user:1"));

  // PostgreSQL numeric 支持 NaN 与正负无穷。
  let value = PgNumeric::from_str("12.34")?;
  assert_eq!(value.to_string(), "12.34");

  // 列式微批保存定宽列，并用独立位图记录空值。
  let mut chunk = BatchChunk::new(&[SqlType::Int4])?;
  chunk.push_row(&[Datum::Int4(7)])?;
  assert_eq!(chunk.get(0, 0)?, Datum::Int4(7));
  Ok(())
}
```

## 按请求计量 CPU

`cpu::CpuMeter` 在每次异步任务开始和结束运行时读取线程 CPU 时钟。任务挂起、网络阻塞和等待锁的时间不计入。读取失败会报错，禁止用响应耗时代替。独立请求在同线程内嵌套运行时，外层会扣除内层的消耗。

- 对可随时取消的操作使用 `run`，一次轮询结束时就能发现超限。
- 涉及事务时使用 `track`，在长循环、脚本回跳和提交前调用 `cpu::checkpoint()`。提交完成后保留真实结果。检查点之间可能略微超过组限时，计量保留实际耗时。
- 在请求入口读取 `GroupPolicy`。同一次请求的重试、分批取数和内部函数沿用原预算。新请求才读取更新后的组配置。

托管服务启动工作核时启用默认组，单次 CPU 时限为 1 秒。嵌入式宿主调用 `cpu_policy().enable()` 启用组限时，单独接入统计不会改变查询行为。完整示例见 `examples/cpu.rs`。

宿主通过 `GroupPolicy::attach` 接入同一工作核共享的 `GroupCache`。在计时前调用 `resolve`，传入认证时确定的组织、登录角色和可选的 `UserId`。外部策略只认组织与用户，不能把角色号当成用户号。

```rust
use anydb_base::{Result, RoleId, OrgId, cpu::{CpuMeter, GroupPolicy, checkpoint}};

async fn request(
  policy: &GroupPolicy,
  org: OrgId,
  login: RoleId,
  cpu_ns: &mut u64,
) -> Result<()> {
  let mut meter = CpuMeter::new(policy.limit(org, login));
  let outcome = meter.track(async { checkpoint() }).await;
  // 先记录实耗，超限失败的请求也要记账。
  *cpu_ns = cpu_ns.saturating_add(meter.used_ns());
  outcome?
}
```

## 接口

### 标识与权限

- `OrgId`：`u64` 组织标识，`SYS` 为 0 并保留给系统目录；`check_user` 拒绝系统组织。
- `DatabaseId`、`SchemaId`、`TableId`、`ScopeId`、`ColId`、`IndexId`、`RoleId`、`Oid`：四级命名空间与目录对象标识（`ScopeId` 用于 Mode A 共享模板前导隔离，`ColId` 同时用作 Fory Tag ID）。
- `RoleScope`：角色行政广度，`ClusterSuperuser`、`OrgAdmin`、`DatabaseScoped`，全仓库唯一定义，`to_u8` / `from_u8` 供元数据编解码。
- `StorageEpoch`：存储代际，`advance` 用于 O(1) 截断与隔离旧任务。
- `PrivFlag`：`USAGE`、`CREATE`、`CONNECT`、`SELECT`、`INSERT`、`UPDATE`、`DELETE`、`TRUNCATE`、`REFERENCES`、`TRIGGER`、`MAINTAIN` 权限位，支持位运算与 `ALL` 组合。

### 存储分层

- `StorageTier`：`Hot`、`Hybrid`、`Cold`，热路径默认 `Hot`。
- `TierWritePolicy`：`ReadWrite`、`AppendOnly`、`ReadOnly`。
- `TierPolicy`：`Copy` 的分层与写策略，`HOT_ONLY` 为零开销默认值，`is_hot_only` 与 `allows_write` 为 `const fn`；`Cold` 或 `ReadOnly` 均拒绝写入。

### 键区间

- `KeyBound`：`Unbounded`、`Included`、`Excluded` 三种端点。
- `KeyRange`：半开区间 `[begin, end)`，提供 `new`、`checked`、`all`、`prefix_range`、`contains`、`is_empty` 与 `fingerprint`。
- `strinc`：前缀的紧邻后继；空前缀或全 `0xFF` 前缀返回 `None`。

### 版本与键空间

- `Tso`：TiKV PD 分配的 64 位单调 Timestamp Oracle（高 46 位物理毫秒 + 低 18 位逻辑计数器），提供 `compose`、`physical_ms`、`logical`、`to_be_bytes` / `from_be_bytes`。
- `KeyspaceId`：校验 TiKV API v2 的 24-bit 集群 keyspace ID（上限 `MAX_KEYSPACE_ID = 0x00FF_FFFF`），`api_v2_prefix` 输出 4 字节 `[b'x', b2, b1, b0]`；`api_v2_upper_bound` 给出排他上界，末位 keyspace 返回 `[b'y']` 以匹配 TiKV 的非空 `end_key` 规则。
- `KeyPrefix`：内联栈存储的物理键前缀（`SmallVec<[u8; KEYSPACE_PREFIX_LEN]>`），提供 `from_keyspace`、`from_slice`、`pack` / `strip`、`pack_range` 与 `range`。
- `RootScope`：TiKV 集群级根隔离域，包含 `Default`（`"anydb"`）、`Named`（`named` 构造并校验非空且不含 `'/'`）与 `Id(KeyspaceId)`。

### 数值与类型

- `PgNumeric`：有限十进制加 `NaN`、`Infinity`、`-Infinity`，排序遵循 PostgreSQL；支持解析、格式化与半远离零舍入。
- `SqlType`：PostgreSQL 19 内建类型、无符号与高位宽扩展类型（`i8`、`u8`、`u16`、`u32`、`u64`、`i128`、`u128`、`vector`），以及 MariaDB 与 Oracle 的 `year`、`set64`、`binary_float`、`binary_double`、`raw`、`blob`、`clob`；`oid` / `from_oid` 双向映射，扩展类型同时提供数组 OID 的正反映射。
- `OidMap`：PostgreSQL 原生 OID 与固定扩展区间 `EXT_BASE`。

### 数据模型

- `Datum<'a>`：借用文本、字节串与数值，零拷贝解码；另有 `Date`（Unix 纪元天数）、`Time` / `TimeTz`（微秒）、`Interval`、`Vector`、`Oid` 与 `Jsonb`。
- `OwnedDatum`：拥有文本、字节串与向量，可重新借出为 `Datum`。
- `PgInterval`：PostgreSQL `interval` 的月、日与微秒三段表示，月与日是日历量而非固定时长。
- `RowSlice<'a>`：`SmallVec` 内联 16 个值的行。
- `BatchChunk`：定宽列缓冲、空值位图与 `SelVec` 活跃行选择；`SelVec` 支持全选与位掩码。

### 超时

- `TimeoutKind`：语句、事务、事务内空闲、锁等待与会话空闲五种超时，`sqlstate` 与 `message` 对应 PostgreSQL 19 的 SQLSTATE 和原文，`is_fatal` 区分 `ERROR` 与 `FATAL`。
- `TimeoutCeiling`：组织、数据库或角色任一层施加的硬上限，`strict_multi_org` 给出多组织隔离的默认值；`0` 表示该层不设限。`validate_child` 拒绝宽于父层的子层配置，`validate_explicit_set` 在父层非零时同时拒绝越界值与显式 `0`（改用 `RESET` 继承），`clamp_to` 在运行时按父层收紧既有配置。
- `TimeoutCfg`：会话请求的超时值，`0` 表示未请求，不能绕过任何非零上限。
- `EffectiveTimeout`：`resolve` 取会话请求与组织、数据库、角色四层中的最小非零值；`lock_ttl_cap_ms` 只由后三层决定，不存在进程级全局上限。
- `resolve_conn_limit`：取组织、数据库、角色三层中最小的有效连接上限，`0` 与负数表示该层不限或继承，三层都不设限时返回 `0`。
- `TimeoutBudget`：语句、事务与锁三组 `Instant` 截止时间，提供 `effective_deadline`、`remaining_ms`、`remaining_dur` 与 `expired_kind`；平局时锁优先，事务超时因 `FATAL` 优先上报。

### 错误与工具

- `Error`：分类错误，`sqlstate` 映射 PostgreSQL SQLSTATE，`is_retryable` 标记可重试冲突，`to_pg_diag` 转为线上诊断。
- `PgDiag`：映射 PostgreSQL v3 `ErrorResponse` 的 `C`/`M`/`D`/`H`/`P`/`s`/`t`/`c`/`n`/`d` 字段，提供 `with_detail`、`with_hint`、`with_position`、`with_object` 及高频报错构造器。
- `pg_err`：由 `tool/pgErrSync.js` 从 PostgreSQL 19 生成的 269 个 SQLSTATE 常量与 3603 条报错模板；`lookup_errmsg_sqlstate` 按字面量片段匹配消息并返回 SQLSTATE。
- `Result<T>`：固定使用 `Error` 的结果别名。
- `crc32`、`now_us`：记录校验与微秒级粗粒度时钟。
