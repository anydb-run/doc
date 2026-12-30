# mcut_bench

เครื่องมือประเมินเปรียบเทียบอิสระ ภายใต้ชุดข้อมูลและพารามิเตอร์การคอมไพล์ที่เหมือนกัน เพื่อเปรียบเทียบเชิงเปรียบเทียบ [mcut](https://atomgit.com/anydb/alg-text/tree/main/mcut) กับไลบรารีแบ่งคำภาษา Rust ยอดนิยม ([jieba-rs](https://docs.rs/jieba-rs), [charabia](https://docs.rs/charabia), [unicode-segmentation](https://docs.rs/unicode-segmentation)) ทั้งในด้านปริมาณงาน (throughput) การใช้หน่วยความจำ heap ขณะสตาร์ทเครื่อง (cold start) และการใช้หน่วยความจำ RSS ของกระบวนการ

เครื่องมือนี้ออกแบบมาสำหรับการวัดผลและเก็บข้อมูลภายในเท่านั้น ไม่เปิดเผยต่อสาธารณะ

## วิธีใช้งาน

```bash
# รันการวัดผล memory และ throughput แบบแยก subprocess สำหรับทุก engine
cargo run --profile bench -p mcut_bench

# output ผลการเก็บข้อมูล JSON เพื่อให้ SVG chart และ document generator นำไปใช้
cargo run --profile bench -p mcut_bench -- --json data/local.json

# สร้าง SVG chart เปรียบเทียบและเขียนลงเอกสารวัดผลภาษาจีน-อังกฤษ
./bench/bench.js --local

# แสดงผลการแยกคำแบบ Precise / Search สำหรับประโยคทดสอบภาษาจีนตัวย่อ/ตัวเต็มและประโยคผสมที่พบบ่อย
cargo run --profile bench -p mcut_bench -- --sample
```

## ออกแบบการวัดผล

- การแยก process: โหมด master โดย default จะสร้าง subprocess แยก `--worker <engine>` สำหรับแต่ละ engine เพื่อป้องกันไม่ให้ static cache ภายในหรือ dictionary ที่โหลดแล้วของแต่ละไลบรารีส่งผลต่อ heap memory และ `Max RSS` ของกันและกัน
- สถิติ memory: ใช้ตัวนับ atomic ใน `#[global_allocator]` แบบกำหนดเองเพื่อติดตามจำนวนไบต์ heap ที่ยังอยู่, ค่า peak ของ heap และจำนวนครั้งในการจัดสรรแบบเรียลไทม์ พร้อมทั้งเก็บข้อมูล high-water mark resident set จริงของระบบ (`Max RSS`) ผ่าน `libc::getrusage`
- ครอบคลุมฉาก: เปรียบเทียบ `mcut-stream` (dictionary ใหญ่โดย default), `mcut-sm` (dictionary เล็ก), `mcut-zh` และ baseline หลักกระแส ครอบคลุมประโยคสั้นภาษาจีนตัวย่อ (`zh_short`), บทความยาวภาษาจีนตัวย่อ (`zh_doc`), บทความยาวภาษาจีนตัวเต็ม (`zht_doc`), โหมดค้นหาภาษาจีน (`zh_search`), บทความยาวภาษาญี่ปุ่น (`ja_doc`), บทความยาวภาษาไทย (`th_doc`) และบทความยาวผสม 7 ภาษา (`mixed_doc`)
- ขอบเขตการเปรียบเทียบ: `charabia` เปิดใช้ฟีเจอร์ `chinese,thai,hebrew,greek,vietnamese,khmer,german-segmentation,turkish,swedish-recomposition` ในขอบเขตที่ใช้งานแบบ offline ได้ (ไม่รวมฟีเจอร์ `japanese` และ `korean` ที่ต้องดาวน์โหลด dictionary ขนาดใหญ่ผ่านเน็ตตอน build)
