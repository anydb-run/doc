# anydb_tuple

ເຊັ້ນ encode/decode ລະຫວ່າງຄ່າຂອງ PostgreSQL ແລະ ຮູບແບບ storage ຂອງ TiKV 9 (row format v2, Comparable Datum, `VectorFloat32` ແລະ relative logical key).

Local execution engine, TiKV row storage ແລະ Coprocessor DAG ທັງໝົດແບ່ງປັນເຊັ້ນນີ້, ເຊິ່ງຮັບປະກັນ byte-level consistency ລະຫວ່າງ write ແລະ read. ແປງເປັນ relative logical key ສະເໝີ; prefix `x{keyspace}` ຖືກ inject ຫຼື strip ໂດຍ `kv/tikv` ເທົ່ານັ້ນ.

## ການໃຊ້

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // Row values ໃຊ້ compact payload v2; NULL columns ບັນທຶກ column ID ເທົ່ານັ້ນ.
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

  // Distance kernels accumulate ດ້ວຍ f32, ສະໝັກກັບ TiKV.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Comparable Datum: sign bit ຖືກ flip; float NaN ຖືກ normalize ໃຫ້ sort ໃຈກວ່າ positive infinity.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## ສ່ວນຕໍ່ລາຍ

### Row Format v2

- `RowColumn`: column ID ແລະ compact payload; `None` ແທນ NULL.
- `encode_row`: small rows ໃຊ້ `u8`/`u16_le`; ເມື່ອ column ID ຈະກວ່າ 255 ຫຼື payload ຈະກວ່າ 65535 bytes, ຈະ auto-switch ເປັນ large row format `u32_le`.
- `encode_row_with_checksum_stream`: ລາຍ normalized column values ຕາມ column ID ascending ເຂົ້າ streaming CRC32, ເພີ່ມ tail 5 ຫຼື 9 bytes, ບໍ່ allocate intermediate buffer ທົ່ວໆ.
- `RowV2`: ຫຼັງຈາກ parse, ໃຊ້ binary search ໂດຍ column ID; `get` ແລະ `is_null` ບໍ່ deserialize column ແອນ. `verify_checksum_stream` ຄິດ checksum ໃໝ່ ໂດຍ streaming ແລ້ວ compare ກັບ tail checksum.

### Comparable Datum

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: ເຮັດ comparable key encoding ແລະ compact value encoding ແຕ່; `encode_key_li` ສາມາດ encode ຄ່າຫຼາຍໆຕົວຕໍ່ເນື່ອງ.
- Comparable key encoding ຈະ normalize `-0.0` ໃຫ້ເປັນ `+0.0` ກ່ອນ, ຈາກນັ້ນ normalize NaN ທັງໝົດ (ລວມ negative NaN) ໃຫ້ເປັນ canonical positive `NaN`, ແລ້ວ flip sign bit; ດັ່ງນັ້ນ `NaN` ຈະກວ່າ positive infinity ແລະ ເທົ່າກັບຕົນເອງ. Value encoding ຮັກສາ sign ຂອງ `-0.0` ແລະ raw NaN payload, ຮັບປະກັນ byte-level ສະໝັກກັບ TiKV.
- Length ໃນ `COMPACT_BYTES` ໃຊ້ signed zig-zag varint ຂອງ TiKV, ບໍ່ແມ່ນ unsigned varint.

### ເວັກເຕີ

- `VectorFloat32` / `VectorFloat32Ref`: ປະກອບດ້ວຍ `u32_le` dimension ຕໍ່ດ້ວຍ contiguous `f32_le` values; empty vector ເປັນ `[0, 0, 0, 0]`.
- ເວລາ construct ແລະ decode ຈະ strictly reject `NaN` ແລະ positive/negative infinity.
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: ສະໝັກກັບ TiKV, ໃຊ້ `f32` accumulation.
- `l2_norm`: ສະໝັກກັບ pgvector, ໃຊ້ `f64` accumulation.
- `cosine_distance`: ສຳລັບ zero vector ຈະ return `NaN`.

### ຄີໂລຈິກ

- `encode_i64` / `decode_i64`: big-endian integers, ແລະ MSB sign bit ຖືກ flip.
- ຄີແຖວ: `b't' || encode_i64(table_id) || b"_r" || handle`.
- Index key: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || column_values || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, encode ເປັນ `tail_len | 125 | 1 | 127 | u16_be(length) | handle`; ເມື່ອ length ເປັນ 9 bytes ຫຼື ນ້ອຍກວ່າ, TiKV ອາດ misread ເປັນ old encoding, ດັ່ງນັ້ນ handle ທີ່ສັ້ນເກີນຈະຖືກ reject.
- `encode_memcmp` / `decode_memcmp`: TiKV memory comparable string, chunk ເປັນ 8 bytes, ສ່ວນບໍ່ພຽງພໍຈະຖືກ zero-pad, ຕໍ່ດ້ວຍ `0xFF - pad_bytes` marker.
