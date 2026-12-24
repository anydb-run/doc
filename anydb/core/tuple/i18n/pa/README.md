# anydb_tuple

PostgreSQL ਮੁੱਲਾਂ ਅਤੇ TiKV 9 ਸਟੋਰੇਜ ਫਾਰਮੈਟ (ਰੋ ਫਾਰਮੈਟ v2, Comparable Datum, `VectorFloat32` ਅਤੇ ਸਾਪੇਖ ਲੌਜਿਕਲ ਕੀ) ਵਿਚਕਾਰ ਐਨਕੋਡਿੰਗ/ਡੀਕੋਡਿੰਗ ਪਰਤ।

ਲੋਕਲ ਇਜ਼ੈਕਿਊਸ਼ਨ ਇੰਜਣ, TiKV ਰੋ ਸਟੋਰੇਜ ਅਤੇ Coprocessor DAG ਸਾਰੇ ਇਸ ਪਰਤ ਨੂੰ ਸਾਂਝਾ ਕਰਦੇ ਹਨ, ਜਿਸ ਨਾਲ ਲਿਖਣ ਅਤੇ ਪੜ੍ਹਨ ਦੀ ਬਾਈਟ-ਪੱਧਰੀ ਇਕਸਾਰਤਾ ਯਕੀਨੀ ਬਣਦੀ ਹੈ। ਕੀ ਹਮੇਸ਼ਾ ਸਾਪੇਖ ਲੌਜਿਕਲ ਕੀ ਹੁੰਦੇ ਹਨ; `x{keyspace}` ਪ੍ਰੀਫਿਕਸ ਸਿਰਫ਼ `kv/tikv` ਦੁਆਰਾ ਹੀ ਸ਼ਾਮਲ ਜਾਂ ਹਟਾਇਆ ਜਾਂਦਾ ਹੈ।

## ਵਰਤੋਂ

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // ਰੋ ਮੁੱਲ ਕੰਪੈਕਟ v2 ਪੇਲੋਡ ਦੀ ਵਰਤੋਂ ਕਰਦੇ ਹਨ; NULL ਕਾਲਮਾਂ ਵਿੱਚ ਸਿਰਫ਼ ਕਾਲਮ ID ਰਿਕਾਰਡ ਕੀਤੀ ਜਾਂਦੀ ਹੈ।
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

  // ਦੂਰੀ ਨਿਊਕਲੀਅਸ f32 ਨਾਲ ਜੋੜਿਆ ਜਾਂਦਾ ਹੈ, TiKV ਦੇ ਅਨੁਕੂਲ।
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Comparable Datum: ਚਿੰਨ੍ਹ ਬਿੱਟ ਉਲਟਾਇਆ ਜਾਂਦਾ ਹੈ; ਫਲੋਟਿੰਗ-ਪੁਆਇੰਟ NaN ਨੂੰ ਧਨਾਤਮਕ ਅਨੰਤ ਤੋਂ ਉੱਪਰ ਕ੍ਰਮਬੱਧ ਕਰਨ ਲਈ ਨਾਰਮਲਾਈਜ਼ ਕੀਤਾ ਜਾਂਦਾ ਹੈ।
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## ਇੰਟਰਫੇਸ

### Row Format v2

- `RowColumn`: ਕਾਲਮ ਦੀ ID ਅਤੇ ਕੰਪੈਕਟ ਪੇਲੋਡ; `None` ਦਾ ਅਰਥ NULL ਹੈ।
- `encode_row`: ਛੋਟੇ ਰੋ ਲਈ `u8`/`u16_le` ਦੀ ਵਰਤੋਂ ਕੀਤੀ ਜਾਂਦੀ ਹੈ; ਜਦੋਂ ਕਾਲਮ ID 255 ਤੋਂ ਵੱਧ ਜਾਂ ਪੇਲੋਡ 65535 ਬਾਈਟਾਂ ਤੋਂ ਵੱਧ ਹੋਵੇ, ਤਾਂ ਆਪਣੇ ਆਪ ਵੱਡੇ ਰੋ ਫਾਰਮੈਟ `u32_le` ਵਿੱਚ ਬਦਲ ਜਾਂਦਾ ਹੈ।
- `encode_row_with_checksum_stream`: ਨਾਰਮਲਾਈਜ਼ਡ ਕਾਲਮ ਮੁੱਲਾਂ ਨੂੰ ਕਾਲਮ ID ਦੇ ਚੜ੍ਹਦੇ ਕ੍ਰਮ ਅਨੁਸਾਰ ਸਟ੍ਰੀਮਿੰਗ CRC32 ਵਿੱਚ ਲਿਖਦਾ ਹੈ, ਫਿਰ 5 ਜਾਂ 9 ਬਾਈਟਾਂ ਦੀ ਟੇਲ ਜੋੜਦਾ ਹੈ; ਪੂਰੀ ਪ੍ਰਕਿਰਿਆ ਦੌਰਾਨ ਕੋਈ ਵਿਚਕਾਰਲਾ ਬਫ਼ਰ ਅਲਾਟ ਨਹੀਂ ਕੀਤਾ ਜਾਂਦਾ।
- `RowV2`: ਪਾਰਸ ਕਰਨ ਤੋਂ ਬਾਅਦ ਕਾਲਮ ID ਦੇ ਆਧਾਰ 'ਤੇ ਬਾਈਨਰੀ ਖੋਜ ਕਰਦਾ ਹੈ; `get` ਅਤੇ `is_null` ਹੋਰ ਕਾਲਮਾਂ ਨੂੰ ਡੀਸੀਰੀਅਲਾਈਜ਼ ਨਹੀਂ ਕਰਦੇ। `verify_checksum_stream` ਸਟ੍ਰੀਮਿੰਗ ਢੰਗ ਨਾਲ ਚੈੱਕਸਮ ਦੁਬਾਰਾ ਗਣਨਾ ਕਰਦਾ ਹੈ ਅਤੇ ਇਸ ਦੀ ਟੇਲ ਚੈੱਕਸਮ ਨਾਲ ਤੁਲਨਾ ਕਰਦਾ ਹੈ।

### Comparable Datum

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`।
- `encode_key` / `encode_value`: ਕ੍ਰਮਵਾਰ ਤੁਲਨਾਯੋਗ ਕੀ ਐਨਕੋਡਿੰਗ ਅਤੇ ਕੰਪੈਕਟ ਮੁੱਲ ਐਨਕੋਡਿੰਗ ਤਿਆਰ ਕਰਦੇ ਹਨ; `encode_key_li` ਲਗਾਤਾਰ ਕਈ ਮੁੱਲਾਂ ਨੂੰ ਐਨਕੋਡ ਕਰ ਸਕਦਾ ਹੈ।
- ਤੁਲਨਾਯੋਗ ਕੀ ਐਨਕੋਡਿੰਗ ਪਹਿਲਾਂ `-0.0` ਨੂੰ `+0.0` ਵਿੱਚ ਨਾਰਮਲਾਈਜ਼ ਕਰਦੀ ਹੈ, ਫਿਰ ਸਾਰੇ `NaN` (ਨਕਾਰਾਤਮਕ NaN ਸਮੇਤ) ਨੂੰ ਮਿਆਰੀ ਧਨਾਤਮਕ `NaN` ਵਿੱਚ ਨਾਰਮਲਾਈਜ਼ ਕਰਦੀ ਹੈ, ਅਤੇ ਅੰਤ ਵਿੱਚ ਚਿੰਨ੍ਹ ਬਿੱਟ ਨੂੰ ਉਲਟਾ ਦਿੰਦੀ ਹੈ; ਇਸ ਲਈ `NaN` ਧਨਾਤਮਕ ਅਨੰਤ ਤੋਂ ਵੱਡਾ ਅਤੇ ਆਪਣੇ ਆਪ ਦੇ ਬਰਾਬਰ ਹੁੰਦਾ ਹੈ। ਮੁੱਲ ਐਨਕੋਡਿੰਗ `-0.0` ਦੇ ਚਿੰਨ੍ਹ ਅਤੇ ਮੂਲ NaN ਪੇਲੋਡ ਨੂੰ ਸੰਭਾਲ ਕੇ ਰੱਖਦੀ ਹੈ, ਜਿਸ ਨਾਲ TiKV ਨਾਲ ਬਾਈਟ-ਦਰ-ਬਾਈਟ ਇਕਸਾਰਤਾ ਯਕੀਨੀ ਬਣਦੀ ਹੈ।
- `COMPACT_BYTES` ਵਿੱਚ ਲੰਬਾਈ ਲਈ TiKV ਦਾ ਸਾਈਨਡ zig-zag ਵੇਰੀਏਬਲ-ਲੈਂਥ ਪੂਰਨ ਅੰਕ ਵਰਤਿਆ ਜਾਂਦਾ ਹੈ, ਅਨਸਾਈਨਡ ਵੇਰੀਏਬਲ-ਲੈਂਥ ਪੂਰਨ ਅੰਕ ਨਹੀਂ।

### ਵੈਕਟਰ

- `VectorFloat32` / `VectorFloat32Ref`: `u32_le` ਡਾਇਮੈਨਸ਼ਨ ਤੋਂ ਬਾਅਦ ਲਗਾਤਾਰ `f32_le` ਮੁੱਲਾਂ ਤੋਂ ਬਣੇ ਹੁੰਦੇ ਹਨ; ਖਾਲੀ ਵੈਕਟਰ `[0, 0, 0, 0]` ਹੁੰਦਾ ਹੈ।
- ਬਣਾਉਣ ਅਤੇ ਡੀਕੋਡ ਕਰਨ ਵੇਲੇ `NaN` ਅਤੇ ਧਨਾਤਮਕ/ਨਕਾਰਾਤਮਕ ਅਨੰਤ ਨੂੰ ਸਖ਼ਤੀ ਨਾਲ ਰੱਦ ਕੀਤਾ ਜਾਂਦਾ ਹੈ।
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: TiKV ਦੇ ਅਨੁਕੂਲ, `f32` ਨਾਲ ਜੋੜ ਕੀਤਾ ਜਾਂਦਾ ਹੈ।
- `l2_norm`: pgvector ਦੇ ਅਨੁਕੂਲ, `f64` ਨਾਲ ਜੋੜ ਕੀਤਾ ਜਾਂਦਾ ਹੈ।
- `cosine_distance`: ਸਿਫ਼ਰ ਵੈਕਟਰ ਲਈ `NaN` ਵਾਪਸ ਕਰਦਾ ਹੈ।

### ਲੌਜਿਕਲ ਕੀ

- `encode_i64` / `decode_i64`: ਬਿੱਗ-ਐਂਡੀਅਨ ਪੂਰਨ ਅੰਕ, ਜਿਸ ਵਿੱਚ ਸਭ ਤੋਂ ਉੱਚੇ ਕ੍ਰਮ ਵਾਲਾ ਚਿੰਨ੍ਹ ਬਿੱਟ ਉਲਟਾਇਆ ਜਾਂਦਾ ਹੈ।
- ਰਾਉ ਕੀ: `b't' || encode_i64(table_id) || b"_r" || handle`।
- ਇੰਡੈਕਸ ਕੀ: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || column_values || [handle]`।
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, ਜਿਸ ਨੂੰ `tail_len | 125 | 1 | 127 | u16_be(length) | handle` ਵਜੋਂ ਐਨਕੋਡ ਕੀਤਾ ਜਾਂਦਾ ਹੈ; ਜਦੋਂ ਲੰਬਾਈ 9 ਬਾਈਟ ਜਾਂ ਇਸ ਤੋਂ ਘੱਟ ਹੋਵੇ, TiKV ਇਸ ਨੂੰ ਗ਼ਲਤੀ ਨਾਲ ਪੁਰਾਣੇ ਫਾਰਮੈਟ ਦੀ ਐਨਕੋਡਿੰਗ ਸਮਝ ਸਕਦਾ ਹੈ, ਇਸ ਲਈ ਬਹੁਤ ਛੋਟੇ ਹੈਂਡਲਾਂ ਨੂੰ ਰੱਦ ਕਰ ਦਿੱਤਾ ਜਾਂਦਾ ਹੈ।
- `encode_memcmp` / `decode_memcmp`: TiKV ਦੀ ਮੈਮੋਰੀ-ਤੁਲਨਾਯੋਗ ਸਟ੍ਰਿੰਗ ਨੂੰ 8 ਬਾਈਟਾਂ ਦੇ ਬਲਾਕਾਂ ਵਿੱਚ ਵੰਡਿਆ ਜਾਂਦਾ ਹੈ; ਘੱਟ ਲੰਬਾਈ ਵਾਲੇ ਹਿੱਸੇ ਨੂੰ ਸਿਫ਼ਰਾਂ ਨਾਲ ਪੂਰਾ ਕੀਤਾ ਜਾਂਦਾ ਹੈ, ਜਿਸ ਤੋਂ ਬਾਅਦ `0xFF - pad_bytes` ਟੈਗ ਲੱਗਾਇਆ ਜਾਂਦਾ ਹੈ।
