# anydb_tuple

PostgreSQL අගයන් සහ TiKV 9 ගබඩා ආකෘතිය අතර කේතනය/විකේතන ස්තරය: පේළි ආකෘතිය v2, සංසන්දනීය Datum, `VectorFloat32`, සහ සාපේක්ෂ තාර්කික යතුරු.

ස්ථානීය ක්‍රියාත්මක ඉන්ජින්, TiKV පේළි ගබඩාව සහ Coprocessor DAG සියල්ලම මෙම ස්තරය බෙදාගනී, ලිවීම් සහ කියවීම් අතර බයට්-පාදක එකතාවය සහතික කරයි. යතුරු සැමවිටම සාපේක්ෂ තාර්කික යතුරු වේ; `x{keyspace}` පූර්වප්‍රත්‍යය `kv/tikv` විසින් පමණක් ඇතුළත් කරනු ලබයි හෝ ඉවත් කරනු ලබයි.

## භාවිතය

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // පේළි අගයන් සඳහා සංක්ෂිප්ත v2 දත්ත භාවිත වේ; NULL තීරු සඳහා තීරු හැඳුනුම්කරණය පමණක් සටහන් වේ.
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

  // දුර කර්නල් TiKV හි මෙන් f32 තුළ එකතු වේ.
  left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  left සහ right අතර L2 දුර 5.0 බව තහවුරු කරන්න;

  // සංසන්දනීය Datum: සංඥා බිටුව හැරවේ; ශේෂරාශ්‍රීය NaN ධන අනන්තයට ඉහළින් වර්ගීකරණය වන පරිදි සාමාන්‍යකරණය කෙරේ.
  key = Vec::new();
  KeyDatum::Int(-1) සඳහා key එක encode කරන්න;
  key අගය [0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF] බව තහවුරු කරන්න;
  Ok(())
}
```

## අතුරුමුහුණත්

### පේළි ආකෘති v2

- `RowColumn`: තීරුවක අනන්‍යකය සහ සංක්ෂිප්ත ප්‍රයෝජන දත්ත; `None` යනු NULL ය.
- `encode_row`: කුඩා පේළි සඳහා `u8`/`u16_le` භාවිත කරයි; තීරු අනන්‍යකය 255 ඉක්මවා ගියහොත් හෝ ප්‍රයෝජන දත්ත 65535 බයිට් ඉක්මවා ගියහොත්, එය ස්වයංක්‍රීයව විශාල-පේළි `u32_le` ආකෘතියට මාරු වේ.
- `encode_row_with_checksum_stream`: සාමාන්‍යකරණය කළ තීරු අගයන් තීරු-අනන්‍යක අනුව ආරෝහණ පිළිවෙළින් streaming CRC32 එකකට ලියයි, බයිට් 5ක හෝ 9ක trailer එකක් එක් කරයි, සහ මුළු ක්‍රියාවලිය පුරාම කිසිදු අතරමැදි බුෆරයක් වෙන් නොකරයි.
- `RowV2`: විශ්ලේෂණය කිරීමෙන් පසු, තීරු අනන්‍යක අනුව ද්විමය සෙවීමක් සිදු කරයි; `get` සහ `is_null` විසින් වෙනත් තීරු deserialise නොකෙරේ. `verify_checksum_stream` checksum එක streaming ආකාරයෙන් නැවත ගණනය කර trailer එක සමඟ සංසන්දනය කරයි.

### // සංසන්දනීය Datum

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: පිළිවෙළින් සංසන්දනීය key encoding සහ සංක්ෂිප්ත value encoding ජනනය කරයි; `encode_key_li` විසින් අගයන් කිහිපයක් එකිනෙකට පසුව encode කරයි.
- සංසන්දනීය යතුරු කේතනය පළමුව `-0.0` ට `+0.0` ලෙස සාමාන්‍යකරණය කරයි, ඉන්පසු සියලු `NaN` (ෘණ NaN ඇතුළුව) කැනොනික ධන `NaN` ලෙස සාමාන්‍යකරණය කර, අවසානයේ සංඥා බිටුව පෙරළයි; එබැවින් `NaN` ධන අනන්තයට වඩා විශාල ලෙස සංසන්දනය වන අතර තමන්ම සමඟ සමාන වේ. අගය කේතනය `-0.0` හි සංඥාව සහ මුල් NaN පේලෝඩය ආරක්ෂා කරමින් TiKV සමඟ බයට්-පාදයෙන් පාදයට එකම ස්ථාවරත්වය සහතික කරයි.
- `COMPACT_BYTES` හි දිග TiKV හි සංඥා සහිත zig-zag varint භාවිත කරයි, අසංඥා varint එකක් නොවේ.

### දෛශික

- `VectorFloat32` / `VectorFloat32Ref`: `u32_le` මානයක් පසුව අඛණ්ඩ `f32_le` අගයන්; හිස් දෛශිකයක් `[0, 0, 0, 0]` වේ.
- නිර්මාණය සහ විකේතනය `NaN` සහ ධන/ෘණ අනන්තය දැඩි ලෙස ප්‍රතික්ෂේප කරයි.
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: TiKV හි මෙන් `f32` තුළ සමුච්චය කරයි.
- `l2_norm`: pgvector හි මෙන් `f64` තුළ සමුච්චය කරයි.
- `cosine_distance`: ශූන්‍ය දෛශික සඳහා `NaN` ආපසු දෙයි.

### තාර්කික යතුරු

- `encode_i64` / `decode_i64`: වැඩිම තැනැත්තේ සංඥා බිටුව පෙරළූ big-endian පූර්ණ සංඛ්‍යා.
- පේළි යතුර: `b't' || encode_i64(table_id) || b"_r" || handle`.
- ප්‍රාදර්ශක යතුර: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || column_values || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, `tail_len | 125 | 1 | 127 | u16_be(length) | handle` ලෙස කේතනය කරයි; දිග බයට් 9ක් හෝ ඊට අඩු වන විට TiKV එය පැරණි කේතනය ලෙස වැරදියෙන් කියවිය හැකි බැවින් අතිශයින් කෙටි handle ප්‍රතික්ෂේප කරයි.
- `encode_scope_datum`: Mode A හි, `_scope_id` `[0x04, u64_be(scope_id)]` ලෙස කේතනය කරයි; `scope_range` / `scope_index_range` එම පරාසය සඳහා අර්ධ-විවෘත අන්තරාලය ලබා දෙයි, එහි ඉහළ සීමාව `u64::MAX` ලෙස `[0x05]` මඟින් කේතනය කරයි.
- `encode_memcmp` / `decode_memcmp`: TiKV මත්තේ සංසන්දනීය පෙළ, බයට් 8ක කට්ටලවලට කණ්ඩායම් කර, ශූන්‍යවලින් පුරවා, `0xFF - pad_bytes` සලකුණකින් පසු කරයි.
