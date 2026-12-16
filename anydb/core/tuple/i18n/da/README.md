# anydb_tuple

Kodnings-/afkodningslaget mellem PostgreSQL-værdier og TiKV 9-lagringsformatet: Rækkeformat v2, sammenlignelig Datum, `VectorFloat32` og relative logiske nøgler.

Den lokale udførelsesmotor, TiKV-rækkelagring og Coprocessor DAG deler alle dette lag, hvilket garanterer byte-for-byte-konsistens mellem skrive- og læseoperationer. Nøgler er altid relative logiske nøgler; præfikset `x{keyspace}` indsættes eller fjernes kun af `kv/tikv`.

## Brug

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // Rækkens værdier bruger kompakte v2-last; NULL-søjler registrerer kun søjle-ID'et.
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

  // Afstandskerner akkumuleres i f32, ligesom i TiKV.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Sammenlignelig Datum: fortegnsbiten vendes; flydende NaN normaliseres til at sortere over positiv uendelighed.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## Grænseflader

### Rækkeformat v2

- `RowColumn`: en søjles ID og kompakte last; `None` betegner NULL.
- `encode_row`: små rækker bruger `u8`/`u16_le`; når en søjle-ID overstiger 255, eller en last overstiger 65535 bytes, skifter den automatisk til stor række-`u32_le`.
- `encode_row_with_checksum_stream`: skriver normaliserede søjleværdier i stigende søjle-ID-orden til en streaming-CRC32, føjer en 5-byte eller 9-byte trailer til og allokerer ingen mellembuffere undervejs.
- `RowV2`: efter fortolkning udfører den binærsøgning efter søjle-ID; `get` og `is_null` deserialiserer ikke andre søjler. `verify_checksum_stream` genberegner kontrolsummen i streamingform og sammenligner den med traileren.

### Sammenlignelig Datum

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: genererer henholdsvis sammenlignelig nøglekodning og kompakt værdikodning; `encode_key_li` koder flere værdier efter hinanden.
- Sammenlignelig nøglekodning normaliserer først `-0.0` til `+0.0`, normaliserer derefter alle `NaN` (inklusive negativ NaN) til den kanoniske positive `NaN` og vender til sidst fortegningsbiten; derved sammenlignes `NaN` som større end positiv uendelighed og lig med sig selv. Værdikodning bevarer fortegnet på `-0.0` og den oprindelige NaN-betal, hvilket sikrer byte-for-byte-konsistens med TiKV.
- Længden i `COMPACT_BYTES` bruger TiKV's signede zig-zag-varint, ikke en unsigned varint.

### Vektorer

- `VectorFloat32` / `VectorFloat32Ref`: `u32_le`-dimension efterfulgt af sammenhængende `f32_le`-værdier; en tom vektor er `[0, 0, 0, 0]`.
- Konstruktion og afkodning afviser strengt `NaN` samt positiv/negativ uendelighed.
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: akkumuleres i `f32`, som i TiKV.
- `l2_norm`: akkumuleres i `f64`, som i pgvector.
- `cosine_distance`: returnerer `NaN` for nulvektorer.

### Logiske nøgler

- `encode_i64` / `decode_i64`: big-endian-heltal med den mest signifikante fortegningsbit vendt.
- Radnøgle: `b't' || encode_i64(table_id) || b"_r" || handle`.
- Indeksnøgle: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || column_values || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, kodet som `tail_len | 125 | 1 | 127 | u16_be(length) | handle`; når længden er 9 bytes eller færre, kan TiKV fejllæse det som den ældre kodning, så alt for korte handles afvises.
- `encode_scope_datum`: i tilstand A kodes `_scope_id` som `[0x04, u64_be(scope_id)]`; `scope_range` / `scope_index_range` giver det halvt åbne interval for det pågældende scope, hvor den øvre grænse `u64::MAX` kodes som `[0x05]`.
- `encode_memcmp` / `decode_memcmp`: TiKV's sammenlignelige strenge i hukommelsen, grupperet i blokke på 8 bytes, nulpudret og efterfulgt af en `0xFF - pad_bytes`-markør.
