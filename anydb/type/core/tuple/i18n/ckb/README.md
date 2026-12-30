# anydb_tuple

چینەی کۆدکردن/کۆدشکاندن لەنێوان بەهاکانی PostgreSQL و شێوازی هەڵگرتنی TiKV 9 (شێوازی ڕیز v2، Comparable Datum، `VectorFloat32` و کلیلی لۆژیکی ڕێژەیی).

بزوێنەری جێبەجێکردنی ناوخۆیی، هەڵگرتنی ڕیزی TiKV و Coprocessor DAG هەموویان ئەم چینەیە هاوبەش دەکەن، بۆیە یەکسانیی ئاستی بایت لەنووسین و خوێندنەوەدا دڵنیادەکرێتەوە. کلیڵەکان هەمیشە کلیلی لۆژیکی ڕێژەیین؛ پێشگرەکانی `x{keyspace}` تەنها لەلایەن `kv/tikv` زیاد یان لابردەن.

## شێوازی بەکارهێنان

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // بەهای ڕیزەکان باریکاری پچڕاوی v2 بەکاردەهێنێن؛ ستوونە NULLەکان تەنها ناسنامەی ستوون تۆمار دەکەن.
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

  // دووری بە f32 کۆدەکرێتەوە، لەگەڵ TiKV یەکسانە.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Comparable Datum: نیشانەی بایتەکان پێچەوانە دەکرێتەوە؛ NaNە هەڵپەڕکێتییەکان یەکسان دەکرێنەوە بۆ بەهایەک کە لە بێکۆتاییی ئەرێنی بەرزتر ڕیزبەندی دەکرێت.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## ڕووکارەکان

### شێوازی ڕیز v2

- `RowColumn`: ناسنامەی ستوون و باریکاری پچڕاو؛ `None` واتە NULL.
- `encode_row`: بۆ ڕیزە بچووکەکان `u8`/`u16_le` بەکاردەهێنێت؛ کاتێک ناسنامەی ستوون لە 255 زیاتر بێت یان باریکاری لە 65535 بایت زیاتر بێت، بە شێوەی خۆکار دەگوازرێتەوە بۆ شێوازی ڕیزی گەورەی `u32_le`.
- `encode_row_with_checksum_stream`: بەها ستوونە یەکسانکراوەکان بە پێی ناسنامەی ستوون بە ڕیزبەندیی بەرزبوونەوە دەنووسێتە ناو CRC32ی ڕەوتی، پاشان 5 یان 9 بایتی کۆتایی زیاد دەکات، بێ ئەوەی هیچ بافەری ناوەندییەک تەرخان بکرێت.
- `RowV2`: دوای شیکردنەوە، بە پێی ناسنامەی ستوون گەڕانێکی دووانە ئەنجام دەدات؛ `get` و `is_null` ستوونەکانی دیکە دیکۆد ناکەن. `verify_checksum_stream` بە شێوەی ڕەوتی کۆدی پشکنین لەنوێوە هەژمار دەکات و بە کۆدی پشکنینی کۆتایی بەراوردی دەکات.

### Comparable Datum

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: بە ڕیز کۆدی کلیلی بەراوردپذیر و کۆدی بەهای پچڕاو دروست دەکەن؛ `encode_key_li` دەتوانێت چەند بەها بەردەوام کۆد بکات.
- کۆدی کلیلی بەراوردپذیر سەرەتا `-0.0` یەکسان دەکاتەوە بۆ `+0.0`، پاشان هەموو `NaN`ەکان (لەوانەش NaNی نەرێنی) یەکسان دەکاتەوە بۆ `NaN`ی ئەرێنی ستاندارد، و لە کۆتایی نیشانەی بایتەکان پێچەوانە دەکاتەوە؛ بۆیە `NaN` لە بێکۆتاییی ئەرێنی گەورەترە و لەگەڵ خۆی یەکسانە. کۆدی بەهاش نیشانەی `-0.0` و باریکاری سەرەتایی NaN هەڵدەگرێت، بۆ ئەوەی بە بایت بە بایت لەگەڵ TiKV یەکسان بێت.
- درێژییەکان لە `COMPACT_BYTES`دا ژمارە گۆڕاوە نیشانەدارەکانی TiKV بەکاردەهێنن، نەک ژمارە گۆڕاوە بێ‌نیشانەکان.

### ڤێکتەرەکان

- `VectorFloat32` / `VectorFloat32Ref`: لە `u32_le`ی ڕەهەند پێکەوە بە بەها بەردەوامەکانی `f32_le` پێک دێت؛ ڤێکتەری بەتاڵ بریتییە لە `[0, 0, 0, 0]`.
- لە کاتی دروستکردن و کۆدشکاندندا، `NaN` و بێکۆتاییی ئەرێنی/نەرێنی بە توندی ڕەت دەکرێنەوە.
- `l1_distance`، `l2_distance`، `inner_product`، `negative_inner_product`: لەگەڵ TiKV یەکسانن و `f32` بۆ کۆکردنەوە بەکاردەهێنن.
- `l2_norm`: لەگەڵ pgvector یەکسانە و `f64` بۆ کۆکردنەوە بەکاردەهێنێت.
- `cosine_distance`: بۆ ڤێکتەری سفر `NaN` دەگەڕێنێتەوە.

### کلیلە لۆجیکییەکان

- `encode_i64` / `decode_i64`: ژمارەی تەواوی بێگەنجینەی گەورەن و بەرزیترین بیتی نیشانەیان پێچەوانە کراوەتەوە.
- کلیلی ڕیز: `b't' || encode_i64(table_id) || b"_r" || handle`.
- کلیلی ئیندێکس: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || column_values || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`، بە شێوەی `tail_len | 125 | 1 | 127 | u16_be(length) | handle` کۆد دەکرێت؛ کاتێک درێژییەکە 9 بایت یان کەمتر بێت، TiKV ڕەنگە بە هەڵە وەک کۆدی وەشانی کۆن بخوێنێتەوە، بۆیە handleی زۆر کورت ڕەت دەکرێتەوە.
- `encode_memcmp` / `decode_memcmp`: بۆ هێڵەکانی بەراوردپذیری ناو بیرگەی TiKV، بە بلۆکی 8 بایتی دابەش دەکرێن؛ بەشی کەم‌تر بە سفر پڕ دەکرێتەوە و پاشان نیشانەی `0xFF - pad_bytes` زیاد دەکرێت.
