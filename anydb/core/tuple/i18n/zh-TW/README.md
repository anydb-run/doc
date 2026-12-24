# anydb_tuple

PostgreSQL 值與 TiKV 9 儲存格式（行格式 v2、Comparable Datum、`VectorFloat32` 以及相對邏輯鍵）之間的編碼／解碼層。

本機執行引擎、TiKV 行儲存與 Coprocessor DAG 皆共用此層，以確保寫入與讀取的位元組級一致性。鍵始終為相對邏輯鍵；`x{keyspace}` 前綴僅由 `kv/tikv` 注入或移除。

## 用法

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // 行值使用緊縮的 v2 有效負載；NULL 欄位僅記錄欄位 ID。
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

  // 距離核以 f32 累加，與 TiKV 一致。
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Comparable Datum：符號位取反；浮點 NaN 被歸一化為排序在正無窮大之上。
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## 介面

### 行格式 v2

- `RowColumn`：欄位的 ID 及緊縮有效負載；`None` 表示 NULL。
- `encode_row`：小型行使用 `u8`/`u16_le`；當欄位 ID 超過 255 或有效負載超過 65535 位元組時，自動切換為大型行格式 `u32_le`。
- `encode_row_with_checksum_stream`：按欄位 ID 升序將歸一化的欄位值寫入流式 CRC32，並追加 5 位元組或 9 位元組的結尾，全程不分配中間緩衝區。
- `RowV2`：解析後按欄位 ID 進行二分搜尋；`get` 與 `is_null` 不會反序列化其他欄位。`verify_checksum_stream` 以流式方式重新計算校驗和，並將其與結尾校驗和比較。

### Comparable Datum

- `KeyDatum`：`Null`、`Bytea`、`Int`、`Uint`、`Float`、`Decimal`、`Duration`、`Json`、`Vector`、`Min`、`Max`。
- `encode_key` / `encode_value`：分別產生可比較鍵的編碼與緊縮值的編碼；`encode_key_li` 可連續編碼多個值。
- 可比較鍵編碼首先將 `-0.0` 歸一化為 `+0.0`，然後將所有 `NaN`（包括負 NaN）歸一化為規範的正 `NaN`，最後翻轉符號位；因此 `NaN` 大於正無窮大且等於自身。值編碼則保留 `-0.0` 的符號與原始 NaN 有效負載，確保與 TiKV 逐位元組一致。
- `COMPACT_BYTES` 中的長度使用 TiKV 的有號 zig-zag 變長整數，而非無號變長整數。

### 向量

- `VectorFloat32` / `VectorFloat32Ref`：由 `u32_le` 維度後接連續的 `f32_le` 值組成；空向量為 `[0, 0, 0, 0]`。
- 建構與解碼時嚴格拒絕 `NaN` 以及正／負無窮大。
- `l1_distance`、`l2_distance`、`inner_product`、`negative_inner_product`：與 TiKV 一致，使用 `f32` 累加。
- `l2_norm`：與 pgvector 一致，使用 `f64` 累加。
- `cosine_distance`：對零向量回傳 `NaN`。

### 邏輯鍵

- `encode_i64` / `decode_i64`：大端整數，且最高有效符號位被翻轉。
- 行鍵：`b't' || encode_i64(table_id) || b"_r" || handle`。
- 索引鍵：`b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || column_values || [handle]`。
- `encode_common_handle_index_value`：`IndexValueForClusteredIndexVersion1`，編碼為 `tail_len | 125 | 1 | 127 | u16_be(length) | handle`；當長度為 9 位元組或更短時，TiKV 可能將其誤讀為舊版編碼，因此過短的句柄會被拒絕。
- `encode_memcmp` / `decode_memcmp`：TiKV 記憶體可比較字串，按 8 位元組分塊，不足部分以零填充，後接 `0xFF - pad_bytes` 標記。
