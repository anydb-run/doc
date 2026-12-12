# anydb_tuple

በፖስግሬ ኤስኬል መጋገሪያዎች እና በቲኬቪ 9 የመጫወቻ ቅርጽ መካከል ያለ የመተርጎሚያ ሀገልፈ፦ Row Format v2፣ ማነጻጸሪያ Datum፣ `VectorFloat32` እና አሃድ ሎጂካል ክሎ።

የአካባቢያዊ መረታች፣ ቲኬቪ የረድፍ መጫወቻ እና ፎሰፐሮሰሰር ዲኤጂይ ይህን ሀገልፈ ተጣግሀ፣ ምዝገባና ንብብ በባይት-በባይት እኩልነት ይጠበቃል። ክሎዎች ሁልጊዜ አሃድ ሎጂካል ክሎ ናቸው፣ `x{keyspace}` ቅድመ-ግጥም በ `kv/tikv` ብቻ ይገባ ወይም ይታገባል።

## ጥቅም

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // የረድፍ ዋጋዎች ትንኝ v2 ንጥጎር ይጠቀሙ፣ NULL አምዶች አምድ ID ብቻ ይመዝግባሉ።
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

  // የርቀት ኬርኔሎች በቲኬቪ f32 ስብሰባ ይደረጋሉ።
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // ማነጻጸሪያ Datum፦ የምልክት ቢት ማገለጥ፣ የፍሎት NaN ከማስተካከል በኋላ ከፖዚቲቭ infinity በላይ ይቀመጣል።
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## መገጃ

### የረድፍ ቅርጽ v2

- `RowColumn`፦ የአንድ አምድ አምድ ID እና ትንኝ ንጥጎር፣ `None` NULLን ይወክላል።
- `encode_row`፦ ትንሽ ረገቶች `u8`/`u16_le` ይጠቀሙ፣ አምድ ID ከ 255 በላይ ከሆነ ወይም ንጥጎር ከ 65535 ባይት በላይ ከሆነ ወደ ትልቅ ረገት `u32_le` በራስ-ራስ ይቀያየራል።
- `encode_row_with_checksum_stream`፦ ማስተካካሪ የአምድ ዋጋዎችን በአምድ ID ዝቅ-ከ-ከፍ ተከታይ ወደ ማደግ CRC32 ያድርሳል፣ 5 ባይት ወይም 9 ባይት የመጨረሻ ጎን ይጨምራል፣ በሙሉ ሂደት ውስጥ መካከለኛ ቡፈር አይመደብርም።
- `RowV2`፦ ከመተርጎሚያ በኋላ በአምድ ID ውስጥ በሁለት-ክፍል ፍለጋ ይፈልጋል፣ `get` እና `is_null` ካልሆነ አምዶችን አያገባዉም፤ `verify_checksum_stream` በማደግ እንደገና ይሰላል እና የመጨረሻ ጎንን ይመረትራል።

### ማነጻጸሪያ Datum

- `KeyDatum`፦ `Null`፣ `Bytea`፣ `Int`፣ `Uint`፣ `Float`፣ `Decimal`፣ `Duration`፣ `Json`፣ `Vector`፣ `Min`፣ `Max`።
- `encode_key` / `encode_value`፦ በባቻ ማነጻጸሪያ ክሎ ኮድ እና ትንኝ ዋጋ ኮድ ይፈጥራሉ፤ `encode_key_li` ብዙ ዋጋዎችን በተከታታይ ይኮድራል።
- ማነጻጸሪያ ክሎ ኮድ ፣ -0.0ን ፣ +0.0 ወደ ማስተካከል፣ ሁሉንም `NaN` (አሉታዊ NaNን ጨምሮ) ወደ ፖዚቲቭ መደበኛ `NaN` ማስተካከል፣ በመጨረሻ የምልክት ቢት ማገለጥ፤ ስለዚህ `NaN` ከፖዚቲቭ infinity ከፍተኛ ሲሆን ራሱን ይመሰላል። ዋጋ ኮድ የ `-0.0` ምልክት እና የመጀመሪያ NaN ንጥጎር ይጠብቃል፣ ከቲኬቪ በባይት-በባይት እኩል ይሆናል።
- የ `COMPACT_BYTES` ርዝመት የቲኬቪ ማረጋገጫ zig-zag varint ይጠቀማል፣ ማረጋገጫ ያልሆነ varint ሳይሆን።

### ቪክተር

- `VectorFloat32` / `VectorFloat32Ref`፦ `u32_le` ክፍልፈል እና ተከታዊ `f32_le`፣ ባዶ ቪክተር `[0, 0, 0, 0]` ነው።
- ህንጻና መተርጎም `NaN` እና ፖዚቲቭ/አሉታዊ infinity በቁጥጥር ይገድባሉ።
- `l1_distance`፣ `l2_distance`፣ `inner_product`፣ `negative_inner_product`፦ በቲኬቪ `f32` ስብሰባ ይደረጋል።
- `l2_norm`፦ በ pgvector `f64` ስብሰባ ይደረጋል።
- `cosine_distance`፦ ኒሎ ቪክተር `NaN` ይመልሳል።

### ሎጂካል ክሎ

- `encode_i64` / `decode_i64`፦ ላይኛው የምልክት ቢት የተገለጠ ትልቅ-መጀመሪያ (big-endian) ቁጥር።
- የረገት ክሎ፦ `b't' || encode_i64(table_id) || b"_r" || handle`።
- የአመራሩ ክሎ፦ `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || የአምድ ዋጋ || [handle]`።
- `encode_common_handle_index_value`፦ `IndexValueForClusteredIndexVersion1`፣ `tail_len | 125 | 1 | 127 | u16_be(ርዝመት) | handle`፤ ርዝመት ከ 9 ባይት በታች ከሆነ ቲኬቪ ወደ ጥብቅ ኮድ ስላልተርትበት ይተርፋል፣ ስለዚህ አጫጭር handle ይገደባል።
- `encode_scope_datum`፦ Mode A ውስጥ `_scope_id` እንደ `[0x04, u64_be(scope_id)]` ይኮድራል፤ `scope_range` / `scope_index_range` የዚያ scope ግማሽ-ክፍት ክልል ይሰጣል፣ የ `u64::MAX` የላይኛ ወሰን `[0x05]` ነው።
- `encode_memcmp` / `decode_memcmp`፦ ቲኬቪ የሙሌክሪክ ማነጻጸሪያ ቃል፣ በ8 ባይት ቡድን፣ ዜሮ-ሙሌትና `0xFF - የሙሌት ባይቶች ቁጥር` ምልክት።
