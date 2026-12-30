# fsst_str

ไลบรารีบีบอัดสตริงสั้นที่ใช้อัลกอริทึมตารางสัญลักษณ์แบบนิ่ง FSST รองรับคลายบีบอัดทีละรายการโดยอิสระ และทำงานได้ในสภาพแวดล้อมแบบไม่ใช้ไลบรารีมาตรฐาน.

เหมาะกับข้อความสั้นที่มีระดับการซ้ำสูง เช่น URL, เส้นทางไฟล์, คีย์ tenant และฟิลด์ใน log.

ใช้ [fearless_simd](https://crates.io/crates/fearless_simd) สแกนไบต์ escape และเดินเส้นทางคัดลอกสัญลักษณ์แบบ branchless ในบล็อกข้อมูลที่ไม่มี escape.

${ ./bench.md }

## ฟีเจอร์

- คลายบีบอัดสตริงสั้นทีละรายการแบบเข้าถึงสุ่ม โดยไม่ต้องคลายทั้งก้อนข้อมูล
- ฝึกตารางสัญลักษณ์แบบนิ่งแบบวนซ้ำหลายรอบ คัดเลือกสตริงสั้นที่ปรากฏบ่อยตามระดับผลตอบแทน
- ซีเรียไลซ์ตารางสัญลักษณ์แบบกะทัดรัดเชิงกำหนด พร้อมตรวจสอบรูปแบบอย่างเข้มงวด ข้อมูลเสียหายจะคืนค่า error โดยไม่ทำให้เกิด crash
- การสแกน escape ใช้ SIMD แบบปลอดภัยข้ามแพลตฟอร์ม เปิดใช้การตรวจจับชุดคำสั่งในขณะทำงานโดยค่าเริ่มต้น เมื่อปิดฟีเจอร์เริ่มต้นแล้วจะใช้งานได้ในสภาพแวดล้อมแบบไม่ใช้ไลบรารีมาตรฐาน
- ไม่มีโค้ด unsafe และไม่มี dependency เพิ่มเติมในขณะทำงาน

## ตัวอย่างการใช้งาน

```rust
use fsst_str::{Compressor, Decompressor};

fn main() {
  let sample_li = [
    "https://api.example.com/v1/tenants/acme/users/1001/profile",
    "https://api.example.com/v1/tenants/acme/users/1002/settings",
    "https://api.example.com/v1/tenants/globex/orders/2048/items",
    "https://api.example.com/v1/tenants/globex/invoices/8096/pdf",
    "tenant:acme:region:us-east-1:table:user_events:shard:0001",
    "tenant:globex:region:eu-west-1:table:user_events:shard:0002",
  ];

  // ฝึกตารางสัญลักษณ์แบบนิ่งจากข้อมูลตัวอย่าง
  let compressor = Compressor::train(&sample_li);
  // ซีเรียไลซ์ตารางสัญลักษณ์และตรวจสอบ deserialize อย่างเข้มงวด
  let table_bytes = compressor.decompressor().to_bytes();
  let decompressor = Decompressor::from_bytes(&table_bytes).expect("valid table");

  let mut encoded = Vec::new();
  let mut decoded = Vec::new();

  let mut raw_total = 0usize;
  let mut enc_total = 0usize;

  for &item in &sample_li {
    // ใช้งาน output buffer ซ้ำในการบีบอัดและคลายบีบอัด
    compressor.compress(item.as_bytes(), &mut encoded);
    decompressor
      .decompress(&encoded, &mut decoded)
      .expect("valid stream");
    assert_eq!(decoded, item.as_bytes());
    raw_total += item.len();
    enc_total += encoded.len();
  }

  let ratio = enc_total as f64 / raw_total as f64;
  println!(
    "symbols={} raw={} encoded={} ratio={ratio:.3} table={}",
    compressor.symbol_count(),
    raw_total,
    enc_total,
    table_bytes.len()
  );
}
```

## คำอธิบาย API

### Compressor

- `train`: รับข้อมูลตัวอย่างแบบ slice ฝึกแบบวนซ้ำหลายรอบแล้วสร้างคอมเพรสเซอร์
- `compress`: ล้าง output buffer แล้วเขียน byte stream ที่บีบอัด เพื่อความสะดวกในการใช้ซ้ำแบบวน
- `compress_vec`: บีบอัดแล้วคืน byte array ใหม่ที่จัดสรร
- `decompressor`: สร้าง decompressor แบบอิสระที่ใช้ตารางสัญลักษณ์เดียวกัน
- `symbol_count`: คืนจำนวนสัญลักษณ์ในตารางสัญลักษณ์ปัจจุบัน

### Decompressor

- `to_bytes`: ส่งออกตารางสัญลักษณ์เป็น byte sequence เชิงกำหนด
- `from_bytes`: ตรวจสอบ magic number, version, ความยาว และขอบเขต payload แล้วโหลดตารางสัญลักษณ์
- `decompress`: ล้าง output buffer แล้วคลายบีบอัดทีละรายการโดยอิสระ
- `decompress_vec`: คลายบีบอัดแล้วคืน byte array ใหม่ที่จัดสรร
- `symbol_count`: คืนจำนวนสัญลักษณ์ในตารางสัญลักษณ์ปัจจุบัน

### Error

- `InvalidFormat`: magic number, version หรือ layout ของ byte ท้ายไม่ถูกต้อง
- `Truncated`: metadata ของตาราง, payload ของตาราง หรือ byte stream ของ escape ถูกตัด
- `InvalidSymbolCode`: data stream ที่บีบอัดแล้วอ้างถึง symbol code ที่เกินขอบเขตตารางสัญลักษณ์ปัจจุบัน
- `InvalidTable`: ตารางสัญลักษณ์ที่ซีเรียไลซ์แล้วประกาศความยาวสัญลักษณ์ที่ไม่ถูกต้อง
