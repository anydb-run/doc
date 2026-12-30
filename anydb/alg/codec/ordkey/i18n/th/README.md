# ordkey

ไลบรารีเข้ารหัสคีย์ทูเพิลแบบหนึ่งต่อหนึ่งที่รักษาลำดับ สำหรับเอนจินจัดเก็บข้อมูล ชั้นดัชนี และเมทาดาตาของอ็อบเจกต์ รองรับ `no_std` และ Rust ที่ปลอดภัยโดยสมบูรณ์ ใช้ [fearless_simd](https://crates.io/crates/fearless_simd) เร่งความเร็วการสแกนไบต์ศูนย์และการกลับบิต

เป็นไปตามคุณสมบัติแบบอินเจกทีฟ คุณสมบัติไม่มีคำนำหน้า และอิสอมอร์ฟิซึมที่รักษาลำดับอย่างเคร่งครัด การเชื่อมต่อทูเพิลใดๆ สามารถถอดรหัสกลับได้อย่างเป็นเอกลักษณ์ โดยไม่มีตัวคั่นแบบฮิวริสติกหรือการคาดเดาแบบตัดทอน

## คุณสมบัติ

- การแมปลำดับเต็มของค่าตัวเลขความกว้างคงที่: รองรับจำนวนเต็มไม่มีเครื่องหมาย จำนวนเต็มมีเครื่องหมายแบบกลับบิตเครื่องหมาย เลขทศนิยม IEEE-754 แบบลำดับเต็ม และค่าบูลีน พร้อมทั้งรองรับรูปแบบลดลงอย่างเคร่งครัดด้วยการกลับบิต
- การเข้ารหัสไบต์ความยาวแปรผันแบบหลบไบต์ศูนย์: ลำดับเพิ่มขึ้นจะหลบ `0x00` เป็น `0x00 0xFF` และลงท้ายด้วย `0x00 0x00` ข้อมูลที่ไม่มีไบต์ศูนย์ตามปกติเพิ่มค่าใช้จ่ายเพียง 2 ไบต์ ส่วนลำดับลดลงจะเป็นค่าคอมพลีเมนต์ตามบิตที่แม่นยำ
- ขอบเขตบนของคำนำหน้าที่แม่นยำ: `prefix_end` และ `bytes_prefix_bounds` คำนวณขอบเขตบนที่ไม่ทับซ้อนกันที่เล็กที่สุด ข้อมูลที่เป็น `0xFF` ทั้งหมดคืนค่า `None` อย่างชัดเจน เพื่อหลีกเลี่ยงการวนกลับโดยไม่รู้ตัว
- การถอดรหัสตามข้อกำหนดอย่างเคร่งครัด: `KeyCursor` และตัวถอดรหัสไบต์จะปฏิเสธการตัดทอน การหลบหลักที่ไม่ถูกต้อง ค่าบูลีนที่ไม่ถูกต้อง และไบต์ส่วนเกินท้าย
- ไม่ใช้ `unsafe` เลย สามารถรันในสภาพแวดล้อม `no_std` พร้อม `alloc` ได้

## ตัวอย่างการใช้งาน

```rust
use ordkey::{KeyCursor, KeyEncoder, bytes_prefix_bounds};

fn main() {
  // เข้ารหัสทูเพิลเวอร์ชันของอ็อบเจกต์แบบผสม: (แท็กโดเมน, หมายเลขบัคเก็ต, คีย์อ็อบเจกต์, แทมป์สแตมป์แบบลดลง)
  let domain: u8 = 0x11;
  let bucket_id: u64 = 42;
  let object_key = b"photos/2026/a\x00b.jpg";
  let hlc_ts: u64 = 1_765_000_000_000;

  let encoded = KeyEncoder::new()
    .u8(domain)
    .u64(bucket_id)
    .bytes(object_key)
    .u64_desc(hlc_ts)
    .finish();

  let mut cur = KeyCursor::new(&encoded);
  assert_eq!(cur.u8().expect("domain"), domain);
  assert_eq!(cur.u64().expect("bucket_id"), bucket_id);
  assert_eq!(cur.bytes().expect("object_key"), object_key);
  assert_eq!(cur.u64_desc().expect("hlc_ts"), hlc_ts);
  cur.finish().expect("no trailing bytes");

  // คำนวณช่วงคำนำหน้าแบบกึ่งเปิดที่แม่นยำ เพื่อรองรับการสแกนแบบข้ามที่ยุบตัวคั่น
  let head = KeyEncoder::new().u8(domain).u64(bucket_id).finish();
  let (lo, hi) = bytes_prefix_bounds(&head, b"photos/2026/").expect("finite bounds");
  assert!(lo <= encoded && encoded < hi);

  println!(
    "encoded_len={} bounds=[{}, {})",
    encoded.len(),
    lo.len(),
    hi.len()
  );
}
```

## คำอธิบายอินเทอร์เฟซ

- `KeyEncoder`: ตัวเข้ารหัสทูเพิลแบบต่อเนื่อง รองรับรูปแบบเพิ่มขึ้นและลดลงของประเภทพื้นฐาน รวมถึงการเขียนสตริงไบต์ลงท้ายและคำนำหน้าที่ยังไม่ลงท้าย
- `KeySink`：การนามธรรมของเอาต์พุตตัวเข้ารหัส ค่าเริ่มต้นคือ `Vec<u8>`
- `KeyCursor`：ตัวถอดรหัสแบบลำดับ zero-copy โดย `finish` ตรวจสอบอย่างเข้มงวดว่าไม่มีไบต์ค้างอยู่ที่ท้าย
- `encode_bytes`、`encode_bytes_prefix`、`encode_bytes_desc`、`encode_bytes_desc_prefix`、`decode_bytes`、`decode_bytes_desc`：ฟังก์ชันเข้ารหัส/ถอดรหัสฟิลด์ไบต์อิสระ
- `prefix_end`、`prefix_end_into`、`prefix_end_in_place`、`next_key`、`bytes_prefix_bounds`：ฟังก์ชันขอบบนกึ่งเปิดของคำนำหน้าอย่างแม่นยำ การ increment ในที่ ตัวถัดไปโดยตรง และการคำนวณช่วง
- `encode_*_arr`、`encode_*_desc_arr`、`decode_*_arr`、`decode_*_desc_arr`：ฟังก์ชันเข้ารหัส/ถอดรหัสอาร์เรย์สแต็กขนาดคงที่แบบ zero-allocation
- `first_byte`、`first_zero`、`last_non_byte`、`invert_copy`：ฟังก์ชันช่วยสแกนไบต์แบบเวกเตอร์และการกลับบิต
- `Error`：enum ข้อผิดพลาดเข้ารหัส/ถอดรหัส implement `Display` และ `core::error::Error`
