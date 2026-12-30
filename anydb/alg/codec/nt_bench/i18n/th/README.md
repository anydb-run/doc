# nt_bench

เมื่อประเมิน parser และไลบรารี serialization การนับเฉพาะเวลาที่ใช้ไม่สามารถสะท้อนแรงกดดันด้านหน่วยความจำจาก heap allocation ได้

`nt_bench` คือเกณฑ์เปรียบเทียบสำหรับ [`nt_syntax`](https://atomgit.com/anydb/alg-codec/tree/main/nt_syntax) และ [`serde_nt`](https://atomgit.com/anydb/alg-codec/tree/main/serde_nt)

ใช้ [`nested-text`](https://docs.rs/nested-text) เป็น baseline วัดเวลาเฉลี่ยและจำนวน heap allocation ต่อการดำเนินการพร้อมกัน

ก่อนสิ้นสุด benchmark ตรวจสอบข้ามผล deserialization และ serialization round-trip เพื่อสร้างความมั่นใจว่าความหมายของทั้งสองฝ่ายสอดคล้องกัน

## การใช้งาน

```bash
cargo run --profile bench -p nt_bench
```

ตัวอย่างสร้างในหน่วยความจำ: dict แบบฝังตัว 200 รายการ แต่ละรายการมี string 2 ตัว, list 3 องค์ประกอบ และ sub-dict 2 คีย์（โดย `desc` เป็น multi-line value 3 บรรทัด）

แต่ละการดำเนินการ warm-up 10 ครั้งก่อน จากนั้นจับเวลา 200 รอบ แสดงเวลาเฉลี่ยและจำนวน allocation ต่อการดำเนินการ

## การเปรียบเทียบประสิทธิภาพ

วัดจริงบน `aarch64` ใช้ `--profile bench`（`opt-level = 3`、`lto = "fat"`、`codegen-units = 1`）:

| การดำเนินการ            | การ implement ในครั้งนี้       | [`nested-text`](https://docs.rs/nested-text) | จำนวนการ allocate |
| ---------------- | ------------------------------ | -------------------------------------------- | --------------- |
| ตรวจสอบ syntax          | 78 µs（`nt_syntax::validate`） | 317 µs（`loads`）                            | 5 vs 13,849       |
| Parse เป็น tree ของค่า  | 92 µs（`nt_syntax::parse`）    | 317 µs（`loads`）                            | 812 vs 13,849     |
| ถอดอนุกรม (แบบครอบครอง) | 130 µs (`serde_nt::from_str`) | 379 µs (`from_str`)                         | 2,438 vs 17,682 |
| ถอดอนุกรม (แบบยืม) | 101 µs (`serde_nt::from_str`) | 379 µs (`from_str`)                         | 638 vs 17,682   |
| ทำเป็นอนุกรม      | 40 µs (`serde_nt::to_string`) | 289 µs (`to_string`)                        | 2 vs 10,415     |

เวลาสัมบูรณ์เปลี่ยนแปลงตามฮาร์ดแวร์และพารามิเตอร์การคอมไพล การเปรียบเทียบอัตราส่วนเป็นเท่ากันมีค่ากว่า

## คำอธิบาย

- Baseline ใช้ `loads`, `from_str` และ `to_string` ของ `nested-text` ใน configuration การ build ที่ optimize เหมือนกับ repo นี้
- นับจำนวน allocation ผ่าน `GlobalAlloc` wrapper ทั้ง `alloc` และ `realloc` นับเป็น 1 ครั้ง
- ตัวอย่างสร้างในหน่วยความจำ ไม่อ่าน/เขียน disk เพื่อตัดเสียงรบกวนจากการอ่าน/เขียนไฟล์
- ก่อนสิ้นสุด ตรวจสอบว่าผล deserialization ของทั้งสอง implementations สอดคล้องกัน ฉบับ borrowed และ owned เหมือนกันทุก field และ output serialization parse กลับมาได้
