# anydb_tuple

ຊັ້ນການເຂົ້າລະຫັດ/ຖອດລະຫັດລະຫວ່າງຄ່າຂອງ PostgreSQL ແລະ ຮູບແບບການຈັດເກັບຂໍ້ມູນ TiKV 9: Row Format v2, comparable Datum, `VectorFloat32` ແລະ ກີ່ສຳພາດແບບເຫຼືອສາຍ.

ເຄື່ອງຈັກດຳເນີນການສະເພາະທີ່, ການຈັດເກັບຂໍ້ມູນແບບໂຣວຂອງ TiKV ແລະ Coprocessor DAG ລ້ວນແຕ່ໃຊ້ຊັ້ນນີ້ຮ່ວມກັນ, ເຊິ່ງຮັບປະກັນຄວາມສອດຄ່ອງກັນແບບໄບຕໍ່ໄບລະຫວ່າງການຂຽນ ແລະ ການອ່ານ. ກີ່ຈະເປັນກີ່ສຳພາດແບບເຫຼືອສາຍສະເໝີ; ສ່ວນຕໍ່ໜ້າ `x{keyspace}` ຈະຖືກເພີ່ມເຂົ້າ ຫຼື ຖອດອອກໂດຍ `kv/tikv` ເທົ່ານັ້ນ.

## ການນຳໃຊ້

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // ຄ່າໃນໂຣວໃຊ້ພາຍຫຼັງ v2 ແບບກະທັດຮັດ; ຖັນທີ່ເປັນ NULL ຈະບັນທຶກພຽງແຕ່ ID ຂອງຖັນເທົ່ານັ້ນ.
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

  // ເຄີເນີນຂອງໄລຍະທາງຈະສະສົມໃນ f32, ຄືກັບໃນ TiKV.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Comparable Datum: ບິດສັນຍານຈະຖືກກັບ; ຄ່າ NaN ຂອງຈຸດທົດລອງຈະຖືກປັບໃຫ້ເປັນມາດຕະຖານ ເພື່ອຈັດລຽງໃຫ້ຢູ່ເໜືອຄ່າອະນັນບວກ.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## ສ່ວນຕໍ່ລາຍ

### Row Format v2

- `RowColumn`: ID ຂອງຖັນ ແລະ ພາຍຫຼັງແບບກະທັດຮັດ; `None` ໝາຍເຖິງ NULL.
- `encode_row`: ໂຣວຂະໜາດນ້ອຍໃຊ້ `u8`/`u16_le`; ເມື່ອ ID ຂອງຖັນສູງກວ່າ 255 ຫຼື ພາຍຫຼັງມີຂະໜາດເກີນ 65535 ໄບ, ມັນຈະປ່ຽນໄປໃຊ້ `u32_le` ສຳລັບໂຣວຂະໜາດໃຫຍ່ໂດຍອັດຕະໂນມັດ.
- `encode_row_with_checksum_stream`: ຂຽນຄ່າຖັນທີ່ປັບໃຫ້ເປັນມາດຕະຖານຕາມລຳດັບ ID ຂອງຖັນຈາກໜ້ອຍໄປຫາຫຼາຍເຂົ້າໄປໃນ CRC32 ແບບສະໄຕຣມ໌, ເພີ່ມສ່ວນຕໍ່ທ້າຍ 5 ໄບ ຫຼື 9 ໄບ, ແລະ ບໍ່ຈັດສັນບັບເຟີກາງໃດໆຕະຫຼອດຂະບວນການ.
- `RowV2`: ຫຼັງຈາກການວິເຄາະແລ້ວ, ຈະດຳເນີນການຄົ້ນຫາແບບທະວີຄູນຕາມ ID ຂອງຖັນ; `get` ແລະ `is_null` ຈະບໍ່ຖອດລະຫັດຖັນອື່ນໆ. `verify_checksum_stream` ຈະຄຳນວນຄ່າ checksum ໃໝ່ໃນຮູບແບບສະໄຕຣມ໌ ແລະ ທຽບກັບສ່ວນຕໍ່ທ້າຍ.

### Comparable Datum

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: ສ້າງການເຂົ້າລະຫັດກີ່ທີ່ສາມາດທຽບກັນໄດ້ ແລະ ການເຂົ້າລະຫັດຄ່າແບບກະທັດຮັດຕາມລຳດັບ; `encode_key_li` ເຂົ້າລະຫັດຫຼາຍຄ່າຕໍ່ເນື່ອງກັນ.
- ການເຂົ້າລະຫັດຄີແທ້ນອນ ຈະປັບໃຫ້ຄືກັນ `-0.0` ໃຫ້ເປັນ `+0.0` ກ່ອນ, ຈາກນັ້ນປັບໃຫ້ຄືກັນ `NaN` ທັງໝົດ (ລວມທັງ negative NaN) ໃຫ້ເປັນ `NaN` ທາງບວກແບບປະກອບດ້າຍ, ແລະສຸດທ້າຍກໍປ່ຽນບິດສັນຍານ; ດັ່ງນັ້ນ `NaN` ຈະສູງກວ່າ positive infinity ແລະເທົ່າກັບຕົນເອງ. ການເຂົ້າລະຫັດຄ່າ ຈະຮັກສາສັນຍານຂອງ `-0.0` ແລະ NaN payload ແມ່ນຕົ້ນ, ເພື່ອຮັບປະກັນຄວາມສອດຄ່ອງ byte-for-byte ກັບ TiKV.
- ຄວາມຍາວໃນ `COMPACT_BYTES` ໃຊ້ signed zig-zag varint ຂອງ TiKV, ບໍ່ແມ່ນ unsigned varint.

### ເວັກເຕີ

- `VectorFloat32` / `VectorFloat32Ref`: ຂະໜາດ `u32_le` ຕິດຕາມດ້ວຍຄ່າ `f32_le` ຕໍ່ເນື່ອງ; ເວັກເຕີຄົບ ແມ່ນ `[0, 0, 0, 0]`.
- ການສ້າງ ແລະ ການ decod ຈະຢຸດເຊັກ `NaN` ແລະ positive/negative infinity ຢ່າງແດງເງິນ.
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: ລວບຄູ່ໃນ `f32`, ຈັງໆດັ່ງໃນ TiKV.
- `l2_norm`: ລວບຄູ່ໃນ `f64`, ຈັງໆດັ່ງໃນ pgvector.
- `cosine_distance`: ຕາຍກັບ `NaN` ສຳລັບເວັກເຕີເສີ່ຣ໌.

### ຄີໂລຈິກ

- `encode_i64` / `decode_i64`: ເລກບໍລິສັບ big-endian ທີ່ປ່ຽນບິດສັນຍານທີ່ສູງສຸດ.
- ຄີແຖວ: `b't' || encode_i64(table_id) || b"_r" || handle`.
- ຄີ index: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || column_values || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, ເຂົ້າລະຫັດເປັນ `tail_len | 125 | 1 | 127 | u16_be(length) | handle`; ເມື່ອຄວາມຍາວແມ່ນ 9 ຄືນ ຫຼືນ້ອຍກວ່າ, TiKV ອາດຈະອ່ານຜິດເປັນການເຂົ້າລະຫັດແບບດຶງດາຍ, ດັ່ງນັ້ນ handle ທີ່ສັ້ນເກີນໄປຈະຖືກຢຸດ.
- `encode_scope_datum`: ໃນ Mode A, `_scope_id` ຖືກເຂົ້າລະຫັດເປັນ `[0x04, u64_be(scope_id)]`; `scope_range` / `scope_index_range` ເກີດຜົນເປັນຊ່ວງບໍ່ປິດ (half-open interval) ສຳລັບ scope ດັ່ງກ່າວ, ໂດຍມີຂອບເຂດເທິງຂອງ `u64::MAX` ຖືກເຂົ້າລະຫັດເປັນ `[0x05]`.
- `encode_memcmp` / `decode_memcmp`: ຂໍ້ຄວາມທີ່ສາມາດທຽບເທົ່າໄດ້ໃນໜ່ວຍຄວາມຈຳຂອງ TiKV, ຈັດກຸ່ມເປັນບລັອກຂະໜາດ 8 ໄບ, ເຕີມສູນ (zero-padded), ແລະ ຕາມດ້ວຍຕົວຊີ້ບອກ `0xFF - pad_bytes`.
