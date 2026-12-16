# anydb_tuple

Kodnings-/avkodningslagret mellan PostgreSQL-värden och TiKV 9-lagringsformatet: radformat v2, jämförbara Datum, `VectorFloat32` och relativa logiska nycklar.

Den lokala exekveringsmotorn, TiKV-radlagring och Coprocessor DAG delar alla detta lager, vilket garanterar byte-för-byte-konsistens mellan skrivningar och läsningar. Nycklar är alltid relativa logiska nycklar; prefixet `x{keyspace}` infogas eller tas bort enbart av `kv/tikv`.

## Användning

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // Radvärden använder kompakta v2-lastdata; NULL-kolumner registrerar endast kolumn-ID.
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

  // Avståndskärnor ackumuleras i f32, precis som i TiKV.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Jämförbart Datum: teckenbiten inverteras; flyttals-NaN normaliseras till att sorteras efter positiv oändlighet.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## Gränssnitt

### Radformat v2

- `RowColumn`: en kolumns ID och kompakta lastdata; `None` betecknar NULL.
- `encode_row`: små rader använder `u8`/`u16_le`; när ett kolumn-ID överstiger 255 eller en lastdata överstiger 65535 byte växlar den automatiskt till stor rad med `u32_le`.
- `encode_row_with_checksum_stream`: skriver normaliserade kolumnvärden i stigande kolumn-ID-ordning till en strömmad CRC32, lägger till en 5-byte eller 9-byte trailer och allokerar ingen mellanbuffert under hela processen.
- `RowV2`: efter parsning utför den binärsökning efter kolumn-ID; `get` och `is_null` deserialiserar inte andra kolumner. `verify_checksum_stream` beräknar om kontrollsumman på ett strömmat sätt och jämför den med trailern.

### Jämförbart Datum

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: genererar respektive jämförbar nyckelkodning och kompakt värdekodning; `encode_key_li` kodar flera värden efter varandra.
- Jämförbar nyckelkodning normaliserar först `-0.0` till `+0.0`, normaliserar därefter alla `NaN` (inklusive negativ NaN) till den kanoniska positiva `NaN` och inverterar slutligen teckenbiten; därmed är `NaN` större än positiv oändlighet och lika med sig själv. Värdekodning bevarar tecknet för `-0.0` och den ursprungliga NaN-lasten, vilket säkerställer byte-för-byte-konsistens med TiKV.
- Längden i `COMPACT_BYTES` använder TiKV:s signerade zig-zag-varint, inte en osignerad varint.

### Vektorer

- `VectorFloat32` / `VectorFloat32Ref`: `u32_le`-dimension följt av sammanhängande `f32_le`-värden; en tom vektor är `[0, 0, 0, 0]`.
- Skapande och avkodning avvisar strikt `NaN` samt positiv och negativ oändlighet.
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: ackumuleras i `f32`, precis som i TiKV.
- `l2_norm`: ackumuleras i `f64`, precis som i pgvector.
- `cosine_distance`: returnerar `NaN` för nollvektorer.

### Logiska nycklar

- `encode_i64` / `decode_i64`: big-endian-heltal där den mest signifikanta teckenbiten har inverterats.
- Radnyckel: `b't' || encode_i64(table_id) || b"_r" || handle`.
- Indexnyckel: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || column_values || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, kodad som `tail_len | 125 | 1 | 127 | u16_be(length) | handle`; när längden är 9 bytes eller färre kan TiKV felaktigt läsa den som den äldre kodningen, varför alltför korta handlar avvisas.
- `encode_scope_datum`: i läge A kodas `_scope_id` som `[0x04, u64_be(scope_id)]`; `scope_range` / `scope_index_range` ger det halvöppna intervallet för det omfånget, med en övre gräns på `u64::MAX` kodad som `[0x05]`.
- `encode_memcmp` / `decode_memcmp`: TiKV:s jämförbara strängar i minnet, grupperade i 8-byte-block, nollfyllda och följda av en `0xFF - pad_bytes`-markör.
