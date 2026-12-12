# anydb_tuple

PostgreSQL ಮೌಲ್ಯಗಳು ಮತ್ತು TiKV 9 ಸಂಗ್ರಹಣಾ ಸ್ವರೂಪಗಳ ನಡುವಿನ ಎನ್‌ಕೋಡಿಂಗ್/ಡಿಕೋಡಿಂಗ್ ಪದರ: Row Format v2, ಹೋಲಬಹುದಾದ Datum, `VectorFloat32` ಮತ್ತು ಸಾಪೇಕ್ಷ ತಾರ್ಕಿಕ ಕೀಗಳು.

ಸ್ಥಳೀಯ ನಿರ್ವಹಣಾ ಎಂಜಿನ್, TiKV ಸಾಲು ಸಂಗ್ರಹಣೆ ಮತ್ತು Coprocessor DAG ಈ ಪದರವನ್ನು ಹಂಚಿಕೊಳ್ಳುತ್ತವೆ; ಬರವಣಿಗೆ ಮತ್ತು ಓದು ಬೈಟ್-ದರ-ಬೈಟ್ ಒಂದೇ ರೀತಿಯಲ್ಲಿರುವುದನ್ನು ಖಚಿತಪಡಿಸುತ್ತದೆ. ಎಲ್ಲ ಕೀಗಳು ಸಾಪೇಕ್ಷ ತಾರ್ಕಿಕ ಕೀಗಳಾಗಿರುತ್ತವೆ; `x{keyspace}` ಪೂರ್ವಪ್ರತ್ಯಯವನ್ನು `kv/tikv` ಮಾತ್ರ ಸೇರಿಸುತ್ತದೆ ಅಥವಾ ತೆಗೆದುಹಾಕುತ್ತದೆ.

## ಬಳಕೆ

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // ಸಾಲು ಮೌಲ್ಯಗಳು ಸಂಕುಚಿತ v2 ಪೇಲೋಡ್‌ಗಳನ್ನು ಬಳಸುತ್ತವೆ; NULL ಕಾಲಮ್‌ಗಳಲ್ಲಿ ಕಾಲಮ್ ID ಮಾತ್ರ ದಾಖಲಿಸಲಾಗುತ್ತದೆ.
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

  // ದೂರ ಕರ್ನಲ್‌ಗಳನ್ನು TiKV ಬಳಸುವಂತೆ f32‌ನಲ್ಲಿ ಸೇರಿಸಲಾಗುತ್ತದೆ.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // ಹೋಲಬಹುದಾದ Datum: ಚಿಹ್ನೆ ಬಿಟ್‌ನ್ನು ತಿರುಗಿಸಲಾಗುತ್ತದೆ; ಫ್ಲೋಟಿಂಗ್-ಪಾಯಿಂಟ್ NaN‌ಗಳನ್ನು ಸಾಮಾನ್ಯೀಕರಿಸಿದ ನಂತರ ಅವು ಧನ ಅನಂತಕ್ಕಿಂತ ಮೇಲೆ ಇರುತ್ತವೆ.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## ಇಂಟರ್‌ಫೇಸ್

### ಸಾಲು ಸ್ವರೂಪ v2

- `RowColumn`: ಒಂದು ಕಾಲಮ್‌ನ ಕಾಲಮ್ ID ಮತ್ತು ಸಂಕುಚಿತ ಪೇಲೋಡ್; `None` ಎಂದರೆ NULL.
- `encode_row`: ಚಿಕ್ಕ ಸಾಲುಗಳಿಗೆ `u8`/`u16_le` ಬಳಸುತ್ತದೆ; ಕಾಲಮ್ ID 255 ಅನ್ನು ಮೀರಿದರೆ ಅಥವಾ ಪೇಲೋಡ್ 65535 ಬೈಟ್‌ಗಳನ್ನು ಮೀರಿದರೆ ಸ್ವಯಂಚಾಲಿತವಾಗಿ ದೊಡ್ಡ ಸಾಲುಗಳ `u32_le`ಗೆ ಬದಲಾಗುತ್ತದೆ.
- `encode_row_with_checksum_stream`: ಕಾಲಮ್ IDಗಳ ಏರುವ ಕ್ರಮದಲ್ಲಿ ಸಾಮಾನ್ಯೀಕರಿಸಿದ ಕಾಲಮ್ ಮೌಲ್ಯಗಳನ್ನು ಸ್ಟ್ರೀಮಿಂಗ್ CRC32ಗೆ ಬರೆಯುತ್ತದೆ; 5 ಅಥವಾ 9 ಬೈಟ್‌ಗಳ ಅಂತ್ಯಭಾಗವನ್ನು ಸೇರಿಸುತ್ತದೆ ಮತ್ತು ಇಡೀ ಪ್ರಕ್ರಿಯೆಯಲ್ಲಿ ಮಧ್ಯಂತರ ಬಫರ್‌ಗಳನ್ನು ಮೀಸಲಿಡುವುದಿಲ್ಲ.
- `RowV2`: ವಿಶ್ಲೇಷಿಸಿದ ನಂತರ ಕಾಲಮ್ IDಗಳಲ್ಲಿ ದ್ವಿಮಾನ ಹುಡುಕಾಟ ನಡೆಸುತ್ತದೆ; `get` ಮತ್ತು `is_null` ಇತರ ಕಾಲಮ್‌ಗಳನ್ನು ಡಿಸೀರಿಯಲೈಸ್ ಮಾಡುವುದಿಲ್ಲ; `verify_checksum_stream` ಸ್ಟ್ರೀಮ್‌ನಲ್ಲಿ ಮತ್ತೆ ಚೆಕ್‌ಸಮ್ ಲೆಕ್ಕಹಾಕಿ ಅಂತ್ಯಭಾಗದೊಂದಿಗೆ ಹೋಲಿಸುತ್ತದೆ.

### ಹೋಲಬಹುದಾದ Datum

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: ಕ್ರಮವಾಗಿ ಹೋಲಬಹುದಾದ ಕೀ ಎನ್‌ಕೋಡಿಂಗ್ ಮತ್ತು ಸಂಕುಚಿತ ಮೌಲ್ಯ ಎನ್‌ಕೋಡಿಂಗ್‌ಗಳನ್ನು ರಚಿಸುತ್ತವೆ; `encode_key_li` ಅನೇಕ ಮೌಲ್ಯಗಳನ್ನು ಸತತವಾಗಿ ಎನ್‌ಕೋಡ್ ಮಾಡುತ್ತದೆ.
- ಹೋಲಬಹುದಾದ ಕೀ ಎನ್‌ಕೋಡಿಂಗ್ ಮೊದಲು `-0.0` ಅನ್ನು `+0.0`ಗೆ ಸಾಮಾನ್ಯೀಕರಿಸುತ್ತದೆ; ನಂತರ ಎಲ್ಲ `NaN`ಗಳನ್ನು (ಋಣ NaN ಸಹಿತ) ಧನ ಪ್ರಮಾಣಿತ `NaN`ಗೆ ಸಾಮಾನ್ಯೀಕರಿಸುತ್ತದೆ; ಕೊನೆಯಲ್ಲಿ ಚಿಹ್ನೆ ಬಿಟ್‌ನ್ನು ತಿರುಗಿಸುತ್ತದೆ. ಆದ್ದರಿಂದ `NaN` ಧನ ಅನಂತಕ್ಕಿಂತ ದೊಡ್ಡದಾಗಿದ್ದು, ತನ್ನೊಂದಿಗೆ ಸಮವಾಗಿರುತ್ತದೆ. ಮೌಲ್ಯ ಎನ್‌ಕೋಡಿಂಗ್ `-0.0`ನ ಚಿಹ್ನೆ ಮತ್ತು ಮೂಲ NaN ಪೇಲೋಡ್‌ನ್ನು ಉಳಿಸಿಕೊಳ್ಳುತ್ತದೆ; ಇದು TiKV‌ನೊಂದಿಗೆ ಬೈಟ್-ದರ-ಬೈಟ್ ಹೊಂದಿಕೆಯಾಗುತ್ತದೆ.
- `COMPACT_BYTES`ನ ಉದ್ದಕ್ಕೆ ಅಸಂಕೇತಿತ varint ಬದಲು TiKV‌ನ ಸಂಕೇತಿತ zig-zag varint ಬಳಸಲಾಗುತ್ತದೆ.

### ವೆಕ್ಟರ್‌ಗಳು

- `VectorFloat32` / `VectorFloat32Ref`: `u32_le` ಆಯಾಮದೊಂದಿಗೆ ಸತತ `f32_le`ಗಳು; ಖಾಲಿ ವೆಕ್ಟರ್ `[0, 0, 0, 0]` ಆಗಿರುತ್ತದೆ.
- ನಿರ್ಮಾಣ ಮತ್ತು ಡಿಕೋಡಿಂಗ್ ಸಮಯದಲ್ಲಿ `NaN` ಮತ್ತು ಧನ/ಋಣ ಅನಂತಗಳನ್ನು ಕಟ್ಟುನಿಟ್ಟಾಗಿ ನಿರಾಕರಿಸುತ್ತದೆ.
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: TiKV ಬಳಸುವಂತೆ `f32`‌ನಲ್ಲಿ ಸೇರಿಸಲಾಗುತ್ತವೆ.
- `l2_norm`: pgvector ಬಳಸುವಂತೆ `f64`‌ನಲ್ಲಿ ಸೇರಿಸಲಾಗುತ್ತದೆ.
- `cosine_distance`: ಶೂನ್ಯ ವೆಕ್ಟರ್ ಆಗಿದ್ದರೆ `NaN` ಹಿಂತಿರುಗಿಸುತ್ತದೆ.

### ತಾರ್ಕಿಕ ಕೀಗಳು

- `encode_i64` / `decode_i64`: ಅತ್ಯುನ್ನತ ಚಿಹ್ನೆ ಬಿಟ್‌ನ್ನು ತಿರುಗಿಸಿದ ದೊಡ್ಡ-ಎಂಡ್ ಪೂರ್ಣಾಂಕ.
- ಸಾಲು ಕೀ: `b't' || encode_i64(table_id) || b"_r" || handle`.
- ಸೂಚ್ಯಂಕ ಕೀ: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || ಕಾಲಮ್ ಮೌಲ್ಯಗಳು || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, `tail_len | 125 | 1 | 127 | u16_be(ಉದ್ದ) | handle`; ಉದ್ದವು 9 ಬೈಟ್‌ಗಳನ್ನು ಮೀರದಿದ್ದರೆ TiKV ಅದನ್ನು ಹಳೆಯ ಎನ್‌ಕೋಡಿಂಗ್ ಎಂದು ತಪ್ಪಾಗಿ ಓದಬಹುದು, ಆದ್ದರಿಂದ ಅತಿ ಚಿಕ್ಕ handleಗಳನ್ನು ನಿರಾಕರಿಸಲಾಗುತ್ತದೆ.
- `encode_scope_datum`: Mode Aನ `_scope_id` ಅನ್ನು `[0x04, u64_be(scope_id)]` ಎಂದು ಎನ್‌ಕೋಡ್ ಮಾಡುತ್ತದೆ; `scope_range` / `scope_index_range` ಆ scopeನ ಅರೆ-ತೆರೆದ ಅಂತರವನ್ನು ನೀಡುತ್ತದೆ; `u64::MAX` ಮಿತಿಯು `[0x05]` ಆಗಿರುತ್ತದೆ.
- `encode_memcmp` / `decode_memcmp`: TiKV ಮೆಮೊರಿಯಲ್ಲಿ ಹೋಲಬಹುದಾದ ಸ್ಟ್ರಿಂಗ್‌ಗಳು; ಪ್ರತಿ 8 ಬೈಟ್‌ಗಳನ್ನು ಒಂದು ಗುಂಪಾಗಿ ತೆಗೆದುಕೊಂಡು, ಶೂನ್ಯಗಳಿಂದ ಪೂರೈಸಿ `0xFF - ಪೂರೈಕೆ ಬೈಟ್‌ಗಳ ಸಂಖ್ಯೆ` ಗುರುತನ್ನು ಬರೆಯುತ್ತದೆ.
