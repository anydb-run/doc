# anydb_tuple

ชั้นเข้ารหัสและถอดรหัสระหว่างค่าของ PostgreSQL กับรูปแบบการจัดเก็บของ TiKV 9: Row Format v2, Datum ที่เปรียบเทียบได้, `VectorFloat32` และคีย์เชิงตรรกะแบบสัมพัทธ์

เอนจินประมวลผลภายใน, การจัดเก็บแถวของ TiKV และ Coprocessor DAG ต่างใช้ชั้นนี้ร่วมกัน เพื่อให้แน่ใจว่าการเขียนและการอ่านจะสอดคล้องกันทุกไบต์ คีย์ทั้งหมดเป็นคีย์เชิงตรรกะแบบสัมพัทธ์ ส่วนคำนำหน้า `x{keyspace}` จะถูกแทรกหรือถอดออกโดย `kv/tikv` เท่านั้น

## การใช้งาน

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // ค่าแถวใช้ข้อมูล v2 แบบกระชับ ส่วนคอลัมน์ที่เป็น NULL จะบันทึกเฉพาะ ID ของคอลัมน์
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

  // ระยะห่างถูกคำนวณโดยการบวกสะสมด้วย f32 ตามที่ TiKV ใช้
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Datum ที่เปรียบเทียบได้: พลิกบิตเครื่องหมาย และ NaN ของเลขทศนิยมจะถูกทำให้เป็นมาตรฐานแล้วจัดให้อยู่เหนือค่าบวกอนันต์
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## อินเทอร์เฟซ

### รูปแบบแถว v2

- `RowColumn`: ID ของคอลัมน์และข้อมูลแบบกระชับหนึ่งคอลัมน์ `None` หมายถึง NULL
- `encode_row`: แถวขนาดเล็กจะใช้ `u8`/`u16_le` แต่เมื่อ ID ของคอลัมน์เกิน 255 หรือข้อมูลเกิน 65535 ไบต์ จะเปลี่ยนไปใช้แถวขนาดใหญ่ `u32_le` โดยอัตโนมัติ
- `encode_row_with_checksum_stream`: เขียนค่าคอลัมน์ที่ปรับให้เป็นมาตรฐานตามลำดับ ID ของคอลัมน์ที่เพิ่มขึ้นไปยัง CRC32 แบบสตรีม แล้วต่อท้ายด้วย 5 หรือ 9 ไบต์ โดยไม่มีการจัดสรรบัฟเฟอร์กลางตลอดกระบวนการ
- `RowV2`: หลังจากถอดรหัสแล้วจะค้นหาแบบทวิภาคตาม ID ของคอลัมน์ `get` และ `is_null` จะไม่ทำการดีซีเรียลไลซ์คอลัมน์อื่น `verify_checksum_stream` จะคำนวณค่า CRC32 ซ้ำแบบสตรีมและเปรียบเทียบกับส่วนท้าย

### Datum ที่เปรียบเทียบได้

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`
- `encode_key` / `encode_value`: สร้างการเข้ารหัสคีย์ที่เปรียบเทียบได้และการเข้ารหัสค่าแบบกระชับตามลำดับ `encode_key_li` จะเข้ารหัสค่าหลายค่าต่อเนื่องกัน
- การเข้ารหัสคีย์ที่เปรียบเทียบได้จะปรับ `-0.0` ให้เป็น `+0.0` ก่อน จากนั้นทำให้ `NaN` ทั้งหมด (รวมถึง NaN ติดลบ) เป็นมาตรฐาน `NaN` แบบบวก แล้วจึงพลิกบิตเครื่องหมาย ด้วยเหตุนี้ `NaN` จึงมีค่ามากกว่าบวกอนันต์และเท่ากับตัวมันเอง ส่วนการเข้ารหัสค่าจะคงบิตเครื่องหมายของ `-0.0` และข้อมูลดั้งเดิมของ NaN ไว้ ซึ่งสอดคล้องกับ TiKV ทุกไบต์
- ความยาวของ `COMPACT_BYTES` ใช้ zig-zag varint แบบมีเครื่องหมายของ TiKV ไม่ใช่ varint แบบไม่มีเครื่องหมาย

### เวกเตอร์

- `VectorFloat32` / `VectorFloat32Ref`: มิติแบบ `u32_le` พร้อมด้วย `f32_le` ที่ต่อเนื่องกัน เวกเตอร์ว่างคือ `[0, 0, 0, 0]`
- การสร้างและการถอดรหัสจะปฏิเสธ `NaN` และค่าบวก/ลบอนันต์อย่างเคร่งครัด
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: คำนวณโดยการบวกสะสมด้วย `f32` ตามที่ TiKV ใช้
- `l2_norm`: คำนวณโดยการบวกสะสมด้วย `f64` ตามที่ pgvector ใช้
- `cosine_distance`: คืนค่า `NaN` หากเป็นเวกเตอร์ศูนย์

### คีย์เชิงตรรกะ

- `encode_i64` / `decode_i64`: จำนวนเต็มแบบ big-endian ที่พลิกบิตเครื่องหมายสูงสุด
- คีย์แถว: `b't' || encode_i64(table_id) || b"_r" || handle`
- คีย์ดัชนี: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || ค่าคอลัมน์ || [handle]`
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, `tail_len | 125 | 1 | 127 | u16_be(ความยาว) | handle`; หากความยาวไม่เกิน 9 ไบต์ TiKV จะอ่านผิดว่าเป็นการเข้ารหัสแบบเก่า ดังนั้นจึงปฏิเสธ handle ที่สั้นเกินไป
- `encode_scope_datum`: การเข้ารหัส `_scope_id` ของ Mode A คือ `[0x04, u64_be(scope_id)]` ส่วน `scope_range` / `scope_index_range` จะระบุช่วงกึ่งเปิดของ scope นั้น โดยขอบเขตบนที่เป็น `u64::MAX` คือ `[0x05]`
- `encode_memcmp` / `decode_memcmp`: สตริงที่เปรียบเทียบได้ในหน่วยความจำของ TiKV แบ่งเป็นกลุ่มละ 8 ไบต์ เติมศูนย์และใส่เครื่องหมาย `0xFF - จำนวนไบต์ที่เติม`
