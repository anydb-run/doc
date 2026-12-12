# anydb_tuple

Vrstva kódování a dekódování mezi hodnotami PostgreSQL a formátem úložiště TiKV 9: Row Format v2, porovnatelné Datum, `VectorFloat32` a relativní logické klíče.

Místní vykonávací engine, řádkové úložiště TiKV i Coprocessor DAG sdílejí tuto vrstvu, což zajišťuje shodu po jednotlivých bytech při zápisu i čtení. Všechny klíče jsou relativní logické klíče; prefix `x{keyspace}` vkládá nebo odebírá pouze `kv/tikv`.

## Použití

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // Řádkové hodnoty používají kompaktní payload v2; u NULL sloupců se zaznamenává pouze ID sloupce.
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

  // Vzdálenosti se sčítají pomocí f32 podle TiKV.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Porovnatelné Datum: převrácení znaménkového bitu a normalizace plovoucího NaN, po níž následuje kladné nekonečno.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## Rozhraní

### Formát řádku v2

- `RowColumn`: ID sloupce a kompaktní payload daného sloupce; `None` označuje NULL.
- `encode_row`: pro malé řádky používá `u8`/`u16_le`; pokud ID sloupce překročí 255 nebo payload 65535 bajtů, automaticky přepne na velké řádky s `u32_le`.
- `encode_row_with_checksum_stream`: normalizované hodnoty sloupců zapisuje do proudového CRC32 vzestupně podle ID sloupce a přidá 5- nebo 9bajtový závěr; během celého procesu nealokuje žádný mezipaměťový buffer.
- `RowV2`: po rozbalení provádí binární vyhledávání podle ID sloupce; `get` i `is_null` nedeserializují ostatní sloupce; `verify_checksum_stream` znovu vypočítá kontrolní součet v proudu a porovná jej se závěrem.

### Porovnatelné Datum

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: generují porovnatelnou kódovanou klíčovou hodnotu, respektive kompaktní kódovanou hodnotu; `encode_key_li` kóduje několik hodnot po sobě.
- Kódování porovnatelných klíčů nejprve normalizuje `-0.0` na `+0.0`, poté všechny `NaN` (včetně záporných NaN) na standardní kladné `NaN` a nakonec převrátí znaménkový bit; `NaN` je proto větší než kladné nekonečno a rovno samo sobě. Kódování hodnot zachovává znaménko `-0.0` i původní payload NaN a zaručuje shodu po jednotlivých bytech s TiKV.
- Délka `COMPACT_BYTES` používá TiKVovo znaménkované zig-zag varintové kódování, nikoli bezznaménkové varintové kódování.

### Vektory

- `VectorFloat32` / `VectorFloat32Ref`: `u32_le` pro rozměr následovaný souvislými `f32_le`; prázdný vektor je `[0, 0, 0, 0]`.
- Konstrukce i dekódování striktně odmítají `NaN` i kladné a záporné nekonečno.
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: sčítají pomocí `f32` podle TiKV.
- `l2_norm`: sčítá pomocí `f64` podle pgvector.
- `cosine_distance`: pro nulový vektor vrací `NaN`.

### Logické klíče

- `encode_i64` / `decode_i64`: big-endianové celé číslo s převráceným nejvyšším znaménkovým bitem.
- Klíč řádku: `b't' || encode_i64(table_id) || b"_r" || handle`.
- Klíč indexu: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || hodnoty sloupců || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, `tail_len | 125 | 1 | 127 | u16_be(délka) | handle`; pokud délka nepřesáhne 9 bajtů, TiKV ji může nesprávně interpretovat jako staré kódování, proto se příliš krátké handle odmítají.
- `encode_scope_datum`: v režimu A se `_scope_id` kóduje jako `[0x04, u64_be(scope_id)]`; `scope_range` / `scope_index_range` udává pro daný scope polootevřený interval, přičemž horní mez `u64::MAX` je `[0x05]`.
- `encode_memcmp` / `decode_memcmp`: porovnatelné řetězce pro paměť TiKV; každých 8 bajtů tvoří jednu skupinu, doplněnou nulami a značkou `0xFF - počet doplněných bajtů`.
