# anydb_tuple

ຊັ້ນການເຂົ້າລະຫັດ-ຖອດລະຫັດລະຫວ່າງຄ່າ PostgreSQL ແລະ ຮູບແບບການຈັດເກັບຂໍ້ມູນ TiKV 9: Row Format v2, Datum ທີ່ສາມາດທຽບເທົ່າໄດ້, `VectorFloat32` ແລະ ກີ່ເລົ່າສຳພັດ.

ເຄື່ອງຈັກດຳເນີນການພາຍໃນ, ການຈັດເກັບແບບ Row ຂອງ TiKV ແລະ Coprocessor DAG ໃຊ້ຊັ້ນນີ້ຮ່ວມກັນ, ເພື່ອຮັບປະກັນວ່າການຂຽນ ແລະ ການອ່ານຈະຄືກັນທຸກໄບ. ກີ່ທັງໝົດແມ່ນກີ່ເລົ່າສຳພັດ, ສ່ວນຄ່າເລີ່ມຕົ້ນ `x{keyspace}` ຈະຖືກເພີ່ມເຂົ້າ ຫຼື ຖອດອອກໂດຍ `kv/tikv` ເທົ່ານັ້ນ.

## ການນຳໃຊ້

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // ຄ່າຂອງ Row ໃຊ້ພາຍຫຼັງ v2 ແບບກະທັດຮັດ, ຄົລຳ NULL ຈະບັນທຶກພຽງ ID ຂອງຄົລຳ.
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

  // ຄ່າແກນໄລຍະຫ່າງໃຊ້ f32 ບວກລວມຕາມ TiKV.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Datum ທີ່ສາມາດທຽບເທົ່າໄດ້: ກັບດ້ານບິດສັນຍານ, NaN ຂອງຈຳນວນທົດສະຫຼາຍຈະຖືກຈັດຮູບໃຫ້ເປັນມາດຕະຖານແລ້ວວາງໄວ້ເທິງຄ່າອະນັນບວກ.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## ສ່ວນຕໍ່ໂຍກ

### ຮູບແບບ Row v2

- `RowColumn`: ID ຂອງຄົລຳ ແລະ ພາຍຫຼັງແບບກະທັດຮັດ, `None` ໝາຍຄວາມ NULL.
- `encode_row`: Row ແບບນ້ອຍໃຊ້ `u8`/`u16_le`, ເມື່ອ ID ຂອງຄົລຳເກີນ 255 ຫຼື ພາຍຫຼັງເກີນ 65535 ໄບ, ຈະປ່ຽນໄປໃຊ້ Row ແບບໃຫຍ່ `u32_le` ໂດຍອັດຕະໂນມັດ.
- `encode_row_with_checksum_stream`: ຂຽນຄ່າຄົລຳທີ່ຈັດຮູບແລ້ວຕາມລຳດັບ ID ຂຶ້ນໄປສູ່ CRC32 ແບບສະໄຕຣມ, ຕໍ່ທ້າຍ 5 ຫຼື 9 ໄບ, ໂດຍບໍ່ຈັດສັນບັບເອີກາງເລີຍ.
- `RowV2`: ຫຼັງຈາກຖອດແລ້ວຈະຄົ້ນຫາດ້ວຍການຄົ້ນຫາແບບເບື້ອງຄູ່ຕາມ ID ຂອງຄົລຳ, `get` ແລະ `is_null` ຈະບໍ່ຖອດລະຫັດຄົລຳອື່ນ; `verify_checksum_stream` ຈະຄຳນວນ CRC ໃໝ່ແບບສະໄຕຣມ ແລະ ທຽບກັບຄ່າທ້າຍ.

### Datum ທີ່ສາມາດທຽບເທົ່າໄດ້

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: ສ້າງການເຂົ້າລະຫັດກີ່ທີ່ສາມາດທຽບເທົ່າໄດ້ ແລະ ການເຂົ້າລະຫັດຄ່າແບບກະທັດຮັດຕາມລຳດັບ; `encode_key_li` ຈະເຂົ້າລະຫັດຄ່າຫຼາຍຄ່າຢ່າງຕໍ່ເນື່ອງ.
- ການເຂົ້າລະຫັດກີ່ທີ່ສາມາດທຽບເທົ່າໄດ້ຈະຈັດ `-0.0` ໃຫ້ເປັນ `+0.0` ກ່ອນ, ຈາກນັ້ນຈັດ `NaN` ທັງໝົດ (ລວມທັງ NaN ລົບ) ໃຫ້ເປັນ `NaN` ມາດຕະຖານບວກ, ແລະ ສຸດທ້າຍກັບດ້ານບິດສັນຍານ; ດັ່ງນັ້ນ `NaN` ຈະໃຫຍ່ກວ່າຄ່າອະນັນບວກ ແລະ ເທົ່າກັບຕົວມັນເອງ. ການເຂົ້າລະຫັດຄ່າຈະຮັກສາບິດສັນຍານຂອງ `-0.0` ແລະ ພາຍຫຼັງ NaN ດັ້ງເດີມໄວ້, ເພື່ອໃຫ້ຄືກັນທຸກໄບກັບ TiKV.
- ຄວາມຍາວຂອງ `COMPACT_BYTES` ໃຊ້ zig-zag varint ແບບມີສັນຍານຂອງ TiKV, ບໍ່ແມ່ນ varint ແບບບໍ່ມີສັນຍານ.

### ເວັກເຕີ

- `VectorFloat32` / `VectorFloat32Ref`: ມີມິຕິ `u32_le` ຕາມດ້ວຍ `f32_le` ຕໍ່ເນື່ອງ, ເວັກເຕີເປົ່າແມ່ນ `[0, 0, 0, 0]`.
- ການສ້າງ ແລະ ການຖອດລະຫັດຈະປະຕິເສດ `NaN` ແລະ ຄ່າອະນັນບວກ-ລົບຢ່າງເຂັ້ມງວດ.
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: ບວກລວມດ້ວຍ `f32` ຕາມ TiKV.
- `l2_norm`: ບວກລວມດ້ວຍ `f64` ຕາມ pgvector.
- `cosine_distance`: ເວັກເຕີສູນຈະສົ່ງຄືນ `NaN`.

### ກີ່ເລົ່າ

- `encode_i64` / `decode_i64`: ຈຳນວນນິຍາມແບບ big-endian ທີ່ກັບດ້ານບິດສັນຍານສູງສຸດ.
- ກີ່ຂອງ Row: `b't' || encode_i64(table_id) || b"_r" || handle`.
- ກີ່ຂອງດັດຊະນີ: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || ຄ່າຄົລຳ || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, `tail_len | 125 | 1 | 127 | u16_be(ຄວາມຍາວ) | handle`; ເມື່ອຄວາມຍາວບໍ່ເກີນ 9 ໄບ, TiKV ຈະອ່ານຜິດເປັນການເຂົ້າລະຫັດແບບເກົ່າ, ດັ່ງນັ້ນຈຶ່ງປະຕິເສດ handle ທີ່ສັ້ນເກີນໄປ.
- `encode_scope_datum`: ການເຂົ້າລະຫັດ `_scope_id` ຂອງ Mode A ແມ່ນ `[0x04, u64_be(scope_id)]`; `scope_range` / `scope_index_range` ຈະກຳນົດຊ່ວງແບບເປີດຂອງ scope ນັ້ນ, ຂອບເຂດເທິງ `u64::MAX` ແມ່ນ `[0x05]`.
- `encode_memcmp` / `decode_memcmp`: ຂໍ້ຄວາມທີ່ສາມາດທຽບເທົ່າໄດ້ໃນໜ່ວຍຄວາມຈຳຂອງ TiKV, ແບບກຸ່ມລະ 8 ໄບ, ເພີ່ມສູນຕາມ ແລະ ຂຽນຄ່າ `0xFF - ຈຳນວນໄບທີ່ເຕີມ` ເປັນຕົວໝາຍ.
