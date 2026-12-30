# vacuum_filter

ฟิลเตอร์สุญญากาศแบบไดนามิก (Dynamic Vacuum Filter) รองรับการทำงานเขียน สอบถาม และลบภายใต้โหลดสูง ออกแบบมาสำหรับสภาพแวดล้อม `no_std` และงานประมวลผลเวกเตอร์แบบพกพา

ใช้การระบุตำแหน่ง Alternate Range และการแมปอินวอลิวชันแบบสมมาตรจาก Wang & Zhou (VLDB) รองรับการใช้อัตราการใช้สล็อตสูงในขณะที่ยังรักษา locality อยู่ หากโซ่การขับไล่ (eviction chain) เกินขีดจำกัด จะย้อนกลับ (rollback) การแทนที่ทั้งหมดตามลำดับย้อนกลับและคืนค่า `Error::Full` เพื่อให้แน่ใจว่าคีย์ที่เขียนแล้วจะไม่สูญหาย

ให้ `Vf8` และ `Vf16` ที่มีความกว้าง fingerprint ต่างกัน ทั้งสองมีเคอร์เนลจับคู่ถังเวกเตอร์ที่ปราศจาก `unsafe` ในตัว; ในสภาพแวดล้อม `no_std` จะใช้แบ็กเอนด์ baseline ของแพลตฟอร์มเป้าหมายโดยอัตโนมัติ

${ ./bench.md }

## การใช้

```rust
use vacuum_filter::{Error, Vf8, Vf16};

fn main() -> Result<(), Error> {
  let mut vf8 = Vf8::with_capacity(1_024);
  for key in [b"alpha".as_slice(), b"beta", b"gamma", b"delta"] {
    vf8.insert_key(key)?;
  }
  assert!(vf8.contains_key(b"beta"));
  assert!(!vf8.contains_key(b"epsilon"));

  // ลบคีย์หนึ่งคีย์ คีย์อื่นที่เขียนไว้แล้วยังเข้าถึงได้
  assert!(vf8.delete_key(b"beta"));
  assert!(!vf8.contains_key(b"beta"));
  assert!(vf8.contains_key(b"alpha"));

  // การสอบถามแบบ batch ใช้ค่า hash ล่วงหน้าที่เตรียมไว้ซ้ำ และใช้การจับคู่เวกเตอร์แบบสลับ (interleaved)
  let probe_li = [
    ihash::hash64(b"alpha"),
    ihash::hash64(b"gamma"),
    ihash::hash64(b"epsilon"),
  ];
  let mut out = [false; 3];
  vf8.contains_batch(&probe_li, &mut out);
  assert_eq!(out, [true, true, false]);

  // Vf16 ลดอัตรา false positive อินเทอร์เฟซสมมาตรกับ Vf8
  let mut vf16 = Vf16::with_capacity(1_024);
  let h = ihash::hash64(b"omega");
  vf16.insert_hash(h)?;
  assert!(vf16.contains_hash(h));

  println!(
    "vf8 len={} load={:.4} bytes={}, vf16 len={} bytes={}",
    vf8.len(),
    vf8.load_factor(),
    vf8.bytes(),
    vf16.len(),
    vf16.bytes()
  );
  Ok(())
}
```

## อินเทอร์เฟซ

`Vf8` และ `Vf16` เปิดชุดเมธอดที่สมมาตรกัน:

- `with_capacity(item_n)`: จัดสรรอาร์เรย์ถังตามความจุเป้าหมาย จัดการขอบเขตความจุว่างและความจุขนาดเล็กมากให้อัตโนมัติ
- `insert_hash(hash)` / `insert_key(key)`: เขียนค่า hash ล่วงหน้าหรือคีย์ต้นฉบับ; เมื่อ eviction เกินขีดจำกัด จะ rollback ครบทุกขั้นตอนและคืนค่า `Error::Full`
- `contains_hash(hash)` / `contains_key(key)`: จับคู่ช่อง fingerprint ในถังหลักและถังสำรองแบบขนาน
- `contains_batch(hash_li, out)`: สอบถามแบบ batch ตาม prefix ร่วมของสไลซ์อินพุตและเอาต์พุต
- `delete_hash(hash)` / `delete_key(key)`: ลบสำเนา fingerprint ที่ตรงกันหนึ่งตัว คืนค่าว่าลบสำเร็จหรือไม่
- `len()` / `is_empty()` / `capacity()` / `load_factor()` / `bytes()`: อ่านสถานะปัจจุบันและค่าใช้จ่ายพื้นที่จัดเก็บ fingerprint
- `clear()`: ล้างช่องทั้งหมดและรักษาลำดับความจำที่จัดสรรไว้

## ประเภทข้อผิดพลาด

- `Error::Full`: ถึงขีดจำกัด eviction ไม่สามารถ insert ต่อได้ rollback เสร็จสมบูรณ์แล้ว
- `Error::CapacityOverflow`: การคำนวณความจุเกินขอบเขตหน่วยความจำที่ address ได้

## ฟีเจอร์และการพึ่งพา

เปิดใช้ฟีเจอร์ `std` โดยค่าเริ่มต้น เพื่อเปิด runtime dispatch คำสั่งเวกเตอร์; เมื่อปิดฟีเจอร์ค่าเริ่มต้นจะพึ่งพาเฉพาะ `alloc` เท่านั้น

- [ihash](https://crates.io/crates/ihash): การคำนวณ hash ของคีย์ต้นฉบับ
- [fearless_simd](https://crates.io/crates/fearless_simd): การจับคู่เวกเตอร์ที่ปลอดภัยและพกพาได้
