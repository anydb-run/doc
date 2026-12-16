# anydb_tuple

Koding-/avkodingslaget mellom PostgreSQL-verdier og TiKV 9-lagringsformatet: Radformat v2, komparabel Datum, `VectorFloat32` og relative logiske nøkler.

Den lokale kjøremotoren, TiKV-radlagring og Coprocessor DAG deler alle dette laget, noe som garanterer byte-for-byte-konsistens mellom skriving og lesing. Nøkler er alltid relative logiske nøkler; prefikset `x{keyspace}` settes inn eller fjernes bare av `kv/tikv`.

## Bruk

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // Radverdier bruker kompakte v2-lastebærere; NULL-kolonner registrerer bare kolonne-ID-en.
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

  // Avstandskjerner akkumuleres i f32, som i TiKV.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Komparabel Datum: fortegnbiten vris; flyttall-NaN normaliseres til å sorteres over positiv uendelig.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## Grensesnitt

### Radformat v2

- `RowColumn`: en kolonnes ID og kompakte lastebærer; `None` betegner NULL.
- `encode_row`: små rader bruker `u8`/`u16_le`; når en kolonne-ID overstiger 255 eller en lastebærer overstiger 65535 byte, byttes det automatisk til stor-rad-formatet `u32_le`.
- `encode_row_with_checksum_stream`: skriver normaliserte kolonneverdier i stigende kolonne-ID-orden til en strømmende CRC32, legger til en trailer på 5 eller 9 byte og allokerer ingen mellombuffer underveis.
- `RowV2`: etter parsing utfører den binærsøk etter kolonne-ID; `get` og `is_null` deserialiserer ikke andre kolonner. `verify_checksum_stream` beregner kontrollsummen på nytt i strømmeform og sammenligner den med traileren.

### Komparabel Datum

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: genererer henholdsvis komparabel nøkkelkoding og kompakt verdikoding; `encode_key_li` koder flere verdier etter hverandre.
- Sammenlignbar nøkkelkoding normaliserer først `-0.0` til `+0.0`, deretter normaliseres alle `NaN`-verdier (inkludert negativ NaN) til den kanoniske positive `NaN`, og til slutt vris fortegnbiten; dermed er `NaN` større enn positiv uendelig og lik seg selv. Verdikoding bevarer fortegnet til `-0.0` og den opprinnelige NaN-dataen, noe som sikrer byte-for-byte-konsistens med TiKV.
- Lengden i `COMPACT_BYTES` bruker TiKV's signerte zig-zag-varint, ikke en usignert varint.

### Vektorer

- `VectorFloat32` / `VectorFloat32Ref`: `u32_le`-dimensjon etterfulgt av sammenhengende `f32_le`-verdier; en tom vektor er `[0, 0, 0, 0]`.
- Konstruksjon og avkoding avviser strengt `NaN` og positiv/negativ uendelig.
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: akkumuleres i `f32`, som i TiKV.
- `l2_norm`: akkumuleres i `f64`, som i pgvector.
- `cosine_distance`: returnerer `NaN` for nullvektorer.

### Logiske nøkler

- `encode_i64` / `decode_i64`: big-endian-heltall der den mest signifikante fortegnbiten er vrist.
- Radnøkkel: `b't' || encode_i64(table_id) || b"_r" || handle`.
- Indeksnøkkel: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || column_values || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, kodet som `tail_len | 125 | 1 | 127 | u16_be(length) | handle`; når lengden er 9 byte eller færre, kan TiKV feilaktig lese den som den eldre kodingen, så altfor korte håndtak avvises.
- `encode_scope_datum`: i modus A kodes `_scope_id` som `[0x04, u64_be(scope_id)]`; `scope_range` / `scope_index_range` gir det halvåpne intervallet for det omfanget, med en øvre grense på `u64::MAX` kodet som `[0x05]`.
- `encode_memcmp` / `decode_memcmp`: TiKV's sammenlignbare strenger i minnet, gruppert i blokker på 8 byte, nullpadet og etterfulgt av en `0xFF - pad_bytes`-markør.
