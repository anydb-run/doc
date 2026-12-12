# anydb_tuple

The encoding/decoding layer between PostgreSQL values and TiKV 9 storage format: Row Format v2, comparable Datum, `VectorFloat32`, and relative logical keys.

The local execution engine, TiKV row storage, and Coprocessor DAG all share this layer, guaranteeing byte-for-byte consistency between writes and reads. Keys are always relative logical keys; the `x{keyspace}` prefix is injected or stripped only by `kv/tikv`.

## Usage

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // Row values use compact v2 payloads; NULL columns record only the column ID.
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

  // Distance kernels accumulate in f32, as in TiKV.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Comparable Datum: sign bit is flipped; floating-point NaN is normalized to sort above positive infinity.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## Interfaces

### Row Format v2

- `RowColumn`: a column's ID and compact payload; `None` denotes NULL.
- `encode_row`: small rows use `u8`/`u16_le`; when a column ID exceeds 255 or a payload exceeds 65535 bytes, it automatically switches to large-row `u32_le`.
- `encode_row_with_checksum_stream`: writes normalized column values in ascending column-ID order into a streaming CRC32, appends a 5-byte or 9-byte trailer, and allocates no intermediate buffer throughout.
- `RowV2`: after parsing, performs binary search by column ID; `get` and `is_null` do not deserialize other columns. `verify_checksum_stream` recomputes the checksum in a streaming fashion and compares it against the trailer.

### Comparable Datum

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: generate comparable key encoding and compact value encoding, respectively; `encode_key_li` encodes multiple values consecutively.
- Comparable key encoding first normalizes `-0.0` to `+0.0`, then normalizes all `NaN` (including negative NaN) to the canonical positive `NaN`, and finally flips the sign bit; thus `NaN` compares greater than positive infinity and equal to itself. Value encoding preserves the sign of `-0.0` and the original NaN payload, ensuring byte-for-byte consistency with TiKV.
- The length in `COMPACT_BYTES` uses TiKV's signed zig-zag varint, not an unsigned varint.

### Vectors

- `VectorFloat32` / `VectorFloat32Ref`: `u32_le` dimension followed by contiguous `f32_le` values; an empty vector is `[0, 0, 0, 0]`.
- Construction and decoding strictly reject `NaN` and positive/negative infinity.
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: accumulate in `f32`, as in TiKV.
- `l2_norm`: accumulates in `f64`, as in pgvector.
- `cosine_distance`: returns `NaN` for zero vectors.

### Logical Keys

- `encode_i64` / `decode_i64`: big-endian integers with the most-significant sign bit flipped.
- Row key: `b't' || encode_i64(table_id) || b"_r" || handle`.
- Index key: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || column_values || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, encoded as `tail_len | 125 | 1 | 127 | u16_be(length) | handle`; when the length is 9 bytes or fewer, TiKV may misread it as the legacy encoding, so overly short handles are rejected.
- `encode_scope_datum`: in Mode A, `_scope_id` is encoded as `[0x04, u64_be(scope_id)]`; `scope_range` / `scope_index_range` yields the half-open interval for that scope, with an upper bound of `u64::MAX` encoded as `[0x05]`.
- `encode_memcmp` / `decode_memcmp`: TiKV in-memory comparable strings, grouped in 8-byte blocks, zero-padded, and followed by a `0xFF - pad_bytes` marker.
