# anydb_tuple

PostgreSQL අගයන් සහ TiKV 9 ගබඩා ආකෘති අතර කේතනය/විකේතනය ස්තරය: Row Format v2, සංසන්දනය කළ හැකි Datum, `VectorFloat32` සහ සාපේක්ෂ තාර්කික යතුරු.

ස්ථානීය ක්‍රියාත්මක ඉන්ජින, TiKV පේළි ගබඩාව සහ Coprocessor DAG මෙම ස්තරය බෙදාගන්නා අතර, ලිවීම් සහ කියවීම් බයිට්-පිරිවෙනින් එකම බව සහතික කරයි. සියලු යතුරු සාපේක්ෂ තාර්කික යතුරු වන අතර, `x{keyspace}` පෙරපෙළ `kv/tikv` විසින් පමණක් ඇතුළත් කරනු ලබයි හෝ ඉවත් කරනු ලබයි.

## භාවිතය

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // පේළි අගයන් සඳහා සංක්ෂිප්ත v2 ප්‍රයෝජන භාවිත කරන අතර, NULL තීරු සඳහා තීරු ID පමණක් සටහන් කරයි.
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

  // TiKV මෙන් f32 භාවිතයෙන් දුර ගණනය න්‍යාස එකතු කරයි.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // සංසන්දනය කළ හැකි Datum: සංකේත බිටුව හැරවීම සහ ප්‍රවාහී අංක NaN සමාන කළ පසු ධන අසීමිතයට ඉහළින් තැබීම.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## අතුරුමුහුණත

### පේළි ආකෘතිය v2

- `RowColumn`: එක් තීරුවක තීරු ID සහ සංක්ෂිප්ත ප්‍රයෝජනය; `None` යනු NULL යන්න දක්වයි.
- `encode_row`: කුඩා පේළි සඳහා `u8`/`u16_le` භාවිත කරන අතර, තීරු ID 255 ඉක්මවා ගියහොත් හෝ ප්‍රයෝජනය බයිට් 65535 ඉක්මවා ගියහොත් ස්වයංක්‍රීයව විශාල පේළි සඳහා `u32_le` වෙත මාරු වේ.
- `encode_row_with_checksum_stream`: තීරු ID ආරෝහණ පිළිවෙළට සමාන කළ තීරු අගයන් ප්‍රවාහාත්මක CRC32 එකකට ලියන අතර, බයිට් 5 හෝ 9ක අවසාන කොටසක් එක් කරයි; මධ්‍යන්‍ය බෆර් කිසිවක් වෙන් නොකරයි.
- `RowV2`: විශ්ලේෂණය කළ පසු තීරු ID අනුව ද්විමය සෙවීම සිදු කරයි; `get` සහ `is_null` විසින් වෙනත් තීරු ප්‍රති-කේතනය නොකරයි; `verify_checksum_stream` විසින් ප්‍රවාහාත්මකව නැවත ගණනය කර අවසාන කොටස සමඟ සංසන්දනය කරයි.

### සංසන්දනය කළ හැකි Datum

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: පිළිවෙළින් සංසන්දනය කළ හැකි යතුරු කේතනය සහ සංක්ෂිප්ත අගය කේතනය නිර්මාණය කරයි; `encode_key_li` විසින් අගයන් රාශියක් අඛණ්ඩව කේතනය කරයි.
- සංසන්දනය කළ හැකි යතුරු කේතනය පළමුව `-0.0` ධන `+0.0` වෙත සමාන කරයි, ඉන්පසු සියලු `NaN` (ෘණ NaN ඇතුළුව) ධන ප්‍රමිත `NaN` වෙත සමාන කරයි, අවසානයේ සංකේත බිටුව හැරවයි; එබැවින් `NaN` ධන අසීමිතයට වඩා විශාල වන අතර තමන්ම සමාන වේ. අගය කේතනය `-0.0` හි සංකේතය සහ මුල් NaN ප්‍රයෝජනය ආරක්ෂා කරගන්නා අතර, TiKV සමඟ බයිට්-පිරිවෙනින් එකම වේ.
- `COMPACT_BYTES` හි දිග සඳහා TiKV හි සංකේතිත zig-zag varint භාවිත කරන අතර, අසංකේතිත varint භාවිත නොකරයි.

### දෛශික

- `VectorFloat32` / `VectorFloat32Ref`: `u32_le` මානයක් සහ අඛණ්ඩ `f32_le` අගයන්; හිස් දෛශිකය `[0, 0, 0, 0]` වේ.
- නිර්මාණය සහ විකේතනය `NaN` සහ ධන හෝ ඍණ අසීමිත අගයන් දැඩිව ප්‍රතික්ෂේප කරයි.
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: TiKV මෙන් `f32` භාවිතයෙන් එකතු කරයි.
- `l2_norm`: pgvector මෙන් `f64` භාවිතයෙන් එකතු කරයි.
- `cosine_distance`: ශුන්‍ය දෛශිකයක් සඳහා `NaN` ආපසු දෙයි.

### තාර්කික යතුරු

- `encode_i64` / `decode_i64`: ඉහළම සංකේත බිටුව හැරවූ මහා-අන්ත අංක.
- පේළි යතුර: `b't' || encode_i64(table_id) || b"_r" || handle`.
- නිර්දේශක යතුර: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || තීරු අගයන් || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, `tail_len | 125 | 1 | 127 | u16_be(දිග) | handle`; දිග බයිට් 9 ඉක්මවා නොගියහොත් TiKV විසින් පැරණි කේතනයක් ලෙස වැරදියට කියවනු ලැබේ, එබැවින් අතිකෙටි handle ප්‍රතික්ෂේප කරයි.
- `encode_scope_datum`: Mode A හි `_scope_id` `[0x04, u64_be(scope_id)]` ලෙස කේතනය කරයි; `scope_range` / `scope_index_range` එම scope හි අර්ධ-විවෘත පරාසය දක්වන අතර, `u64::MAX` ඉහළ සීමාව `[0x05]` වේ.
- `encode_memcmp` / `decode_memcmp`: TiKV මතකයේ සංසන්දනය කළ හැකි අක්ෂර පෙළ; බයිට් 8 බැගින් කාණ්ඩ කර, ශුන්‍යවලින් පුරවා `0xFF - පුරවන බයිට් සංඛ්‍යාව` ලකුණු එක් කරයි.
