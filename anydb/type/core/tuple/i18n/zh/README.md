# anydb_tuple

PostgreSQL 值与统一键值存储格式（行格式 v2、Comparable Datum、`VectorFloat32` 以及相对逻辑键）之间的编码/解码层。

本地执行引擎与键值存储后端均共享此层，从而保证写入与读取的字节级一致性。键始终为相对逻辑键，键空间 `x{keyspace}` 前缀由共享的 `KeyspaceCodec` 注入或剥离。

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

  // 距离核以 f32 累加。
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

### 键值编码

- `encode_key` 和 `decode_key` 处理保序键。`encode_key_li` 一次编码多个字段。`encode_value` 和 `decode_value` 处理紧凑值。两类解码器各自拒绝另一类专用标签，空字节串也需要完整编码。
- `key_datum_len` 和 `value_datum_len` 可直接定位下一字段。十进制长度包含头部和完整载荷，截断时返回错误。
- 键编码统一正负零和所有非数，排序时非数大于正无穷。值编码保留负零符号和非数的原始位。

### 向量

- `VectorFloat32` / `VectorFloat32Ref`：由 `u32_le` 维度后接连续的 `f32_le` 值组成；空向量为 `[0, 0, 0, 0]`。
- 构造和解码时严格拒绝 `NaN` 及正/负无穷大。
- `l1_distance`、`l2_distance`、`inner_product`、`negative_inner_product`：按元素顺序用 `f32` 累加，避免求和顺序改变导致本地与下推结果不同。
- `l2_norm` 通过 `vec_dist::l2_norm_f32_le` 直接读取小端字节，用 `f64` 累加，无需复制或对齐。调用方用 `l2_norm()?` 传递长度错误。
- `cosine_distance`：对零向量返回 `NaN`。

### 逻辑键

- 表编号和索引编号直接用 `ordkey::encode_i64_arr` 翻转符号位并写为大端字节。`decode_i64` 读取输入开头的八个字节并还原编号。
- `record_prefix_arr` 在栈上生成行前缀。行键由 `b't'`、表编号、`b"_r"` 和行句柄依次组成。
- 索引键由 `b't'`、表编号、`b"_i"`、索引编号、列值和可选的行句柄依次组成。
- `encode_common_handle_index_value`：`IndexValueForClusteredIndexVersion1`，编码为 `tail_len | 125 | 1 | 127 | u16_be(length) | handle`；标记与 `u16_be(length)` 长度头共同区分合法短句柄与旧版九字节载荷，而不是总宽度。空串句柄仍为三字节（`0x01 0x00 0x00`），构成九字节值且可正常解码；零字节句柄、声明的长度与内容不符以及截断帧在读写两侧都会被拒绝。
- `encode_memcmp` / `decode_memcmp`：内存可比较字符串，按 8 字节分块，不足部分以零填充，后接 `0xFF - pad_bytes` 标记。
