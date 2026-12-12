# anydb_tuple

PostgreSQL ਮੁੱਲਾਂ ਅਤੇ TiKV 9 ਸਟੋਰੇਜ ਫਾਰਮੈਟ ਵਿਚਕਾਰ ਐਨਕੋਡਿੰਗ-ਡੀਕੋਡਿੰਗ ਪਰਤ: Row Format v2, ਤੁਲਨਾਯੋਗ Datum, `VectorFloat32` ਅਤੇ ਸਾਪੇਖ ਤਾਰਕਿਕ ਕੁੰਜੀਆਂ।

ਸਥਾਨਕ ਨਿਰਪਾਦਨ ਇੰਜਣ, TiKV ਰੋ-ਸਟੋਰੇਜ ਅਤੇ Coprocessor DAG ਇਸੇ ਪਰਤ ਨੂੰ ਸਾਂਝਾ ਕਰਦੇ ਹਨ, ਜਿਸ ਨਾਲ ਲਿਖਤ ਅਤੇ ਪੜ੍ਹਤ ਬਾਈਟ-ਦਰ-ਬਾਈਟ ਇਕਸਾਰ ਰਹਿੰਦੀ ਹੈ। ਸਾਰੀਆਂ ਕੁੰਜੀਆਂ ਸਾਪੇਖ ਤਾਰਕਿਕ ਕੁੰਜੀਆਂ ਹੁੰਦੀਆਂ ਹਨ; `x{keyspace}` ਪ੍ਰੀਫਿਕਸ ਸਿਰਫ਼ `kv/tikv` ਵੱਲੋਂ ਹੀ ਸ਼ਾਮਲ ਜਾਂ ਹਟਾਇਆ ਜਾਂਦਾ ਹੈ।

## ਵਰਤੋਂ

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // ਰੋ-ਮੁੱਲ ਸੰਖੇਪ v2 ਪੇਲੋਡ ਦੀ ਵਰਤੋਂ ਕਰਦੇ ਹਨ; NULL ਕਾਲਮਾਂ ਵਿੱਚ ਸਿਰਫ਼ ਕਾਲਮ ID ਰਿਕਾਰਡ ਕੀਤਾ ਜਾਂਦਾ ਹੈ।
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

  // ਦੂਰੀ TiKV ਵਾਂਗ f32 ਨਾਲ ਜੋੜੀ
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // ਤੁਲਨਾਯੋਗ Datum: ਚਿੰਨ੍ਹ ਬਿੱਟ ਉਲਟਾਅ, ਫਲੋਟਿੰਗ-ਪੁਆਇੰਟ NaN ਨੂੰ ਨਾਰਮਲਾਈਜ਼ ਕਰਨ ਤੋਂ ਬਾਅਦ ਧਨਾਤਮਕ ਅਨੰਤ ਤੋਂ ਉੱਪਰ ਰੱਖਿਆ ਜਾਂਦਾ ਹੈ।
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## ਇੰਟਰਫੇਸ

### ਲਾਈਨ ਫਾਰਮੈਟ v2

- `RowColumn`: ਇੱਕ ਕਾਲਮ ਦੀ ਕਾਲਮ ID ਅਤੇ ਕੰਪੈਕਟ ਪੇਲੋਡ; `None` ਦਾ ਅਰਥ NULL ਹੈ।
- `encode_row`: ਛੋਟੀਆਂ ਲਾਈਨਾਂ ਲਈ `u8`/`u16_le` ਵਰਤੀਆਂ ਜਾਂਦੀਆਂ ਹਨ; ਜਦੋਂ ਕਾਲਮ ID 255 ਤੋਂ ਵੱਧ ਜਾਂ ਪੇਲੋਡ 65535 ਬਾਈਟਾਂ ਤੋਂ ਵੱਧ ਹੋਵੇ, ਤਾਂ ਆਪਣੇ ਆਪ ਵੱਡੀ ਲਾਈਨ `u32_le` ਵੱਲ ਬਦਲ ਜਾਂਦੀ ਹੈ।
- `encode_row_with_checksum_stream`: ਨਾਰਮਲਾਈਜ਼ਡ ਕਾਲਮ ਮੁੱਲਾਂ ਨੂੰ ਕਾਲਮ ID ਦੇ ਚੜ੍ਹਦੇ ਕ੍ਰਮ ਅਨੁਸਾਰ ਸਟ੍ਰੀਮਿੰਗ CRC32 ਵਿੱਚ ਲਿਖਦਾ ਹੈ, ਫਿਰ 5 ਜਾਂ 9 ਬਾਈਟਾਂ ਦੀ ਟੇਲ ਜੋੜਦਾ ਹੈ; ਪੂਰੀ ਪ੍ਰਕਿਰਿਆ ਦੌਰਾਨ ਕੋਈ ਵਿਚਕਾਰਲਾ ਬਫ਼ਰ ਅਲਾਟ ਨਹੀਂ ਕੀਤਾ ਜਾਂਦਾ।
- `RowV2`: ਪਾਰਸ ਕਰਨ ਤੋਂ ਬਾਅਦ ਕਾਲਮ ID ਦੇ ਆਧਾਰ 'ਤੇ ਬਾਈਨਰੀ ਖੋਜ ਕਰਦਾ ਹੈ; `get` ਅਤੇ `is_null` ਦੋਵੇਂ ਹੋਰ ਕਾਲਮਾਂ ਨੂੰ ਡੀਸੀਰੀਅਲਾਈਜ਼ ਨਹੀਂ ਕਰਦੇ; `verify_checksum_stream` ਸਟ੍ਰੀਮਿੰਗ ਢੰਗ ਨਾਲ ਚੈੱਕਸਮ ਦੁਬਾਰਾ ਗਣਨਾ ਕਰਕੇ ਟੇਲ ਨਾਲ ਮੇਲ ਖਾਂਦਾ ਹੈ।

### ਤੁਲਨਾਯੋਗ Datum

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`।
- `encode_key` / `encode_value`: ਕ੍ਰਮਵਾਰ ਤੁਲਨਾਯੋਗ ਕੁੰਜੀ ਕੋਡ ਅਤੇ ਕੰਪੈਕਟ ਮੁੱਲ ਕੋਡ ਤਿਆਰ ਕਰਦੇ ਹਨ; `encode_key_li` ਲਗਾਤਾਰ ਕਈ ਮੁੱਲਾਂ ਨੂੰ ਕੋਡ ਕਰਦਾ ਹੈ।
- ਤੁਲਨਾਯੋਗ ਕੁੰਜੀ ਕੋਡ ਪਹਿਲਾਂ `-0.0` ਨੂੰ `+0.0` ਵਿੱਚ ਨਾਰਮਲਾਈਜ਼ ਕਰਦਾ ਹੈ, ਫਿਰ ਸਾਰੇ `NaN` (ਨਕਾਰਾਤਮਕ NaN ਸਮੇਤ) ਨੂੰ ਧਨਾਤਮਕ ਮਿਆਰੀ `NaN` ਵਿੱਚ ਨਾਰਮਲਾਈਜ਼ ਕਰਦਾ ਹੈ, ਅਤੇ ਅੰਤ ਵਿੱਚ ਚਿੰਨ੍ਹ ਬਿੱਟ ਨੂੰ ਉਲਟਾ ਦਿੰਦਾ ਹੈ; ਇਸ ਲਈ `NaN` ਧਨਾਤਮਕ ਅਨੰਤ ਤੋਂ ਵੱਡਾ ਅਤੇ ਆਪਣੇ ਆਪ ਦੇ ਬਰਾਬਰ ਹੁੰਦਾ ਹੈ। ਮੁੱਲ ਕੋਡ `-0.0` ਦੇ ਚਿੰਨ੍ਹ ਅਤੇ ਮੂਲ NaN ਪੇਲੋਡ ਨੂੰ ਸੰਭਾਲ ਕੇ ਰੱਖਦਾ ਹੈ, ਜੋ TiKV ਦੇ ਬਾਈਟ-ਦਰ-ਬਾਈਟ ਫਾਰਮੈਟ ਨਾਲ ਮੇਲ ਖਾਂਦਾ ਹੈ।
- `COMPACT_BYTES` ਦੀ ਲੰਬਾਈ ਲਈ TiKV ਦਾ ਸਾਈਨਡ zig-zag varint ਵਰਤਿਆ ਜਾਂਦਾ ਹੈ, ਅਨਸਾਈਨਡ varint ਨਹੀਂ।

### ਵੈਕਟਰ

- `VectorFloat32` / `VectorFloat32Ref`: `u32_le` ਡਾਇਮੈਨਸ਼ਨ ਦੇ ਨਾਲ ਲਗਾਤਾਰ `f32_le`; ਖਾਲੀ ਵੈਕਟਰ `[0, 0, 0, 0]` ਹੁੰਦਾ ਹੈ।
- ਨਿਰਮਾਣ ਅਤੇ ਡੀਕੋਡਿੰਗ ਦੌਰਾਨ `NaN` ਅਤੇ ਧਨਾਤਮਕ/ਨਕਾਰਾਤਮਕ ਅਨੰਤ ਨੂੰ ਸਖ਼ਤੀ ਨਾਲ ਰੱਦ ਕੀਤਾ ਜਾਂਦਾ ਹੈ।
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: TiKV ਅਨੁਸਾਰ `f32` ਨਾਲ ਜੋੜੇ ਜਾਂਦੇ ਹਨ।
- `l2_norm`: pgvector ਅਨੁਸਾਰ `f64` ਨਾਲ ਜੋੜਿਆ ਜਾਂਦਾ ਹੈ।
- `cosine_distance`: ਸਿਫ਼ਰ ਵੈਕਟਰ ਲਈ `NaN` ਵਾਪਸ ਕਰਦਾ ਹੈ।

### ਲੌਜਿਕਲ ਕੁੰਜੀ

- `encode_i64` / `decode_i64`: ਉੱਚਤਮ ਚਿੰਨ੍ਹ ਬਿੱਟ ਨੂੰ ਉਲਟਾਇਆ ਗਿਆ ਬਿੱਗ-ਐਂਡੀਅਨ ਪੂਰਨ ਅੰਕ।
- ਲਾਈਨ ਕੁੰਜੀ: `b't' || encode_i64(table_id) || b"_r" || handle`।
- ਇੰਡੈਕਸ ਕੁੰਜੀ: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || ਕਾਲਮ ਮੁੱਲ || [handle]`।
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, `tail_len | 125 | 1 | 127 | u16_be(ਲੰਬਾਈ) | handle`; ਜੇ ਲੰਬਾਈ 9 ਬਾਈਟਾਂ ਤੋਂ ਘੱਟ ਜਾਂ ਬਰਾਬਰ ਹੋਵੇ, ਤਾਂ TiKV ਇਸ ਨੂੰ ਗ਼ਲਤੀ ਨਾਲ ਪੁਰਾਣੇ ਕੋਡ ਵਜੋਂ ਪੜ੍ਹ ਸਕਦਾ ਹੈ, ਇਸ ਲਈ ਬਹੁਤ ਛੋਟੇ handle ਨੂੰ ਰੱਦ ਕੀਤਾ ਜਾਂਦਾ ਹੈ।
- `encode_scope_datum`: Mode A ਵਿੱਚ `_scope_id` ਨੂੰ `[0x04, u64_be(scope_id)]` ਵਜੋਂ ਕੋਡ ਕੀਤਾ ਜਾਂਦਾ ਹੈ; `scope_range` / `scope_index_range` ਉਸ scope ਦਾ ਅਰਧ-ਖੁੱਲ੍ਹਾ ਅੰਤਰਾਲ ਦਿੰਦੇ ਹਨ, ਅਤੇ `u64::MAX` ਦਾ ਉੱਪਰੀ ਸੀਮਾ `[0x05]` ਹੈ।
- `encode_memcmp` / `decode_memcmp`: TiKV ਦੇ ਮੈਮੋਰੀ-ਤੁਲਨਾਯੋਗ ਸਟ੍ਰਿੰਗਾਂ, ਹਰ 8 ਬਾਈਟਾਂ ਦਾ ਇੱਕ ਸਮੂਹ; ਸਿਫ਼ਰਾਂ ਨਾਲ ਪੂਰਾ ਕਰਕੇ `0xFF - ਪੂਰਾ ਕੀਤੇ ਬਾਈਟਾਂ ਦੀ ਗਿਣਤੀ` ਮਾਰਕਰ ਲਿਖਿਆ ਜਾਂਦਾ ਹੈ।
