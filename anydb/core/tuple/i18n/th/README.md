# anydb_tuple

เลเยอร์สำหรับเข้ารหัส/ถอดรหัสระหว่างค่าของ PostgreSQL กับรูปแบบการจัดเก็บข้อมูล TiKV 9: Row Format v2, Comparable Datum, `VectorFloat32` และคีย์เชิงตรรกะแบบสัมพัทธ์

เอนจินการประมวลผลเฉพาะที่, การจัดเก็บแถวของ TiKV และ Coprocessor DAG ต่างใช้เลเยอร์นี้ร่วมกัน โดยรับประกันความสอดคล้องกันแบบไบต์ต่อไบต์ระหว่างการเขียนและการอ่าน คีย์ทั้งหมดเป็นคีย์เชิงตรรกะแบบสัมพัทธ์เสมอ ส่วนคำนำหน้า `x{keyspace}` จะถูกแทรกหรือถอดออกโดย `kv/tikv` เท่านั้น

## การใช้งาน

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // ค่าในแถวจะใช้ข้อมูลแบบ v2 ที่กระชับ ส่วนคอลัมน์ที่เป็น NULL จะบันทึกเฉพาะ ID ของคอลัมน์เท่านั้น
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

  // เคอร์เนลคำนวณระยะทางจะสะสมค่าใน f32 เช่นเดียวกับใน TiKV
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Comparable Datum: บิตเครื่องหมายจะถูกสลับค่า ส่วนค่า NaN ของเลขทศนิยมจะถูกปรับให้เป็นมาตรฐานเพื่อให้เรียงลำดับอยู่เหนือค่าบวกอนันต์
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## อินเทอร์เฟซ

### Row Format v2

- `RowColumn`: ID ของคอลัมน์และข้อมูลแบบกระชับ; `None` หมายถึง NULL
- `encode_row`: แถวขนาดเล็กจะใช้ `u8`/`u16_le`; เมื่อ ID ของคอลัมน์เกิน 255 หรือข้อมูลเกิน 65535 ไบต์ จะเปลี่ยนไปใช้รูปแบบแถวขนาดใหญ่ `u32_le` โดยอัตโนมัติ
- `encode_row_with_checksum_stream`: เขียนค่าคอลัมน์ที่ปรับให้เป็นมาตรฐานตามลำดับ ID คอลัมน์ที่เพิ่มขึ้นเข้าไปใน CRC32 แบบสตรีม ต่อท้ายด้วยเทรเลอร์ขนาด 5 หรือ 9 ไบต์ และไม่มีการจัดสรรบัฟเฟอร์ระหว่างกลางเลยตลอดกระบวนการ
- `RowV2`: หลังจากผ่านการวิเคราะห์แล้ว จะทำการค้นหาแบบทวิภาคตาม ID คอลัมน์; `get` และ `is_null` จะไม่ถอดรหัสคอลัมน์อื่น `verify_checksum_stream` จะคำนวณค่า checksum ใหม่แบบสตรีมและเปรียบเทียบกับเทรเลอร์

### Comparable Datum

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`
- `encode_key` / `encode_value`: สร้างการเข้ารหัสคีย์ที่สามารถเปรียบเทียบได้และการเข้ารหัสค่าแบบกระชับตามลำดับ; `encode_key_li` จะเข้ารหัสค่าหลายค่าต่อเนื่องกัน
- การเข้ารหัสคีย์แบบเปรียบเทียบได้ (Comparable key encoding) จะปรับค่า `-0.0` ให้เป็น `+0.0` ก่อน จากนั้นปรับค่า `NaN` ทั้งหมด (รวมถึง NaN ติดลบ) ให้เป็นค่า `NaN` บวกตามมาตรฐาน และสุดท้ายจะกลับบิตเครื่องหมาย; ดังนั้น `NaN` จึงมีค่ามากกว่าค่าอนันต์บวกและเท่ากับตัวมันเอง ส่วนการเข้ารหัสค่า (Value encoding) จะรักษาสัญญาณของ `-0.0` และข้อมูลส่วนท้าย (payload) ของ NaN ดั้งเดิมไว้ เพื่อให้แน่ใจว่าข้อมูลจะเหมือนกันทุกไบต์กับ TiKV
- ความยาวใน `COMPACT_BYTES` ใช้ signed zig-zag varint ของ TiKV ไม่ใช่ unsigned varint

### เวกเตอร์

- `VectorFloat32` / `VectorFloat32Ref`: มิติแบบ `u32_le` ตามด้วยค่า `f32_le` ที่ต่อเนื่องกัน; เวกเตอร์ว่างคือ `[0, 0, 0, 0]`
- การสร้างและการถอดรหัสจะปฏิเสธค่า `NaN` และค่าอนันต์บวก/ลบอย่างเคร่งครัด
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: สะสมผลลัพธ์ในรูปแบบ `f32` เช่นเดียวกับใน TiKV
- `l2_norm`: สะสมผลลัพธ์ในรูปแบบ `f64` เช่นเดียวกับใน pgvector
- `cosine_distance`: คืนค่า `NaN` สำหรับเวกเตอร์ศูนย์

### คีย์เชิงตรรกะ

- `encode_i64` / `decode_i64`: จำนวนเต็มแบบ big-endian ที่กลับบิตเครื่องหมายที่มีนัยสำคัญที่สุด
- คีย์แถว: `b't' || encode_i64(table_id) || b"_r" || handle`
- คีย์ดัชนี: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || column_values || [handle]`
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1` ซึ่งเข้ารหัสเป็น `tail_len | 125 | 1 | 127 | u16_be(length) | handle`; เมื่อความยาวเป็น 9 ไบต์หรือน้อยกว่า TiKV อาจอ่านผิดว่าเป็นรูปแบบการเข้ารหัสแบบเก่า ดังนั้น handle ที่สั้นเกินไปจึงถูกปฏิเสธ
- `encode_scope_datum`: ในโหมด A `_scope_id` จะถูกเข้ารหัสเป็น `[0x04, u64_be(scope_id)]`; `scope_range` / `scope_index_range` จะให้ช่วงค่าแบบเปิดปลายเดียว (half-open interval) สำหรับ scope นั้น โดยมีขอบเขตบนเป็น `u64::MAX` ซึ่งเข้ารหัสเป็น `[0x05]`
- `encode_memcmp` / `decode_memcmp`: สตริงแบบเปรียบเทียบได้ในหน่วยความจำของ TiKV จัดกลุ่มเป็นบล็อกขนาด 8 ไบต์ เติมศูนย์ให้เต็ม และตามด้วยตัวบ่งชี้ `0xFF - pad_bytes`
