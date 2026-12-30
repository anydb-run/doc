![การเปรียบเทียบการใช้หน่วยความจำและอัตราการประมวลผลหลายภาษาของ mcut กับไลบรารีตัดคำ Rust ชั้นนำ](https://x-0.kdns.fr/cUu4kQ2cjTJAuT9r5OfB2h68jS6In2aFvkVw6sAVyUs)

แพลตฟอร์มทดสอบจริง: **Apple M2 Max** (`darwin · arm64 · ทดสอบบนเครื่องจริง · bench profile (LTO=fat)`) โดยแต่ละเอนจินถูกแยกเก็บข้อมูลใน subprocess ([mcut_bench](https://atomgit.com/anydb/alg-text/tree/main/mcut_bench)):

| Engine | Cold Start (ms) | Resident Live Heap (KB) | Max RSS (KB) | zh_doc (MB/s) | zht_doc (MB/s) | mixed_doc (MB/s) | Allocations ต่อครั้ง (steady-state) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| `mcut-stream` | 15.22 | 0.0 | 10560 | 234.20 | 245.84 | 84.16 | 0 ครั้ง / 0 B |
| `mcut-sm` | 6.77 | 0.0 | 5760 | 255.18 | 265.73 | 82.80 | 0 ครั้ง / 0 B |
| `jieba-rs` | 52.59 | 33273.4 | 39376 | 206.29 | 171.57 | - | 1 ครั้ง / 142416 B |
| `charabia` | 106.58 | 45791.6 | 50704 | 24.75 | 26.87 | 33.12 | 2525 ครั้ง / 662424 B |

- **Heap ถาวรเป็นศูนย์และ RSS ต่ำมาก**: `mcut-stream` / `mcut-sm` ใช้การ map read-only faulted page ผ่าน `&'static [u8]` เท่านั้น, `Init Heap = 0.0 KB`, ประหยัดหน่วยความจำกายภาพประมาณ 1 order of magnitude เมื่อเทียบกับ `jieba-rs` (heap 32.5 MB) และ `charabia` (heap 44.7 MB)
- **Hot path ไม่มีการ allocate บน heap**: สตรีม API `cut_each` ทำ heap allocation `0` ครั้งต่อการแบ่งเอกสารแต่ละครั้ง; `jieba-rs` และ `charabia` สร้าง heap allocation `1` ครั้งและหลายพันครั้งต่อครั้ง
- **ครอบคลุมทั้งจีนตัวย่อ-จีนตัวเต็มและหลายภาษา**: `mcut-stream` และ `mcut-sm` รองรับข้อความภาษาจีนตัวย่อ จีนตัวเต็ม ญี่ปุ่น ไทย และข้อความผสมเจ็ดภาษาได้โดยตรง ส่วน `charabia` ในคุณลักษณะเริ่มต้นแบบออฟไลน์จะไม่รวมภาษาญี่ปุ่น ดู[สรุปผลการประเมินฉบับเต็ม](https://atomgit.com/anydb/alg-text/blob/main/mcut/i18n/zh/bench/detail.md)
