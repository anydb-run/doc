# anydb_tuple

PostgreSQL 值与 TiKV 9 存储格式之间的编解码层：Row Format v2、可比较 Datum、`VectorFloat32` 与相对逻辑键。

本地执行引擎、TiKV 行存储与 Coprocessor DAG 共用这一层，保证写入与读取逐字节一致。键一律是相对逻辑键，`x{keyspace}` 前缀只由 `kv/tikv` 注入或剥离。

## 使用

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // 行值使用紧凑 v2 载荷，NULL 列只记录列 ID。
  let id = 7_i64.to_le_bytes();
  let row = encode_row(&[
    RowColumn::new(1, Some(&id)),
    RowColumn::new(2, Some(b"hello")),
    RowColumn::new(3, None),
  ])?;
  let parsed = RowV2::parse(&row)?;
  assert_eq!(parsed.get(2)?, Some(b"hello".as_slice()));

  // 按列 ID 投影，无需反序列化整行；缺失列回退到默认值。
  let default = b"default";
  let mut projected = Vec::new();
  parsed.project_into(&[1, 2, 3, 4], Some(default), &mut projected)?;
  assert_eq!(projected[2], Some(default.as_slice()));

  // 零向量余弦距离返回 NaN，由表达层按 PostgreSQL 语义处理。
  let left = VectorFloat32::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.as_ref().l2_distance(right.as_ref())?, 5.0);

  // 可比较 Datum：符号位翻转，浮点 NaN 归一化后排在正无穷之上。
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## 接口

### 行格式 v2

- `RowColumn`：一列的列 ID 与紧凑载荷，`None` 表示 NULL。
- `encode_row`：小行用 `u8`/`u16_le`，列 ID 超过 255 或载荷超过 65535 字节时自动切换大行 `u32_le`。
- `encode_row_with_checksum`：按列 ID 升序把规范化列值交给回调，追加 5 字节或 9 字节 CRC32 尾部。
- `RowV2`：解析后按列 ID 二分查找，`get` 不反序列化其他列；`project_into` 用双指针投影有序列 ID，缺失或 NULL 列回退 `default`；`verify_checksum` 重算并比对。

### 可比较 Datum

- `KeyDatum`：`Null`、`Bytea`、`Int`、`Uint`、`Float`、`Decimal`、`Duration`、`Json`、`Vector`、`Min`、`Max`。
- `encode_key` / `encode_value`：分别生成可比较键编码与紧凑值编码；`encode_key_li` / `encode_value_li` 连续编码多个值。
- `split_datum`：按 TiKV `split_datum` 规则切出第一个 Datum。
- 可比较键编码先把 `-0.0` 归一到 `+0.0`，再把所有 `NaN`（含负 NaN）归一到正标准 `NaN`，最后翻转符号位；因此 `NaN` 大于正无穷且等于自身。值编码保留 `-0.0` 的符号与原始 NaN 载荷，与 TiKV 逐字节一致。
- `COMPACT_BYTES` 的长度使用 TiKV 的有符号 zig-zag varint，而非无符号 varint。

### 向量

- `VectorFloat32` / `VectorFloat32Ref`：`u32_le` 维度加连续 `f32_le`，空向量为 `[0, 0, 0, 0]`。
- 构造与解码严格拒绝 `NaN` 与正负无穷。
- `l1_distance`、`l2_distance`、`l2_squared_distance`、`inner_product`、`negative_inner_product`：按 TiKV 用 `f32` 累加。
- `l2_norm`：按 pgvector 用 `f64` 累加。
- `cosine_distance`：零向量返回 `NaN`。

### 逻辑键

- `encode_i64` / `decode_i64`：最高符号位翻转的大端整数。
- 行键：`b't' || encode_i64(table_id) || b"_r" || handle`。
- 索引键：`b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || 列值 || [handle]`。
- `encode_common_handle_index_value`：`IndexValueForClusteredIndexVersion1`，`tail_len | 125 | 1 | 127 | u16_be(长度) | handle`；长度不超过 9 字节时会被 TiKV 误读为旧编码，因此拒绝过短 handle。
- `encode_scope_datum`：Mode A 的 `_scope_id` 编码为 `[0x04, u64_be(scope_id)]`；`scope_range` / `scope_index_range` 给出该 scope 的半开区间，`u64::MAX` 的上界为 `[0x05]`。
- `encode_memcmp` / `decode_memcmp` / `encoded_memcmp_len`：TiKV 内存可比较字串，每 8 字节一组，补零并写 `0xFF - 补齐字节数` 标记。
