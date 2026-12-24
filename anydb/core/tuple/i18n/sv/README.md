# anydb_tuple

Kodnings- och avkodningslager mellan PostgreSQL-värden och TiKV 9:s lagringsformat (radformat v2, Comparable Datum, `VectorFloat32` samt relativa logiska nycklar).

Den lokala exekveringsmotorn, TiKV:s radlagring och Coprocessor DAG delar alla detta lager, vilket säkerställer byte-till-byte-konsistens mellan skrivningar och läsningar. Nycklar är alltid relativa logiska nycklar; prefixet `x{keyspace}` infogas eller tas bort enbart av `kv/tikv`.

## Användning

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // Radvärden använder en kompakt v2-payload; NULL-kolumner registrerar endast kolumn-ID.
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

  // Avståndsberäkningarnas kärna ackumulerar som f32, i enlighet med TiKV.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Comparable Datum: teckenbit inverterad; flyttals-NaN normaliseras så att de sorteras ovanför positivt oändligt.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## Gränssnitt

### Radformat v2

- `RowColumn`: kolumnens ID och en kompakt payload; `None` betyder NULL.
- `encode_row`: små rader använder `u8`/`u16_le`; när kolumn-ID:t överstiger 255 eller payloaden överstiger 65535 byte växlas automatiskt till det stora radformatet `u32_le`.
- `encode_row_with_checksum_stream`: skriver normaliserade kolumnvärden i stigande ordning efter kolumn-ID till en strömmad CRC32, lägger till en svans på 5 eller 9 byte och undviker helt och hållet mellanbuffertar.
- `RowV2`: efter parsning utförs en binärsökning efter kolumn-ID; `get` och `is_null` deserialiserar inte andra kolumner. `verify_checksum_stream` beräknar om kontrollsumman strömmat och jämför den med kontrollsumman i svansen.

### Comparable Datum

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: genererar respektive en jämförbar nyckelkodning och en kompakt värdekodning; `encode_key_li` kan kodna flera värden i följd.
- Den jämförbara nyckelkodningen normaliserar först `-0.0` till `+0.0`, normaliserar därefter alla `NaN` (inklusive negativ NaN) till den kanoniska positiva `NaN` och inverterar slutligen teckenbiten; därmed är `NaN` större än positivt oändligt och lika med sig självt. Värdekodningen bevarar däremot tecknet för `-0.0` och den ursprungliga NaN-payloaden, vilket säkerställer byte-för-byte-konsistens med TiKV.
- Längden i `COMPACT_BYTES` använder TiKV:s signerade zig-zag-varierande heltal, inte osignerade varierande heltal.

### Vektorer

- `VectorFloat32` / `VectorFloat32Ref`: består av en `u32_le`-dimension följt av sammanhängande `f32_le`-värden; en tom vektor är `[0, 0, 0, 0]`.
- `NaN` samt positivt och negativt oändligt förkastas strikt vid konstruktion och avkodning.
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: i enlighet med TiKV, med ackumulering som `f32`.
- `l2_norm`: i enlighet med pgvector, med ackumulering som `f64`.
- `cosine_distance`: returnerar `NaN` för nollvektorer.

### Logiska nycklar

- `encode_i64` / `decode_i64`: big-endian-heltal, där den mest signifikanta teckenbiten inverteras.
- Radnyckel: `b't' || encode_i64(table_id) || b"_r" || handle`.
- Indexnyckel: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || column_values || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, kodad som `tail_len | 125 | 1 | 127 | u16_be(length) | handle`; när längden är 9 byte eller kortare kan TiKV felaktigt tolka den som en äldre kodning, varför för korta handtagskodningar förkastas.
- `encode_memcmp` / `decode_memcmp`: TiKV:s jämförbara strängar i minnet delas upp i block om 8 byte, fylls ut med nollor om de är kortare och följs av markören `0xFF - pad_bytes`.
