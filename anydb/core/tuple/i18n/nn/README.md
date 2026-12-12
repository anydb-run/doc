# anydb_tuple

Koding-/dekodingslaget mellom PostgreSQL-verdiar og TiKV 9-lagringsformatet: Row Format v2, komparerbare Datum, `VectorFloat32` og relative logiske nøklar.

Den lokale køyremotoren, TiKV-radlagringa og Coprocessor DAG deler dette laget, noko som sikrar at skriving og lesing er byte-for-byte identiske. Nøklane er alltid relative logiske nøklar, og prefikset `x{keyspace}` blir berre sett inn eller fjerna av `kv/tikv`.

## Bruk

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // Radverdiar brukar kompakt v2-last; NULL-kolonner registrerer berre kolonne-ID.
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

  // Avstandskjernen blir akkumulert med f32 i samsvar med TiKV.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Komparerbare Datum: forteiknsbiten blir snudd, og flyttals-NaN-ar blir normaliserte slik at dei blir plasserte over positiv uendeleg.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## Grensesnitt

### Radformat v2

- `RowColumn`: kolonne-ID og kompakt last for ein kolonne; `None` betyr NULL.
- `encode_row`: små rader brukar `u8`/`u16_le`; når kolonne-ID overstig 255 eller lasta overstig 65535 byte, blir det automatisk bytt til store rader med `u32_le`.
- `encode_row_with_checksum_stream`: normaliserte kolonneverdiar blir skrivne i stigande kolonne-ID-rekkjefølgje til strøymande CRC32, med eit halefelt på 5 eller 9 byte; inga mellombuffering blir allokerast.
- `RowV2`: etter parsing brukar ein binærsøking etter kolonne-ID; verken `get` eller `is_null` deserialiserer andre kolonner; `verify_checksum_stream` reknar kontrollsummen på nytt strøymande og samanliknar med halefeltet.

### Komparerbare Datum

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: genererer høvesvis komparerbare nøkkelkodar og kompakte verdikodar; `encode_key_li` kodar fleire verdiar i ein kontinuerleg røyleg.
- Ved koding av komparerbare nøklar blir `-0.0` først normalisert til `+0.0`, deretter blir alle `NaN`-verdiar (inkludert negative NaN) normaliserte til standard positiv `NaN`, og til slutt blir forteiknsbiten snudd. Difor er `NaN` større enn positiv uendeleg og lik seg sjølv. Verdikodinga bevarer forteiknet til `-0.0` og den opphavlege NaN-lasten, noko som er byte-for-byte identisk med TiKV.
- Lengda til `COMPACT_BYTES` brukar den forteikna TiKV-zig-zag-varinten, ikkje den uforteikna varinten.

### Vektorar

- `VectorFloat32` / `VectorFloat32Ref`: `u32_le`-dimensjon pluss kontinuerlege `f32_le`-verdiar; ein tom vektor er `[0, 0, 0, 0]`.
- Konstruksjon og dekoding avvísar strengt `NaN` og positiv/negativ uendeleg.
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: blir akkumulert med `f32` i samsvar med TiKV.
- `l2_norm`: blir akkumulert med `f64` i samsvar med pgvector.
- `cosine_distance`: returnerer `NaN` for nullvektorar.

### Logiske nøklar

- `encode_i64` / `decode_i64`: big-endian-heltal med det høgste forteiknsbiten snudd.
- Radnøkkel: `b't' || encode_i64(table_id) || b"_r" || handle`.
- Indeksnøkkel: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || kolonneverdiar || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, `tail_len | 125 | 1 | 127 | u16_be(lengde) | handle`; når lengda er 9 byte eller kortare, vil TiKV feiltolke ho som den gamle kodinga, og for korte handlar blir difor avviste.
- `encode_scope_datum`: i Mode A blir `_scope_id` kodet som `[0x04, u64_be(scope_id)]`; `scope_range` / `scope_index_range` oppgjev det halvopne intervallet for scope-et, og øvre grensa `u64::MAX` er `[0x05]`.
- `encode_memcmp` / `decode_memcmp`: minnekomparerbare strengar for TiKV, grupperte i 8-byte-blokker; blokkene blir utfylte med nullar og merkte med `0xFF - antall utfyllingsbyte`.
