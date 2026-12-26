# anydb_base

anydb 各层共用的基础类型：组织与对象标识符、权限位、键范围、版本时间戳、PostgreSQL 数值类型、零拷贝 `Datum`、列式微批次以及统一错误。

该模块仅依赖 `anydb_int`，不涉及任何 I/O 操作。上层模块使用它来描述组织隔离、键空间边界、网络传输类型以及失败语义。

`OwnedDatum`、`SqlDecimal` 和时间戳类型被 SQL 引擎、`core/tuple` 行编码以及 `kv/` 解码路径并发使用。因此，高精度十进制和时间相关的依赖项在 crate 层面保持共享，不会按 SQL 方言拆分为不同特性。

## 按请求计量 CPU

`cpu::CpuMeter` 在异步任务开始和结束运行时读取线程 CPU 时钟。挂起等待网络与锁的时间不计费。托管服务默认组的单次 CPU 限时为 1 秒。

`UsageSlice` 是工作核交给收集器的固定 128 字节记录。`user_id` 为认证时的稳定数据库用户号，零表示未归属。`cpu_ns` 保留线程 CPU 纳秒，按用户汇总后再换算。登录角色和以微秒为单位的诊断计数不参与计费。

## 使用示例

```rust
use std::str::FromStr;

use anydb_base::{BatchChunk, Datum, Error, KeyRange, PgNumeric, SqlType, OrgId};

fn main() -> Result<(), Error> {
  // 组织 0 保留用于系统目录；业务组织必须为非零值。
  let org = OrgId::new(7).check_user()?;
  assert_eq!(org.get(), 7);

  // 左闭右开区间 [prefix, prefix_end(prefix))；全 0xFF 前缀可扩展至键空间末尾。
  let range = KeyRange::prefix_range(b"user:");
  assert!(range.contains(b"user:1"));

  // PostgreSQL 数值类型支持 NaN 以及正负无穷大。
  let value = PgNumeric::from_str("12.34")?;
  assert_eq!(value.to_string(), "12.34");

  // 列式微批次存储固定宽度的列，并使用独立的位图记录空值。
  let mut chunk = BatchChunk::new(&[SqlType::Int4])?;
  chunk.push_row(&[Datum::Int4(7)])?;
  assert_eq!(chunk.get(0, 0)?, Datum::Int4(7));
  Ok(())
}
```

## 接口

### 身份与权限

- `OrgId`：`u64` 类型的组织标识符；`SYS` 对应 0，保留用于系统目录。`check_user` 会拒绝系统组织。
- `DatabaseId`、`SchemaId`、`TableId`、`ColId`、`IndexId`、`RoleId`、`Oid`：四级命名空间及目录对象标识符。
- `UserOrgId`、`OrgScope`：编译期强制非零的租户标识（`OrgScope::System` 与 `OrgScope::Org(UserOrgId)`）。多级租户层级与授权门控（`TenantPlane`、`TenantAuthSpi`、`GateSlot`）位于 `anydb_tenant` 与 `anydb_spi_tenant`。
- `StorageEpoch`：存储代次。`advance` 用于实现 O(1) 截断并隔离过期任务。
- `PrivFlag`：对应 `USAGE`、`CREATE`、`CONNECT`、`SELECT`、`INSERT`、`UPDATE`、`DELETE`、`TRUNCATE`、`REFERENCES`、`TRIGGER` 和 `MAINTAIN` 的权限位，支持按位操作以及 `ALL` 组合。

### 存储分层

- `StorageTier`：`Hot`、`Hybrid`、`Cold`；热路径默认为 `Hot`。
- `TierWritePolicy`：`ReadWrite`、`AppendOnly`、`ReadOnly`。
- `TierPolicy`：`Copy` 的分层与写策略；`HOT_ONLY` 为零开销默认值；`is_hot_only` 和 `allows_write` 为 `const fn`；`Cold` 或 `ReadOnly` 均拒绝写入。

### 键范围

- `KeyBound`：三种端点类型——`Unbounded`、`Included`、`Excluded`。
- `KeyRange`：半开区间 `[begin, end)`；提供 `new`、`checked`、`all`、`prefix_range`、`contains`、`is_empty` 及 `fingerprint`。
- 扫描整个前缀时，直接用 `ordkey::prefix_end` 求排他上界。空前缀和全 `0xFF` 前缀没有有限上界。只读取单个键时，用 `ordkey::next_key` 在键后追加零字节。

### 版本与键空间

- `Tso`：64 位单调递增时间戳预言机，高位为 46 位物理毫秒、低位为 18 位逻辑计数器；提供 `new`、`get`、`compose`、`physical_ms`、`to_be_bytes` / `from_be_bytes`，以及 `tso_to_hlc` / `hlc_to_tso` / `hlc_to_tso_u64` 转换。
- `KeyspaceId`：校验 AnyDB 自研对称存储的 24 位键空间 ID（上界 `MAX_KEYSPACE_ID = 0x00FF_FFFF`），定义位于 `anydb_spi_type`；`prefix_bytes` 输出 4 字节 `[b'x', b2, b1, b0]`；`upper_bound` 返回排他上界，最后一个键空间返回 `[b'y']`，使每个键空间保持非空且前缀有序的半开区间 `[x<id>, next_prefix)`。
- `KeyPrefix`：栈内联的物理键前缀（`SmallVec<[u8; KEYSPACE_PREFIX_LEN]>`）；提供 `from_keyspace`、`from_slice`、`pack` / `strip`、`pack_range` 及 `range`。

### 数值与类型

二进制字段的文本编解码由 [pg_bytea](https://crates.io/crates/pg_bytea) 提供。向已有缓冲区写入带前缀的十六进制值时，直接调用 `pg_bytea::write`。

- `PgNumeric`：有限小数及 `NaN`、`Infinity`、`-Infinity`；排序遵循 PostgreSQL；支持解析、格式化及半远离零舍入。
- `SqlType`：PostgreSQL 19 内置类型、无符号及宽泛扩展类型（`i8`、`u8`、`u16`、`u32`、`u64`、`i128`、`u128`、`vector`），以及 MariaDB 和 Oracle 的 `year`、`set64`、`binary_float`、`binary_double`、`raw`、`blob`、`clob`；`oid` / `from_oid` 双向互转，扩展类型还携带正向/反向数组 OID 映射。
- `OidMap`：PostgreSQL 原生 OID 及固定扩展范围 `EXT_BASE`。

### 数据模型

- `Datum<'a>`：借用文本、字节串及数值实现零拷贝解码；还包括 `Date`（自 Unix 纪元起的天数）、`Time` / `TimeTz`（微秒）、`Interval`、`Vector`、`Oid` 及 `Jsonb`。
- `OwnedDatum`：拥有文本、字节串及向量，可重新借用为 `Datum`。
- 由月、日和微秒三个分量表示的 PostgreSQL `interval` 类型，其中月和日是基于日历的时间量，而非固定时长的数值。
- 在一个 `SmallVec` 中直接内联 16 个值的行结构。
- 包含固定宽度列缓冲区、空值位图以及用于活动行选择的 `SelVec`；`SelVec` 支持全选和位掩码。

### 超时

- 五种超时类别——语句、事务、事务内空闲、锁等待和会话空闲。`sqlstate` 和 `message` 对应 PostgreSQL 19 的 SQLSTATE 和原始消息文本；`is_fatal` 用于区分 `ERROR` 与 `FATAL`。
- 在组织、数据库或角色级别施加的硬性上限。`strict_multi_org` 为多组织隔离提供默认值；`0` 表示该级别无限制。`validate_child` 会拒绝比父级更宽松的子级设置；`validate_explicit_set` 会拒绝超出范围的数值以及父级非零时显式设置的 `0`（如需继承请使用 `RESET`）；`clamp_to` 在运行时收紧现有设置，使其符合父级上限。
- 会话请求的超时值；`0` 表示未请求，且无法绕过任何非零上限。
- `resolve` 选取会话请求、组织、数据库和角色四个层级中最小的非零值；`lock_ttl_cap_ms` 仅由后三个层级决定，不设进程级全局上限。
- `resolve_conn_limit`: 选取组织、数据库和角色层级中最小的有效连接数上限；`0` 或负值表示该层级无限制或继承上级。若三个层级均未设置限制，则返回 `0`。
- 包含语句、事务和锁三组 `Instant` 截止时间，提供 `effective_deadline`、`remaining_ms`、`remaining_dur` 和 `expired_kind`。并列时锁超时优先；事务超时首先触发，因为其级别为 `FATAL`。

### 重试与取消

`AbortableBackoff` 和 `cas_backoff_wait` 遵循语句、事务和锁等待预算。前者还能响应取消。退避策略、同键请求合并和滑动窗口限流由调用方直接从 [hio_ctrl](https://crates.io/crates/hio_ctrl) 导入。

### 错误与工具

- 分类错误。`sqlstate` 对应 PostgreSQL SQLSTATE，`is_retryable` 标记可重试冲突，`to_pg_diag` 将其转换为网络传输诊断信息。
- 映射 PostgreSQL v3 `ErrorResponse` 中的 `C`/`M`/`D`/`H`/`P`/`s`/`t`/`c`/`n`/`d` 字段；提供 `with_detail`、`with_hint`、`with_position`、`with_object` 及常见错误场景的构造函数。
- `pg_err`：由 `tool/pgErrSync.js` 从 PostgreSQL 19 生成的 269 个 SQLSTATE 常量和 3,603 条错误消息模板；`lookup_errmsg_sqlstate` 通过字面片段匹配消息并返回 SQLSTATE。
- `Result<T>`：一个始终使用 `Error` 的结果别名。
- `crc32`、`now_us`：记录校验和以及具有微秒级精度的粗粒度时钟。
