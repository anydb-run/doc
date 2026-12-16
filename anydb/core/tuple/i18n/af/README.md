# anydb_tuple

Die kodeer-/dekodeerlaag tussen PostgreSQL-waardes en TiKV 9 se stoorformaat: Ryformaat v2, vergelykbare Datum, `VectorFloat32` en relatiewe logiese sleutels.

Die plaaslike uitvoeringsenjin, TiKV-ryberging en Coprocessor DAG deel almal hierdie laag, wat byte-vir-byte-konsekwentheid tussen skrywings en leesbeurte waarborg. Sleutels is altyd relatiewe logiese sleutels; die `x{keyspace}`-voorsel word slegs deur `kv/tikv` ingevoeg of verwyder.

## Gebruik

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // Rywaardes gebruik kompakte v2-laaie; NULL-kolomme rekord slegs die kolom-ID.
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

  // Afstandkerne word in f32 opgehoop, soos in TiKV.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Vergelykbare Datum: die tekenbit word omgekeer; dryfpunt-NaN word genormaliseer om bo positiewe oneindig te sorteer.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## Koppelvlakke

### Ryformaat v2

- `RowColumn`: ’n kolom se ID en kompakte lading; `None` dui NULL aan.
- `encode_row`: klein rye gebruik `u8`/`u16_le`; wanneer ’n kolom-ID 255 oorskry of ’n lading 65535 grepe oorskry, skakel dit outomaties oor na groot-ry-`u32_le`.
- `encode_row_with_checksum_stream`: skryf genormaliseerde kolomwaardes in stygende kolom-ID-volgorde na ’n stromende CRC32, voeg ’n 5-byte- of 9-byte-afwerking by en allokeer deurgaans geen tussentydse buffer nie.
- `RowV2`: na ontleding voer dit ’n binêre soektog volgens kolom-ID uit; `get` en `is_null` ontsleutel nie ander kolomme nie. `verify_checksum_stream` bereken die kontrolesom op ’n stromende wyse en vergelyk dit met die afwerking.

### Vergelykbare Datum

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: genereer onderskeidelik vergelykbare sleutelkodeering en kompakte waardekodeering; `encode_key_li` kodeer verskeie waardes agtereenvolgens.
- Vergelykbare sleutelkodeering normaliseer eers `-0.0` na `+0.0`, normaliseer dan alle `NaN` (insluitend negatiewe NaN) na die kanonieke positiewe `NaN`, en draai uiteindelik die tekenbit om; dus is `NaN` groter as positiewe oneindigheid en gelyk aan homself. Waardekodeering behou die teken van `-0.0` en die oorspronklike NaN-laaigewig, wat byt-vir-byt-konsekwentheid met TiKV verseker.
- Die lengte in `COMPACT_BYTES` gebruik TiKV se getekende zig-zag-varint, nie 'n ongetekende varint nie.

### Vektore

- `VectorFloat32` / `VectorFloat32Ref`: `u32_le`-dimensie gevolg deur aaneenlopende `f32_le`-waardes; 'n leë vektor is `[0, 0, 0, 0]`.
- Konstruksie en dekodering verwerp `NaN` en positiewe/negatiewe oneindigheid streng.
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: akkumuleer in `f32`, soos in TiKV.
- `l2_norm`: akkumuleer in `f64`, soos in pgvector.
- `cosine_distance`: gee `NaN` vir nolvektore terug.

### Logiese sleutels

- `encode_i64` / `decode_i64`: groot-einde-hele getalle waarvan die mees betekenisvolle tekenbit omgekeer is.
- Rysleutel: `b't' || encode_i64(table_id) || b"_r" || handle`.
- Indeksleutel: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || column_values || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, gekodeer as `tail_len | 125 | 1 | 127 | u16_be(length) | handle`; wanneer die lengte 9 byte of minder is, kan TiKV dit verkeerd as die ou kodeering lees, dus word buitensporig kort handvatsels verwerp.
- `encode_scope_datum`: in Modus A word `_scope_id` gekodeer as `[0x04, u64_be(scope_id)]`; `scope_range` / `scope_index_range` lewer die halfopen interval vir daardie omvang, met 'n boonste grens van `u64::MAX` gekodeer as `[0x05]`.
- `encode_memcmp` / `decode_memcmp`: TiKV se in-geheue vergelykbare stringe, gegroepeer in blokke van 8 byte, met nulopvulling, gevolg deur 'n `0xFF - pad_bytes`-merker.
