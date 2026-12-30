# anydb_tuple

ชั้นการเข้ารหัส/ถอดรหัสระหว่างค่าของ PostgreSQL กับรูปแบบการจัดเก็บของ TiKV 9 (รูปแบบแถว v2, Comparable Datum, `VectorFloat32` และคีย์เชิงตรรกะสัมพัทธ์)

เอนจินประมวลผลภายใน การจัดเก็บแถวของ TiKV และ Coprocessor DAG ต่างก็ใช้ชั้นนี้ร่วมกัน เพื่อให้แน่ใจว่าไบต์ที่เขียนและอ่านจะสอดคล้องกันทีละไบต์ คีย์จะเป็นคีย์เชิงตรรกะสัมพัทธ์เสมอ ส่วนคำนำหน้า `x{keyspace}` จะถูกแทรกหรือตัดออกโดย `kv/tikv` เท่านั้น

## วิธีใช้งาน

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // ค่าแถวใช้ข้อมูลส่วนท้ายแบบ v2 ที่กระชับ ส่วนคอลัมน์ที่เป็น NULL จะบันทึกเพียง ID ของคอลัมน์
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

  // ระยะทางจะถูกรวมด้วย f32 ซึ่งสอดคล้องกับ TiKV
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Comparable Datum: พลิกบิตเครื่องหมาย; ค่า NaN ของเลขทศนิยมจะถูกทำให้เป็นมาตรฐานเพื่อให้เรียงอยู่เหนือค่าบวกอนันต์
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## อินเทอร์เฟซ

### Row Format v2

- `RowColumn`: ID ของคอลัมน์และข้อมูลส่วนท้ายแบบกระชับ; `None` หมายถึง NULL
- `encode_row`: แถวขนาดเล็กจะใช้ `u8`/`u16_le`; เมื่อ ID ของคอลัมน์เกิน 255 หรือข้อมูลส่วนท้ายเกิน 65535 ไบต์ จะเปลี่ยนไปใช้รูปแบบแถวขนาดใหญ่ `u32_le` โดยอัตโนมัติ
- `encode_row_with_checksum_stream`: เขียนค่าคอลัมน์ที่ทำให้เป็นมาตรฐานแล้วตามลำดับ ID ที่เพิ่มขึ้นไปยัง CRC32 แบบสตรีม จากนั้นต่อท้ายด้วย 5 หรือ 9 ไบต์ โดยไม่มีการจัดสรรบัฟเฟอร์กลางตลอดกระบวนการ
- `RowV2`: หลังจากวิเคราะห์แล้วจะทำการค้นหาแบบทวิภาคตาม ID ของคอลัมน์; `get` และ `is_null` จะไม่ทำการดีซีเรียลไลซ์คอลัมน์อื่น `verify_checksum_stream` จะคำนวณค่าตรวจสอบซ้ำแบบสตรีมและเปรียบเทียบกับค่าตรวจสอบท้ายแถว

### Comparable Datum

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`
- `encode_key` / `encode_value`: สร้างการเข้ารหัสคีย์ที่เปรียบเทียบได้และการเข้ารหัสค่าแบบกระชับตามลำดับ; `encode_key_li` สามารถเข้ารหัสค่าหลายค่าต่อเนื่องกันได้
- การเข้ารหัสคีย์ที่เปรียบเทียบได้จะเริ่มจากการทำให้ `-0.0` เป็นมาตรฐานเป็น `+0.0` จากนั้นทำให้ค่า `NaN` ทั้งหมด (รวมถึง NaN ติดลบ) เป็นมาตรฐานเป็น NaN บวกแบบมาตรฐาน และสุดท้ายพลิกบิตเครื่องหมาย; ดังนั้น `NaN` จึงมีค่ามากกว่าบวกอนันต์และเท่ากับตัวมันเอง ส่วนการเข้ารหัสค่าจะคงบิตเครื่องหมายของ `-0.0` และข้อมูลส่วนท้ายของ NaN ดั้งเดิมไว้ เพื่อให้แน่ใจว่าสอดคล้องกับ TiKV ทีละไบต์
- ความยาวใน `COMPACT_BYTES` ใช้จำนวนเต็มแบบแปรผันซิกแซกที่มีเครื่องหมายของ TiKV ไม่ใช่จำนวนเต็มแบบแปรผันที่ไม่มีเครื่องหมาย

### เวกเตอร์

- `VectorFloat32` / `VectorFloat32Ref`: ประกอบด้วยมิติ `u32_le` ตามด้วยค่า `f32_le` ต่อเนื่องกัน; เวกเตอร์ว่างคือ `[0, 0, 0, 0]`
- ระหว่างการสร้างและถอดรหัสจะปฏิเสธค่า `NaN` และค่าบวก/ลบอนันต์อย่างเคร่งครัด
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: สอดคล้องกับ TiKV โดยใช้การรวมด้วย `f32`
- `l2_norm`: สอดคล้องกับ pgvector โดยใช้การรวมด้วย `f64`
- `cosine_distance`: คืนค่า `NaN` สำหรับเวกเตอร์ศูนย์

### คีย์เชิงตรรกะ

- `encode_i64` / `decode_i64`: เป็นจำนวนเต็มแบบ big-endian และบิตเครื่องหมายที่มีนัยสำคัญสูงสุดจะถูกพลิก
- คีย์แถว: `b't' || encode_i64(table_id) || b"_r" || handle`
- คีย์ดัชนี: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || column_values || [handle]`
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1` ซึ่งเข้ารหัสเป็น `tail_len | 125 | 1 | 127 | u16_be(length) | handle`; เมื่อความยาวเป็น 9 ไบต์หรือน้อยกว่า TiKV อาจอ่านผิดว่าเป็นการเข้ารหัสเวอร์ชันเก่า ดังนั้น handle ที่สั้นเกินไปจะถูกปฏิเสธ
- `encode_memcmp` / `decode_memcmp`: สตริงที่เปรียบเทียบได้ในหน่วยความจำของ TiKV จะถูกแบ่งเป็นบล็อกขนาด 8 ไบต์ ส่วนที่ไม่ครบจะถูกเติมด้วยศูนย์ แล้วตามด้วยมาร์กเกอร์ `0xFF - pad_bytes`
