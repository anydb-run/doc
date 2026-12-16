# anydb_tuple

Kódovacie/dekódovacie vrstva medzi hodnotami PostgreSQL a formátom úložiska TiKV 9: formát riadka v2, porovnateľné Datum, `VectorFloat32` a relatívne logické kľúče.

Lokálne vykonávacie jadro, riadkova úložná sústava TiKV a DAG koprosesora zdieľajú túto vrstvu, čím zaručujú bytovú zhodu medzi zápisom a čítaním. Kľúče sú vždy relatívne logické kľúče; predpona `x{keyspace}` sa vkladá alebo odstraňuje iba pomocou `kv/tikv`.

## Použitie

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // Hodnoty riadkov používajú kompaktné v2 dáta; stĺpce NULL zapisujú len ID stĺpca.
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

  // Jadierka vzdialeností akumulujú v f32, podobne ako v TiKV.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Porovnateľné Datum: znakový bit je invertovaný; plávajúce NaN je normalizované tak, aby sa zoradilo nad kladnou nekonečnosť.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## Rozhrania

### Formát riadka v2

- `RowColumn`: ID stĺpca a kompaktné dáta; `None` označuje NULL.
- `encode_row`: malé riadky používajú `u8`/`u16_le`; keď ID stĺpca presiahne 255 alebo dáta presiahnu 65 535 bajtov, automaticky prepní na formát veľkých riadkov `u32_le`.
- `encode_row_with_checksum_stream`: zapíše normalizované hodnoty stĺpcov v vzostupnom poradí ID stĺpca do prúžkového CRC32, priloží 5-bajtový alebo 9-bajtový záverečný úsek a počas celého procesu nealokuje žiadny intermediárny buffer.
- `RowV2`: po spracovaní vykonáva binárne hľadáranie podľa ID stĺpca; `get` a `is_null` nedeserializujú ostatné stĺpce. `verify_checksum_stream` vypočíta kontrolný súčet prúžkovým spôsobom a porovná ho so záverečným úsekom.

### Porovnateľné Datum

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: generujú porovnateľné kódovanie kľúča a kompaktné kódovanie hodnoty, resp.; `encode_key_li` kóduje viacero hodnôt za sebou.
- Kódovanie porovnateľných kľúčov najprv normalizuje `-0.0` na `+0.0`, potom normalizuje všetky `NaN` (vrátane záporného NaN) na kánonické kladné `NaN` a nakoniec prepne bit znamienka; preto je `NaN` porovnávateľne väčší ako kladná nekonečnosť a rovný sám sebe. Kódovanie hodnôt zachováva znamienko `-0.0` a pôvodný náklad NaN, čím sa zabezpečuje konzistencia bajt po bajte s TiKV.
- Dĺžka v `COMPACT_BYTES` používa TiKV-ový signovaný zig-zag varint, nie bezsignový varint.

### Vektory

- `VectorFloat32` / `VectorFloat32Ref`: rozmer `u32_le` nasledovaný po sebe idúcimi hodnotami `f32_le`; prázdny vektor je `[0, 0, 0, 0]`.
- Konštrukcia a dešifrovanie striktne odmieta `NaN` a kladnú/zápornú nekonečnosť.
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: akumulujú v `f32`, tak ako v TiKV.
- `l2_norm`: akumuluje v `f64`, tak ako v pgvector.
- `cosine_distance`: pre nulové vektory vráta `NaN`.

### Logické kľúče

- `encode_i64` / `decode_i64`: big-endian celé čísla s prepnutým najvýznamnejším bitom znamienka.
- Kľúč riadku: `b't' || encode_i64(table_id) || b"_r" || handle`.
- Kľúč indexu: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || column_values || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, kódované ako `tail_len | 125 | 1 | 127 | u16_be(length) | handle`; ak je dĺžka 9 bajtov alebo menej, TiKV ju môže nesprávne rozpoznať ako zastaralé kódovanie, preto sa príliš krátke handlery zamietajú.
- `encode_scope_datum`: v režime A sa `_scope_id` koduje ako `[0x04, u64_be(scope_id)]`; `scope_range` / `scope_index_range` vráta polootvorený interval pre daný rozsah, pričom horná hranica `u64::MAX` sa koduje ako `[0x05]`.
- `encode_memcmp` / `decode_memcmp`: TiKV porovnateľné reťazce v pamäti, rozdelené do 8-bajtových blokov, doplnené nulami a nasledované značkou `0xFF - pad_bytes`.
