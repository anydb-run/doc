# anydb_tuple

Kóðunar- og afkóðunarlag milli gilda í PostgreSQL og geymsluformats TiKV 9: Row Format v2, samanburðarhæf Datum, `VectorFloat32` og hlutfallslegir röklyklar.

Staðbundinn útfærslumotor, TiKV-ráðageymsla og Coprocessor DAG deila þessu lagi og tryggja að skriftir og lestur séu eins byte fyrir byte. Allir lyklar eru hlutfallslegir röklyklar; `x{keyspace}`-forskeytið er aðeins sett inn eða fjarlægt af `kv/tikv`.

## Notkun

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // Ráðagildi nota þjappaðan v2-lykil; NULL-dálkar skrá aðeins dálk-ID.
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

  // Fjarlægðarkarnar leggja saman með f32 samkvæmt TiKV.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Samanburðarhæf Datum: teiknbiti snúið, flótta NaN-gildi staðlað og sett ofan við jákvæðan óendanleika.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## Viðmót

### Ráðform v2

- `RowColumn`: dálk-ID og þjappaður lykil fyrir einn dálk; `None` táknar NULL.
- `encode_row`: litlar raðir nota `u8`/`u16_le`; þegar dálk-ID fer yfir 255 eða lykillinn fer yfir 65535 baitar er sjálfkrafa skipt yfir í stórar raðir með `u32_le`.
- `encode_row_with_checksum_stream`: staðlaðar dálkgildi eru skrifuð í streymandi CRC32 í vaxandi röð eftir dálk-ID; 5 eða 9 baita lokahluti er bætt við, án þess að neitt miðlægt buffert sé úthlutað.
- `RowV2`: eftir greiningu er tvíundarleit notuð eftir dálk-ID; `get` og `is_null` afkóða ekki aðra dálka; `verify_checksum_stream` endurreiknar og ber saman lokahlutinn í streymi.

### Samanburðarhæf Datum

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: mynda aðskildar samanburðarhæfar lykil- og þjappaðar gildiskóðanir; `encode_key_li` kóðar mörg gildi í samfelldri röð.
- Samanburðarhæf lykil kóðun staðlar fyrst `-0.0` í `+0.0`, síðan öll `NaN` (þar á meðal neikvæð NaN) í jákvætt staðlað `NaN`, og að lokum snýr hún teiknbitanum; þess vegna er `NaN` stærra en jákvæður óendanleiki og jafnt sjálfu sér. Gildiskóðun varðveitir teikn `-0.0` og upprunalegan NaN-lykil, og er byte-fyrir-byte samkvæm TiKV.
- Lengd `COMPACT_BYTES` notar merkta zig-zag varint frá TiKV, en ekki ómerktan varint.

### Vigrar

- `VectorFloat32` / `VectorFloat32Ref`: `u32_le`-vídd ásamt samfelldum `f32_le`-gildum; tómur vigur er `[0, 0, 0, 0]`.
- Smíði og afkóðun hafna `NaN` og jákvæðum eða neikvæðum óendanleika strönglega.
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: lögð saman með `f32` samkvæmt TiKV.
- `l2_norm`: lögð saman með `f64` samkvæmt pgvector.
- `cosine_distance`: skilar `NaN` fyrir núllvigur.

### Röklyklar

- `encode_i64` / `decode_i64`: stór-endi heiltala þar sem efsti teiknbiti er snúið.
- Ráðalykil: `b't' || encode_i64(table_id) || b"_r" || handle`.
- Vísilykil: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || dálkgildi || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, `tail_len | 125 | 1 | 127 | u16_be(lengd) | handle`; ef lengdin er ekki meiri en 9 baitar mun TiKV misskilja hana sem gamlan kóðun, þess vegna er of stutt handle hafnað.
- `encode_scope_datum`: í Mode A er `_scope_id` kóðað sem `[0x04, u64_be(scope_id)]`; `scope_range` / `scope_index_range` gefa hállopið fyrir þetta scope, og efri mörkin fyrir `u64::MAX` eru `[0x05]`.
- `encode_memcmp` / `decode_memcmp`: TiKV-minnisbætur sem hægt er að bera saman; í 8-baita blokkum, fyllt með núllum og merkið `0xFF - fjöldi fyllibaita` skrifað.
