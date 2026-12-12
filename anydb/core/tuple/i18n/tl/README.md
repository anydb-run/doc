# anydb_tuple

Layer ng encoding at decoding sa pagitan ng mga value ng PostgreSQL at ng storage format ng TiKV 9: Row Format v2, maihahambing na Datum, `VectorFloat32`, at mga relative logical key.

Pinagsasaluhan ng local execution engine, TiKV row storage, at Coprocessor DAG ang layer na ito upang matiyak na magkapareho ang pagsulat at pagbasa sa bawat byte. Ang lahat ng key ay relative logical key; ang `x{keyspace}` prefix ay ini-inject o inaalis lamang ng `kv/tikv`.

## Paggamit

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // Gumagamit ang mga row value ng compact v2 payload; para sa mga NULL na column, tanging ang column ID ang itinatala.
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

  // Ang distance kernel ay iniipon gamit ang f32 ayon sa TiKV.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Maihahambing na Datum: binabaligtad ang sign bit; pagkatapos i-normalize ang mga floating-point NaN, inilalagay ang mga ito sa itaas ng positive infinity.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## Interface

### Row Format v2

- `RowColumn`: column ID at compact payload ng isang column; ang `None` ay nangangahulugang NULL.
- `encode_row`: para sa maliliit na row, ginagamit ang `u8`/`u16_le`; kapag lumampas sa 255 ang column ID o lumampas sa 65535 bytes ang payload, awtomatikong lumilipat sa malaking row na `u32_le`.
- `encode_row_with_checksum_stream`: isinusulat ang mga na-normalize na column value sa isang stream-based CRC32 ayon sa pataas na pagkakasunod-sunod ng column ID, dinadagdagan ng 5 o 9 bytes na trailer, at hindi naglalaan ng anumang intermediate buffer sa buong proseso.
- `RowV2`: pagkatapos i-parse, nagsasagawa ng binary search ayon sa column ID; hindi dine-deserialize ng `get` at `is_null` ang ibang mga column; muling kinakalkula at ikinukumpara ng `verify_checksum_stream` ang trailer sa pamamagitan ng stream.

### Maihahambing na Datum

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: bumubuo ng maihahambing na key encoding at compact value encoding ayon sa pagkakasunod-sunod; patuloy na nag-e-encode ang `encode_key_li` ng maraming value.
- Sa maihahambing na key encoding, unang ini-normalize ang `-0.0` sa `+0.0`, pagkatapos ay ini-normalize ang lahat ng `NaN` (kasama ang negatibong NaN) sa positibong standard na `NaN`, at sa huli ay binabaligtad ang sign bit; kaya naman, mas malaki ang `NaN` kaysa sa positive infinity at katumbas nito ang sarili nito. Pinapanatili ng value encoding ang sign ng `-0.0` at ang orihinal na NaN payload, na nagiging byte-for-byte na katugma ng TiKV.
- Ginagamit ng haba ng `COMPACT_BYTES` ang signed zig-zag varint ng TiKV, hindi ang unsigned varint.

### Vector

- `VectorFloat32` / `VectorFloat32Ref`: `u32_le` na dimensyon kasama ang magkakasunod na `f32_le`; ang isang empty vector ay `[0, 0, 0, 0]`.
- Mahigpit na tinatanggihan ng construction at decoding ang `NaN` at ang positive at negative infinity.
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: iniipon gamit ang `f32` ayon sa TiKV.
- `l2_norm`: iniipon gamit ang `f64` ayon sa pgvector.
- `cosine_distance`: nagbabalik ng `NaN` para sa zero vector.

### Logical Key

- `encode_i64` / `decode_i64`: big-endian integer kung saan binabaligtad ang pinakamataas na sign bit.
- Row key: `b't' || encode_i64(table_id) || b"_r" || handle`.
- Index key: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || column values || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, `tail_len | 125 | 1 | 127 | u16_be(length) | handle`; kapag hindi lalampas sa 9 bytes ang haba, maaaring maling mabasa ito ng TiKV bilang lumang encoding, kaya tinatanggihan ang masyadong maikling handle.
- `encode_scope_datum`: ang `_scope_id` ng Mode A ay ini-encode bilang `[0x04, u64_be(scope_id)]`; ibinibigay ng `scope_range` / `scope_index_range` ang half-open interval para sa scope na iyon, at ang upper bound ng `u64::MAX` ay `[0x05]`.
- `encode_memcmp` / `decode_memcmp`: mga memory-comparable string ng TiKV; hinahati sa mga grupo ng 8 bytes, dinadagdagan ng zero padding, at isinusulat ang markang `0xFF - bilang ng padding bytes`.
