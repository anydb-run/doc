# anydb_tuple

Vrstva kódovania a dekódovania medzi hodnotami PostgreSQL a formátom úložiska TiKV 9: formát riadka v2, porovnateľné Datum, `VectorFloat32` a relatívne logické kľúče.

Miestny vykonávací engine, riadkové úložisko TiKV a Coprocessor DAG zdieľajú túto vrstvu a zabezpečujú porizbitovú zhodu pri zápise aj čítaní. Všetky kľúče sú relatívne logické kľúče; prefix `x{keyspace}` vkladá alebo odstraňuje iba `kv/tikv`.

## Použitie

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // Hodnoty riadkov používajú kompaktné dáta v2; pri NULL stĺpci sa zaznamenáva iba ID stĺpca.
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

  // Vzdialenosť sa sčítava pomocou f32 podľa spôsobu TiKV.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Porovnateľné Datum: prevratenie znamienkového bitu; po normalizácii sa NaN umiestni nad kladné nekonečno.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## Rozhrania

### Formát riadka v2

- `RowColumn`: ID stĺpca a kompaktné dáta jedného stĺpca; `None` označuje NULL.
- `encode_row`: malé riadky používajú `u8`/`u16_le`; keď ID stĺpca prekročí 255 alebo dáta 65 535 bajtov, automaticky sa prepnú na veľké riadky s `u32_le`.
- `encode_row_with_checksum_stream`: normalizované hodnoty stĺpcov sa v stúpajúcom poradí ID stĺpcov zapisujú do prúdového CRC32 a doplnia 5- alebo 9-bajtovým koncom, pričom sa počas celého procesu nealokuje žiadny medzipamäťový buffer.
- `RowV2`: po analýze sa používa binárne vyhľadávanie podľa ID stĺpca; `get` ani `is_null` nedekódujú ostatné stĺpce. `verify_checksum_stream` znova vypočíta kontrolný súčet v prúde a porovná ho s koncom.

### Porovnateľné Datum

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: generujú porovnateľné kódovanie kľúča, respektíve kompaktné kódovanie hodnoty; `encode_key_li` kóduje postupne viacero hodnôt.
- Porovnateľné kódovanie kľúča najprv normalizuje `-0.0` na `+0.0`, potom všetky `NaN` (vrátane záporných `NaN`) na kladné štandardné `NaN` a napokon prev
- Dĺžka `COMPACT_BYTES` sa kóduje pomocou podpísaného zig-zag varintu TiKV, nie bezznakového varintu.

### Vektory

- `VectorFloat32` / `VectorFloat32Ref`: dimenzia `u32_le` a následne súvislé `f32_le`; prázdny vektor je `[0, 0, 0, 0]`.
- Konštrukcia aj dekódovanie striktne odmieta `NaN` aj kladné aj záporné nekonečno.
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: podľa TiKV sa kumuluje pomocou `f32`.
- `l2_norm`: podľa pgvector sa kumuluje pomocou `f64`.
- `cosine_distance`: nulový vektor vráti `NaN`.

### Logické kľúče

- `encode_i64` / `decode_i64`: big-endianové celé číslo s preklípnutým najvyšším bitom znamienka.
- Rádcový kľúč: `b't' || encode_i64(table_id) || b"_r" || handle`.
- Indexový kľúč: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || hodnota stĺpca || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, `tail_len | 125 | 1 | 127 | u16_be(dĺžka) | handle`; ak dĺžka neprekračuje 9 bajtov, TiKV ju môže nesprávne interpretovať ako staré kódovanie, preto sa príliš krátke handle odmieta.
- `encode_scope_datum`: v Mode A sa `_scope_id` kóduje ako `[0x04, u64_be(scope_id)]`; `scope_range` / `scope_index_range` definuje polootvorený interval daného scope, horná hranica `u64::MAX` je `[0x05]`.
- `encode_memcmp` / `decode_memcmp`: v TiKV porovnateľné reťazce v pamäti, v 8-bajtových blokoch, doplnené nulami s označením `0xFF - počet doplnených bajtov`.
