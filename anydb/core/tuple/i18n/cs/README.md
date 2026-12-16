# anydb_tuple

Vrstva pro kódování a dekódování mezi hodnotami PostgreSQL a formátem úložiště TiKV 9: Formát řádku v2, srovnatelné Datum, `VectorFloat32` a relativní logické klíče.

Místní vykonávací engine, řádkové úložiště TiKV i Coprocessor DAG sdílejí tuto vrstvu, což zaručuje bytovou konzistenci mezi zápisy a čteními. Klíče jsou vždy relativní logické klíče; předponu `x{keyspace}` vkládá nebo odebírá pouze `kv/tikv`.

## Použití

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // Hodnoty řádku používají kompaktní užitečná data v2; pro sloupce NULL se zaznamenává pouze ID sloupce.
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

  // Jádra výpočtu vzdálenosti se akumulují jako f32, stejně jako v TiKV.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Srovnatelné Datum: znaménkový bit se invertuje; NaN s pohyblivou řádovou čárkou se normalizuje tak, aby se řadilo za kladné nekonečno.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## Rozhraní

### Formát řádku v2

- `RowColumn`: ID sloupce a kompaktní užitečná data; `None` označuje NULL.
- `encode_row`: malé řádky používají `u8`/`u16_le`; překročí-li ID sloupce 255 nebo užitečná data 65535 bajtů, automaticky přejde na `u32_le` pro velké řádky.
- `encode_row_with_checksum_stream`: zapisuje normalizované hodnoty sloupců vzestupně podle ID sloupce do streamujícího CRC32, přidá 5bajtový nebo 9bajtový závěrečný blok a během celého procesu nealokuje žádný mezipaměťový buffer.
- `RowV2`: po načtení provádí binární vyhledávání podle ID sloupce; `get` a `is_null` nedekódují ostatní sloupce. `verify_checksum_stream` znovu vypočítá kontrolní součet streamovacím způsobem a porovná jej se závěrečným blokem.

### Srovnatelné Datum

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: generují srovnatelné kódování klíče resp. kompaktní kódování hodnoty; `encode_key_li` kóduje několik hodnot za sebou.
- Porovnatelné kódování klíčů nejprve normalizuje `-0.0` na `+0.0`, poté normalizuje všechny hodnoty `NaN` (včetně záporného `NaN`) na kanonickou kladnou hodnotu `NaN` a nakonec obrátí znaménkový bit; tím je `NaN` při porovnání větší než kladné nekonečno a shodné se samým sebou. Kódování hodnot zachovává znaménko `-0.0` i původní payload `NaN`, čímž zajišťuje porupňovou shodu s TiKV.
- Délka v `COMPACT_BYTES` používá TiKVovo znaménkové zig-zag varint, nikoli bez znaménka varint.

### Vektory

- `VectorFloat32` / `VectorFloat32Ref`: dimenze `u32_le` následovaná souvislými hodnotami `f32_le`; prázdný vektor je `[0, 0, 0, 0]`.
- Při konstrukci a dekódování jsou hodnoty `NaN` i kladné a záporné nekonečno striktně odmítány.
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: akumulují se jako `f32`, stejně jako v TiKV.
- `l2_norm`: akumuluje se jako `f64`, stejně jako v pgvector.
- `cosine_distance`: pro nulové vektory vrací `NaN`.

### Logické klíče

- `encode_i64` / `decode_i64`: celá čísla v big-endianovém formátu s obráceným nejvýznamnějším znaménkovým bitem.
- Řádkový klíč: `b't' || encode_i64(table_id) || b"_r" || handle`.
- Indexový klíč: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || column_values || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, zakódované jako `tail_len | 125 | 1 | 127 | u16_be(length) | handle`; pokud je délka 9 bajtů nebo méně, TiKV to může nesprávně přečíst jako starší kódování, proto jsou příliš krátké identifikátory (handle) odmítány.
- `encode_scope_datum`: v režimu A se `_scope_id` kóduje jako `[0x04, u64_be(scope_id)]`; `scope_range` / `scope_index_range` vrací polouzavřený interval pro daný rozsah, přičemž horní mez `u64::MAX` se kóduje jako `[0x05]`.
- `encode_memcmp` / `decode_memcmp`: porovnatelné řetězce TiKV v paměti, seskupené do 8bajtových bloků, doplněné nulami a ukončené značkou `0xFF - pad_bytes`.
