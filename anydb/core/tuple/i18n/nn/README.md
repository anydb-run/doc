# anydb_tuple

Kodings- og dekodingslaget mellom PostgreSQL-verdiar og TiKV-lagingsformatet: Radformat v2, komparabel Datum, `VectorFloat32` og relative logiske nøklar.

Den lokale køyremotoren, TiKV-radlagringa og Coprocessor DAG deler alle dette laget, noko som garanterer byte-for-byte-konsistens mellom skriving og lesing. Nøklar er alltid relative logiske nøklar; prefikset `x{keyspace}` blir berre sett inn eller fjerna av `kv/tikv`.

## Bruk

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // Radverdiar brukar kompakte v2-lastar; NULL-kolonner lagrar berre kolonne-ID-en.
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

  // Avstandskjernar akkulerer i f32, slik som i TiKV.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Komparabel Datum: forteiknsbiten blir snudd; flyttals-NaN blir normalisert til å sortere over positiv uendelegheit.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## Grensesnitt

### Radformat v2

- `RowColumn`: kolonne-ID-en og den kompakte lasten; `None` tyder NULL.
- `encode_row`: små rader brukar `u8`/`u16_le`; når ein kolonne-ID overstig 255 eller ein last overstig 65535 byte, bytts det automatisk over til stor-rad-formatet `u32_le`.
- `encode_row_with_checksum_stream`: skriv normaliserte kolonneverdiar i stigande kolonne-ID-rekkjefølgje inn i ein strøymande CRC32, legg til ein trailer på 5 eller 9 byte og bruker ingen mellombelse buffer undervegs.
- `RowV2`: etter parsing utfører han binærsøking etter kolonne-ID; `get` og `is_null` deserialiserer ikkje andre kolonnar. `verify_checksum_stream` reknar ut kontrollsummen på nytt på ein strøymande måte og samanliknar han med traileren.

### Komparabel Datum

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: genererer høvesvis komparabel nøkkelkoding og kompakt verdikoding; `encode_key_li` kodar fleire verdiar etter kvarandre.
- Sammenliknbar nøkkelkoding normaliserer først `-0.0` til `+0.0`, normaliserer deretter alle `NaN`-verdiar (inkludert negativ NaN) til den kanoniske positive `NaN`, og snur til slutt forteiknsbiten; dermed blir `NaN` samanlikna som større enn positiv uendeleg og lik seg sjølv. Verdikoding bevarer forteiknet til `-0.0` og den opphavlege NaN-payloaden, og sikrar byte-for-byte-konsistens med TiKV.
- Lengda i `COMPACT_BYTES` bruker TiKV sin signerte zig-zag-varint, ikkje ei ikkje-signert varint.

### Vektorar

- `VectorFloat32` / `VectorFloat32Ref`: `u32_le`-dimensjon følgd av samanhengande `f32_le`-verdiar; ein tom vektor er `[0, 0, 0, 0]`.
- Konstruksjon og dekoding avviser strengt `NaN` og positiv/negativ uendeleg.
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: akkumulerer i `f32`, slik som i TiKV.
- `l2_norm`: akkumulerer i `f64`, slik som i pgvector.
- `cosine_distance`: returnerer `NaN` for nullvektorar.

### Logiske nøklar

- `encode_i64` / `decode_i64`: big-endian-heiltal der den mest signifikante forteiknsbiten er snudd.
- Radnøkkel: `b't' || encode_i64(table_id) || b"_r" || handle`.
- Indeksnøkkel: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || column_values || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, kodet som `tail_len | 125 | 1 | 127 | u16_be(length) | handle`; når lengda er 9 byte eller færre, kan TiKV mislese det som den eldre kodinga, så altfor korte handles blir avviste.
- `encode_scope_datum`: i modus A blir `_scope_id` kodet som `[0x04, u64_be(scope_id)]`; `scope_range` / `scope_index_range` gjev det halvopne intervallet for det omfanget, med `u64::MAX` som øvre grense kodet som `[0x05]`.
- `encode_memcmp` / `decode_memcmp`: TiKV-samanliknbare strengar i minnet, grupperte i blokkar på 8 byte, nullpadde og følgde av ein `0xFF - pad_bytes`-markør.
