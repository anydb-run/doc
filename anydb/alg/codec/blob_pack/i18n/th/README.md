# blob_pack

ไลบรารีวอลุ่มแพ็กเกจแบบ immutable สำหรับคลังข้อมูลอ็อบเจ็กต์ไฟล์ขนาดเล็กจำนวนมากและบันทึกคีย์-แวล류 ปลอดภัยด้วย Rust ล้วนและรองรับ `no_std` ผสมผสาน [ptr_mph](https://crates.io/crates/ptr_mph) กับ [eliasfano](https://crates.io/crates/eliasfano) เพื่อสร้างดัชนีท้ายกระบอกแบบกะทัดรัด พร้อมรับประกันความสมบูรณ์ของการอ่านช่วงเดียวและอัตราข้อผิดพลาดเป็นศูนย์ผ่าน CRC32C คู่

รวมไฟล์ขนาดเล็กนับหมื่นนับแสนเข้าด้วยกันตามขอบเขตการปรับแนวเป็นวอลุ่มแพ็กเกจแบบอ่านอย่างเดียว ลดภาระ inode จำนวนมากจากระบบไฟล์พื้นฐาน พร้อมให้ตัววางแผนการเลือกวอลุ่มเพื่อรีไซเคิลพื้นที่แบบขยายพื้นที่โดยไม่มีสถานะ

## ฟีเจอร์

- การเขียนแบบเพิ่มท้ายพร้อมการจัดแนว: `PackBuilder` รองรับการจัดแนวตามกำลังสองตั้งแต่ 64 ไบต์ถึง 64 KiB แยกส่วนจำนวน ลำดับความยาว และส่วนหัวตรวจสอบ CRC32C สำหรับแต่ละรายการ
- ดัชนีท้ายกระบอกแบบกะทัดรัด: ใช้ [ptr_mph](https://crates.io/crates/ptr_mph) แบบ minimum perfect hash กับ [eliasfano](https://crates.io/crates/eliasfano) การเข้ารหัสออฟเซ็ตแบบโมโนโทนิก ประกอบกับการตรวจสอบ CRC32C แบบ slicing-by-8 คู่บน `PackTrailer` ขนาด 48 ไบต์
- การอ่านช่วงเดี่ยวนั้นไม่มีผลบวกลวง: `PackIndexRef::locate` และอินเทอร์เฟซ batch แบบเวกเตอร์ `locate_batch` ให้ช่วงการอ่านที่เป็นไปได้ภายในเวลาคงที่ `decode_needle_record` ตรวจสอบลำดับ ความยาว และ CRC32C อย่างเข้มงวด กุญแจที่ไม่อยู่จะไม่ส่งกลับผลบวกลวง
- มุมมองวอลุ่มเต็มแบบไม่มีค๊อปปี: `PackView` ให้การอ่านตามลำดับกับการวนรอบตรวจสอบแบบลำดับ
- แผนการรีไซเคิลแบบกำหนดได้: `CompactionPicker` เลือกวอลุ่มภายในงบประมาณ I/O ตามอัตราการใช้งานเพิ่มขึ้น ไบต์ที่รีไซเคิลได้ลดลง และหมายเลขวอลุ่มเพิ่มขึ้น
- การใช้งานแบบไม่มี `unsafe` รองรับ `no_std` พร้อม `alloc`

## คำแนะนำการใช้งาน

```rust
use blob_pack::{
  CompactionPicker, CompactionPolicy, PackBuilder, PackIndexRef, PackStat, PackTrailer, PackView,
  TRAILER_LEN, decode_needle_record,
};

fn main() {
  // แพ็กเกจอ็อบเจ็กต์ขนาดเล็กตามการปรับแนว 64 ไบต์
  let mut builder = PackBuilder::new(7, 6).expect("create pack builder");
  builder.push(1001, b"hello small object").expect("push 1001");
  builder.push(1002, b"second blob payload").expect("push 1002");
  let raw = builder.finish().expect("seal pack");

  // คำค้นในมุมมองวอลุ่มเต็มแบบไม่มีค๊อปปีจากหน่วยความจำ
  let view = PackView::from_bytes(&raw).expect("open pack view");
  assert_eq!(view.get(1001).expect("read 1001"), Some(&b"hello small object"[..]));
  assert_eq!(view.get(9999).expect("absent id"), None);

  // จำลองการอ่านช่วงเดียวจากระยะไกลจากส่วนท้ายและดัชนี
  let trailer_start = raw.len() - TRAILER_LEN;
  let trailer = PackTrailer::decode(&raw[trailer_start..]).expect("decode trailer");
  let idx_start = trailer.index_offset as usize;
  let idx_end = idx_start + trailer.index_len as usize;
  let index = PackIndexRef::from_parts(trailer, &raw[idx_start..idx_end]).expect("open index");
  let span = index.locate(1002).expect("locate span");
  let slice = &raw[span.offset as usize..(span.offset as usize + span.record_len as usize)];
  let body = decode_needle_record(slice, 1002, span.raw_len).expect("verify needle");
  assert_eq!(body, b"second blob payload");

  // เลือกแพ็กเกจวอลุ่มที่รอการรีไซเคิลและคอมแพคแบบกำหนดได้
  let stat_li = [
    PackStat {
      pack_id: 1,
      total_bytes: 1000,
      live_bytes: 900,
    },
    PackStat {
      pack_id: 2,
      total_bytes: 1000,
      live_bytes: 200,
    },
    PackStat {
      pack_id: 3,
      total_bytes: 1000,
      live_bytes: 400,
    },
  ];
  let pick_li = CompactionPicker::pick(
    &stat_li,
    CompactionPolicy {
      min_live_ratio_bps: 5_000,
      min_reclaim_bytes: 500,
      max_batch_bytes: 2_000,
    },
  );
  assert_eq!(pick_li, vec![2, 3]);
  println!("pack_bytes={} entries={} pick_li={pick_li:?}", raw.len(), view.index().len());
}
```

## คำแนะนำอินเทอร์เฟซ

- `PackBuilder`: เพิ่มอ็อบเจ็กต์ขนาดเล็กและสร้างลำดับไบต์แบบไม่สามารถเปลี่ยนแปลงที่ประกอบด้วยเนื้อหา ดัชนีท้ายกระบอก และส่วนท้าย
- `PackTrailer`: เข้ารหัส/ถอดรหัสส่วนท้ายแบบคงที่ 48 ไบต์ ตรวจสอบ magic number, เวอร์ชัน, บิตสำรอง, การปรับแนว และ CRC32C
- `PackIndexRef`: มุมมองแบบไม่มีค๊อปปีที่ยืมเฉพาะส่วนท้ายและดัชนีท้ายกระบอก พร้อมให้ `locate` และ `span_at_phys`
- `PackView` และ `PackIter`: มุมมองแบบไม่มีค๊อปปีและตัววนรอบตรวจสอบแบบลำดับสำหรับวอลุ่มแพ็กเกจเต็ม
- `decode_needle_record`: ตรวจสอบลำดับ ความยาว และ CRC32C ที่ส่งกลับจากการอ่านช่วงไกล
- `CompactionPicker`, `CompactionPolicy` และ `PackStat`: ตัววางแผนการเลือกวอลุ่มเพื่อรีไซเคิลแบบไม่มีสถานะ
- `Error`: ค่า error แบบ enumeration สำหรับขั้นตอนการสร้าง การวิเคราะห์ และการตรวจสอบ รองรับ `Display` และ `core::error::Error`
