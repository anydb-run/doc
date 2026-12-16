# anydb_tuple

Kóðunar-/afkóðunarþekjan milli PostgreSQL-gilda og TiKV 9-geymsluformans: Raðform v2, samanburðarhæft Datum, `VectorFloat32` og tiltækir röklegir lyklar.

Staðbundin útfærsluvélin, raðgeymsla TiKV og Coprocessor DAG deila öll þessari þekju, sem tryggir byte-fyrir-byte-samsvörun milli skrifta og lestra. Lyklar eru alltaf tiltækir röklegir lyklar; `x{keyspace}`-forskeytið er aðeins bætt við eða fjarlægt af `kv/tikv`.

## Notkun

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // Raðgildi nota þjappað v2-efni; NULL-staflar skrá aðeins staflaauðkennið.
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

  // Fjarlægðarkjarnar safna saman sem f32, líkt og í TiKV.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Samanburðarhæft Datum: táknbíti er snúinn; flotatölulegt NaN er staðlað svo það raðist yfir jákvæðan óendanleika.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## Viðmót

### Raðform v2

- `RowColumn`: staflaauðkenni og þjappað efni; `None` táknar NULL.
- `encode_row`: smáar raðir nota `u8`/`u16_le`; þegar staflaauðkenni fer yfir 255 eða efni fer yfir 65535 baita skiptir það sjálfkrafa yfir í `u32_le` fyrir stórar raðir.
- `encode_row_with_checksum_stream`: skrifar staðlaðar staflagildi í vaxandi röð eftir staflaauðkenni í streymandi CRC32, bætir við 5- eða 9-baita lokatexta og beinir engum millibúferli.
- `RowV2`: eftir greiningu framkvæmir það tvíundarleit eftir staflaauðkenni; `get` og `is_null` afkóða ekki aðra stafla. `verify_checksum_stream` reiknar enduráritun á ný með streymingarhætti og ber hana saman við lokatextann.

### Samanburðarhæft Datum

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: mynda annars vegar samanburðarhæfa lykkjakóðun og hins vegar þjappaða gildiskóðun; `encode_key_li` kóðar mörg gildi samfleytt.
- Himsending samanburðarlykla stillir fyrst `-0.0` í `+0.0`, síðan allan `NaN` (þar á meðal neikvæðan NaN) í staðlaðan jákvæða `NaN` og snýr að lokum við merkjabítinn; þannig er `NaN` stærri en jákvætt óendanlegt og jafnt sjálfu sér. Gildishimsending varðveitir merki `-0.0` og upprunalega NaN-gagnaíburð og tryggir þannig bíta-samsvörun við TiKV.
- Lengdin í `COMPACT_BYTES` notar undirtikinn zig-zag-varint TiKV, ekki óundirtikinn varint.

### Vigrar

- `VectorFloat32` / `VectorFloat32Ref`: `u32_le` vídd fylgt samfelldum `f32_le` gildum; tómur vigur er `[0, 0, 0, 0]`.
- Smíði og afkóðun hafna `NaN` og jákvæðu/neikvæðu óendanlegu af ströngu.
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: safnað er saman í `f32`, líkt og í TiKV.
- `l2_norm`: safnað er saman í `f64`, líkt og í pgvector.
- `cosine_distance`: skilar `NaN` fyrir núllvigra.

### Rökfræðilegir lyklar

- `encode_i64` / `decode_i64`: stór-endi heiltölur þar sem fremsta merkjabíturinn hefur verið snúið við.
- Röðulykill: `b't' || encode_i64(table_id) || b"_r" || handle`.
- Indexlykill: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || column_values || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, heimsent sem `tail_len | 125 | 1 | 127 | u16_be(length) | handle`; þegar lengdin er 9 baitar eða færri getur TiKV lesið þetta ranglega sem fornu himsendingu, svo of stuttir handföng eru hafnaðir.
- `encode_scope_datum`: í hammi A er `_scope_id` heimsent sem `[0x04, u64_be(scope_id)]`; `scope_range` / `scope_index_range` gefur hállopið fyrir þann umfang, þar sem efri mörkin `u64::MAX` eru heimsent sem `[0x05]`.
- `encode_memcmp` / `decode_memcmp`: minnisbundnir samanburðarstrengir TiKV, flokkaðir í 8-bita blokkir, núllfylltir og með `0xFF - pad_bytes` merki á eftir.
