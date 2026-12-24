# anydb_tuple

Tabaka la kunakisha/kufuta makusanyo ya PostgreSQL na muundo wa hifadhi ya TiKV 9 (muundo wa mstari v2, Datum Inayolinganishika, `VectorFloat32`, na kiingilio cha kimantiki cha kihusisha).

Mwindaji wa utekelezaji wa ndani, hifadhi ya mistari ya TiKV, na DAG ya Coprocessor zote zinahudumia tabaka hili, hivyo kuhakikisha usawa wa kiwango cha baiti kwa kuandika na kusoma. Kiingilio daima ni kiingilio cha kimantiki cha kihusisha; kifurushi cha `x{keyspace}` kinawekwa au kutolewa pekee na `kv/tikv`.

## Matumizi

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // Thamani za mstari zinatumia mizigo ya v2 yenye kunyooka; nguzo ya NULL inarekodi tu Kitambulisho cha Nguzo.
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

  // Kiini cha umbali kinajumlishwa kwa f32, kulingana na TiKV.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Datum Inayolinganishika: nafasi ya alama inageuzwa; NaN ya nambari za uwezo inasisitizwa iwe juu ya usio na mwisho chanya kwenye mpangilio.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## Vizio

### Muundo wa Safu v2

- `RowColumn`: Kitambulisho cha nguzo na mizigo yenye kunyooka; `None` inamaanisha NULL.
- `encode_row`: mistari fupi inatumia `u8`/`u16_le`; wakati Kitambulisho cha nguzo linazidi 255 au mizigo inazidi baiti 65535, inabadilika kiotomatiki kuwa muundo wa mistari ndefu `u32_le`.
- `encode_row_with_checksum_stream`: thamani zilizosisitizwa za nguzo zinaandikwa kwa mfuatano wa Kitambulisho cha nguzo kwa mpangilio wa chini-kwenda-juu kwenye mtiririko wa CRC32, kwa kuongeza mwisho wa baiti 5 au 9, bila kutenganisha hifadhi ya kati wakati wote.
- `RowV2`: baada ya uchambuzi, utafutaji wa binari unafanywa kwa Kitambulisho cha nguzo; `get` na `is_null` haziundishi upya nguzo nyingine. `verify_checksum_stream` inakokotoa upya jumla ya kuthibitisha kwa mtiririko na kulinganisha na jumla ya mwisho.

### Comparable Datum

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: zinatengeneza mchoro wa kiingilio kinacholinganishika na mchoro wa thamani yenye kunyooka kulingana na uhusiano; `encode_key_li` inaweza kumchora thamani nyingi kwa mfuatano.
- Mchoro wa kiingilio kinacholinganishika kwanza unasisitiza `-0.0` iwe `+0.0`, kisha unasisitiza `NaN` zote (ikiwa na NaN hasi) ziwe NaN chanya ya kawaida, na hatimaye ungeuza nafasi ya alama; kwa hiyo `NaN` ni kubwa kuliko usio na mwisho chanya na inalingana na yenyewe. Mchoro wa thamani unahifadhi alama ya `-0.0` na mizigo ya asili ya NaN, kuhakikisha usawa wa baiti kwa baiti na TiKV.
- Urefu ndani ya `COMPACT_BYTES` unatumia nambari za urefu tofauti za zig-zag zenye alama za TiKV, sio nambari za urefu tofauti zisizo na alama.

### Veki

- `VectorFloat32` / `VectorFloat32Ref`: inajengewa na `u32_le` kiwango kifuata thamani za `f32_le` zilizounganishwa; vekta tupu ni `[0, 0, 0, 0]`.
- Wakati wa ujenzi na ufutaji, `NaN` na usio na mwisho chanya/hasi hukataliwa kwa mkali.
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: zikilingana na TiKV, zinatumia `f32` kwa kujumlisha.
- `l2_norm`: ikilingana na pgvector, inatumia `f64` kwa kujumlisha.
- `cosine_distance`: inarudisha `NaN` kwa vekta sifuri.

### Ufunguo wa Kimantiki

- `encode_i64` / `decode_i64`: nambari za mguu mkubwa, na nafasi ya alama ya muhimu zaidi inageuzwa.
- Ufunguo wa safu: `b't' || encode_i64(table_id) || b"_r" || handle`.
- Kiingilio cha kiasi: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || column_values || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, inachorwa kama `tail_len | 125 | 1 | 127 | u16_be(length) | handle`; wakati urefu ni baiti 9 au chini, TiKV inaweza kuiandaa kama mchoro wa zamani, hivyo viungo viufupi hukataliwa.
- `encode_memcmp` / `decode_memcmp`: nyaraka zinazolinganishika za kumbukumbu za TiKV, zikagawanywa kwa vipande vya baiti 8, sehemu isiyo kamili inajazwa na sifuri, ikifuatiwa na alama ya `0xFF - pad_bytes`.
