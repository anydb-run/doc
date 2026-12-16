# anydb_tuple

PostgreSQL 值與 TiKV 9 儲存格式（行格式 v2、可比較 Datum、`VectorFloat32` 及相對邏輯鍵）之間的編碼/解碼層。

本機執行引擎、TiKV 行儲存與 Coprocessor DAG 皆共用此層，確保寫入與讀取之間逐位元一致。鍵始終為相對邏輯鍵；`x{keyspace}` 前綴僅由 `kv/tikv` 注入或移除。

## 用法

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // 行值採用精簡的 v2 有效負載；NULL 欄位僅記錄欄位 ID。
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

  // 距離內核以 f32 累加，與 TiKV 相同。
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // 可比較 Datum：符號位取反；浮點 NaN 會正規化為排序在正無限大之上。
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## 介面

### 行格式 v2

- `RowColumn`：欄位 ID 與精簡有效負載；`None` 表示 NULL。
- `encode_row`：小型行使用 `u8`/`u16_le`；當欄位 ID 超過 255 或有效負載超過 65535 位元組時，自動切換為大型行的 `u32_le`。
- `encode_row_with_checksum_stream`：以遞增欄位 ID 順序將正規化欄位值寫入流式 CRC32，附加 5 位元組或 9 位元組的後綴，且全程不分配中間緩衝區。
- `RowV2`：解析後依欄位 ID 進行二元搜尋；`get` 與 `is_null` 不會反序列化其他欄位。`verify_checksum_stream` 以流式方式重新計算校驗和，並與後綴中的校驗和比對。

### 可比較 Datum

- `KeyDatum`：`Null`、`Bytea`、`Int`、`Uint`、`Float`、`Decimal`、`Duration`、`Json`、`Vector`、`Min`、`Max`。
- `encode_key` / `encode_value`：分別產生可比較鍵編碼與精簡值編碼；`encode_key_li` 連續編碼多個值。
- 可比較鍵編碼首先將 `-0.0` 正規化為 `+0.0`，接著將所有 `NaN`（含負 NaN）正規化為規範的正 `NaN`，最後翻轉符號位；因此 `NaN` 的比較結果大於正無窮大，且與自身相等。值編碼則保留 `-0.0` 的符號與原始 NaN 有效負載，確保與 TiKV 逐位元一致。
- `COMPACT_BYTES` 中的長度採用 TiKV 的有號 zig-zag varint，而非無號 varint。

### 向量

- `VectorFloat32` / `VectorFloat32Ref`：`u32_le` 維度後接連續的 `f32_le` 值；空向量為 `[0, 0, 0, 0]`。
- 建構與解碼時會嚴格拒絕 `NaN` 以及正、負無窮大。
- `l1_distance`、`l2_distance`、`inner_product`、`negative_inner_product`：以 `f32` 累加，與 TiKV 一致。
- `l2_norm`：以 `f64` 累加，與 pgvector 一致。
- `cosine_distance`：對零向量回傳 `NaN`。

### 邏輯鍵

- `encode_i64` / `decode_i64`：大端序整數，翻轉最高有效符號位。
- 行鍵：`b't' || encode_i64(table_id) || b"_r" || handle`。
- 索引鍵：`b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || column_values || [handle]`。
- `encode_common_handle_index_value`：`IndexValueForClusteredIndexVersion1`，編碼為 `tail_len | 125 | 1 | 127 | u16_be(length) | handle`；當長度為 9 位元組或更短時，TiKV 可能誤讀為舊版編碼，因此過短的 handle 會被拒絕。
- `encode_scope_datum`：在 Mode A 中，`_scope_id` 編碼為 `[0x04, u64_be(scope_id)]`；`scope_range` / `scope_index_range` 產生該 scope 的半開區間，上界 `u64::MAX` 編碼為 `[0x05]`。
- `encode_memcmp` / `decode_memcmp`：TiKV 記憶體中可比較字串，以 8 位元組區塊分組，零填充，並附上 `0xFF - pad_bytes` 標記。
