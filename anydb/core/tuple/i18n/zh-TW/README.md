# anydb_tuple

PostgreSQL 值与 TiKV 9 存储格式之间的编解码层：Row Format v2、可比较 Datum、`VectorFloat32` 与相对逻辑键。

本地执行引擎、TiKV 行存储与 Coprocessor DAG 共用这一层，确保写入与读取逐字节一致。键一律是相对逻辑键，`x{keyspace}` 前缀仅由 `kv/tikv` 注入或剥离。

## 使用

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // 行值使用紧凑 v2 有效负载，NULL 列仅记录列 ID。
  let id = 7_i64.to_le_bytes();
  let text = b"hello";
  let row = encode_row(&[
    RowColumn::new(1, Some(&id)),
    RowColumn::new(2, Some(text)),
    RowColumn::new(3, None),
  ])?;
  let parsed = RowV2::parse(&row)?;
  assert_eq!(parsed.get(2)?, Some(text.as_slice()));
  assert_eq!(parsed.get(3)?, None);
  assert!(parsed.is_null(3));
  assert!(!parsed.is_null(4));

  // 距离核依 TiKV 以 f32 累加。
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // 可比较 Datum：符号位翻转，浮点 NaN 经归一化后置于正无穷之上。
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## 接口

### 行格式 v2

- `RowColumn`：单列的列 ID 与紧凑有效负载，`None` 表示 NULL。
- `encode_row`：小型行使用 `u8`/`u16_le`；当列 ID 超过 255 或有效负载超过 65535 字节时，自动切换为大型行 `u32_le`。
- `encode_row_with_checksum_stream`：依列 ID 升序将规范化列值写入流式 CRC32，追加 5 字节或 9 字节表尾，全程不分配中间缓冲区。
- `RowV2`：解析后依列 ID 进行二分查找，`get` 与 `is_null` 均不会反序列化其他列；`verify_checksum_stream` 以流式方式重新计算并与表尾比对。

### 可比较 Datum

- `KeyDatum`：`Null`、`Bytea`、`Int`、`Uint`、`Float`、`Decimal`、`Duration`、`Json`、`Vector`、`Min`、`Max`。
- `encode_key` / `encode_value`：分别生成可比较键编码与紧凑值编码；`encode_key_li` 连续编码多个值。
- 可比较键编码先将 `-0.0` 归一化为 `+0.0`，再将所有 `NaN`（含负 NaN）归一化为正标准 `NaN`，最后翻转符号位；因此 `NaN` 大于正无穷且等于自身。值编码保留 `-0.0` 的符号与原始 NaN 有效负载，与 TiKV 逐字节一致。
- `COMPACT_BYTES` 的长度采用 TiKV 的有符号 zig-zag varint，而非无符号 varint。

### 向量

- `VectorFloat32` / `VectorFloat32Ref`：`u32_le` 维度后接连续的 `f32_le`，空向量为 `[0, 0, 0, 0]`。
- 构造与解码严格拒绝 `NaN` 以及正负无穷。
- `l1_distance`、`l2_distance`、`inner_product`、`negative_inner_product`：依 TiKV 以 `f32` 累加。
- `l2_norm`：依 pgvector 以 `f64` 累加。
- `cosine_distance`：零向量返回 `NaN`。

### 逻辑键

- `encode_i64` / `decode_i64`：最高符号位翻转的大端整数。
- 行键：`b't' || encode_i64(table_id) || b"_r" || handle`。
- 索引键：`b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || 列值 || [handle]`。
- `encode_common_handle_index_value`：`IndexValueForClusteredIndexVersion1`，`tail_len | 125 | 1 | 127 | u16_be(长度) | handle`；若长度不超过 9 字节，TiKV 会误读为旧编码，因此拒绝过短的 handle。
- `encode_scope_datum`：Mode A 的 `_scope_id` 编码为 `[0x04, u64_be(scope_id)]`；`scope_range` / `scope_index_range` 提供该 scope 的半开区间，`u64::MAX` 的上界为 `[0x05]`。
- `encode_memcmp` / `decode_memcmp`：TiKV 内存可比较字符串，每 8 字节为一组，补零后写入 `0xFF - 补齐字节数` 标记。
