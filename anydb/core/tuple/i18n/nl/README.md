# anydb_tuple

De coderings-/decoderingslaag tussen PostgreSQL-waarden en het TiKV 9-opslagformaat: Row Format v2, vergelijkbare Datum, `VectorFloat32` en relatieve logische sleutels.

De lokale uitvoeringsengine, TiKV-regelopslag en Coprocessor DAG delen allemaal deze laag, wat byte-voor-byte-consistentie tussen schrijf- en leesoperaties garandeert. Sleutels zijn altijd relatieve logische sleutels; het `x{keyspace}`-prefix wordt alleen ingevoegd of verwijderd door `kv/tikv`.

## Gebruik

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // Regelwaarden gebruiken compacte v2-payloads; NULL-kolommen registreren alleen de kolom-ID.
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

  // Afstands-kernels worden opgeteld in f32, zoals in TiKV.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Vergelijkbare Datum: het tekenbit wordt omgedraaid; floating-point NaN wordt genormaliseerd zodat het boven positieve oneindigheid wordt gesorteerd.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## Interfaces

### Row Format v2

- `RowColumn`: de ID van een kolom en een compacte payload; `None` duidt op NULL.
- `encode_row`: kleine regels gebruiken `u8`/`u16_le`; wanneer een kolom-ID groter is dan 255 of een payload groter is dan 65535 bytes, schakelt het automatisch over naar `u32_le` voor grote regels.
- `encode_row_with_checksum_stream`: schrijft genormaliseerde kolomwaarden in oplopende kolom-ID-volgorde naar een streaming CRC32, voegt een trailer van 5 of 9 bytes toe en gebruikt gedurende het hele proces geen tussenbuffer.
- `RowV2`: voert na het parsen een binaire zoekopdracht uit op basis van kolom-ID; `get` en `is_null` deserialiseren geen andere kolommen. `verify_checksum_stream` berekent de checksum opnieuw op een streaming manier en vergelijkt deze met de trailer.

### Vergelijkbare Datum

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: genereren respectievelijk een vergelijkbare sleutelcodering en een compacte waardecodering; `encode_key_li` codeert meerdere waarden achter elkaar.
- De codering van vergelijkbare sleutels normaliseert eerst `-0.0` naar `+0.0`, normaliseert vervolgens alle `NaN` (inclusief negatieve NaN) naar de canonieke positieve `NaN` en keert ten slotte het tekenbit om; hierdoor is `NaN` groter dan positieve oneindigheid en gelijk aan zichzelf. Waarcodering behoudt het teken van `-0.0` en de oorspronkelijke NaN-nutslading, wat byte-voor-byte consistentie met TiKV garandeert.
- De lengte in `COMPACT_BYTES` gebruikt TiKV's getekende zig-zag varint, geen ongetekende varint.

### Vectoren

- `VectorFloat32` / `VectorFloat32Ref`: `u32_le`-dimensie gevolgd door aaneengesloten `f32_le`-waarden; een lege vector is `[0, 0, 0, 0]`.
- Constructie en decodering wijzen `NaN` en positieve/negatieve oneindigheid strikt af.
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: accumuleren in `f32`, zoals in TiKV.
- `l2_norm`: accumuleert in `f64`, zoals in pgvector.
- `cosine_distance`: geeft `NaN` terug voor nulvectoren.

### Logische sleutels

- `encode_i64` / `decode_i64`: big-endian gehele getallen waarbij het meest significante tekenbit is omgekeerd.
- Rij-sleutel: `b't' || encode_i64(table_id) || b"_r" || handle`.
- Indexsleutel: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || column_values || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, gecodeerd als `tail_len | 125 | 1 | 127 | u16_be(length) | handle`; wanneer de lengte 9 bytes of minder is, kan TiKV dit verkeerd lezen als de verouderde codering, dus overmatig korte handles worden afgewezen.
- `encode_scope_datum`: in Modus A wordt `_scope_id` gecodeerd als `[0x04, u64_be(scope_id)]`; `scope_range` / `scope_index_range` levert het halfopen interval voor die scope op, met een bovengrens van `u64::MAX` gecodeerd als `[0x05]`.
- `encode_memcmp` / `decode_memcmp`: TiKV's vergelijkbare in-geheugen-strings, gegroepeerd in blokken van 8 bytes, met nul-padding en gevolgd door een `0xFF - pad_bytes`-marker.
