# anydb_tuple

Vrstva kódovania a dekódovania medzi hodnotami PostgreSQL a formátom úložiska TiKV 9 (formát riadka v2, Comparable Datum, `VectorFloat32` a relatívne logické kľúče).

Túto vrstvu zdieľajú lokálny vykonávací engine, riadkové úložisko TiKV aj Coprocessor DAG, čím sa zabezpečuje konzistencia na úrovni bajtov pri zápise aj čítaní. Kľúče sú vždy relatívne logické kľúče; prefix `x{keyspace}` vkladá alebo odstraňuje iba `kv/tikv`.

## Použitie

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // Hodnoty riadkov používajú kompaktné užitočné zaťaženie v2; pri NULL stĺpcoch sa zaznamenáva iba ID stĺpca.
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

  // Vzdialenosť sa sčítava pomocou f32, rovnako ako v TiKV.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Comparable Datum: znamienkový bit sa invertuje; plávajúce NaN sa normalizujú tak, aby boli zoradené nad kladným nekonečnom.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## Rozhrania

### Formát riadka v2

- `RowColumn`: ID stĺpca a kompaktné užitočné zaťaženie; `None` označuje NULL.
- `encode_row`: malé riadky používajú `u8`/`u16_le`; keď ID stĺpca prekročí 255 alebo užitočné zaťaženie 65535 bajtov, automaticky sa prepne na formát veľkého riadka `u32_le`.
- `encode_row_with_checksum_stream`: normalizované hodnoty stĺpcov sa v stúpajúcom poradí podľa ID stĺpcov zapisujú do prúdového CRC32 a pripojí sa 5-bajtový alebo 9-bajtový koncový údaj, pričom sa počas celého procesu nealokuje žiadny medzipamäťový buffer.
- `RowV2`: po rozbaľovaní sa vykoná binárne vyhľadávanie podľa ID stĺpcov; `get` a `is_null` nedezerializujú ostatné stĺpce. `verify_checksum_stream` prepočíta kontrolný súčet prúdovým spôsobom a porovná ho s kontrolným súčtom v koncovom údaji.

### Comparable Datum

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: generujú porovnateľné kódovanie kľúča, resp. kompaktné kódovanie hodnoty; `encode_key_li` umožňuje kódovať viacero hodnôt za sebou.
- Porovnateľné kódovanie kľúča najprv normalizuje `-0.0` na `+0.0`, potom všetky `NaN` (vrátane záporných `NaN`) normalizuje na štandardné kladné `NaN` a napokon invertuje znamienkový bit; preto je `NaN` väčšie než kladné nekonečno a rovná sa samo sebe. Kódovanie hodnoty zachováva znamienko `-0.0` aj pôvodné užitočné zaťaženie NaN, čím sa zabezpečuje úplná zhoda s TiKV na úrovni bajtov.
- Dĺžky v `COMPACT_BYTES` používajú znamienkové premenlivé celé čísla TiKV so zig-zag kódovaním, nie bezznamienkové premenlivé celé čísla.

### Vektory

- `VectorFloat32` / `VectorFloat32Ref`: pozostávajú z rozmeru `u32_le` nasledovaného súvislými hodnotami `f32_le`; prázdny vektor má hodnotu `[0, 0, 0, 0]`.
- Pri konštrukcii aj dekódovaní sa hodnoty `NaN` aj kladné/záporné nekonečno prísne odmietajú.
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: rovnako ako v TiKV používajú na sčítanie `f32`.
- `l2_norm`: rovnako ako v pgvector používa na sčítanie `f64`.
- `cosine_distance`: pre nulový vektor vráti `NaN`.

### Logické kľúče

- `encode_i64` / `decode_i64`: veľkoendianske celé čísla, pričom sa invertuje najvýznamnejší bit znamienka.
- Kľúč riadku: `b't' || encode_i64(table_id) || b"_r" || handle`.
- Indexový kľúč: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || column_values || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1` sa kóduje ako `tail_len | 125 | 1 | 127 | u16_be(length) | handle`; keď dĺžka nepresahuje 9 bajtov, TiKV ju môže omylom interpretovať ako kódovanie staršej verzie, preto sa príliš krátke rukoväte odmietajú.
- `encode_memcmp` / `decode_memcmp`: porovnateľné reťazce v pamäti TiKV sa rozdeľujú na 8-bajtové bloky, pričom nedostatočne dlhé bloky sa doplnia nulami a následne sa pripojí značka `0xFF - pad_bytes`.
