# anydb_tuple

Kóðunar- og afkóðunarlag milli gilda í PostgreSQL og geymsluformats TiKV 9 (línuform v2, Comparable Datum, `VectorFloat32` og hlutfalllegir röklyklar).

Staðbundinn útfærslumótari, línugeymsla TiKV og Coprocessor DAG deila öll þessu lagi, sem tryggir samræmi á byltastigi við skrift og lestur. Lykillinn er alltaf hlutfalllegur röklykill; `x{keyspace}`-forskeytið er aðeins sett inn eða fjarlægt af `kv/tikv`.

## Notkun

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // Línuálag notar þjappað v2-álag; NULL-súlur skrá aðeins súlustuðulinn.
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

  // Fjarlægðarkjarni safnar með f32, í samræmi við TiKV.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Comparable Datum: táknbiti snúinn; fluttfærðar NaN eru staðlaðar þannig að þær komi fyrir ofan jákvætt óendanlegt í röð.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## Viðmót

### Raðform v2

- `RowColumn`: Stuðull súlu og þjappað álag; `None` táknar NULL.
- `encode_row`: Smáar línur nota `u8`/`u16_le`; þegar súlustuðull fer yfir 255 eða álagið yfir 65535 byltið er sjálfkrafa skipt yfir í stórt línuform `u32_le`.
- `encode_row_with_checksum_stream`: Staðlaðar súlugildi eru skrifuð í streymis-CRC32 eftir vaxandi súlustuðli, með 5- eða 9-byltum lokahluta; ekkert millibuffert er úthlutað á öllum ferlinu.
- `RowV2`: Eftir greiningu er tvíundarleit framkvæmd eftir súlustuðli; `get` og `is_null` afkóða ekki aðrar súlur. `verify_checksum_stream` reiknar streymiskóðunina aftur og ber hana saman við lokakóðunina.

### Comparable Datum

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: Mynda aðskildar samanburðarhæfar lykil- og þjappaðar gildiskóðanir; `encode_key_li` getur kóðað mörg gildi í röð.
- Samanburðarhæf lykilskóðun staðlar fyrst `-0.0` í `+0.0`, staðlar síðan öll `NaN` (inklúdírað neikvæð `NaN`) í staðlaða jákvæða `NaN` og snýr að lokum táknbitnum; þar af leiðandi er `NaN` stærri en jákvætt óendanlegt og jafn sér sjálfri. Gildiskóðunin varðveitir hins vegar táknið á `-0.0` og upprunalega NaN-álagið, svo samræmi við TiKV sé bylt fyrir bylt.
- Lengdin í `COMPACT_BYTES` notar merktar zig-zag-breytilegar heiltölur TiKV, en ekki ómerktar breytilegar heiltölur.

### Vigrar

- `VectorFloat32` / `VectorFloat32Ref`: Samanstendur af `u32_le`-vídd fylgt samfelldum `f32_le`-gildum; tómur vigur er `[0, 0, 0, 0]`.
- NaN og jákvætt/neikvætt óendanlegt eru stranglega hafin við smíði og afkóðun.
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: Í samræmi við TiKV, með `f32`-söfnun.
- `l2_norm`: Í samræmi við pgvector, með `f64`-söfnun.
- `cosine_distance`: Skilar `NaN` fyrir núllvigur.

### Rökfræðilegir lyklar

- `encode_i64` / `decode_i64`: Stórendaheiltölur, þar sem efsti táknbitinn er snúinn.
- Röðulykill: `b't' || encode_i64(table_id) || b"_r" || handle`.
- Vísilýkil: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || column_values || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, kóðað sem `tail_len | 125 | 1 | 127 | u16_be(length) | handle`; þegar lengdin er 9 byltir eða minni gæti TiKV lesið þetta ranglega sem gömlu kóðunarmáta, þannig að of stutt handföng eru hafin.
- `encode_memcmp` / `decode_memcmp`: Minnisbærir samanburðarhæfir strengir í TiKV, skiptir í 8-bytublokka; skammar blokkar fyllir með núllum og merkið `0xFF - pad_bytes` bætt við aftan.
