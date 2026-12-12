# anydb_tuple

De coderings-/decoderingslaag tussen PostgreSQL-waarden en de TiKV 9-opslagindeling: Row Format v2, vergelijkbare Datum, `VectorFloat32` en relatieve logische sleutels.

De lokale uitvoeringsengine, de TiKV-regelopslag en de Coprocessor-DAG delen deze laag, zodat schrijf- en leesoperaties byte voor byte consistent blijven. Sleutels zijn altijd relatieve logische sleutels; het `x{keyspace}`-prefix wordt uitsluitend door `kv/tikv` ingevoegd of verwijderd.

## Gebruik

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // Regewaarden gebruiken een compacte v2-lading; voor NULL-kolommen wordt alleen de kolom-ID geregistreerd.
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

  // Afstandscores worden conform TiKV met f32 opgeteld.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Vergelijkbare Datum: het tekenbit wordt omgedraaid; genormaliseerde floating-point NaN-waarden worden boven positief oneindig geplaatst.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## Interfaces

### Rijindeling v2

- `RowColumn`: de kolom-ID en de compacte lading van één kolom; `None` duidt op NULL.
- `encode_row`: voor kleine rijen `u8`/`u16_le`; schakelt automatisch over naar `u32_le` voor grote rijen als de kolom-ID groter is dan 255 of de lading groter dan 65535 bytes.
- `encode_row_with_checksum_stream`: genormaliseerde kolomwaarden worden in oplopende volgorde van kolom-ID naar een stroom-CRC32 geschreven, waaraan een staart van 5 of 9 bytes wordt toegevoegd; er worden geen tussenbuffers gealloceerd.
- `RowV2`: na het parsen wordt per kolom-ID een binaire zoektoepassing gebruikt; `get` en `is_null` deserialiseren geen andere kolommen; `verify_checksum_stream` berekent de checksum in een stroom opnieuw en vergelijkt deze met de staart.

### Vergelijkbare Datum

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: genereren respectievelijk een vergelijkbare sleutelcodering en een compacte waardecodering; `encode_key_li` codeert meerdere waarden aaneengesloten.
- De vergelijkbare sleutelcodering normaliseert eerst `-0.0` naar `+0.0`, daarna alle `NaN`-waarden (inclusief negatieve NaN) naar de positieve standaard-NaN, en draait tot slot het tekenbit om; daardoor is `NaN` groter dan positief oneindig en gelijk aan zichzelf. De waardecodering behoudt het teken van `-0.0` en de oorspronkelijke NaN-lading, zodat deze byte voor byte overeenkomt met TiKV.
- De lengte van `COMPACT_BYTES` gebruikt de getekende zig-zag-varint van TiKV, geen ongetekende varint.

### Vectoren

- `VectorFloat32` / `VectorFloat32Ref`: een `u32_le`-dimensie gevolgd door aaneengesloten `f32_le`-waarden; een lege vector is `[0, 0, 0, 0]`.
- Constructie en decodering weigeren `NaN` alsook positief en negatief oneindig.
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: opgeteld met `f32`, conform TiKV.
- `l2_norm`: opgeteld met `f64`, conform pgvector.
- `cosine_distance`: een nulvector geeft `NaN` terug.

### Logische sleutels

- `encode_i64` / `decode_i64`: big-endian geheel getal met het meest significante tekenbit omgedraaid.
- Regelsleutel: `b't' || encode_i64(table_id) || b"_r" || handle`.
- Indexsleutel: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || kolomwaarde || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, `tail_len | 125 | 1 | 127 | u16_be(lengte) | handle`; wanneer de lengte niet meer dan 9 bytes bedraagt, wordt dit door TiKV onjuist gelezen als de oude codering, waardoor te korte handles worden afgewezen.
- `encode_scope_datum`: `_scope_id` in Modus A wordt gecodeerd als `[0x04, u64_be(scope_id)]`; `scope_range` / `scope_index_range` geven het halfopen interval van de scope aan, waarbij de bovengrens `u64::MAX` wordt weergegeven als `[0x05]`.
- `encode_memcmp` / `decode_memcmp`: geheugenvergelijkbare tekenreeksen in TiKV, per groep van 8 bytes, aangevuld met nullen en gemarkeerd met `0xFF - aantal opvulbytes`.
