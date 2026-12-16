# anydb_tuple

PostgreSQL ስፍራዎች እና TiKV 9 የክምችት መልክ መካከል ያለው የኮድ/የዲኮድ ንድፍ፡ Row Format v2፣ የማነጻጸር ዳታም፣ `VectorFloat32`፣ እና ከራሱ ጋር የተገናሣ ሎጂካዊ ቁልፎች።

የአካባቢ የስርዓት ሞተር፣ የTiKV ሙተር ክምችት፣ እና Coprocessor DAG በሚገለጹት ሁሉም ይህን ንድፍ ያካፍላሉ ሲሆን፣ ግብቶች እና ማውጣቶች መካከል ባት በባት ተፈጸፈ እንዲሆን ያረጋግጣል። ቁልፎች ሁልጊዜ ከራሱ ጋር የተገናሣ ሎጂካዊ ቁልፎች ናቸው፤ የ`x{keyspace}` ቅድመ-ግጥም የሚቀረጽ ወይም የሚነጠል `kv/tikv` ብቻ ነው።

## ጠቀሜታ

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // የሙተር ዋጋዎች የተጠበቁ v2 ፐይሎዶችን ይጠቀማሉ፤ NULL ኮሉሞች ኮሉም መለያን ብቻ ይመዘግቡ።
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

  // ርቀት ሞተሮች እንደ TiKV ያሉት በf32 ይጠቃሉ።
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // የማነጻጸር ዳታም፡ የምልክት ባት ይገልበጣል፤ የመሸቆ ፍሪን NaN ወደ አዎንታዊ ገደብ ላይ ለማስተዋወጅ ይመረጠዋል።
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## መገናኛዎች

### የሙተር ምድብ v2

- `RowColumn`፡ የኮሉም መለያ እና የተጠበቀ ፐይሎድ፤ `None` NULLን ያመለክታል።
- `encode_row`፡ ትናንሽ ሙተሮች `u8`/`u16_le`ን ይጠቀማሉ፤ ኮሉም መለያ ከ255 በላይ ሲሆን ወይም ፐይሎድ ከ65535 ባት በላይ ሲሆን፣ በራስ-ገዢነት ወደ ትልቅ-ሙተር `u32_le` ይቀያይራል።
- `encode_row_with_checksum_stream`፡ ዛሬ ያደላ ኮሉም ዋጋዎችን በዝግጋይ ኮሉም-መለያ ቅደም ተከተል ወደ በፍሰት CRC32 ይጽፋል፣ 5-ባት ወይም 9-ባት ኋላ-ቁልፍ ይጨምራል፣ እና በሁሉም ጊዜ መካከለኛ ቆቅራ አያስቀምጥም።
- `RowV2`፡ ከማበራራይ በኋላ፣ በኮሉም መለያ ባይነሪ ፍለጋ ያካሂዳል፤ `get` እና `is_null` ሌሎች ኮሉሞችን አያበራሩም። `verify_checksum_stream` ቸክሰሙን በፍሰት ሁኔታ እንደገና ሲሰላ ከኋላ-ቁልፍ ጋር ይነጻጸራል።

### የማነጻጸር ዳታም

- `KeyDatum`፡ `Null`፣ `Bytea`፣ `Int`፣ `Uint`፣ `Float`፣ `Decimal`፣ `Duration`፣ `Json`፣ `Vector`፣ `Min`፣ `Max`።
- `encode_key` / `encode_value`፡ ለቀጣይ የማነጻጸር ዳታም ቁልፍ ኮድ እና የተጠበቀ ዋጋ ኮድ ይፈጥራሉ፤ `encode_key_li` ብዙ ዋጋዎችን በተከብብር ይኮድሳል።
- የማነጻጸር ቁልፍ ኢንኮዲንግ መጀመሪያ `-0.0`ን ወደ `+0.0` ያደናግራል፣ ከዚያም ሁሉንም `NaN` (አሉታዊ NaNን ጨምሮ) ወደ መደበኛው አዎንታዊ `NaN` ያደናግራል፣ በመጨረሻም የምልክት ቢቱን ይገለበጣል፤ ስለዚህ `NaN` ከአዎንታዊ ወሰን አልባነት ከበለጠ ሲሆን ከራሱ ጋር እኩል ነው። የእሴት ኢንኮዲንግ የ `-0.0`ን ምልክት እና የመጀመሪያውን NaN ፓይሎት ይጠብቃል፣ ይህም ከTiKV ጋር በባይት በባይት ወጥነትን ያረጋግጣል።
- በ `COMPACT_BYTES` ውስጥ ያለው ርዝመት የTiKV ምልክት ያለው ዚግ-ዛግ ቫርኢንትን ይጠቀማል፣ ምልክት የሌለው ቫርኢንትን አይደለም።

### ቬክተሮች

- `VectorFloat32` / `VectorFloat32Ref`: `u32_le` ልኬትን ተከትሎ ተከታታይ `f32_le` እሴቶች፤ ባዶ ቬክተር `[0, 0, 0, 0]` ነው።
- መገንባት እና ዲኮዲንግ `NaN`ን እና አዎንታዊ/አሉታዊ ወሰን አልባነትን በጥብቅ ይገደባሉ።
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: እንደ TiKV በ `f32` ውስጥ ይሰበስባሉ።
- `l2_norm`: እንደ pgvector በ `f64` ውስጥ ይሰበስባል።
- `cosine_distance`: ለዜሮ ቬክተሮች `NaN`ን ይመልሳል።

### ሎጂካዊ ቁልፎች

- `encode_i64` / `decode_i64`: ከፍተኛው ምልክት ቢት የተገለበጠባቸው ቢግ-ኢንዲያን ኢንቲጀሮች።
- የስርዓተ ቁልፍ፡ `b't' || encode_i64(table_id) || b"_r" || handle`።
- የኢንዴክስ ቁልፍ፡ `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || column_values || [handle]`።
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`፣ እንደ `tail_len | 125 | 1 | 127 | u16_be(length) | handle` የተኮደ፤ ርዝመቱ 9 ባይቶች ወይም ከዚያ ያነሰ ሲሆን TiKV እንደ ጥንታዊው ኢንኮዲንግ ሊያነበው ስለሚችል፣ ከመጠን በታች ለሆኑ ሃንድሎች ይገደባሉ።
- `encode_scope_datum`: በMode A ውስጥ `_scope_id` እንደ `[0x04, u64_be(scope_id)]` ይኮዳል፤ `scope_range` / `scope_index_range` ለዚያ ስኮፕ ግማሽ-ክፍት ክልልን ይሰጣል፣ የላይኛው ወሰን `u64::MAX` ደግሞ እንደ `[0x05]` ይኮዳል።
- `encode_memcmp` / `decode_memcmp`: በTiKV ውስጥ ለማነጻጸር የሚያገለግሉ ስትሪንጎች፣ በ8 ባይት ብሎኮች የተመደቡ፣ በዜሮ የተሞሉ፣ እና በ `0xFF - pad_bytes` ማርከር የተከተሉ።
