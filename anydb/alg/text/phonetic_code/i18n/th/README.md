# phonetic_code

ไลบรารีอัลกอริทึมเข้ารหัสเสียงแบบคลาสสิกสำหรับ `no_std` ที่ไม่มีการพึ่งพาภายนอก โดยมีกฎและลำดับผลลัพธ์ที่สอดคล้องกับ PostgreSQL `contrib/fuzzystrmatch` อย่างสมบูรณ์ ประกอบด้วย Soundex, Metaphone แบบรหัสเดียว, Double Metaphone และรหัสเสียงหกตำแหน่งของ Daitch-Mokotoff。

- [คุณสมบัติ](#คุณสมบัติ)
- [ตัวอย่างการใช้งาน](#ตัวอย่างการใช้งาน)
- [รายละเอียดอินเทอร์เฟซ](#รายละเอียดอินเทอร์เฟซ)

## คุณสมบัติ

- ไม่มีการพึ่งพาภายนอกและไม่ใช้โค้ด `unsafe` เลย ต้องใช้เพียง `core` และ `alloc` เท่านั้น
- `soundex` คืนค่ารหัสขนาดสี่ไบต์ หากไม่มีตัวอักษร ASCII จะคืนค่าไบต์ศูนย์สี่ตัว พฤติกรรมสอดคล้องกับ PostgreSQL
- `soundex_difference` นับจำนวนตำแหน่งที่รหัส Soundex ทั้งสองตรงกันในระดับบิต (ในช่วง `0..=4`)
- `metaphone` ตรวจสอบข้อจำกัดความยาว 255 ไบต์ของทั้งอินพุตและเอาต์พุตอย่างเข้มงวด และคืนค่าข้อผิดพลาดผ่าน `PhoneticErr`
- `double_metaphone` แปลงรหัส UTF-8 ของ `Ç`/`ç` และ `Ñ`/`ñ` พร้อมกำจัดการชนกันของไบต์เริ่มต้นที่ไม่ใช่ละติน แล้วคืนค่ารหัสหลักสี่ไบต์พร้อมรหัสทางเลือกที่อาจแตกต่างกัน (ถ้ามี)
- `daitch_mokotoff` แบ่งข้อมูลตามกฎการจัดกลุ่มด้วยไบต์เริ่มต้น และแสดงรหัสเสียงหกตำแหน่งทั้งหมดตามลำดับการท่องต้นไม้ของ PostgreSQL

## ตัวอย่างการใช้งาน

```rust
use phonetic_code::{
  PhoneticErr, daitch_mokotoff, double_metaphone, metaphone, soundex, soundex_difference,
};

fn main() {
  // คำนวณรหัส Soundex ขนาดสี่ไบต์และความคล้ายคลึงในระดับบิต。
  assert_eq!(&soundex("Robert"), b"R163");
  assert_eq!(&soundex("Ashcraft"), b"A226");
  assert_eq!(soundex("123!"), [0, 0, 0, 0]);
  assert_eq!(soundex_difference("Anne", "Ann"), 4);
  assert_eq!(soundex_difference("Anne", "Andrew"), 2);

  // คำนวณ Metaphone แบบรหัสเดียว พร้อมตรวจสอบข้อจำกัด 255 ไบต์และผลลัพธ์ที่ไม่ใช่ศูนย์。
  assert_eq!(metaphone("GUMBO", 4), Ok(String::from("KM")));
  assert_eq!(metaphone("WHALE", 4), Ok(String::from("HL")));
  assert_eq!(metaphone("WHALE", 0), Err(PhoneticErr::ZeroOutputLen));

  // คำนวณรหัสหลักของ Double Metaphone, รหัสทางเลือกที่อาจแตกต่างกัน และผลของการปรับมาตรฐาน UTF-8。
  assert_eq!(double_metaphone("gumbo"), (String::from("KMP"), None));
  assert_eq!(
    double_metaphone("Smith"),
    (String::from("SM0"), Some(String::from("XMT")))
  );
  assert_eq!(double_metaphone("Niño"), (String::from("NN"), None));
  assert_eq!(double_metaphone("สวัสดี"), (String::new(), None));

  // แสดงผลรหัสเสียง Daitch-Mokotoff หกตำแหน่งตามลำดับของ PostgreSQL。
  assert_eq!(
    daitch_mokotoff("Halberstadt"),
    vec![*b"587943", *b"587433"]
  );
  assert!(daitch_mokotoff("!!!").is_empty());
}
```

## รายละเอียดอินเทอร์เฟซ

- `soundex(input: &str) -> [u8; 4]`: สร้างรหัส Soundex ขนาดสี่ไบต์ (หากไม่มีตัวอักษร ASCII จะคืนค่า `[0; 4]`)
- `soundex_difference(left: &str, right: &str) -> u8`: คำนวณจำนวนตำแหน่งที่รหัส Soundex ทั้งสองตรงกัน (ในช่วง `0..=4`)
- `metaphone(input: &str, max_output_len: usize) -> Result<String, PhoneticErr>`: สร้าง Metaphone แบบรหัสเดียว โดยจำกัดอินพุตและเอาต์พุตไม่ให้เกิน 255 ไบต์
- `double_metaphone(input: &str) -> (String, Option<String>)`: สร้างรหัสหลักสี่ไบต์พร้อมรหัสทางเลือกที่อาจแตกต่างกัน (ถ้ามี)
- `daitch_mokotoff(input: &str) -> Vec<[u8; 6]>`: สร้างรหัสเสียง Daitch-Mokotoff หกตำแหน่งทั้งหมดตามลำดับของ PostgreSQL
- `PhoneticErr`: enum สำหรับข้อผิดพลาด ประกอบด้วย `InputTooLong`, `OutputTooLong` และ `ZeroOutputLen` โดย implement `Display` และ `core::error::Error`
