# tier_codec

ไลบรารีการบีบอัด/คลายการบีบอัดแบบหลายชั้นสำหรับเอนจินจัดเก็บข้อมูลแบบคอร์เดียว เลือกวิธีจัดเก็บแบบดิบ LZ4 หรือ Zstd ตามคุณลักษณะของข้อมูลขาเข้าและชั้นการจัดเก็บ

## คุณสมบัติหลัก

- `LocalTierCodec` ใช้งานได้เฉพาะในเธรดที่สร้างขึ้นเท่านั้น `with_local_tier_codec` จะสร้างตัวเข้ารหัส/ถอดรหัสที่จัดแนวแล้วบนฮีปเมื่อยืมครั้งแรก และนำกลับมาใช้ซ้ำในเธรดเดิมในครั้งถัดไป โดยจะคืนหน่วยความจำเมื่อเธรดสิ้นสุด การยืมแบบซ้อนกันจะคืนค่า `CodecBusy` การถอดรหัสเฟรมดิบไม่จำเป็นต้องเริ่มต้นตัวเข้ารหัส/ถอดรหัส
- Magic number และการคัดกรองเอนโทรปีสูง: ระบุ magic number ของข้อมูลที่บีบอัดแล้ว เช่น JPEG, PNG, WebP, MP4, HEIC, GZIP, ZSTD โดยอัตโนมัติและข้ามการประมวลผลไปเลย สำหรับข้อมูลนำเข้าขนาดใหญ่จะสุ่มตัวอย่างใช้ FearlessSIMD วิเคราะห์การกระจายตัวทางสถิติ และรองรับการส่งต่อ inherited_high_entropy เพื่อหลีกเลี่ยงการตรวจสอบซ้ำ
- ผลตอบแทนและมาตรการป้องกัน: หากอัตราการบีบอัดต่ำกว่าประมาณ 3.125% หรือข้อมูลนำเข้ามีขนาดเล็กเกินไป จะกลับไปใช้ Raw โดยอัตโนมัติ พร้อมตรวจสอบขีดจำกัดการคลายการบีบอัดและหน้าต่างการถอดรหัสอย่างเข้มงวดเพื่อป้องกันการโจมตีแบบ decompression bomb

## ตัวอย่างการใช้งาน

```rust
use tier_codec::{LocalTierCodec, TierProfile};

fn main() {
  let mut codec = LocalTierCodec::new().unwrap();
  let input = b"example-structured-object-payload-for-tier-codec-".repeat(16);
  let enc = codec.encode(&input, TierProfile::Hot, false).unwrap();
  let dec = codec
    .decode_ref(enc.codec, &enc.payload, enc.raw_len, None)
    .unwrap();
  assert_eq!(dec, input);
}
```
