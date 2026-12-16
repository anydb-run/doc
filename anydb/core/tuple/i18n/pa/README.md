# anydb_tuple

PostgreSQL ਮੁੱਲਾਂ ਅਤੇ TiKV 9 ਸਟੋਰੇਜ ਫਾਰਮੈਟ ਵਿਚਕਾਰ ਐਨਕੋਡਿੰਗ/ਡੀਕੋਡਿੰਗ ਪਰਤ: Row Format v2, comparable Datum, `VectorFloat32`, ਅਤੇ ਸਾਪੇਖ ਤਾਰਕਿਕ ਕੀ।

ਸਥਾਨਕ ਨਿਰਪਾਦਨ ਇੰਜਣ, TiKV ਰੋ ਸਟੋਰੇਜ ਅਤੇ Coprocessor DAG ਸਾਰੇ ਇਸ ਪਰਤ ਨੂੰ ਸਾਂਝਾ ਕਰਦੇ ਹਨ, ਜੋ ਲਿਖਤਾਂ ਅਤੇ ਪੜ੍ਹਾਈਆਂ ਵਿਚਕਾਰ ਬਾਈਟ-ਦਰ-ਬਾਈਟ ਸੰਗਤਤਾ ਯਕੀਨੀ ਬਣਾਉਂਦਾ ਹੈ। ਕੀ ਹਮੇਸ਼ਾ ਸਾਪੇਖ ਤਾਰਕਿਕ ਕੀ ਹੁੰਦੇ ਹਨ; `x{keyspace}` ਪ੍ਰੀਫਿਕਸ ਸਿਰਫ਼ `kv/tikv` ਦੁਆਰਾ ਸ਼ਾਮਲ ਜਾਂ ਹਟਾਇਆ ਜਾਂਦਾ ਹੈ।

## ਵਰਤੋਂ

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // Row ਮੁੱਲ ਕੰਪੈਕਟ v2 ਪੇਲੋਡ ਵਰਤਦੇ ਹਨ; NULL ਕਾਲਮ ਸਿਰਫ਼ ਕਾਲਮ ID ਰਿਕਾਰਡ ਕਰਦੇ ਹਨ।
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

  // TiKV ਵਾਂਗ, ਦੂਰੀ ਕਰਨਲ f32 ਵਿੱਚ ਸੰਚਿਤ ਹੁੰਦੇ ਹਨ।
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Comparable Datum: ਚਿੰਨ੍ਹ ਬਿੱਟ ਉਲਟਾ ਦਿੱਤਾ ਜਾਂਦਾ ਹੈ; ਫਲੋਟਿੰਗ-ਪੁਆਇੰਟ NaN ਨੂੰ ਧਨਾਤਮਕ ਅਨੰਤਤਾ ਤੋਂ ਉੱਪਰ ਸੋਰਟ ਕਰਨ ਲਈ ਨਾਰਮਲਾਈਜ਼ ਕੀਤਾ ਜਾਂਦਾ ਹੈ।
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## ਇੰਟਰਫੇਸ

### Row Format v2

- `RowColumn`: ਕਾਲਮ ਦੀ ID ਅਤੇ ਕੰਪੈਕਟ ਪੇਲੋਡ; `None` ਦਾ ਅਰਥ NULL ਹੈ।
- `encode_row`: ਛੋਟੇ ਰੋ `u8`/`u16_le` ਵਰਤਦੇ ਹਨ; ਜਦੋਂ ਕੋਈ ਕਾਲਮ ID 255 ਤੋਂ ਵੱਧ ਹੋ ਜਾਂਦੀ ਹੈ ਜਾਂ ਕੋਈ ਪੇਲੋਡ 65535 ਬਾਈਟ ਤੋਂ ਵੱਧ ਹੋ ਜਾਂਦਾ ਹੈ, ਤਾਂ ਇਹ ਆਪਣੇ ਆਪ ਵੱਡੇ-ਰੋ `u32_le` ਵਿੱਚ ਬਦਲ ਜਾਂਦਾ ਹੈ।
- `encode_row_with_checksum_stream`: ਨਾਰਮਲਾਈਜ਼ਡ ਕਾਲਮ ਮੁੱਲਾਂ ਨੂੰ ਵਧਦੇ ਕਾਲਮ-ID ਕ੍ਰਮ ਵਿੱਚ ਇੱਕ ਸਟ੍ਰੀਮਿੰਗ CRC32 ਵਿੱਚ ਲਿਖਦਾ ਹੈ, 5-ਬਾਈਟ ਜਾਂ 9-ਬਾਈਟ ਟ੍ਰੇਲਰ ਜੋੜਦਾ ਹੈ, ਅਤੇ ਪੂਰੀ ਪ੍ਰਕਿਰਿਆ ਦੌਰਾਨ ਕੋਈ ਵਿਚਕਾਰਲਾ ਬਫ਼ਰ ਅਲਾਟ ਨਹੀਂ ਕਰਦਾ।
- `RowV2`: ਪਾਰਸ ਕਰਨ ਤੋਂ ਬਾਅਦ, ਕਾਲਮ ID ਅਨੁਸਾਰ ਬਾਈਨਰੀ ਖੋਜ ਕਰਦਾ ਹੈ; `get` ਅਤੇ `is_null` ਹੋਰ ਕਾਲਮਾਂ ਨੂੰ ਡੀਸੀਰੀਅਲਾਈਜ਼ ਨਹੀਂ ਕਰਦੇ। `verify_checksum_stream` ਸਟ੍ਰੀਮਿੰਗ ਢੰਗ ਨਾਲ ਚੈਕਸਮ ਦੁਬਾਰਾ ਗਣਨਾ ਕਰਦਾ ਹੈ ਅਤੇ ਇਸਦੀ ਤੁਲਨਾ ਟ੍ਰੇਲਰ ਨਾਲ ਕਰਦਾ ਹੈ।

### Comparable Datum

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`।
- `encode_key` / `encode_value`: ਕ੍ਰਮਵਾਰ ਤੁਲਨਾਯੋਗ ਕੀ ਐਨਕੋਡਿੰਗ ਅਤੇ ਕੰਪੈਕਟ ਮੁੱਲ ਐਨਕੋਡਿੰਗ ਤਿਆਰ ਕਰਦੇ ਹਨ; `encode_key_li` ਕਈ ਮੁੱਲਾਂ ਨੂੰ ਲਗਾਤਾਰ ਐਨਕੋਡ ਕਰਦਾ ਹੈ।
- ਤੁਲਨਾਯੋਗ ਕੀ ਕੋਡਿੰਗ ਪਹਿਲਾਂ `-0.0` ਨੂੰ `+0.0` ਵਿੱਚ ਮਿਆਰੀ ਕਰਦੀ ਹੈ, ਫਿਰ ਸਾਰੇ `NaN` (ਨਕਾਰਾਤਮਕ NaN ਸਮੇਤ) ਨੂੰ ਮਿਆਰੀ ਧਨਾਤਮਕ `NaN` ਵਿੱਚ ਮਿਆਰੀ ਕਰਦੀ ਹੈ, ਅਤੇ ਅੰਤ ਵਿੱਚ ਚਿੰਨ੍ਹ ਬੀਟ ਫਲਿਪ ਕਰਦੀ ਹੈ; ਇਸ ਲਈ `NaN`, ਧਨਾਤਮਕ ਅਨੰਤ ਤੋਂ ਵੱਡਾ ਮੰਨਿਆ ਜਾਂਦਾ ਹੈ ਅਤੇ ਆਪਣੇ ਆਪ ਦੇ ਬਰਾਬਰ ਹੈ। ਮੁੱਲ ਕੋਡਿੰਗ `-0.0` ਦੇ ਚਿੰਨ੍ਹ ਅਤੇ ਮੂਲ NaN ਪਲੇਡਲੋਡ ਨੂੰ ਸੁਰੱਖਿਅਤ ਰੱਖਦੀ ਹੈ, ਜੋ TiKV ਨਾਲ ਬਾਈਟ-ਤੋਂ-ਬਾਈਟ ਸੁਮਾਨਿਤਾ ਯਕੀਨੀ ਬਣਾਉਂਦੀ ਹੈ।
- `COMPACT_BYTES` ਵਿੱਚ ਲੰਬਾਈ TiKV ਦੇ ਚਿੰਨ੍ਹ-ਵਾਲੇ ਜ਼ਿਗ-ਜ਼ੈਗ ਵੇਰੀੰਟ ਦੀ ਵਰਤੋਂ ਕਰਦੀ ਹੈ, ਅਸੰਕੇਤ ਵੇਰੀੰਟ ਦੀ ਨਹੀਂ।

### ਵੈਕਟਰ

- `VectorFloat32` / `VectorFloat32Ref`: `u32_le` ਮਾਪ ਫਿਰ ਲਗਾਤਾਰ `f32_le` ਮੁੱਲ; ਖਾਲੀ ਵੈਕਟਰ `[0, 0, 0, 0]` ਹੁੰਦਾ ਹੈ।
- ਨਿਰਮਾਣ ਅਤੇ ਡੀ-ਕੋਡਿੰਗ ਵਿੱਚ `NaN` ਅਤੇ ਧਨਾਤਮਕ/ਨਕਾਰਾਤਮਕ ਅਨੰਤ ਨੂੰ ਕਟਵੇਂ ਢੰਗ ਨਾਲ ਨਕਾਰਿਆ ਜਾਂਦਾ ਹੈ।
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: `f32` ਵਿੱਚ ਜੋੜੇ ਜਾਂਦੇ ਹਨ, ਜਿਵੇਂ TiKV ਵਿੱਚ ਹੈ।
- `l2_norm`: `f64` ਵਿੱਚ ਜੋੜਿਆ ਜਾਂਦਾ ਹੈ, ਜਿਵੇਂ pgvector ਵਿੱਚ ਹੈ।
- `cosine_distance`: ਸਿਫ਼ਰ ਵੈਕਟਰਾਂ ਲਈ `NaN` ਲਾਟਦੀ ਹੈ।

### ਲੌਜਿਕਲ ਕੀ

- `encode_i64` / `decode_i64`: ਬਿਗ-ਏਂਡੀਅਨ ਪੂਰਨ ਅੰਕ ਜਿੱਥੇ ਸਭ ਤੋਂ ਮਹੱਤਵਪੂਰਨ ਚਿੰਨ੍ਹ ਬੀਟ ਫਲਿਪ ਕੀਤੀ ਹੁੰਦੀ ਹੈ।
- ਰਾਉ ਕੀ: `b't' || encode_i64(table_id) || b"_r" || handle`।
- ਇੰਡੈਕਸ ਕੀ: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || column_values || [handle]`।
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, ਜਿਸਨੂੰ `tail_len | 125 | 1 | 127 | u16_be(length) | handle` ਵਜੋਂ ਕੋਡ ਕੀਤਾ ਜਾਂਦਾ ਹੈ; ਜਦੋਂ ਲੰਬਾਈ 9 ਬਾਈਟ ਜਾਂ ਘੱਟ ਹੋਵੇ, ਤਾਂ TiKV ਇਸਨੂੰ ਪੁਰਾਤਨ ਕੋਡਿੰਗ ਵਜੋਂ ਗਲਤ ਪੜ੍ਹ ਸਕਦਾ ਹੈ, ਇਸ ਲਈ ਬਹੁਤ ਛੋਟੇ ਹੈਂਡਲ ਨੂੰ ਨਕਾਰਿਆ ਜਾਂਦਾ ਹੈ।
- `encode_scope_datum`: ਮੋਡ A ਵਿੱਚ, `_scope_id` ਨੂੰ `[0x04, u64_be(scope_id)]` ਵਜੋਂ ਕੋਡ ਕੀਤਾ ਜਾਂਦਾ ਹੈ; `scope_range` / `scope_index_range` ਉਸ ਸਕੋਪ ਲਈ ਅਧਾੜ-ਖੁੱਲ੍ਹ ਅੰਤਰਾਲ ਪ੍ਰਦਾਨ ਕਰਦਾ ਹੈ, ਜਿੱਥੇ `u64::MAX` ਉੱਪਰੀ ਸੀਮਾ ਨੂੰ `[0x05]` ਵਜੋਂ ਕੋਡ ਕੀਤਾ ਜਾਂਦਾ ਹੈ।
- `encode_memcmp` / `decode_memcmp`: TiKV ਦੇ ਅੰਦਰੂਨੀ-ਯਾਦ ਤੁਲਨਾਯੋਗ ਸਤਰ, ਜੋ 8-ਬਾਈਟ ਬਲਾਕਾਂ ਵਿੱਚ ਸਮੂਹਿਤ, ਜ਼ੀਰੋ-ਪੈਡ ਕੀਤੇ, ਅਤੇ ਇੱਕ `0xFF - pad_bytes` ਮਾਰਕਰ ਨਾਲ ਖਤਮ ਹੁੰਦੇ ਹਨ।
