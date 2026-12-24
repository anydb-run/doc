# anydb_tuple

Isang layer para sa pag-encode/pag-decode sa pagitan ng mga value ng PostgreSQL at ng format ng storage ng TiKV 9 (row format v2, Comparable Datum, `VectorFloat32`, at mga relative logical key).

Ibinabahagi ng local execution engine, TiKV row storage, at Coprocessor DAG ang layer na ito, kaya tinitiyak ang byte-level consistency sa pagsulat at pagbasa. Ang mga key ay palaging mga relative logical key; ang `x{keyspace}` prefix ay ipinapasok o inaalis lamang ng `kv/tikv`.

## Paggamit

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // Gumagamit ang mga row value ng compact na v2 payload; para sa mga NULL na column, ang column ID lamang ang itinatala.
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

  // Ang mga distance kernel ay iniipon gamit ang `f32`, alinsunod sa TiKV.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Comparable Datum: binabaligtad ang sign bit; ang mga floating-point NaN ay ginagawang normal upang mapuwesto sa itaas ng positive infinity.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## Mga Interface

### Row Format v2

- `RowColumn`: ang ID ng column at ang compact na payload; ang `None` ay kumakatawan sa NULL.
- `encode_row`: para sa maliliit na row, ginagamit ang `u8`/`u16_le`; kapag lumampas sa 255 ang column ID o lumampas sa 65535 bytes ang payload, awtomatikong lumilipat sa malaking row format na `u32_le`.
- `encode_row_with_checksum_stream`: isinusulat ang mga normalized na column value ayon sa pataas na pagkakasunod ng column ID sa isang stream-based na CRC32, at nagdadagdag ng 5 o 9 bytes na trailer; walang intermediate buffer na inilalaan sa buong proseso.
- `RowV2`: pagkatapos i-parse, nagsasagawa ng binary search ayon sa column ID; hindi dine-deserialize ng `get` at `is_null` ang ibang mga column. Muling kinakalkula ng `verify_checksum_stream` ang checksum sa paraang stream-based at ikinukumpara ito sa checksum sa trailer.

### Comparable Datum

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: bumubuo ng mga comparable key encoding at compact value encoding ayon sa pagkakasunod-sunod; kayang mag-encode nang sunud-sunod ng maraming value ang `encode_key_li`.
- Ang mga comparable key encoding ay unang ginagawang normal ang `-0.0` bilang `+0.0`, pagkatapos ay ginagawang normal ang lahat ng `NaN` (kabilang ang mga negative NaN) bilang isang standard na positive `NaN`, at sa huli ay binabaligtad ang sign bit; kaya naman, ang `NaN` ay mas malaki kaysa sa positive infinity at katumbas ng sarili nito. Pinapanatili naman ng value encoding ang sign ng `-0.0` at ang orihinal na NaN payload upang matiyak ang byte-by-byte na pagiging tugma sa TiKV.
- Ang mga length sa `COMPACT_BYTES` ay gumagamit ng signed zig-zag variable-length integer ng TiKV, hindi ng unsigned variable-length integer.

### Mga Vector

- `VectorFloat32` / `VectorFloat32Ref`: binubuo ng `u32_le` na dimensyon na sinusundan ng magkakasunod na `f32_le` na value; ang empty vector ay `[0, 0, 0, 0]`.
- Mahigpit na tinatanggihan ang `NaN` at ang positive/negative infinity sa pag-construct at pag-decode.
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: katulad ng TiKV, gumagamit ng `f32` accumulation.
- `l2_norm`: katulad ng pgvector, gumagamit ng `f64` accumulation.
- `cosine_distance`: nagbabalik ng `NaN` para sa zero vector.

### Mga Logical Key

- `encode_i64` / `decode_i64`: big-endian integer, at binaligtad ang pinakamahalagang sign bit.
- Row key: `b't' || encode_i64(table_id) || b"_r" || handle`.
- Index key: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || column_values || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, naka-encode bilang `tail_len | 125 | 1 | 127 | u16_be(length) | handle`; kapag 9 bytes o mas maikli ang haba, maaaring mabasa ito ng TiKV bilang lumang bersyon ng encoding, kaya tinatanggihan ang masyadong maikling handle.
- `encode_memcmp` / `decode_memcmp`: mga TiKV na memory-comparable string, hinahati sa 8-byte na mga block; ang kulang na bahagi ay pinupuno ng zero, na sinusundan ng marker na `0xFF - pad_bytes`.
