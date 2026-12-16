# anydb_frame

เฟรมการบีบอัดแบบปรับตัว (Adaptive compression frames) ซึ่งให้การเข้ารหัส LZ4 พร้อมการตรวจสอบความสมบูรณ์ด้วย CRC32 สำหรับเรคคอร์ด หน้าข้อมูล และไฟล์ spill

ข้อมูลขนาดสั้นและข้อมูลที่บีบอัดไม่ได้จะถูกจัดเก็บไว้ตามเดิม โดยจะเพิ่มเฟรมก็ต่อเมื่อการบีบอัดให้ผลดีจริงเท่านั้น ส่วนหัวของเฟรมจะบันทึกความยาวดั้งเดิมและค่า IEEE CRC-32 ไว้ เมื่อคลายการบีบอัด จะตรวจสอบทั้งค่า magic number, เวอร์ชัน, ความยาว และค่า checksum เพื่อตรวจจับการตัดทอนหรือความเสียหาย ค่าสูงสุดเริ่มต้นสำหรับผลลัพธ์หลังคลายการบีบอัดคือ 64 MiB

## การใช้งาน

```rust
use anydb_frame::{Frame, FrameBody};

let raw = vec![7u8; 256 * 1024];
let packed = Frame::pack_adaptive(&raw).expect("pack");
assert!(packed.len() < raw.len());

match Frame::unpack(&packed).expect("unpack") {
  FrameBody::Owned(decoded) => assert_eq!(decoded, raw),
  FrameBody::Borrowed(_) => unreachable!("compressible payloads are framed"),
}
```

สำหรับการเรียกใช้ที่มีความถี่สูง ให้ใช้บัฟเฟอร์เดิมซ้ำ:

```rust
use anydb_frame::Frame;

let mut out = Vec::new();
let mut scratch = Vec::new();
Frame::pack_adaptive_into(b"payload", &mut out, &mut scratch).expect("pack");
```

## อินเทอร์เฟซ

- `Frame::pack_adaptive`: ข้อมูลขนาดสั้นและข้อมูลที่บีบอัดไม่ได้จะถูกส่งคืนตามเดิม ส่วนข้อมูลดิบ (raw) ที่ขึ้นต้นด้วยค่า magic number ของเฟรมจะถูกห่อด้วยเฟรมเสมอ เพื่อให้มั่นใจว่าสามารถแยกแยะรูปแบบทั้งสองออกจากกันได้
- `Frame::pack_adaptive_into`: เขียนข้อมูลลงในบัฟเฟอร์ของผู้เรียกใช้ และนำบัฟเฟอร์สำหรับบีบอัดกลับมาใช้ใหม่ผ่าน `scratch` ที่แยกต่างหาก เมื่อบีบอัดข้อมูลขนาดเดิมซ้ำๆ จะไม่มีการรีเซ็ตบัฟเฟอร์เป็นศูนย์อีกต่อไป
- `Frame::unpack`: ข้อมูลที่ไม่ได้ห่อด้วยเฟรมจะถูกยืมมาใช้งานโดยตรง ส่วนข้อมูลที่ห่อด้วยเฟรมจะถูกคลายการบีบอัดและส่งคืนในรูปแบบของ owned bytes
