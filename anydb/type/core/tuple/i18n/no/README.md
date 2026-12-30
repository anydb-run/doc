# anydb_tuple

Et kode-/avkodingslag mellom PostgreSQL-verdier og TiKV 9s lagringsformat (radformat v2, Comparable Datum, `VectorFloat32` og relative logiske nøkler).

Den lokale kjøremotoren, TiKV-radlagringen og Coprocessor DAG deler alle dette laget, og sikrer dermed konsistens på bytenivå ved både skriving og lesing. Nøklene er alltid relative logiske nøkler; prefikset `x{keyspace}` settes inn eller fjernes kun av `kv/tikv`.

## Bruk

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // Radverdier bruker kompakt v2-nyttelast; NULL-kolonner registrerer kun kolonne-ID.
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

  // Avstandskjernen akkumulerer i f32, i tråd med TiKV.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Comparable Datum: fortegnsbiten inverteres; flyttalls-NaN normaliseres til å sorteres over positiv uendelig.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## Grensesnitt

### Radformat v2

- `RowColumn`: Kolonnens ID og kompakte nyttelast; `None` betyr NULL.
- `encode_row`: Små rader bruker `u8`/`u16_le`; når kolonne-ID overstiger 255 eller nyttelasten overstiger 65535 byte, byttes det automatisk til stort radformat `u32_le`.
- `encode_row_with_checksum_stream`: Skriver de normaliserte kolonneverdiene i stigende kolonne-ID-rekkefølge til en strømmende CRC32, legger til en hale på 5 eller 9 byte, og allokerer aldri mellomliggende buffere underveis.
- `RowV2`: Etter parsing utføres binærsøk etter kolonne-ID; `get` og `is_null` deserialiserer ikke andre kolonner. `verify_checksum_stream` beregner kontrollsummen på nytt i strømmingsmodus og sammenligner den med kontrollsummen i halen.

### Comparable Datum

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: Genererer henholdsvis komparabel nøkkelkoding og kompakt verdikoding; `encode_key_li` kan kode flere verdier fortløpende.
- Komparabel nøkkelkoding normaliserer først `-0.0` til `+0.0`, deretter normaliseres alle `NaN` (inkludert negativ NaN) til en kanonisk positiv `NaN`, og til slutt inverteres fortegnsbiten; dermed er `NaN` større enn positiv uendelig og lik seg selv. Verdikoding bevarer derimot fortegnet til `-0.0` og den opprinnelige NaN-nyttelasten, slik at den er byte for byte identisk med TiKV.
- Lengden i `COMPACT_BYTES` bruker TiKVs fortegnsbeheftede zig-zag-variable heltall, ikke fortegnsløse variable heltall.

### Vektorer

- `VectorFloat32` / `VectorFloat32Ref`: Består av en `u32_le`-dimensjon etterfulgt av sammenhengende `f32_le`-verdier; en tom vektor er `[0, 0, 0, 0]`.
- `NaN` samt positiv og negativ uendelig avvises strengt ved både konstruksjon og avkoding.
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: I tråd med TiKV, med akkumulering i `f32`.
- `l2_norm`: I tråd med pgvector, med akkumulering i `f64`.
- `cosine_distance`: Returnerer `NaN` for nullvektorer.

### Logiske nøkler

- `encode_i64` / `decode_i64`: Store-endian-heltall, der den mest signifikante fortegnsbiten inverteres.
- Radnøkkel: `b't' || encode_i64(table_id) || b"_r" || handle`.
- Indeksnøkkel: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || column_values || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, kodet som `tail_len | 125 | 1 | 127 | u16_be(length) | handle`; når lengden er 9 byte eller mindre, kan TiKV feiltolke den som gammel koding, og for korte håndtak avvises derfor.
- `encode_memcmp` / `decode_memcmp`: TiKV-minnesammenlignbare strenger, delt inn i blokker på 8 byte, der resten fylles ut med nuller, etterfulgt av merket `0xFF - pad_bytes`.
