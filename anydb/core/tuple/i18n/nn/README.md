# anydb_tuple

Kodings-/avkodingslaget mellom PostgreSQL-verdiar og TiKV 9-lagsformatet (radformat v2, Comparable Datum, `VectorFloat32` og relative logiske nøklar).

Den lokale køyringsmotoren, TiKV-radlagringa og Coprocessor DAG deler alle dette laget, noko som sikrar byte-nivå konsistens mellom skriving og lesing. Nøklane er alltid relative logiske nøklar; prefikset `x{keyspace}` blir berre sett inn eller fjerna av `kv/tikv`.

## Bruk

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // Radverdiane brukar ein kompakt v2-last; NULL-kolonner registrerer berre kolonne-ID-en.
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

  // Avstandskjernene brukar f32-akkumulering, i samsvar med TiKV.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Comparable Datum: forteiknsbiten blir invertert; flyttals-NaN blir normalisert til å sorterast over positiv uendeleg.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## Grensesnitt

### Radformat v2

- `RowColumn`: kolonne-ID-en og den kompakte lasta; `None` tyder NULL.
- `encode_row`: små rader brukar `u8`/`u16_le`; når kolonne-ID-en overstig 255 eller lasta overstig 65535 byte, blir det automatisk bytt til storraddformatet `u32_le`.
- `encode_row_with_checksum_stream`: skriv normaliserte kolonneverdiar i stigande kolonne-ID-rekkjefølgje til ein strøymd CRC32, legg til ein hale på anten 5 eller 9 byte og unngår heile tida å allokere mellombelse bufrer.
- `RowV2`: etter parsing blir det utført binærsøking etter kolonne-ID; `get` og `is_null` deserialiserer ikkje andre kolonner. `verify_checksum_stream` reknar ut kontrollsummen på nytt i strøymd form og samanliknar han med kontrollsummen i halen.

### Comparable Datum

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: genererer høvesvis komparabel nøkkelkoding og kompakt verdikoding; `encode_key_li` kan kode fleire verdiar etter kvarandre.
- Komparabel nøkkelkoding normaliserer først `-0.0` til `+0.0`, normaliserer deretter alle `NaN`-verdiar (inkludert negativ NaN) til standardisert positiv `NaN` og inverterar til slutt forteiknsbiten; dermed er `NaN` større enn positiv uendeleg og lik seg sjølv. Verdikodinga bevarar derimot forteiknet til `-0.0` og den opphavlege NaN-lasten for å sikre byte-for-byte-konsistens med TiKV.
- Lengdene i `COMPACT_BYTES` brukar TiKVs forteikna zig-zag-varlengd heiltal, snarare enn forteiknslause varlengd heiltal.

### Vektorar

- `VectorFloat32` / `VectorFloat32Ref`: består av ein `u32_le`-dimensjon etterfølgd av kontinuerlege `f32_le`-verdiar; ein tom vektor er `[0, 0, 0, 0]`.
- `NaN` og positiv/negativ uendeleg blir strengt avviste ved både konstruksjon og avkoding.
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: er i samsvar med TiKV og brukar `f32`-akkumulering.
- `l2_norm`: er i samsvar med pgvector og brukar `f64`-akkumulering.
- `cosine_distance`: returnerer `NaN` for nullvektorar.

### Logiske nøklar

- `encode_i64` / `decode_i64`: big-endian heiltal der den mest signifikante forteiknsbiten er invertert.
- Radnøkkel: `b't' || encode_i64(table_id) || b"_r" || handle`.
- Indeksnøkkel: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || column_values || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, kodet som `tail_len | 125 | 1 | 127 | u16_be(length) | handle`; når lengda er 9 byte eller kortare, kan TiKV feilaktig tolke han som eit gammalt kodingsformat, og for korte handteringar blir difor avviste.
- `encode_memcmp` / `decode_memcmp`: TiKV-samanliknbare minnestrengar blir delte inn i blokker på 8 byte, utfylte med nullar dersom dei er kortare, og etterfølgde av merket `0xFF - pad_bytes`.
