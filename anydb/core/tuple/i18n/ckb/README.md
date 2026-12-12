# anydb_tuple

قاتی کۆدکردن و دیکۆدکردن لەنێوان بەهای PostgreSQL و شێوازی هەڵگرتنی TiKV 9: Row Format v2، Datumی بەراوردپذیر، `VectorFloat32` و کلیلی لۆجیکیی سەرەبەخۆ.

ئینجینی جێبەجێکردنی ناوخۆیی، هەڵگرتنی ڕیزی TiKV و DAGی Coprocessor هەمان قات بەکاردەهێنن، بۆ دڵنیابوونەوە لەوەی نووسین و خوێندنەوە بە بایت بە بایت یەکسان بن. کلیل هەمیشە کلیلی لۆجیکیی سەرەبەخۆن، پێشکەوتی `x{keyspace}` تەنها لەلایەن `kv/tikv`ەوە دەخرێتە ناو یان دەردەکرێت.

## بەکارهێنان

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // بەهای ڕیز بە باره‌بەری چڕی v2 بەکاردێت؛ بۆ ستوونی NULL تەنها ناسنامەی ستوون تۆمار دەکرێت.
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

  // دوورییەکان بە TiKV بە f32 کۆ دەکرێنەوە.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Datumی بەراوردپذیر: نیشانەی بیت دەگۆڕدرێت، NaNی هەڵکەوتەکان دوای یەکگرتن لەسەر بێکۆتاییی ئەرێنی دابەش دەکرێن.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## ڕووکار

### شێوازی ڕیز v2

- `RowColumn`: ناسنامەی ستوون و باره‌بەری چڕی یەک ستوون؛ `None` واتە NULL.
- `encode_row`: بۆ ڕیزی بچووک `u8`/`u16_le` بەکاردێت؛ کاتێک ناسنامەی ستوون لە 255 زیاتر بێت یان باره‌بەرەکە لە 65535 بایت زیاتر بێت، بە شێوەی خۆکار دەگوازرێتەوە بۆ ڕیزی گەورەی `u32_le`.
- `encode_row_with_checksum_stream`: بەپێی ڕیزبەندی بەرزبوونەوەی ناسنامەی ستوون، بەهای ستوونییە ڕێکخراوەکان دەنووسێتە ناو CRC32ی ڕەوتی؛ پاشان کۆتاییی 5 یان 9 بایتی زیاد دەکات، بەبێ تەرخانکردنی هیچ بیرگەی ناوەندییەک.
- `RowV2`: دوای شیکردنەوە بە ناسنامەی ستوون گەڕانی دووانەیی دەکات؛ `get` و `is_null` هیچ ستوونێکی دیکە دیکۆد ناکەن؛ `verify_checksum_stream`یش بە شێوەی ڕەوتی دووبارە هەژمار و بە کۆتاییەکە بەراورد دەکات.

### Datumی بەراوردپذیر

- `KeyDatum`: `Null`، `Bytea`، `Int`، `Uint`، `Float`، `Decimal`، `Duration`، `Json`، `Vector`، `Min`، `Max`.
- `encode_key` / `encode_value`: بە ڕیز کۆدکردنی کلیلی بەراوردپذیر و کۆدکردنی بەهای چڕ دروست دەکەن؛ `encode_key_li`یش چەند بەها بەردەوام کۆد دەکات.
- کۆدکردنی کلیلی بەراوردپذیر سەرەتا `-0.0` دەگۆڕێت بۆ `+0.0`، پاشان هەموو `NaN`ەکان (لەوانەش NaNی نەرێنی) دەگۆڕێت بۆ `NaN`ی ستانداردی ئەرێنی، و لە کۆتایی نیشانەی بیت دەگۆڕێت؛ بۆیە `NaN` لە بێکۆتاییی ئەرێنی گەورەترە و هاوتای خۆیەتی. کۆدکردنی بەها نیشانەی `-0.0` و باره‌بەری NaNی سەرەتایی دەپارێزێت و بە TiKV بە بایت بە بایت یەکسانە.
- درێژیی `COMPACT_BYTES` zig-zag varintی هەڵبژاردەی TiKV بەکاردێت، نەک varintی بێ‌هەڵبژاردە.

### ڤێکتەر

- `VectorFloat32` / `VectorFloat32Ref`: ڕەهەندی `u32_le` لەگەڵ `f32_le`ی بەردەوام؛ ڤێکتەری بەتاڵ بریتییە لە `[0, 0, 0, 0]`.
- دروستکردن و دیکۆدکردن بە توندی `NaN` و بێکۆتاییی ئەرێنی و نەرێنی ڕەت دەکەنەوە.
- `l1_distance`، `l2_distance`، `inner_product`، `negative_inner_product`: بە TiKV بە `f32` کۆ دەکرێنەوە.
- `l2_norm`: بە pgvector بە `f64` کۆ دەکرێتەوە.
- `cosine_distance`: بۆ ڤێکتەری سفر `NaN` دەگەڕێنێتەوە.

### کلیلی لۆجیکی

- `encode_i64` / `decode_i64`: ژمارەی تەواوی big-endian کە بەرزترین بیتی نیشانەکەی گۆڕدراوە.
- کلیلی ڕیز: `b't' || encode_i64(table_id) || b"_r" || handle`.
- کلیلی ئیندێکس: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || بەهای ستوون || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`، `tail_len | 125 | 1 | 127 | u16_be(درێژی) | handle`؛ کاتێک درێژی نەپەڕێت 9 بایت، TiKV بە هەڵە وەک کۆدکردنی کۆن لێی تێدەگات، بۆیە handleی زۆر کورت ڕەت دەکرێتەوە.
- `encode_scope_datum`: لە Mode Aدا `_scope_id` بە شێوەی `[0x04, u64_be(scope_id)]` کۆد دەکرێت؛ `scope_range` / `scope_index_range` مەودای نیمکراوەی ئەو scopeە دیاری دەکات، و سنووری سەرەوەی `u64::MAX` بریتییە لە `[0x05]`.
- `encode_memcmp` / `decode_memcmp`: زنجیرەی بەراوردپذیری بیرگەی TiKV؛ هەر گرووپێکی 8 بایت پڕ دەکرێتەوە بە سفر و نیشانەی `0xFF - ژمارەی بایتەکانی پڕکردنەوە` دەنووسرێت.
