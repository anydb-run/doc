# anydb_tuple

PostgreSQL අගයන් සහ TiKV 9 ගබඩා ආකෘති (පේළි ආකෘතිය v2, Comparable Datum, `VectorFloat32` සහ සාපේක්ෂ තාර්කික යතුරු) අතර කේතන/විකේතන ස්තරය.

ස්ථානීය ක්‍රියාත්මක ඉංජින, TiKV පේළි ගබඩාව සහ Coprocessor DAG සියල්ලම මෙම ස්තරය බෙදාගන්නා බැවින් ලිවීම සහ කියවීම අතර බයිට් මට්ටමේ එකම බව සහතික වේ. යතුරු සැමවිටම සාපේක්ෂ තාර්කික යතුරු වේ; `x{keyspace}` පෙරපෙළ `kv/tikv` විසින් පමණක් ඇතුළත් කරනු ලබන අතර ඉවත් කරනු ලබයි.

## භාවිතය

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // පේළි අගයන් සඳහා සංක්ෂිප්ත v2 ප්‍රයෝජන භාවිතා කරයි; NULL තීරු සඳහා තීරු ID පමණක් සටහන් කරයි.
  let id = 7_i64.to_le_bytes();
  let text = b"hello";
  let row = encode_row(&[
    RowColumn::new(1, Some(&id)),
    RowColumn::new(2, Some(text)),
    RowColumn::new(3, None),
  ])?;
  let parsed = RowV2::parse(&row)?;
  assert_eq
  parsed[3] අගය None බව තහවුරු කරන්න;
  parsed[3] NULL බව තහවුරු කරන්න;
  parsed[4] NULL නොවන බව තහවුරු කරන්න;

  // දුර හැසිරවීම f32 මගින් එකතු කරන අතර, එය TiKV සමඟ අනුකූල වේ.
  left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  left සහ right අතර L2 දුර 5.0 බව තහවුරු කරන්න;

  // Comparable Datum: සංඥා බිටුව පෙරළේ; පාවෙන-බින්දු NaN අගයන් සාමාන්‍යකරණය කර ධන අනන්තයට ඉහළින් පෙළ ගැස්වේ.
  key = Vec::new();
  KeyDatum::Int(-1) සඳහා key එක encode කරන්න;
  key අගය [0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF] බව තහවුරු කරන්න;
  Ok(())
}
```

## අතුරුමුහුණත්

### පේළි ආකෘති v2

- `RowColumn`: තීරුවේ ID සහ සංක්ෂිප්ත ප්‍රයෝජන; `None` යනු NULL අදහස් කරයි.
- `encode_row`: කුඩා පේළි සඳහා `u8`/`u16_le` භාවිතා කරයි; තීරු ID 255 ඉක්මවා ගියහොත් හෝ ප්‍රයෝජන බයිට් 65535 ඉක්මවා ගියහොත්, ස්වයංක්‍රීයව විශාල පේළි ආකෘතිය වන `u32_le` වෙත මාරු වේ.
- `encode_row_with_checksum_stream`: සාමාන්‍යකරණය කළ තීරු අගයන් තීරු ID ආරෝහණ පිළිවෙළට ප්‍රවාහ CRC32 එකකට ලියන අතර, බයිට් 5 හෝ 9ක අවසානයක් එක් කරයි, මධ්‍යන්‍ය බෆර් කිසිවක් වෙන් නොකරයි.
- `RowV2`: විශ්ලේෂණය කළ පසු තීරු ID අනුව ද්විමය සෙවීම සිදු කරයි; `get` සහ `is_null` විසින් වෙනත් තීරු අනුකේතනය නොකෙරේ. `verify_checksum_stream` ප්‍රවාහ ආකාරයෙන් පරීක්ෂණ එක නැවත ගණනය කර, එය අවසාන පරීක්ෂණ එක සමඟ සංසන්දනය කරයි.

### Comparable Datum

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: පිළිවෙළින් සංසන්දනීය යතුරු කේතනය සහ සංක්ෂිප්ත අගය කේතනය නිර්මාණය කරයි; `encode_key_li` මගින් අගයන් රාශියක් අඛණ්ඩව කේතනය කළ හැක.
- සංසන්දනීය යතුරු කේතනය පළමුව `-0.0` සාමාන්‍යකරණය කර `+0.0` බවට පත් කරයි; ඉන්පසු සියලු `NaN` (ෘණ NaN ඇතුළුව) සාමාන්‍යකරණය කර ප්‍රමිත ධන `NaN` බවට පත් කරයි; අවසානයේ සංඥා බිටුව පෙරළයි. එබැවින් `NaN` ධන අනන්තයට වඩා විශාල වන අතර තමන්ටම සමාන වේ. අගය කේතනය නම් `-0.0` හි සංඥාව සහ මුල් NaN ප්‍රයෝජන ආරක්ෂා කර ගනී, TiKV සමඟ බයිට්-දර්ශකයෙන්ම එකම බව සහතික කරයි.
- `COMPACT_BYTES` තුළ දිග TiKV හි සංඥා සහිත zig-zag විචල්‍ය-දිග පූර්ණ සංඛ්‍යාවක් භාවිතා කරයි; සංඥා රහිත විචල්‍ය-දිග පූර්ණ සංඛ්‍යාවක් නොවේ.

### දෛශික

- `VectorFloat32` / `VectorFloat32Ref`: `u32_le` මානයකින් පසු අඛණ්ඩ `f32_le` අගයන්ගෙන් සමන්විත වේ; හිස් දෛශිකය `[0, 0, 0, 0]` වේ.
- නිර්මාණය කිරීමේ සහ විකේතනය කිරීමේදී `NaN` සහ ධන/ෘණ අනන්ත අගයන් දැඩිව ප්‍රතික්ෂේප කරයි.
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: TiKV සමඟ අනුකූලව `f32` මගින් එකතු කරයි.
- `l2_norm`: pgvector සමඟ අනුකූලව `f64` මගින් එකතු කරයි.
- `cosine_distance`: ශූන්‍ය දෛශිකයක් සඳහා `NaN` ආපසු දෙයි.

### තාර්කික යතුරු

- `encode_i64` / `decode_i64`: මහා-අන්ත පූර්ණ සංඛ්‍යා වන අතර, ඉහළම සංඥා බිටුව පෙරළා ඇත.
- පේළි යතුර: `b't' || encode_i64(table_id) || b"_r" || handle`.
- නිශ්චය යතුර: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || column_values || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1` ලෙස, `tail_len | 125 | 1 | 127 | u16_be(length) | handle` ලෙස කේතනය කරයි; දිග බයිට් 9 හෝ ඊට අඩු වන විට TiKV විසින් එය පැරණි කේතනයක් ලෙස වැරදියට කියවිය හැකි බැවින්, අඩු දිගක් සහිත handle ප්‍රතික්ෂේප කරයි.
- `encode_memcmp` / `decode_memcmp`: TiKV මතකයේ සංසන්දනය කළ හැකි පෙළ; බයිට් 8ක කොටස්වලට බෙදා, අඩු කොටස් ශූන්‍යවලින් පුරවා, අවසානයේ `0xFF - pad_bytes` ලකුණු එක් කරයි.
