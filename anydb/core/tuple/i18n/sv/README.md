# anydb_tuple

Kodnings- och avkodningslager mellan PostgreSQL-värden och TiKV 9-lagringsformat: radformat v2, jämförbara Datum, `VectorFloat32` och relativa logiska nycklar.

Den lokala exekveringsmotorn, TiKV:s radlagring och Coprocessor DAG delar detta lager för att garantera bytevisa identiska skrifter och läsningar. Alla nycklar är relativa logiska nycklar; prefixet `x{keyspace}` infogas eller tas bort endast av `kv/tikv`.

## Användning

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // Radvärden använder en kompakt v2-last; NULL-kolumner registrerar endast kolumn-ID.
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

  // Avståndsberäkningen ackumuleras med f32 enligt TiKV.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Jämförbara Datum: teckenbiten inverteras, och efter normalisering placeras flyttals-NaN över positivt oändligt.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## Gränssnitt

### Radformat v2

- `RowColumn`: ett kolumn-ID och en kompakt last; `None` betyder NULL.
- `encode_row`: små rader använder `u8`/`u16_le`; om kolumn-ID:t överstiger 255 eller lasten överstiger 65535 byte växlas automatiskt till stora rader med `u32_le`.
- `encode_row_with_checksum_stream`: skriver normaliserade kolumnvärden i stigande kolumn-ID-ordning till en strömmad CRC32, lägger till en svans på 5 eller 9 byte och undviker helt mellanliggande buffertar.
- `RowV2`: efter parsning utförs binärsökning efter kolumn-ID; `get` och `is_null` deserialiserar inte andra kolumner; `verify_checksum_stream` beräknar om och jämför svansen i strömmad form.

### Jämförbara Datum

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: genererar respektive jämförbar nyckelkodning och kompakt värdeskodning; `encode_key_li` kodar flera värden i följd.
- Jämförbar nyckelkodning normaliserar först `-0.0` till `+0.0`, därefter normaliseras alla `NaN` (inklusive negativ NaN) till standard-`NaN` med positivt tecken, och till sist inverteras teckenbiten; därmed är `NaN` större än positivt oändligt och lika med sig självt. Värdeskodningen bevarar `-0.0` tecken och den ursprungliga NaN-lasten, vilket ger bytevis identitet med TiKV.
- Längden för `COMPACT_BYTES` använder TiKV:s signerade zig-zag-varint, inte en osignerad varint.

### Vektorer

- `VectorFloat32` / `VectorFloat32Ref`: `u32_le`-dimension följt av kontinuerliga `f32_le`; en tom vektor är `[0, 0, 0, 0]`.
- Konstruktion och avkodning förbjuder strikt `NaN` samt positivt och negativt oändligt.
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: ackumuleras med `f32` enligt TiKV.
- `l2_norm`: ackumuleras med `f64` enligt pgvector.
- `cosine_distance`: nollvektorer returnerar `NaN`.

### Logiska nycklar

- `encode_i64` / `decode_i64`: ett big-endian-heltal där den högsta teckenbiten inverteras.
- Radnyckel: `b't' || encode_i64(table_id) || b"_r" || handle`.
- Indexnyckel: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || kolumnvärde || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, `tail_len | 125 | 1 | 127 | u16_be(längd) | handle`; när längden är högst 9 byte misstolkas den av TiKV som äldre kodning, därför avvisas för korta handle.
- `encode_scope_datum`: `_scope_id` i Mode A kodas som `[0x04, u64_be(scope_id)]`; `scope_range` / `scope_index_range` anger det halvöppna intervallet för denna scope, och den övre gränsen för `u64::MAX` är `[0x05]`.
- `encode_memcmp` / `decode_memcmp`: TiKV:s minnesjämförbara strängar, i grupper om 8 byte, nollfylls och markeras med `0xFF - antal utfyllnadsbyte`.
