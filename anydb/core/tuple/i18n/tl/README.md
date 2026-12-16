# anydb_tuple

Ang layer ng encoding/decoding sa pagitan ng mga value ng PostgreSQL at ng TiKV 9 storage format: Row Format v2, Comparable Datum, `VectorFloat32`, at mga relative logical key.

Ang local execution engine, TiKV row storage, at Coprocessor DAG ay parehong gumagamit ng layer na ito, na tinitiyak ang byte-for-byte na pagkakapareho sa pagitan ng mga write at read. Ang mga key ay palaging mga relative logical key; ang `x{keyspace}` prefix ay idinaragdag o inaalis lamang ng `kv/tikv`.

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

  // Ang mga distance kernel ay naiipon bilang f32, tulad ng sa TiKV.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Comparable Datum: binabaligtad ang sign bit; ang floating-point NaN ay nino-normalize para ma-sort nang mas mataas kaysa sa positive infinity.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## Mga Interface

### Row Format v2

- `RowColumn`: ang ID ng isang column at ang compact payload nito; ang `None` ay nangangahulugang NULL.
- `encode_row`: para sa maliliit na row, gumagamit ng `u8`/`u16_le`; kapag lumampas sa 255 ang column ID o lumampas sa 65535 bytes ang payload, awtomatiko itong lumilipat sa `u32_le` para sa malalaking row.
- `encode_row_with_checksum_stream`: isinusulat ang mga normalized na column value ayon sa pataas na pagkakasunod-sunod ng column ID sa isang streaming CRC32, nagdadagdag ng 5-byte o 9-byte na trailer, at hindi gumagawa ng anumang intermediate buffer sa buong proseso.
- `RowV2`: pagkatapos i-parse, nagsasagawa ng binary search ayon sa column ID; hindi dine-deserialize ng `get` at `is_null` ang ibang mga column. Muling kinakalkula ng `verify_checksum_stream` ang checksum sa paraang streaming at ikinukumpara ito sa trailer.

### Comparable Datum

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: bumubuo ng comparable key encoding at compact value encoding, ayon sa pagkakasunod-sunod; ini-encode ng `encode_key_li` ang maraming value nang magkakasunod.
- Ang comparable key encoding ay unang nagpo-normalize ng `-0.0` tungo sa `+0.0`, pagkatapos ay nagpo-normalize ng lahat ng `NaN` (kabilang ang negatibong NaN) tungo sa canonical na positibong `NaN`, at sa wakas ay binaligtad ang sign bit; kaya ang `NaN` ay mas malaki kaysa sa positibong infinity at katumbas ng sarili nito. Pinapanatili ng value encoding ang sign ng `-0.0` at ang orihinal na payload ng NaN, upang tiyakin ang byte-for-byte na pagkakasunod sa TiKV.
- Ang haba sa `COMPACT_BYTES` ay gumagamit ng signed zig-zag varint ng TiKV, hindi ng unsigned varint.

### Mga Vector

- `VectorFloat32` / `VectorFloat32Ref`: `u32_le` na dimensyon na sinusundan ng magkakasunod na `f32_le` na value; ang walang laman na vector ay `[0, 0, 0, 0]`.
- Mahigpit na tinatanggihan ng construction at decoding ang `NaN` at ang positibo/negatibong infinity.
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: iniipon sa `f32`, katulad ng sa TiKV.
- `l2_norm`: iniipon sa `f64`, katulad ng sa pgvector.
- `cosine_distance`: nagbabalik ng `NaN` para sa mga zero vector.

### Mga Logical Key

- `encode_i64` / `decode_i64`: mga big-endian na integer kung saan binaligtad ang pinakamahalagang sign bit.
- Row key: `b't' || encode_i64(table_id) || b"_r" || handle`.
- Index key: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || column_values || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, na naka-encode bilang `tail_len | 125 | 1 | 127 | u16_be(length) | handle`; kapag ang haba ay 9 bytes o mas kaunti, maaaring maling mabasa ito ng TiKV bilang legacy encoding, kaya tinatanggihan ang masyadong maikling handle.
- `encode_scope_datum`: sa Mode A, ang `_scope_id` ay naka-encode bilang `[0x04, u64_be(scope_id)]`; ang `scope_range` / `scope_index_range` ay nagbibigay ng half-open na interval para sa scope na iyon, kung saan ang upper bound na `u64::MAX` ay naka-encode bilang `[0x05]`.
- `encode_memcmp` / `decode_memcmp`: mga in-memory na comparable string ng TiKV, na pinagsama-sama sa mga 8-byte na bloke, nilagyan ng zero padding, at sinusundan ng marker na `0xFF - pad_bytes`.
