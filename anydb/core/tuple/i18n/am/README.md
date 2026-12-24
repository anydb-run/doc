# anydb_tuple

የ PostgreSQL እሴቶች ከ TiKV 9 የማከማቻ ቅርጾች (የመስመር ቅርጽ v2፣ Comparable Datum፣ `VectorFloat32` እና አንጻራዊ ሎጂካዊ ቁልፎች) መካከል ያለ የኢንኮዲንግ/ዲኮዲንግ ንብርብር።

የአካባቢ አፈጻጸም ሞተር፣ የ TiKV የመስመር ማከማቻ እና Coprocessor DAG ሁሉም ይህን ንብርብር ይጋራሉ፤ ይህም በጽሕፈትና በነባብ ላይ የባይት ደረጃ ወጥነትን ያረጋግጣል። ቁልፎች ሁልጊዜ አንጻራዊ ሎጂካዊ ቁልፎች ናቸው፤ የ `x{keyspace}` ቅድመ-ቅጥያዎችን `kv/tikv` ብቻ ያስገባል ወይም ያስወግዳል።

## አጠቃቀም

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // የመስመር እሴቶች ቀጥተኛ የ v2 ጭነት ይጠቀማሉ፤ NULL ኮሎሞች የኮሎም መለያቸውን ብቻ ይመዘግባሉ።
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

  // የርቀት ኩርናጾች በ f32 ይጠመባሉ፣ ከ TiKV ጋር ወጥ በሆነ ሁኔታ።
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Comparable Datum፦ የምልክት ቢት ይገለበጣል፤ የፍሎቶ NaN ወደ አዎንታዊ infinity ከላይ ለመደራጀት ይደመወጣል።
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## መገናኛዎች

### የሙተር ምድብ v2

- `RowColumn`፦ የኮሎም መለያ እና ቀጥተኛ ጭነት፤ `None` NULLን ያመለክታል።
- `encode_row`፦ ትናንሽ መስመሮች `u8`/`u16_le` ይጠቀማሉ፤ የኮሎም መለያ ከ 255 በላይ ሲሆን ወይም ጭነቱ ከ 65535 ባይቶች በላይ ሲሆን ወደ ትልቁ የመስመር ቅርጽ `u32_le` በራሱ ይቀየራል።
- `encode_row_with_checksum_stream`፦ የተደመወጡትን የኮሎም እሴቶች በኮሎም መለያ ከፍታ ቅደም ተከተል ወደ ስትሪሚንግ CRC32 ይጽፋል፤ 5 ወይም 9 ባይቶች ላላቸው መጨረሻ ይጨምራል፣ በሙሉው ሂደት መካከለኛ ቡፈር አይመደብም።
- `RowV2`፦ ከተተረጎመ በኋላ በኮሎም መለያ ላይ የሁለትዮሽ ፍለጋ ያከናውናል፤ `get` እና `is_null` ሌሎችን ኮሎሞች አይዲሲሪያላይዝም። `verify_checksum_stream` ቼክሰሙን በስትሪም ዘዴ እንደገና ያሰላል እና ከመጨረሻው ቼክሰም ጋር ያነጻጽረዋል።

### Comparable Datum

- `KeyDatum`፡ `Null`፣ `Bytea`፣ `Int`፣ `Uint`፣ `Float`፣ `Decimal`፣ `Duration`፣ `Json`፣ `Vector`፣ `Min`፣ `Max`።
- `encode_key` / `encode_value`፦ በቅደም ተከተል ሊነጻጸሩ የሚችሉ የቁልፍ ኢንኮዲንግ እና ቀጥተኛ የእሴት ኢንኮዲንግ ይፈጥራሉ፤ `encode_key_li` ብዙ እሴቶችን ተከታትኢት በሆነ መንገድ ሊኢንኮድ ይችላል።
- ሊነጻጸሩ የሚችሉ የቁልፍ ኢንኮዲንግ መጀመሪያ `-0.0`ን ወደ `+0.0` ይደመወጣል፤ ከዚያ ሁሉንም `NaN` (አሉታዊ NaNን ጨምሮ) ወደ መደበኛ አዎንታዊ `NaN` ይደመወጣል፤ በመጨረሻም የምልክት ቢቱን ይገለበጣል። ስለዚህ `NaN` ከአዎንታዊ infinity በላይ ሲሆን ከራሱ ጋር እኩል ነው። የእሴት ኢንኮዲንግ ግን `-0.0`ን ምልክት እና የመጀመሪያውን የ NaN ጭነት ይጠብቃል፤ ይህም ከ TiKV ጋር በባይት ደረጃ ወጥነትን ያረጋግጣል።
- በ `COMPACT_BYTES` ውስጥ ያለው ርዝመት የ TiKVን ምልክታዊ zig-zag ተለዋዋጭ-ርዝመት ኢንቲጀር ይጠቀማል፣ ያለምልክት ተለዋዋጭ-ርዝመት ኢንቲጀርን አይጠቀምም።

### ቬክተሮች

- `VectorFloat32` / `VectorFloat32Ref`፦ ከ `u32_le` ለመጠን በኋላ ተከታታይ `f32_le` እሴቶችን ይይዛል፤ ባዶ ቬክተር `[0, 0, 0, 0]` ነው።
- በመገንባትና በዲኮዲንግ ጊዜ `NaN` እና አዎንታዊ/አሉታዊ infinityዎች በጥብቅ ይገድባሉ።
- `l1_distance`፣ `l2_distance`፣ `inner_product`፣ `negative_inner_product`፦ ከ TiKV ጋር ወጥ በሆነ መልኩ በ `f32` ይጠመባሉ።
- `l2_norm`፦ ከ pgvector ጋር ወጥ በሆነ መልኩ በ `f64` ይጠመባል።
- `cosine_distance`፦ ለዜሮ ቬክተር `NaN` ይመልሳል።

### ሎጂካዊ ቁልፎች

- `encode_i64` / `decode_i64`፦ ትልቅ-ጫፍ ኢንቲጀሮች ሲሆኑ፣ ከፍተኛው የምልክት ቢት ይገለበጣል።
- የስርዓተ ቁልፍ፡ `b't' || encode_i64(table_id) || b"_r" || handle`።
- የኢንዴክስ ቁልፍ፦ `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || column_values || [handle]`።
- `encode_common_handle_index_value`፦ `IndexValueForClusteredIndexVersion1`፣ በ `tail_len | 125 | 1 | 127 | u16_be(length) | handle` ይኢንኮዳል፤ ርዝመቱ 9 ባይቶች ወይም ከዚያ አጭር ሲሆን TiKV በስህተት እንደ አሮጌ ኢንኮዲንግ ሊያነበው ስለሚችል፣ ከመጠን ያነሱ ሃንድሎች ይገድባሉ።
- `encode_memcmp` / `decode_memcmp`፦ የ TiKV በማህደረ ትውስታ ሊነጻጸሩ የሚችሉ ገረጥ፣ በ 8 ባይቶች ይከፋፈላሉ፣ ያልሞሉት ክፍል በዜሮ ይሙላል፣ ከዚያም `0xFF - pad_bytes` ምልክት ይከተላል።
