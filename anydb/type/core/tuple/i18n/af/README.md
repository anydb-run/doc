# anydb_tuple

Die kodeer-/ontkodeerlaag tussen PostgreSQL-waardes en die TiKV 9-stoorformate (reëlvormaat v2, Comparable Datum, `VectorFloat32` en relatiewe logiese sleutels).

Die plaaslike uitvoeringsenjin, TiKV-reëlstooring en die Coprocessor DAG deel almal hierdie laag, wat bytvlak-konsekwentheid tussen skryf- en leesoperasies verseker. Sleutels is altyd relatiewe logiese sleutels; die `x{keyspace}`-voorsel word slegs deur `kv/tikv` ingevoeg of verwyder.

## Gebruik

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // Reëlwaardes gebruik ’n kompakte v2-laaigewig; NULL-kolomme registreer slegs die kolom-ID.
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

  // Afstandekerne word met f32 opgetel, ooreenstemmend met TiKV.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Comparable Datum: die tekenbit word omgekeer; dryfpunt-NaN's word genormaliseer sodat hulle bo positiewe oneindig geplaas word.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## Koppelvlakke

### Ryformaat v2

- `RowColumn`: die kolom-ID en die kompakte laaigewig; `None` dui NULL aan.
- `encode_row`: klein reëls gebruik `u8`/`u16_le`; wanneer die kolom-ID 255 oorskry of die laaigewig meer as 65535 grepe beslaan, skakel dit outomaties oor na die grootreëlformaat `u32_le`.
- `encode_row_with_checksum_stream`: skryf die genormaliseerde kolomwaardes in stygende volgorde van kolom-ID na ’n stromende CRC32, voeg ’n stert van 5 of 9 grepe by, en gebruik gedurende die hele proses geen tussentydse buffervoorraad nie.
- `RowV2`: ná ontleding word binêre soektogte volgens kolom-ID uitgevoer; `get` en `is_null` ontserialiseer nie ander kolomme nie. `verify_checksum_stream` bereken die kontrolesom stromend weer en vergelyk dit met die stertkontrolesom.

### Comparable Datum

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: genereer onderskeidelik vergelykbare sleutelkodeerders en kompakte waardekodeerders; `encode_key_li` kan verskeie waardes aaneenhangend kodeer.
- Vergelykbare sleutelkodeerders normaliseer eers `-0.0` na `+0.0`, normaliseer daarna alle `NaN`-waardes (insluitend negatiewe NaN) na die gestandaardiseerde positiewe `NaN`, en keer laastens die tekenbit om; gevolglik is `NaN` groter as positiewe oneindig en gelyk aan homself. Waardekodeerders behou daarenteen die teken van `-0.0` en die oorspronklike NaN-laaigewig om byt-vir-byt-konsekwentheid met TiKV te verseker.
- Die lengtes in `COMPACT_BYTES` gebruik TiKV se getekende zigzag-variabele-heelgetalle, nie ongetekende variabele-heelgetalle nie.

### Vektore

- `VectorFloat32` / `VectorFloat32Ref`: bestaan uit ’n `u32_le`-dimensie gevolg deur aaneenhangende `f32_le`-waardes; ’n leë vektor is `[0, 0, 0, 0]`.
- `NaN`-waardes en positiewe/negatiewe oneindig word streng verwerp tydens konstruksie en ontkodering.
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: stem ooreen met TiKV en gebruik `f32`-akkumulasie.
- `l2_norm`: stem ooreen met pgvector en gebruik `f64`-akkumulasie.
- `cosine_distance`: gee `NaN` terug vir ’n nulvektor.

### Logiese sleutels

- `encode_i64` / `decode_i64`: groot-einde-heelgetalle waarvan die mees signifikante tekenbit omgekeer is.
- Rysleutel: `b't' || encode_i64(table_id) || b"_r" || handle`.
- Indekssleutel: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || column_values || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, gekodeer as `tail_len | 125 | 1 | 127 | u16_be(length) | handle`; wanneer die lengte 9 grepe of minder is, kan TiKV dit moontlik as ’n ouer kodeerder misverstaan, en daarom word hanterings wat te kort is, verwerp.
- `encode_memcmp` / `decode_memcmp`: TiKV se geheue-vergliekbare stringe word in blokke van 8 grepe verdeel; onvolledige blokke word met nullen opgevul, gevolg deur die merker `0xFF - pad_bytes`.
