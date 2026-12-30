# ultra_loglog

ไลบรารี UltraLogLog สำหรับประมาณจำนวนสมาชิก (cardinality) ที่รองรับทั้ง `no_std` และ `alloc` โดยนำการเข้ารหัสรีจิสเตอร์ 8 บิตและตัวประมาณค่า FGRA แบบ closed-form ที่ Otmar Ertl เสนอในงาน VLDB 2024 มาปรับใช้

ใช้ [fearless_simd](https://crates.io/crates/fearless_simd) เร่งความเร็วการรวมรีจิสเตอร์ด้วยการประมวลผลแบบเวกเตอร์ ใช้ [libm](https://crates.io/crates/libm) สำหรับการคำนวณทางคณิตศาสตร์แบบไม่พึ่งไลบรารีมาตรฐาน และใช้ [ihash](https://crates.io/crates/ihash) สำหรับการแฮชไบต์แบบเริ่มต้น

## การประเมินประสิทธิภาพ

ผลการวัดจริงจากการรันการทดสอบเปรียบเทียบประสิทธิภาพภายใต้การสร้างสำหรับ Apple Silicon มีดังนี้

อัตรา throughput ในการรวม (เปรียบเทียบระหว่างการประมวลผลแบบเวกเตอร์กับ implementation แบบอ้างอิงสเกลาร์):

- `p=10` (รีจิสเตอร์ขนาด 1024 ไบต์): แบบเวกเตอร์ `91.5 ns` (`11.19 GB/s`), แบบสเกลาร์ `941.9 ns`, เร่งความเร็ว `10.30x`
- `p=12` (รีจิสเตอร์ขนาด 4096 ไบต์): แบบเวกเตอร์ `370.9 ns` (`11.04 GB/s`), แบบสเกลาร์ `4150.9 ns`, เร่งความเร็ว `11.19x`
- `p=14` (รีจิสเตอร์ขนาด 16384 ไบต์): แบบเวกเตอร์ `1488.4 ns` (`11.01 GB/s`), แบบสเกลาร์ `26190.1 ns`, เร่งความเร็ว `17.60x`

อัตรา throughput ในการแทรกแบบครั้งเดียวและแบบกลุ่มสี่ทาง (แฮช 64 บิตแบบสุ่ม 1 ล้านรายการ):

- `p=10`: ครั้งเดียว `1.75 ns/op` (`570.5 M/s`), แบบกลุ่ม `1.59 ns/op` (`630.5 M/s`)
- `p=12`: ครั้งเดียว `2.32 ns/op` (`431.2 M/s`), แบบกลุ่ม `2.16 ns/op` (`463.4 M/s`)
- `p=14`: ครั้งเดียว `3.79 ns/op` (`263.6 M/s`), แบบกลุ่ม `3.44 ns/op` (`290.7 M/s`)

การประเมินความแม่นยำ (จำนวนสมาชิก `100000`, การทดลองอิสระ 256 กลุ่ม):

- `p=10` (หน่วยความจำ 1024 ไบต์): ค่าเบี่ยงเบนเฉลี่ย `-0.034%`, ค่าความคลาดเคลื่อนมาตรฐานสัมพัทธ์ที่วัดได้ `2.304%`, ค่าทางทฤษฎี `2.444%`, ค่าทางทฤษฎีของ HyperLogLog ที่ใช้หน่วยความจำเท่ากัน `3.250%`
- `p=12` (หน่วยความจำ 4096 ไบต์): ค่าเบี่ยงเบนเฉลี่ย `-0.162%`, ค่าความคลาดเคลื่อนมาตรฐานสัมพัทธ์ที่วัดได้ `1.200%`, ค่าทางทฤษฎี `1.222%`, ค่าทางทฤษฎีของ HyperLogLog ที่ใช้หน่วยความจำเท่ากัน `1.625%`

## ฟีเจอร์

- ช่วงพารามิเตอร์ความแม่นยำถูกจำกัดไว้ที่ `4..=20` หากเกินขอบเขตหรือความแม่นยำไม่ตรงกัน จะคืนค่าข้อผิดพลาดอย่างชัดเจน
- รีจิสเตอร์ขนาดหนึ่งไบต์เข้ารหัสตามรูปแบบ `(k << 2) | h` โดย `0` หมายถึงช่องว่าง 6 บิตบนบันทึกลำดับหลัก และ 2 บิตล่างบันทึกบิตประวัติรอง
- การแทรกและการรวมใช้กฎการเปลี่ยนสถานะรีจิสเตอร์ชุดเดียวกัน ซึ่งสอดคล้องกับกฎการสลับที่ กฎการเปลี่ยนกลุ่ม และกฎการเป็นสมาชิกในตัวเอง
- แกนการรวมใช้คำสั่งเวกเตอร์แบบไม่มี branch ซึ่งให้ผลลัพธ์เทียบเท่ากับ implementation แบบอ้างอิงสเกลาร์ในระดับไบต์
- มีรูปแบบการ serialize ในตัวพร้อมค่า magic number, เวอร์ชัน, ฟิลด์สำรอง และการตรวจสอบความถูกต้องของรีจิสเตอร์ รองรับการประมาณค่าโดยตรงผ่านมุมมองการยืมแบบ zero-copy
- implementation ด้วย Rust ที่ปลอดภัยโดยสมบูรณ์ ไม่มีการใช้ `unsafe`

## ตัวอย่างการใช้งาน

```rust
use ultra_loglog::{UltraLogLog, UltraLogLogRef};

fn main() {
  let mut left = UltraLogLog::new(12).expect("valid precision");
  let mut right = UltraLogLog::new(12).expect("valid precision");

  // เขียนชุดคีย์ที่มีส่วนตัดกันลงในสเก็ตช์อิสระสองชุด
  for id in 0..50_000u64 {
    let key = format!("user:{id}");
    left.add_key(key.as_bytes());
  }
  for id in 25_000..75_000u64 {
    let key = format!("user:{id}");
    right.add_key(key.as_bytes());
  }

  let est_left = left.estimate();
  let est_right = right.estimate();

  // ใช้การรวมรีจิสเตอร์แบบเวกเตอร์
  left.merge(&right).expect("matching precision");
  let est_merged = left.estimate();

  // ทำการ serialize และตรวจสอบ/อ่านผ่านมุมมองการยืมแบบ zero-copy
  let raw = left.to_bytes();
  let view = UltraLogLogRef::from_bytes(&raw).expect("valid bytes");
  assert_eq!(view.precision(), left.precision());
  assert_eq!(view.as_bytes(), left.as_bytes());

  println!(
    "p={} reg_bytes={} serialized_bytes={}",
    left.precision(),
    left.len(),
    raw.len()
  );
  println!(
    "left={est_left:.1} (actual=50000) right={est_right:.1} (actual=50000) merged={est_merged:.1} (actual=75000)"
  );
}
```

## คำอธิบายอินเทอร์เฟซ

- `MIN_PRECISION`, `MAX_PRECISION`, `HEADER_LEN`: ค่าคงที่สำหรับขอบเขตความแม่นยำและความยาวส่วนหัวของการ serialize
- `UltraLogLog`: สเก็ตช์ประมาณจำนวนสมาชิกแบบปรับเปลี่ยนได้ มีเมธอด `new`, `add_hash`, `add_key`, `add_hash_batch`, `merge`, `estimate`, `precision`, `len`, `is_empty`, `clear`, `as_bytes`, `to_bytes`, `from_bytes`, `as_ref`
- `UltraLogLogRef`: มุมมองอ่านอย่างเดียวแบบ zero-copy ที่สร้างจากไบต์ที่ serialize แล้ว มีเมธอด `from_bytes`, `precision`, `estimate`, `as_bytes`, `is_empty`
- `merge_bytes`: ฟังก์ชันรวมไบต์รีจิสเตอร์แบบ in-place โดยใช้คำสั่งเวกเตอร์
- `merge_bytes_scalar`, `merge_reg_scalar`: ฟังก์ชันรวมแบบอ้างอิงสเกลาร์ ใช้สำหรับการตรวจสอบความเทียบเท่าและการเปรียบเทียบประสิทธิภาพ
- `Error`: enum ข้อผิดพลาดที่คืนค่าเมื่อการตรวจสอบพารามิเตอร์ การรวม หรือการ deserialize ล้มเหลว ซึ่ง implement `Display` และ `core::error::Error`
