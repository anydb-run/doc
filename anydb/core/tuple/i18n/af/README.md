# anydb_tuple

Kodeer-/ontkoderingslaag tussen PostgreSQL-waardes en die TiKV 9-stoorformaat: Ryformaat v2, vergelykbare Datum, `VectorFloat32` en relatiewe logiese sleutels.

Die plaaslike uitvoeringsenjin, TiKV-rystoor en Coprocessor DAG deel hierdie laag, wat verseker dat skryf- en leesoperasies byte vir byte identies is. Sleutels is altyd relatiewe logiese sleutels; die `x{keyspace}`-voorsel word slegs deur `kv/tikv` ingevoeg of verwyder.

## Gebruik

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // Rywaardes gebruik kompakte v2-laaie; NULL-kolomme teken slegs die kolom-ID aan.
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

  // Afstandekerne word volgens TiKV se metode met f32 opgetel.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Vergelykbare Datum: die tekenbit word omgekeer, en vloptyp-NaN word genormaliseer sodat dit bo positiewe oneindig geplaas word.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## Koppelvlak

### Ryformaat v2

- `RowColumn`: 'n kolom se kolom-ID en kompakte lading; `None` dui NULL aan.
- `encode_row`: Klein rye gebruik `u8`/`u16_le`; wanneer die kolom-ID 255 oorskry of die lading meer as 65535 grepe beslaan, skakel dit outomaties oor na groot rye met `u32_le`.
- `encode_row_with_checksum_stream`: Skryf genormaliseerde kolomwaardes in oplopende kolom-ID-volgorde na 'n stroom-CRC32, en voeg 'n stert van 5 of 9 grepe by; geen tussentydse buffertoewysing word gedurende die hele proses gedoen nie.
- `RowV2`: Ná ontleding word 'n binêre soektog volgens kolom-ID uitgevoer; `get` en `is_null` ontserialiseer nie ander kolomme nie; `verify_checksum_stream` bereken die som stroomgewys opnieuw en vergelyk dit met die stert.

### Vergelykbare Datum

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: Genereer onderskeidelik vergelykbare sleutelkoderings en kompakte waardekoderings; `encode_key_li` kodeer verskeie waardes aaneen.
- Vergelykbare sleutelkodering normaliseer eers `-0.0` na `+0.0`, normaliseer dan alle `NaN`s (insluitend negatiewe NaN) na die positiewe standaard-`NaN`, en keer laastens die tekenbit om; gevolglik is `NaN` groter as positiewe oneindig en gelyk aan homself. Waardekodering behou die teken van `-0.0` en die oorspronklike NaN-lading, en bly byte vir byte identies aan TiKV.
- Die lengte van `COMPACT_BYTES` gebruik TiKV se getekende zig-zag-varint, nie 'n ongetekende varint nie.

### Vektore

- `VectorFloat32` / `VectorFloat32Ref`: 'n `u32_le`-dimensie gevolg deur aaneenlopende `f32_le`-waardes; 'n leë vektor is `[0, 0, 0, 0]`.
- Konstruksie en ontkodering weier `NaN` en positiewe of negatiewe oneindig streng.
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: Word volgens TiKV se metode met `f32` opgetel.
- `l2_norm`: Word volgens pgvector met `f64` opgetel.
- `cosine_distance`: Gee `NaN` terug vir 'n nulvektor.

### Logiese sleutels

- `encode_i64` / `decode_i64`: 'n Big-endyngheelgetal waarvan die hoogste tekenbit omgekeer is.
- Rysleutel: `b't' || encode_i64(table_id) || b"_r" || handle`.
- Indekssleutel: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || kolomwaarde || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, `tail_len | 125 | 1 | 127 | u16_be(lengte) | handle`; wanneer die lengte nie meer as 9 grepe is nie, sal TiKV dit verkeerdelik as die ou kodering lees; daarom word te kort handles geweier.
- `encode_scope_datum`: In Modus A word `_scope_id` gekodeer as `[0x04, u64_be(scope_id)]`; `scope_range` / `scope_index_range` verskaf die halfopen interval vir daardie scope, en die boonste grens `u64::MAX` is `[0x05]`.
- `encode_memcmp` / `decode_memcmp`: TiKV se geheue-vergelykbare tekenreekse word in groepe van 8 grepe verwerk; aanvullende nulle word bygevoeg en die merker `0xFF - aantal aanvullingsgrepe` word geskryf.
