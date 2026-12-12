# anydb_tuple

Kodings- og dekodingslag mellom PostgreSQL-verdier og TiKV 9-lagringsformatet: Row Format v2, komparerbare Datum, `VectorFloat32` og relative logiske nøkler.

Den lokale kjøremotoren, TiKV-radlagring og Coprocessor DAG deler dette laget for å sikre byte-for-byte identisk adferd ved skriving og lesing. Alle nøkler er relative logiske nøkler; prefikset `x{keyspace}` injiseres eller fjernes utelukkende av `kv/tikv`.

## Bruk

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // Radverdier bruker en kompakt v2-last; NULL-kolonner registrerer bare kolonne-ID.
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

  // Avstandsutregninger summeres med f32 i henhold til TiKV.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Komparbare Datum: fortegnsbiten vris, og flyttall-NaN normaliseres slik at de rangeres over positivt uendelig.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## Grensesnitt

### Radformat v2

- `RowColumn`: Kolonne-ID og kompakt last for én kolonne; `None` betyr NULL.
- `encode_row`: Små rader bruker `u8`/`u16_le`; når kolonne-ID overstiger 255 eller lasten overstiger 65535 byte, byttes det automatisk til store rader med `u32_le`.
- `encode_row_with_checksum_stream`: Skriver normaliserte kolonneverdier i stigende kolonne-ID-orden til en strømbasert CRC32, legger til en hale på 5 eller 9 byte og allokere ingen mellombuffer hele veien.
- `RowV2`: Etter parsing utføres binærsøk etter kolonne-ID; `get` og `is_null` deserialiserer ikke andre kolonner. `verify_checksum_stream` beregner kontrollsummen på nytt i strømform og sammenligner den med halen.

### Komparbare Datum

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: Genererer henholdsvis komparerbar nøkkelkoding og kompakt verdikoding; `encode_key_li` koder flere verdier sammenhengende.
- Koding av komparbare nøkler normaliserer først `-0.0` til `+0.0`, deretter normaliseres alle `NaN`-verdier (inkludert negativ NaN) til standard positiv `NaN`, og til slutt vris fortegnsbiten. Dermed er `NaN` større enn positivt uendelig og lik seg selv. Verdikodingen bevarer fortegnet til `-0.0` og den opprinnelige NaN-lasten, slik at den er byte-for-byte identisk med TiKV.
- Lengden til `COMPACT_BYTES` bruker TiKVs tegnede zig-zag-varint, ikke en umerket varint.

### Vektorer

- `VectorFloat32` / `VectorFloat32Ref`: `u32_le`-dimensjon fulgt av sammenhengende `f32_le`-verdier; en tom vektor er `[0, 0, 0, 0]`.
- Konstruksjon og dekoding avviser uttrykkelig `NaN` og positivt/negativt uendelig.
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: Summeres med `f32` i henhold til TiKV.
- `l2_norm`: Summeres med `f64` i henhold til pgvector.
- `cosine_distance`: Returnerer `NaN` for nullvektorer.

### Logiske nøkler

- `encode_i64` / `decode_i64`: Storstilt heltall der den øverste fortegnsbiten vris.
- Radnøkkel: `b't' || encode_i64(table_id) || b"_r" || handle`.
- Indeksnøkkel: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || kolonneverdi || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, `tail_len | 125 | 1 | 127 | u16_be(lengde) | handle`; når lengden ikke overstiger 9 byte, kan TiKV feilaktig tolke den som den gamle kodingen, og derfor avvises for korte handles.
- `encode_scope_datum`: I modus A kodes `_scope_id` som `[0x04, u64_be(scope_id)]`; `scope_range` / `scope_index_range` angir det halvåpne intervallet for dette scopeet, og øvre grense for `u64::MAX` er `[0x05]`.
- `encode_memcmp` / `decode_memcmp`: TiKV-sammenlignbare strenger i minnet, delt inn i grupper på 8 byte, fylles med nuller og merkes med `0xFF - antall utfyllingsbyte`.
