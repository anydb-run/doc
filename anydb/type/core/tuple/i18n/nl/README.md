# anydb_tuple

De coderings-/decoderingslaag tussen PostgreSQL-waarden en het TiKV 9-opslagformaat (rijformaat v2, Comparable Datum, `VectorFloat32` en relatieve logische sleutels).

Zowel de lokale uitvoeringsengine als de TiKV-rijopslag en de Coprocessor DAG delen deze laag, waardoor byte-niveauconsistentie bij schrijven en lezen wordt gegarandeerd. Sleutels zijn altijd relatieve logische sleutels; het `x{keyspace}`-prefix wordt uitsluitend door `kv/tikv` ingevoegd of verwijderd.

## Gebruik

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // Rijwaarden gebruiken een compacte v2-nutslading; voor NULL-kolommen wordt alleen de kolom-ID geregistreerd.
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

  // De afstandskern wordt als f32 opgeteld, in overeenstemming met TiKV.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Comparable Datum: het tekenbit wordt omgekeerd; drijvende-kommagetallen NaN worden genormaliseerd zodat ze boven positief oneindig worden gesorteerd.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## Interfaces

### Row Format v2

- `RowColumn`: de ID van een kolom en de compacte nutslading; `None` duidt op NULL.
- `encode_row`: voor kleine rijen worden `u8`/`u16_le` gebruikt; wanneer de kolom-ID groter is dan 255 of de nutslading meer dan 65535 bytes beslaat, wordt automatisch overgeschakeld naar het grote-rijformaat `u32_le`.
- `encode_row_with_checksum_stream`: schrijft de genormaliseerde kolomwaarden in oplopende volgorde van kolom-ID naar een stroom-CRC32, voegt een staart van 5 of 9 bytes toe en gebruikt gedurende het hele proces geen tussenbuffer.
- `RowV2`: na het parsen wordt een binaire zoekopdracht uitgevoerd op basis van kolom-ID; `get` en `is_null` deserialiseren geen andere kolommen. `verify_checksum_stream` berekent de controlesom opnieuw in stroommodus en vergelijkt deze met de controlesom in de staart.

### Comparable Datum

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: genereren respectievelijk een vergelijkbare sleutelcodering en een compacte waarder codering; `encode_key_li` kan meerdere waarden achter elkaar coderen.
- Vergelijkbare sleutelcoderingen normaliseren eerst `-0.0` naar `+0.0`, normaliseren vervolgens alle `NaN` (inclusief negatieve NaN) naar de gespecificeerde positieve `NaN` en keren ten slotte het tekenbit om; daardoor is `NaN` groter dan positief oneindig en gelijk aan zichzelf. Waardecoderingen behouden het teken van `-0.0` en de oorspronkelijke NaN-nutslading, zodat byte-voor-byte consistentie met TiKV wordt gegarandeerd.
- De lengte in `COMPACT_BYTES` gebruikt de getekende zig-zag-variabele integers van TiKV, geen ongetekende variabele integers.

### Vectoren

- `VectorFloat32` / `VectorFloat32Ref`: bestaat uit een `u32_le`-dimensie gevolgd door opeenvolgende `f32_le`-waarden; een lege vector is `[0, 0, 0, 0]`.
- `NaN` en positief/negatief oneindig worden bij constructie en decodering strikt geweigerd.
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: in overeenstemming met TiKV, met optelling via `f32`.
- `l2_norm`: in overeenstemming met pgvector, met optelling via `f64`.
- `cosine_distance`: geeft `NaN` terug voor een nulvector.

### Logische sleutels

- `encode_i64` / `decode_i64`: big-endian gehele getallen, waarbij het meest significante tekenbit is omgekeerd.
- Rij-sleutel: `b't' || encode_i64(table_id) || b"_r" || handle`.
- Indexsleutel: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || column_values || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, gecodeerd als `tail_len | 125 | 1 | 127 | u16_be(length) | handle`; wanneer de lengte 9 bytes of korter is, kan TiKV dit onterecht interpreteren als een oudere codering, dus te korte handles worden geweigerd.
- `encode_memcmp` / `decode_memcmp`: TiKV-vergelijkbare strings in het geheugen worden in blokken van 8 bytes verwerkt; onvoldoende bytes worden met nullen opgevuld, gevolgd door het teken `0xFF - pad_bytes`.
