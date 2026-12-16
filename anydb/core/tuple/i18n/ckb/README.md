# anydb_tuple

چینەی کۆدکردن/کۆدشکاندن لەنێوان بەهاکانی PostgreSQL و شێوازی هەڵگرتنی TiKV 9: شێوازی ڕیز v2، Datumی بەراوردپذیر، `VectorFloat32`، و کلیلە لۆجیکییە ڕێژەییەکان.

بزوێنەری جێبەجێکردنی ناوخۆ، هەڵگرتنی ڕیزی TiKV، و Coprocessor DAG هەموویان ئەم چینەیە هاوبەش دەکەن، کە یەکسانیی بایت بە بایت لەنێوان نووسین و خوێندنەوەدا مسۆگەر دەکات. کلیلەکان هەمیشە کلیلە لۆجیکییە ڕێژەییەکن؛ پێشگرەکەی `x{keyspace}` تەنها لەلایەن `kv/tikv` زیاد یان لابردە دەکرێت.

## بەکارهێنان

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // بەهاکانی ڕیز پەیجە کورتکراوەکانی v2 بەکاردەهێنن؛ ستوونە NULLەکان تەنها ناسنامەی ستوون تۆمار دەکەن.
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

  // کەرەستەکانی دووری بە f32 کۆدەکرێنەوە، وەک TiKV.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Datumی بەراوردپذیر: بیتە نیشانەکە پێچەوانە دەکرێتەوە؛ NaNی ژمارەی خاڵی گواستنەوە بە شێوەیەکی یەکگرتوو وا دەکرێت لە سەرووی بێکۆتاییی ئەرێنی ڕیزبەندی بکرێت.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## ڕووکارەکان

### شێوازی ڕیز v2

- `RowColumn`: ناسنامەی ستوون و پەیجی کورتکراو؛ `None` نوێنەرایەتی NULL دەکات.
- `encode_row`: ڕیزە بچووکەکان `u8`/`u16_le` بەکاردەهێنن؛ کاتێک ناسنامەی ستوون لە 255 زیاتر بێت یان پەیجەکە لە 65535 بایت زیاتر بێت، بە شێوەیەکی خۆکار دەگوازرێتەوە بۆ `u32_le`ی ڕیزی گەورە.
- `encode_row_with_checksum_stream`: بەهاکانی ستوونی یەکگرتوو بە ڕیزبەندیی بەرزبوونەوەی ناسنامەی ستوون دەنووسێتە ناو CRC32ی ڕەوتی، پاشکۆیەکی 5 یان 9 بایتی زیاد دەکات، و لە تەواوی پرۆسەکەدا هیچ بیرگەی ناوەندییەکی تەرخان ناکات.
- `RowV2`: دوای شیکردنەوە، بە ناسنامەی ستوون گەڕانی دووانە ئەنجام دەدات؛ `get` و `is_null` ستوونەکانی دیکە دیکۆد ناکەن. `verify_checksum_stream` چەکسەمەکە بە شێوەی ڕەوتی دووبارە هەژمار دەکات و بە پ

### داتەمی بەراوردکراو

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: بە ڕیز کۆدکردنی کلیلە بەراوردکراوەکە و کۆدکردنی بەهای کورتکراوەکە دروست دەکەن؛ `encode_key_li` چەند بەها بە یەکدوای یەک کۆد دەکات.
- کۆدکردنی کلیلی بەراوردکراو سەرەتا `-0.0` دەکاتە `+0.0`، پاشان هەموو `NaN`ـەکان (لەوانەش NaNـی نەرێنی) دەکاتە `NaN`ـی ئەرێنی ستاندارد، و لە کۆتاییدا بیتە نیشانەکە پێچەوانە دەکاتەوە؛ بۆیە `NaN` لە بێکۆتایی ئەرێنی گەورەترە و لەگەڵ خۆی یەکسانە. کۆدکردنی بەها نیشانەی `-0.0` و بارەگای سەرەکیی NaNـی ئەسڵی دەپارێزێت، بۆ ئەوەی لە ڕووی بایت بە بایت لەگەڵ TiKV یەکدەست بێت.
- درێژایی لە `COMPACT_BYTES`ـدا varintـی zig-zagـی واژۆداری TiKV بەکاردەهێنێت، نەک varintـی بێ‌واژۆ.

### ڤێکتەرەکان

- `VectorFloat32` / `VectorFloat32Ref`: ڕەهەندێکی `u32_le`، پاشان بەهای بەردەوامی `f32_le`؛ ڤێکتەرێکی بەتاڵ بریتییە لە `[0, 0, 0, 0]`.
- دروستکردن و کۆدشکاندن بە توندی `NaN` و بێکۆتایی ئەرێنی/نەرێنی ڕەت دەکەنەوە.
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: لە `f32`ـدا کۆدەکەنەوە، وەک TiKV.
- `l2_norm`: لە `f64`ـدا کۆدەکاتەوە، وەک pgvector.
- `cosine_distance`: بۆ ڤێکتەرە سفرەکان `NaN` دەگەڕێنێتەوە.

### کلیلە لۆجیکییەکان

- `encode_i64` / `decode_i64`: ژمارە تەواوە big-endianـەکان کە بیتە نیشانەی زۆرترین گرنگی پێچەوانە کراوەتەوە.
- کلیلی ڕیز: `b't' || encode_i64(table_id) || b"_r" || handle`.
- کلیلی ئیندێکس: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || column_values || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`، کە بە شێوەی `tail_len | 125 | 1 | 127 | u16_be(length) | handle` کۆدکراوە؛ کاتێک درێژاییەکە 9 بایت یان کەمتر بێت، TiKV ڕەنگە بە هەڵە وەک کۆدکردنی کۆن بخوێنێتەوە، بۆیە handleـە زۆر کورتەکان ڕەت دەکرێنەوە.
- `encode_scope_datum`: لە Mode Aـدا، `_scope_id` بە شێوەی `[0x04, u64_be(scope_id)]` کۆد دەکرێت؛ `scope_range` / `scope_index_range` ماوەی نیوەکراوەی ئەو scopeـە دەداتەوە، کە سنووری سەرەوەی بە `[0x05]` کۆدکراوە و بریتییە لە `u64::MAX`.
- `encode_memcmp` / `decode_memcmp`: زنجیرە بەراوردکراوە ناو-بیرگەییەکانی TiKV، کە بە بلۆکی 8 بایتی کۆکراونەتەوە، بە سفر پڕ کراونەتەوە و نیشانەی `0xFF - pad_bytes` لە دوایان هاتووە.
