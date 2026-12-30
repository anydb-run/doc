# myers_dist

ไลบรารีระยะการแก้ไขแบบบิตขนานของ Myers และระยะ Levenshtein หนักน้ำหนักแบบแถบของ Ukkonen ที่รองรับ `no_std` พร้อมการตัดตัวนำหน้าและตัวลงท้ายส่วนที่ใช้ร่วมกันโดยอิงจาก [fearless_simd](https://crates.io/crates/fearless_simd)

กรณีต้นทุนเท่ากันใช้เส้นทาง Myers บิตขนาน กรณีน้ำหนักกำหนดเองที่ไม่เป็นลบและการตัดที่ค่าขีดจำกัดใช้ Ukkonen Dynamic Programming แถบแบบอสมมาตร ความหมายสอดคล้องกับ PostgreSQL `levenshtein` และ `levenshtein_less_equal`

## การทดสอบประสิทธิภาพ

สภาพแวดล้อมการทดสอบคือ Apple M2 Max ทดสอบจริงด้วยโปรไฟล์ `bench` (optimization สำหรับ full link) ตรวจสอบลายนิ้วมือผ่านทุกเส้นทางได้ผลลัพธ์ตรงกัน

- ความยาว ASCII 16: Myers 63.12 ns, Dynamic Programming แบบสเกลาร์ 250.68 ns (เร็วขึ้น 3.97 เท่า)
- ความยาว ASCII 64: Myers 277.41 ns, Dynamic Programming แบบสเกลาร์ 3581.13 ns (เร็วขึ้น 12.91 เท่า)
- ความยาว ASCII 128: Myers 857.79 ns, Dynamic Programming แบบสเกลาร์ 18604.90 ns (เร็วขึ้น 21.69 เท่า)
- ความยาว ASCII 255: Myers 2176.60 ns, Dynamic Programming แบบสเกลาร์ 69448.55 ns (เร็วขึ้น 31.91 เท่า)
- ความยาว Unicode 16: สไลซ์อักขระ 80.02 ns, สตริง 122.71 ns, Dynamic Programming แบบสเกลาร์ 337.07 ns (เร็วขึ้น 4.21 เท่า)
- ความยาว Unicode 64: สไลซ์อักขระ 369.12 ns, สตริง 650.58 ns, Dynamic Programming แบบสเกลาร์ 4393.22 ns (เร็วขึ้น 11.90 เท่า)
- ความยาว Unicode 128: สไลซ์อักขระ 1620.96 ns, สตริง 1163.87 ns, Dynamic Programming แบบสเกลาร์ 18795.30 ns (เร็วขึ้น 11.60 เท่า)
- ความยาว Unicode 255: สไลซ์อักขระ 3309.11 ns, สตริง 4949.59 ns, Dynamic Programming แบบสเกลาร์ 72872.69 ns (เร็วขึ้น 22.02 เท่า)
- ตัวนำหน้าส่วนที่ใช้ร่วมกัน 256 ไบต์ (ไม่ตรงตำแหน่ง 240): เส้นทางเวกเตอร์ 6.69 ns, เส้นทางสเกลาร์ 95.93 ns (เร็วขึ้น 14.33 เท่า)

## คุณสมบัติ

- ตัวนำหน้าและตัวลงท้ายส่วนที่ใช้ร่วมกันถูกตัดด้วย SIMD ก่อน สตริง UTF-8 จะหดตามขอบเขตอักขระ ลดความยาวการคำนวณหลัก
- ต้นทุนเท่ากันใช้อัลกอริทึม Myers บิตขนาน: อินพุตสั้นใช้เส้นทางคำเดียว อินพุตขนาดกลางใช้บล็อกหลายคำบนสแต็ก อินพุตยาวมากใช้ heap allocation เมื่อเปิด `alloc`
- รองรับน้ำหนักการแทรก ลบ และเปลี่ยนที่ไม่เป็นลบใดๆ พร้อมการตัดที่ค่าขีดจำกัด จำกัดความกว้างตามการเลื่อนแนวทแยงจริง จัดการต้นทุนศูนย์และน้ำหนักแบบอสมมาตรได้ถูกต้อง
- การ implement Rust แบบ safe ล้วน ไม่มี `unsafe` เลย แม้ปิด `alloc` ก็ยังทำงานแบบไม่มี allocations ภายใน capacity ของสแต็กได้

## ตัวอย่างการใช้งาน

```rust
use myers_dist::{
  Cost, common_prefix_len, common_suffix_len, edit_bytes, try_distance_str,
  try_distance_str_less_equal, try_edit_str,
};

fn main() {
  // ระยะการแก้ไขไบต์ต้นทุนเท่ากัน (Myers บิตขนาน)
  let d_bytes = edit_bytes(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  assert_eq!(d_bytes, 3);

  // ความยาวตัวนำหน้าและตัวลงท้ายส่วนที่ใช้ร่วมกันแบบ SIMD
  let prefix = common_prefix_len(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  let suffix = common_suffix_len(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  println!("unit_bytes={d_bytes} common_prefix={prefix} common_suffix={suffix}");

  // ระยะการแก้ไข Unicode ของสตริง UTF-8
  let d_uni = try_edit_str("中文测试前缀_甲乙丙_后缀", "中文测试前缀_甲丁丙戊_后缀").expect("valid");
  assert_eq!(d_uni, 2);
  println!("unit_unicode={d_uni}");

  // ระยะ Levenshtein หนักน้ำหนักที่สอดคล้องกับความหมายของ PostgreSQL
  let cost = Cost::try_new(2, 3, 5).expect("non-negative costs");
  let d_weighted = try_distance_str("kitten", "sitting", cost).expect("valid");
  let d_capped = try_distance_str_less_equal("kitten", "sitting", cost, 6).expect("valid");
  println!("weighted={d_weighted} capped_at_6={d_capped}");
  assert_eq!(d_capped, 7);

  // ปฏิเสธน้ำหนักติดลบ
  assert!(Cost::try_new(1, -1, 1).is_err());
}
```

## คำอธิบายอินเทอร์เฟซ

- `Cost`: โครงสร้างน้ำหนักการดำเนินการที่ไม่เป็นลบ มีฟิลด์ `ins`, `del`, `sub` และ `UNIT`, `new`, `try_new`, `is_unit`
- `Error`: enum ความผิดพลาด ครอบคลุม `NegativeCost`, `InputTooLong`, `Overflow` implement `Display` และ `core::error::Error`
- `edit_bytes`: ระยะการแก้ไขสไลซ์ไบต์ต้นทุนเท่ากัน (ต้องเปิด feature `alloc`)
- `try_edit_bytes`, `try_edit_chars`, `try_edit_str`: ระยะการแก้ไขต้นทุนเท่ากันที่คืนค่าความผิดพลาดได้ รองรับการใช้งาน `no_std` แบบไม่มี allocations
- `try_distance_bytes`, `try_distance_chars`, `try_distance_str`: ระยะการแก้ไขหนักน้ำหนักที่แม่นยำสำหรับน้ำหนักไม่เป็นลบใดๆ
- `try_distance_bytes_less_equal`, `try_distance_chars_less_equal`, `try_distance_str_less_equal`: ระยะการแก้ไขหนักน้ำหนักพร้อมการตัดที่ค่าขีดจำกัด คืนค่า `min(distance, max_d + 1)`
- `common_prefix_len`, `common_suffix_len`: คำนวณความยาวตัวนำหน้าและตัวลงท้ายไบต์ส่วนที่ใช้ร่วมกันที่ยาวที่สุดด้วยคำสั่งเวกเตอร์
