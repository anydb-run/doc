# anydb_store

anydb 的行存储与事务路由。

行数据按 Row Format v2 编码并附带 CRC32 校验；`values` 内是去标签的 v2 载荷（整数按最小宽度小端、浮点用 8 字节可比编码、文本与向量为原始字节），与 `anydb_tuple` 对齐，校验字节则按 `encode_for_checksum` 的 `i64_le`、`u64_le`、`u32_le(len) || raw` 规范计算。校验直接对原始载荷切片重算，部分列投影不会解码或复制未请求的列。读取时按列掩码投影，缺失列自动取 `ColumnMeta::default_val`，因此 `ADD COLUMN DEFAULT <常量>` 不需要重写存量行。


事务层统一驱动悲观、乐观与流水线三种形态，直接构筑于 `anydb_spi_kv::KvStore`：`FOR SHARE` / `FOR KEY SHARE` 映射为 `LockMode::Shared`，`FOR UPDATE` / `FOR NO KEY UPDATE` 映射为 `LockMode::Exclusive`，均支持 `LockWaitPolicy::NoWait` 与 `LockWaitPolicy::SkipLocked`。

`READ COMMITTED` 默认通过 `begin_stmt_snapshot` 刷新语句级快照：冲突在 `TimeoutBudget` 内做有界重试；分页扫描在刷新时间戳时重开整个扫描，避免同一语句跨页看到不同快照。

`SAVEPOINT` 在本地叠加层中按深度保存写入、`NOTIFY` 与每个键的锁强度，回滚子事务只释放本层新加的行锁；本层把外层共享锁升级为排他锁时，回滚会降级回共享锁，外层锁保持不动。待释放锁用哈希集合去重，回滚成本与本层锁数成正比。

`SERIALIZABLE` 通过点读锁与表级 `_s` 范围纪元校验，在提交时拒绝并发的写偏斜并返回 `40001`。读集锁与纪元行预写都会在提交前验证存活锁与已提交范围纪元，无谓词区间的单行写保留单分片快速路径。直接调用 `SqlTxn::scan*` 时按区间前缀登记纪元：无符号或公共句柄主键与 Mode A 作用域在字节上不可区分，因此同时登记无作用域与候选作用域两个纪元，避免 Mode B 扫描漏掉表级幻读。同一表或作用域的纪元只读取一次。

## 关系索引与号段

二级索引点查和范围查询通过当前事务的 `lookup`、`range` 读取，与主表共用同一快照和写集。分区表必须显式提供分片键。调用 `lookup_in_shard_bounded` 可限制返回数量，并获知是否还有匹配行。

引擎的 `fetch_range(table, col, budget)` 独立预留左闭右开的号段。业务回滚会留下空号。预算为零只读当前水位，溢出时不推进水位。

## 使用

以下示例直接使用内存后端 `MemKvStore` 驱动事务：

```rust
use anydb_mock_kv::spi::MemKvStore;
use anydb_store::{Error, SqlTxn, SqlTxnCfg};

async fn demo(store: MemKvStore) -> Result<(), Error> {
  let mut txn = SqlTxn::begin(store, SqlTxnCfg::new().pessimistic()).await?;
  txn.savepoint("sp")?;
  // 写入留在本地叠加层，提交时才进入 KV 存储。
  txn.put(b"logical-key", b"value")?;
  txn.rollback_to_savepoint("sp").await?;
  txn.commit().await?;
  Ok(())
}
```

## 接口

### 行存储

- `TableStore::new`：绑定表描述与主键列，校验物理表号与 Mode A 作用域。
- `TableStore::row_key`、`row_range`：带作用域的行键与区间。
- `TableStore::get`、`batch_get`、`scan`：按列掩码读取，缺失列补目录默认值；`batch_get` 先查事务叠加层，其余键合并为一次快照批读，供 `BatchPointGet` 与 `IndexLookUp` 回表使用。
- `TableStore::scan_index`：扫描二级索引；`SERIALIZABLE` 下同时登记表级谓词版本。键区间把 `Included` / `Excluded` 端点转换为半开扫描边界。
- `TableStore::put_row`、`insert`、`update`、`delete`：写入与二级索引维护；`put_row` 不维护索引；`tier_policy` 拒绝写入时返回 `Error::ReadOnlyTier`（`25006`）。`insert` 为主行键与非降级 `NULL` 唯一索引键附加 `Assertion::NotExist`，重复插入由预写拒绝。删除与更新复用已读出的原始行长度，删除只解码键与谓词所需列；覆盖索引删除只用 `IndexSpec::key_of` 构造键，因此 `INCLUDE` 列不必进入删除投影。
- `TableStore::prepare_backfill`：为在线建索引生成可复用的索引规格，供 DDL 回填逐行复用。
- `encode_row`、`decode_row`：Row v2 编解码；载荷去标签，`decode_row` 对原始载荷重算 CRC32。

### 事务

- `SqlTxn::begin`、`begin_with_start_ts`：基于任意 `anydb_spi_kv::KvStore` 创建事务，`SqlTxnCfg` 指定隔离级别、并发模式、`txn_source` 与超时预算。
- `SqlTxn::get`、`batch_get`、`scan`、`put`、`delete`：点读先查叠加层，再读 KV 快照；`batch_get` 只把未命中叠加层的键送入一次批量快照读；扫描分页读取并合并本地写入，本地删除不会让结果少于 `limit`；流水线刷写后的范围扫描返回不支持。
- `SqlTxn::lock_key_li`、`get_for_update`：按 `LockStrength` 与 `LockWait` 加锁；`NoWait` 返回 `55P03`，`SkipLocked` 跳过冲突键。
- `SqlTxn::savepoint`、`release_savepoint`、`rollback_to_savepoint`、`notify`：子事务写入与通知缓冲；基础深度不记录叠加上层撤销日志，`RELEASE` 与 `ROLLBACK TO` 直接移出子事务日志并并入父层，不为每个键做克隆。
- `SqlTxn::flush_chunk`：仅在无悲观锁且无保存点时启用流水线刷写；刷写后拒绝 `ROLLBACK TO SAVEPOINT`。
- `SqlTxn::commit`、`rollback`：提交前执行 SSI 校验，回滚立即释放全部锁，读取与提交通过底层 `KvStore` 提供的 `HlcTs` 时间戳单调推进。
- `SqlTxn::attach_schema_validator`：挂接节点本地租约证明；租约有效且版本一致时提交跳过目录读，过期或版本不符时回退到权威的目录栅栏检查。
- `SqlTxn::meter_reads` 按作用域内成功读取的键值计量。扫描先合并本地写入，再按最终返回的分页计量。主表读计行数和字节，二级索引读只计字节。空结果、当前事务的写入（含已刷写的值）、冲突重试丢弃的页面和锁校验的重复读取均不计。
- `SqlTxn::record_usage` 按保存点深度累加 `RawUsageDelta`。`usage_pending` 可查当前增量。`RELEASE` 合并增量，`ROLLBACK TO` 丢弃撤销部分，`COMMIT` 通过 `TxnOutcome.usage` 返回结果。

### 状态与错误

- `IsolationLevel`：`ReadCommitted`、`RepeatableRead`、`Serializable`。
- `TxnStateTag`：`Idle`、`Active`、`Failed`；失败后仅允许回滚，错误码 `25P02`。
- `Error::sqlstate`：`40001` 序列化失败、`55P03` 锁不可用、`57014` 语句超时、`25P04` 事务超时、`25P03` 事务内空闲超时、`25006` 只读分层、`0A000` 不支持；包装的目录与索引错误沿用其自身 SQLSTATE，且与 `to_pg_diag().sqlstate` 一致。
