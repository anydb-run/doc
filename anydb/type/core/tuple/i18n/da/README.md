# anydb_tuple

Kodnings-/afkodningslag mellem PostgreSQL-værdier og TiKV 9-lagringsformatet (rækkeformat v2, Comparable Datum, `VectorFloat32` samt relative logiske nøgler).

Den lokale udførelsesmotor, TiKV-rækkelagring og Coprocessor DAG deler alle dette lag, hvilket sikrer byte-niveau konsistens mellem skrivning og læsning. Nøgler er altid relative logiske nøgler; præfikset `x{keyspace}` indsættes eller fjernes udelukkende af `kv/tikv`.

## Brug

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // Rækkeværdier bruger en kompakt v2-payload; NULL-søjler registrerer kun søjle-ID.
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

  // Afstandskernen akkumuleres som f32, i overensstemmelse med TiKV.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Sammenlignelig Datum: fortegnsbiten inverteres; flydende NaN normaliseres til at sortere over positiv uendelighed.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## Grænseflader

### Rækkeformat v2

- `RowColumn`: Søjle-ID og kompakt payload; `None` angiver NULL.
- `encode_row`: Små rækker bruger `u8`/`u16_le`; når søjle-ID overstiger 255 eller payload overstiger 65535 bytes, skiftes der automatisk til det store rækkeformat `u32_le`.
- `encode_row_with_checksum_stream`: Skriver normaliserede søjleværdier i stigende søjle-ID-rækkefølge til en strømmende CRC32, tilføjer en hale på 5 eller 9 bytes, uden at allokere mellembuffer i hele processen.
- `RowV2`: Efter fortolkning udføres binær søgning efter søjle-ID; `get` og `is_null` deserialiserer ikke andre søjler. `verify_checksum_stream` genberegner kontrolsummen strømmende og sammenligner den med kontrolsummen i halen.

### Comparable Datum

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: Genererer henholdsvis en sammenlignelig nøglekoding og en kompakt værdikoding; `encode_key_li` kan kode flere værdier sammenhængende.
- Sammenlignelig nøglekoding normaliserer først `-0.0` til `+0.0`, normaliserer derefter alle `NaN` (inklusive negativ NaN) til den kanoniske positive `NaN` og inverterer til sidst fortegnsbiten; derfor er `NaN` større end positiv uendelighed og lig med sig selv. Værdikoding bevarer derimod fortegnet for `-0.0` og den oprindelige NaN-payload for at sikre byte-for-byte-overensstemmelse med TiKV.
- Længden i `COMPACT_BYTES` bruger TiKV's tegnede zig-zag-variable-længde-heltal i stedet for et variable-længde-heltal uden fortegn.

### Vektorer

- `VectorFloat32` / `VectorFloat32Ref`: Består af en `u32_le`-dimension efterfulgt af sammenhængende `f32_le`-værdier; en tom vektor er `[0, 0, 0, 0]`.
- `NaN` samt positiv/negativ uendelighed afvises strengt under konstruktion og dekoding.
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: I overensstemmelse med TiKV akkumuleres de som `f32`.
- `l2_norm`: I overensstemmelse med pgvector akkumuleres den som `f64`.
- `cosine_distance`: Returnerer `NaN` for nulvektorer.

### Logiske nøgler

- `encode_i64` / `decode_i64`: Big-endian-heltal, hvor den mest betydende fortegnsbit inverteres.
- Radnøgle: `b't' || encode_i64(table_id) || b"_r" || handle`.
- Indeksnøgle: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || column_values || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, kodet som `tail_len | 125 | 1 | 127 | u16_be(length) | handle`; når længden er 9 bytes eller kortere, kan TiKV fejlagtigt fortolke den som en ældre koding, og for korte håndtag afvises derfor.
- `encode_memcmp` / `decode_memcmp`: TiKV-hukommelses-sammenlignelige strenge opdelt i blokke på 8 bytes; manglende bytes udfyldes med nul, efterfulgt af markøren `0xFF - pad_bytes`.
