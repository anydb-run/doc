# anydb_tuple

Vrstva pro kódování a dekódování mezi hodnotami PostgreSQL a formátem úložiště TiKV 9 (formát řádku v2, Comparable Datum, `VectorFloat32` a relativní logické klíče).

Tuto vrstvu sdílejí lokální vykonávací engine, řádkové úložiště TiKV i Coprocessor DAG, což zajišťuje konzistenci na úrovni bajtů při zápisu i čtení. Klíče jsou vždy relativní logické klíče; prefix `x{keyspace}` vkládá nebo odebírá pouze `kv/tikv`.

## Použití

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // Hodnoty řádků používají kompaktní payload v2; u NULL sloupců se zaznamenává pouze ID sloupce.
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

  // Vzdálenosti se sčítají pomocí f32, stejně jako v TiKV.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Comparable Datum: znaménko se invertuje; NaN hodnoty s pohyblivou řádovou čárkou se normalizují tak, aby byly seřazeny nad kladným nekonečnem.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## Rozhraní

### Formát řádku v2

- `RowColumn`: ID sloupce a kompaktní payload; `None` znamená NULL.
- `encode_row`: malé řádky používají `u8`/`u16_le`; překročí-li ID sloupce 255 nebo payload 65535 bajtů, automaticky se přepne na formát velkých řádků `u32_le`.
- `encode_row_with_checksum_stream`: normalizované hodnoty sloupců se v rostoucím pořadí podle ID sloupce zapisují do streamovaného CRC32 a přidá se 5bajtový nebo 9bajtový závěr, přičemž se během celého procesu nealokuje žádný mezipaměťový buffer.
- `RowV2`: po rozbalení se provádí binární vyhledávání podle ID sloupce; `get` a `is_null` nedeserializují ostatní sloupce. `verify_checksum_stream` znovu vypočítá kontrolní součet streamovaně a porovná jej s kontrolním součtem v závěru.

### Comparable Datum

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: vytvářejí srovnatelnou kódovanou podobu klíče, respektive kompaktní kódovanou podobu hodnoty; `encode_key_li` umožňuje po sobě kódovat více hodnot.
- Kódování srovnatelných klíčů nejprve normalizuje `-0.0` na `+0.0`, poté normalizuje všechny `NaN` (včetně záporných `NaN`) na standardní kladné `NaN` a nakonec invertuje znaménko; `NaN` je proto větší než kladné nekonečno a rovno samo sobě. Kódování hodnot zachovává znaménko `-0.0` i původní payload `NaN`, čímž zajišťuje shodu s TiKV na úrovni jednotlivých bajtů.
- Délky v `COMPACT_BYTES` používají TiKVovo znaménkované zig-zagové variabilně dlouhé číslo, nikoli bez znaménka variabilně dlouhé číslo.

### Vektory

- `VectorFloat32` / `VectorFloat32Ref`: skládají se z dimenze `u32_le` následované souvislými hodnotami `f32_le`; prázdný vektor je `[0, 0, 0, 0]`.
- Při konstrukci i dekódování jsou `NaN` i kladné či záporné nekonečno přísně zamítány.
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: stejně jako v TiKV používají pro sčítání `f32`.
- `l2_norm`: stejně jako pgvector používá pro sčítání `f64`.
- `cosine_distance`: pro nulový vektor vrací `NaN`.

### Logické klíče

- `encode_i64` / `decode_i64`: velkoendianová celá čísla, jejichž nejvýznamnější bit znaménka je invertován.
- Řádkový klíč: `b't' || encode_i64(table_id) || b"_r" || handle`.
- Indexový klíč: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || column_values || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, kódovaný jako `tail_len | 125 | 1 | 127 | u16_be(length) | handle`; při délce 9 bajtů nebo méně by jej TiKV mohl nesprávně interpretovat jako starší kódování, proto se příliš krátké handle zamítají.
- `encode_memcmp` / `decode_memcmp`: srovnatelné řetězce v paměti TiKV se rozdělují do 8bajtových bloků, nedostatek se doplňuje nulami a na závěr se přidává značka `0xFF - pad_bytes`.
