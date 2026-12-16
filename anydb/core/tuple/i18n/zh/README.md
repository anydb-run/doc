# anydb_tuple

PostgreSQL 值与 TiKV 9 存储格式（行格式 v2、Comparable Datum、`VectorFloat32` 以及相对逻辑键）之间的编码/解码层。

本地执行引擎、TiKV 行存储和 Coprocessor DAG 均共享此层，从而保证写入与读取的字节级一致性。键始终为相对逻辑键；`x{keyspace}` 前缀仅由 `kv/tikv` 注入或剥离。

## 用法

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // 行值使用紧凑的 v2 有效负载；NULL 列仅记录列 ID。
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

  // 距离核以 f32 累加，与 TiKV 一致。
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Comparable Datum：符号位取反；浮点 NaN 被归一化为排序在正无穷之上。
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## 接口

### 行格式 v2

- `RowColumn`：列的 ID 及紧凑有效负载；`None` 表示 NULL。
- `encode_row`：小行使用 `u8`/`u16_le`；当列 ID 超过 255 或有效负载超过 65535 字节时，自动切换为大行格式 `u32_le`。
- `encode_row_with_checksum_stream`：按列 ID 升序将归一化的列值写入流式 CRC32，追加 5 字节或 9 字节的尾部，全程不分配中间缓冲区。
- `RowV2`：解析后按列 ID 进行二分查找；`get` 和 `is_null` 不会反序列化其他列。`verify_checksum_stream` 以流式方式重新计算校验和，并将其与尾部校验和进行比较。

### Comparable Datum

- `KeyDatum`：`Null`、`Bytea`、`Int`、`Uint`、`Float`、`Decimal`、`Duration`、`Json`、`Vector`、`Min`、`Max`。
- `encode_key` / `encode_value`：分别生成可比较的键编码和紧凑的值编码；`encode_key_li` 可连续编码多个值。
- 可比较键编码首先将 `-0.0` 归一化为 `+0.0`，然后将所有 `NaN`（包括负 NaN）归一化为规范的正 `NaN`，最后翻转符号位；因此 `NaN` 大于正无穷大且等于自身。值编码则保留 `-0.0` 的符号和原始 NaN 有效载荷，确保与 TiKV 逐字节一致。
- `COMPACT_BYTES` 中的长度使用 TiKV 的有符号 zig-zag 变长整数，而非无符号变长整数。

### 向量

- `VectorFloat32` / `VectorFloat32Ref`：由 `u32_le` 维度后接连续的 `f32_le` 值组成；空向量为 `[0, 0, 0, 0]`。
- 构造和解码时严格拒绝 `NaN` 及正/负无穷大。
- `l1_distance`、`l2_distance`、`inner_product`、`negative_inner_product`：与 TiKV 一致，使用 `f32` 累加。
- `l2_norm`：与 pgvector 一致，使用 `f64` 累加。
- `cosine_distance`：对零向量返回 `NaN`。

### 逻辑键

- `encode_i64` / `decode_i64`：大端整数，且最高有效符号位被翻转。
- 行键：`b't' || encode_i64(table_id) || b"_r" || handle`。
- 索引键：`b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || column_values || [handle]`。
- `encode_common_handle_index_value`：`IndexValueForClusteredIndexVersion1`，编码为 `tail_len | 125 | 1 | 127 | u16_be(length) | handle`；当长度为 9 字节或更短时，TiKV 可能将其误读为旧版编码，因此过短的句柄会被拒绝。
- `encode_scope_datum`：在模式 A 中，`_scope_id` 编码为 `[0x04, u64_be(scope_id)]`；`scope_range` / `scope_index_range` 生成该作用域的左闭右开区间，其上界 `u64::MAX` 编码为 `[0x05]`。
- `encode_memcmp` / `decode_memcmp`：TiKV 内存可比较字符串，按 8 字节分块，不足部分以零填充，后接 `0xFF - pad_bytes` 标记。
