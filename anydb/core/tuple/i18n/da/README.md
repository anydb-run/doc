# anydb_tuple

Kodnings- og afkodningslag mellem PostgreSQL-værdier og TiKV 9-lagringsformat: Row Format v2, sammenlignelige Datum, `VectorFloat32` og relative logiske nøgler.

Den lokale udførelsesmotor, TiKV-rerekordlagring og Coprocessor DAG deler dette lag, så skrift og læsning er identiske byte for byte. Nøgler er altid relative logiske nøgler, og præfikset `x{keyspace}` indsættes eller fjernes udelukkende af `kv/tikv`.

## Brug

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // Rerekordværdier bruger en kompakt v2-last; NULL-søjler registrerer kun søjle-ID.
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

  // Afstandskerne akkumuleres med f32, som i TiKV.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Sammenlignelige Datum: fortegnsbit vendes, og flydende NaN normaliseres til at placeres over positiv uendelighed.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## Grænseflader

### Rerekordformat v2

- `RowColumn`: søjle-ID og kompakt last for én søjle; `None` angiver NULL.
- `encode_row`: små rækker bruger `u8`/`u16_le`; når søjle-ID overstiger 255 eller lasten overstiger 65535 bytes, skiftes automatisk til store rækker med `u32_le`.
- `encode_row_with_checksum_stream`: normaliserede søjleværdier skrives i stigende søjle-ID-rækkefølge til en strømbaseret CRC32, hvorefter en hale på 5 eller 9 bytes føjes til; der allokeres ingen mellembuffere under hele processen.
- `RowV2`: efter parsning udføres binær søgning efter søjle-ID; hverken `get` eller `is_null` deserialiserer andre søjler; `verify_checksum_stream` genberegner kontrollsummen strømbaseret og sammenligner den med halen.

### Sammenlignelige Datum

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: genererer henholdsvis sammenlignelig nøglekodning og kompakt værdikodning; `encode_key_li` kodner flere værdier sammenhængende.
- Sammenlignelig nøglekodning normaliserer først `-0.0` til `+0.0`, dernæst normaliseres alle `NaN`-værdier (inklusive negativ NaN) til den positive standard-NaN, og til sidst vendes fortegnsbiten; derfor er `NaN` større end positiv uendelighed og lig med sig selv. Værdikodningen bevarer fortegnet for `-0.0` og den oprindelige NaN-last, så den er identisk med TiKV byte for byte.
- Længden af `COMPACT_BYTES` bruger TiKV's tegnede zig-zag-varint i stedet for en ufortegnede varint.

### Vektorer

- `VectorFloat32` / `VectorFloat32Ref`: en `u32_le`-dimension efterfulgt af sammenhængende `f32_le`-værdier; en tom vektor er `[0, 0, 0, 0]`.
- Konstruktion og afkodning afviser strengt `NaN` samt positiv og negativ uendelighed.
- `l1_distance`, `l2_distance`, `inner_product` og `negative_inner_product`: akkumuleres med `f32`, som i TiKV.
- `l2_norm`: akkumuleres med `f64`, som i pgvector.
- `cosine_distance`: returnerer `NaN` for nulvektorer.

### Logiske nøgler

- `encode_i64` / `decode_i64`: big-endian-heltal, hvor den højest betydende fortegnbit vendes.
- Rækkenøgle: `b't' || encode_i64(table_id) || b"_r" || handle`.
- Indeksnøgle: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || søjleværdier || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, `tail_len | 125 | 1 | 127 | u16_be(længde) | handle`; hvis længden er 9 bytes eller færre, vil TiKV fejlagtigt fortolke den som den gamle kodning, og derfor afvises for korte handles.
- `encode_scope_datum`: i Mode A kodes `_scope_id` som `[0x04, u64_be(scope_id)]`; `scope_range` / `scope_index_range` angiver det halve åbne interval for scope'et, og øvre grænse for `u64::MAX` er `[0x05]`.
- `encode_memcmp` / `decode_memcmp`: TiKV's sammenlignelige strengen i hukommelsen, grupperet i sæt af 8 bytes; udfyldes med nul og føjes markeringen `0xFF - antal udfyldningsbytes`.
