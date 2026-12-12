# anydb_tuple

PostgreSQL قىممەتلىرى بىلەن TiKV 9 ساقلاش فورماتى ئارىسىدىكى كودلاش-كود يېشىش قەۋىتى：Row Format v2، سېلىشتۇرغىلى بولىدىغان Datum، `VectorFloat32` ۋە نىسپىي لوگىكىلىق ئاچقۇچلار.

يەرلىك ئىجرا قوزغىتىشچىسى، TiKV قۇر ساقلىغۇچىسى ۋە Coprocessor DAG بۇ قەۋەتنى ئورتاق ئىشلىتىپ، يېزىش ۋە ئوقۇشنىڭ بايت بايت ماسلىشىشىغا كاپالەتلىك قىلىدۇ. بارلىق ئاچقۇچلار نىسپىي لوگىكىلىق ئاچقۇچ بولۇپ، `x{keyspace}` ئالدىقى قوشۇمچىسىنى پەقەت `kv/tikv` كىرگۈزىدۇ ياكى ئايرىۋېتىدۇ.

## ئىشلىتىش

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // قۇر قىممىتى مۇراعات v2 يۈكىنى ئىشلىتىدۇ، NULL ئىستون پەقەت ئىستون ID سىنى خاتىرىلەيدۇ.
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

  // يادروغىچە بولغان ئارىلىق TiKV غا ئاساسەن f32 بىلەن يىغىلىدۇ.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // سېلىشتۇرغىلى بولىدىغان Datum：بەلگە بىتلىكى تەتۈر ئۆزگەرتىلىدۇ، فلوات NaN لار بىر تۇتاشلاشتۇرۇلغاندىن كېيىن مۇسبەت چەكسىزلىكتىن يۇقىرى تۇرىدۇ.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## ئارايۈز

### قۇر فورماتى v2

- `RowColumn`：بىر ئىستوننىڭ ئىستون ID سى ۋە مۇراعات يۈكى، `None` NULL نى بىلدۈرىدۇ.
- `encode_row`：كىچىك قۇرلاردا `u8`/`u16_le` ئىشلىتىلىدۇ، ئىستون ID 255 تىن يۇقىرى ياكى يۈك 65535 بايتتىن ئاشقاندا ئاپتوماتىك ھالدا چوڭ قۇر `u32_le` غا ئالماشتۇرۇلىدۇ.
- `encode_row_with_checksum_stream`：ئىستون ID سىنىڭ ئۆسۈش تەرتىپى بويىچە نورماللاشتۇرۇلغان ئىستون قىممەتلىرىنى ئېقىندىكى CRC32 غا يازىدۇ، ئاخىرىغا 5 ياكى 9 بايتلىق قۇيرۇق قوشىدۇ، پۈتكۈل جەرياندا ۋاسىتىلىك بوفېر ئاجرىتىلمايدۇ.
- `RowV2`：ئايرىپ ئوقۇلغاندىن كېيىن ئىستون ID سى بويىچە ئىككىلىك ئىزدەش ئېلىپ بېرىلىدۇ، `get` ۋە `is_null` باشقا ئىستونلارنى دېسېرىياللاشتۇرمايدۇ؛ `verify_checksum_stream` ئېقىندىكى ھالدا چەكلىمىنى قايتا ھېسابلاپ قۇيرۇق بىلەن سېلىشتۇرىدۇ.

### سېلىشتۇرغىلى بولىدىغان Datum

- `KeyDatum`：`Null`، `Bytea`، `Int`، `Uint`، `Float`، `Decimal`، `Duration`، `Json`، `Vector`، `Min`، `Max`.
- `encode_key` / `encode_value`：ئايرىم-ئايرىم ھالدا سېلىشتۇرغىلى بولىدىغان ئاچقۇچ كودى ۋە مۇراعات قىممەت كودىنى ھاسىل قىلىدۇ؛ `encode_key_li` بولسا كۆپ قىممەتنى ئۇدا كودلايدۇ.
- سېلىشتۇرغىلى بولىدىغان ئاچقۇچ كودى ئالدى بىلەن `-0.0` نى `+0.0` غا بىر تۇتاشلاشتۇرىدۇ، ئاندىن بارلىق `NaN` لارنى (مەنپىي NaN لارنىمۇ) مۇسبەت ئۆلچەملىك `NaN` غا بىر تۇتاشلاشتۇرىدۇ، ئاخىرىدا بەلگە بىتلىكىنى تەتۈر ئۆزگەرتىدۇ؛ شۇڭا `NaN` مۇسبەت چەكسىزلىكتىن چوڭ ۋە ئۆزىگە تەڭ بولىدۇ. قىممەت كودى `-0.0` نىڭ بەلگىسى ۋە ئەسلى NaN يۈكىنى ساقلاپ، TiKV بىلەن بايت بايت ماس كېلىدۇ.
- `COMPACT_BYTES` نىڭ ئۇزۇنلۇقىدا TiKV نىڭ بەلگىلىك zig-zag varint ى ئىشلىتىلىدۇ، بەلگىسىز varint ئىشلىتىلمەيدۇ.

### ۋېكتورلار

- `VectorFloat32` / `VectorFloat32Ref`：`u32_le` ئۆلچەمى ۋە ئۇدا كەلگەن `f32_le` لاردىن تەركىب تاپىدۇ، بوش ۋېكتور `[0, 0, 0, 0]` بولىدۇ.
- قۇرۇش ۋە كود يېشىش جەريانىدا `NaN` ۋە مۇسبەت-مەنپىي چەكسىزلىكلەر قەتئىي رەت قىلىنىدۇ.
- `l1_distance`، `l2_distance`، `inner_product`، `negative_inner_product`：TiKV غا ئاساسەن `f32` بىلەن يىغىلىدۇ.
- `l2_norm`：pgvector غا ئاساسەن `f64` بىلەن يىغىلىدۇ.
- `cosine_distance`：نۆل ۋېكتور بولسا `NaN` قايتۇرىدۇ.

### لوگىكىلىق ئاچقۇچلار

- `encode_i64` / `decode_i64`：ئەڭ يۇقىرى بەلگە بىتلىكى تەتۈر ئۆزگەرتىلگەن چوڭ ئۇچلۇق پۈتۈن سان.
- قۇر ئاچقۇچى：`b't' || encode_i64(table_id) || b"_r" || handle`.
- كۆرسەتكۈچ ئاچقۇچى：`b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || ئىستون قىممەتلىرى || [handle]`.
- `encode_common_handle_index_value`：`IndexValueForClusteredIndexVersion1`، `tail_len | 125 | 1 | 127 | u16_be(ئۇزۇنلۇق) | handle`؛ ئۇزۇنلۇقى 9 بايتتىن ئاشمىسا TiKV تەرىپىدىن خاتا ھالدا كونا كود دەپ ئوقۇلۇپ قالىدىغان بولغاچقا، بەك قىسقا handle رەت قىلىنىدۇ.
- `encode_scope_datum`：Mode A دىكى `_scope_id` `[0x04, u64_be(scope_id)]` شەكلىدە كودلىنىدۇ؛ `scope_range` / `scope_index_range` بۇ scope نىڭ يېرىم ئوچۇق ئارىلىقىنى بىلدۈرىدۇ، `u64::MAX` نىڭ يۇقىرى چېكى `[0x05]` بولىدۇ.
- `encode_memcmp` / `decode_memcmp`：TiKV دا ئىچكى سېلىشتۇرغىلى بولىدىغان بەلگە تارقاتمىسى؛ ھەر 8 بايت بىر گۇرۇپپا بولۇپ، نول بىلەن تولدۇرۇلۇپ `0xFF - تولدۇرۇلغان بايت سانى` بەلگىسى يېزىلىدۇ.
