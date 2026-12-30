# anydb_tuple

The encoding/decoding layer between PostgreSQL values and the unified key-value storage format (row format v2, Comparable Datum, `VectorFloat32`, and relative logical keys).

Both the local execution engine and the key-value storage backend share this layer, guaranteeing byte-level consistency between writes and reads. Keys are always relative logical keys; the `x{keyspace}` prefix is injected or stripped by the shared `KeyspaceCodec`.

## Usage

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // Row values use the compact v2 payload; NULL columns only record the column ID.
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

  // Distance kernels accumulate in f32.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Comparable Datum: the sign bit is inverted; floating-point NaN is normalized to sort above positive infinity.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## Interfaces

### Row Format v2

- `RowColumn`: the column ID and its compact payload; `None` represents NULL.
- `encode_row`: small rows use `u8`/`u16_le`; when a column ID exceeds 255 or a payload exceeds 65535 bytes, it automatically switches to the large-row format `u32_le`.
- `encode_row_with_checksum_stream`: writes normalized column values in ascending column ID order into a streaming CRC32, appending a 5-byte or 9-byte tail, without allocating any intermediate buffers.
- `RowV2`: after parsing, performs binary search by column ID; `get` and `is_null` do not deserialize other columns. `verify_checksum_stream` recomputes the checksum in a streaming fashion and compares it against the tail checksum.

### Key-Value Encoding

- `encode_key` and `decode_key` handle order-preserving keys. `encode_key_li` encodes multiple fields in a single pass. `encode_value` and `decode_value` handle compact values. Each decoder rejects the tag reserved for the other category; an empty byte string also requires full encoding.
- `key_datum_len` and `value_datum_len` locate the next field directly. Decimal length includes the header and the full payload; a truncated input returns an error.
- Key encoding normalizes positive and negative zero as well as all NaNs; in sort order, NaNs rank above positive infinity. Value encoding preserves the negative-zero sign and the original bits of NaNs.

### Vectors

- `VectorFloat32` / `VectorFloat32Ref`: composed of a `u32_le` dimension followed by consecutive `f32_le` values; an empty vector is `[0, 0, 0, 0]`.
- Construction and decoding strictly reject `NaN` and positive/negative infinity.
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: accumulate in `f32` in element order so that a changed summation order does not produce different local versus pushed-down results.
- `l2_norm` reads little-endian bytes directly via `vec_dist::l2_norm_f32_le`, accumulating in `f64`, with no copying or alignment required. Callers propagate length errors with `l2_norm()?`.
- `cosine_distance`: returns `NaN` for zero vectors.

### Logical Keys

- Table numbers and index numbers are encoded directly by `ordkey::encode_i64_arr`, which flips the sign bit and writes the value as big-endian bytes. `decode_i64` reads the first eight bytes of the input and reconstructs the number.
- `record_prefix_arr` builds the row prefix on the stack. A row key is composed, in order, of `b't'`, the table number, `b"_r"`, and the row handle.
- An index key is composed, in order, of `b't'`, the table number, `b"_i"`, the index number, the column value, and an optional row handle.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, encoded as `tail_len | 125 | 1 | 127 | u16_be(length) | handle`. The tag plus the `u16_be(length)` header, not the total width, separates lawful short handles from legacy nine-byte payloads. The empty-string handle stays three bytes (`0x01 0x00 0x00`) and forms a nine-byte value that decodes; a zero-byte handle, a mismatched declared length and a truncated frame are rejected on both write and read.
- `encode_memcmp` / `decode_memcmp`: memory-comparable strings, chunked in 8-byte units with zero padding for the remainder, followed by a `0xFF - pad_bytes` marker.
