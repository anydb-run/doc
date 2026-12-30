# nt_syntax

เมื่อแยกวิเคราะห์ [NestedText](https://nestedtext.org) การแยกคำศัพท์ การตรวจสอบการย่อหน้า และการสร้างแผนภูมิค่าที่แยกออกเป็นการสแกนหลายรอบจะนำมาซึ่งการจัดสรรหน่วยความจำฮีปและการคัดลอกหลายครั้ง

`nt_syntax` ทำการตรวจสอบไวยากรณ์ การแยกวิเคราะห์แผนภูมิค่าแบบไม่คัดลอก การสแกนแบบสตรีมระดับบรรทัด และการสกัดชุดย่อยสำหรับการรองรับหลายภาษา ภายในรอบสแกนเดียว

คีย์และค่าบรรทัดเดียวต่างยืมสไลซ์อินพุตโดยตรง

ชั้นบนอย่าง [`serde_nt`](https://atomgit.com/anydb/alg-codec/tree/main/serde_nt), [`i18n_nt_parse`](https://atomgit.com/i18n-site/i18n.site/tree/main/i18n_nt_parse) และ [`i18n_fmt_nt`](https://atomgit.com/i18n-site/i18n.site/tree/main/i18n_fmt_nt) ล้วนสร้างบนชั้นไวยากรณ์นี้

## การใช้งาน

ดูโค้ดตัวอย่างได้ที่ [`parse.rs`](https://atomgit.com/anydb/alg-codec/blob/main/nt_syntax/examples/parse.rs)

คำสั่งรัน：`cargo run -p nt_syntax --example parse`

```rust
//! ตรวจสอบและแยกวิเคราะห์ NestedText สกัดแผนภูมิชุดย่อย i18n พร้อมหมายเลขบรรทัด

use nt_syntax::{Value, check, parse, parse_tree};

fn main() -> Result<(), nt_syntax::SyntaxError> {
  let src = "host: example.com\nport: 8080\ntag_li:\n  - alpha\n  - beta\n";

  check(src)?;
  let value = parse(src)?.expect("เอกสารไม่ว่าง");
  assert!(matches!(value, Value::Dict(_)));
  let dict = value.as_dict().unwrap();
  assert_eq!(dict[0].1.as_str(), Some("example.com"));
  assert_eq!(dict[2].1.as_list().unwrap().len(), 2);

  let entry_li = parse_tree(src)?;
  assert_eq!(entry_li[0].key, "host");
  assert_eq!(entry_li[2].key, "tag_li");
  Ok(())
}
```

## อินเทอร์เฟซ

### check

`pub fn check(src: &str) -> Result<()>`

ตรวจสอบไวยากรณ์ในรอบเดียว และปฏิเสธ CR เปล่าในบรรทัดเพิ่มเติม เพื่อป้องกันการเขียนกลับแบบบรรทัดที่คลาดเคลื่อน

ข้อผิดพลาดทางไวยากรณ์มีความสำคัญกว่าข้อผิดพลาดการจำกัดชุดย่อย เมื่ออินพุตไม่ถูกต้องจะไม่รายงานผิดว่าเป็นการจำกัด CR เปล่า

### validate

`pub fn validate(src: &str) -> Result<()>`

ตรวจสอบเฉพาะไวยากรณ์ของเอกสาร ไม่สร้างคอนเทนเนอร์ และไม่ต่อสตริงหลายบรรทัด

### parse

`pub fn parse(src: &str) -> Result<Option<Value<'_>>>`

แยกวิเคราะห์เอกสารเป็น `Value`; เอกสารว่างหรืออินพุตที่มีเฉพาะความคิดเห็นและบรรทัดว่างจะคืนค่า `None`

### parse_tree

`pub fn parse_tree(src: &str) -> Result<Vec<Entry<'_>>>`

แยกวิเคราะห์แผนภูมิชุดย่อยสำหรับการรองรับหลายภาษา คืนค่ารายการ `Entry` พร้อมหมายเลขบรรทัดที่เริ่มต้นที่ 1

รองรับพจนานุกรมราก พจนานุกรมซ้อน สตริงบรรทัดเดียวหรือหลายบรรทัด และรายการสตริงล้วน

รูปแบบที่เกินชุดย่อย (ระดับบนสุดที่ไม่ใช่พจนานุกรม คอลเลกชันในบรรทัด คีย์หลายบรรทัด รายการซ้อน CR เปล่าในบรรทัด) จะทำการตรวจสอบไวยากรณ์ให้เสร็จก่อน

จากนั้นจึงรายงาน `SyntaxError::Unsupported`

### scan

`pub fn scan(src: &str) -> Result<Vec<Item<'_>>>`

ดำเนินการ `check` ก่อน จากนั้นสแกนส่วนค่าที่แปลได้ คืนค่าช่วงไบต์ การย่อหน้า โครงสร้างบรรทัดและข้อความ ค่าว่างจะไม่สร้างรายการ

### parse_inline

`pub fn parse_inline(input: &str, line_no: u32) -> Result<Value<'_>>`

แยกวิเคราะห์คอลเลกชันในบรรทัด `[...]` หรือ `{...}` บรรทัดเดียวแบบไม่คัดลอกเป็น `Value`

### line_iter และ Line

`pub fn line_iter(src: &str) -> impl Iterator<Item = Line<'_>>`

สร้าง `Line` ที่ไม่ว่างและไม่ใช่ความคิดเห็นแบบสตรีม：

- `line_no`：หมายเลขบรรทัด
- `start` / `end` / `after`：ออฟเซ็ตเริ่มต้นและสิ้นสุดของบรรทัดปัจจุบัน และออฟเซ็ตไบต์เริ่มต้นของบรรทัดถัดไป
- `depth` / `rest`：จำนวนช่องว่างย่อหน้าและเนื้อหาที่ตัดการย่อหน้าออก

### Value

```rust
pub enum Value<'a> {
  Str(Cow<'a, str>),
  List(Vec<Value<'a>>),
  Dict(Vec<(Cow<'a, str>, Value<'a>)>),
}
```

มีเมธอด `empty_str`, `as_str`, `as_list`, `as_dict` และ `into_owned`

### Entry และ Node

`Entry<'a>` บันทึกคีย์พจนานุกรม `key` หมายเลขบรรทัด `line_no` และโหนดค่า `node`

`Node<'a>` แยกความแตกต่างระหว่าง `Str(Cow<'a, str>)`, `List(Vec<(u32, Cow<'a, str>)>)` และ `Dict(Vec<Entry<'a>>)`

### Item และ Kind

`Item<'a>` เก็บช่วงไบต์ `span` จำนวนช่องว่างย่อหน้า `indent` โครงสร้างบรรทัด `kind` และข้อความ `text`

`Kind<'a>` แยกความแตกต่างระหว่าง `Block` (บล็อกหลายบรรทัด `>`) `List` (รายการ `-`) และ `Dict(&'a str)` (ป้ายพจนานุกรมที่มีเครื่องหมายทวิภาค)

### render_inline, render_block และ push_indent

คำสั่งพื้นฐานสำหรับเขียนกลับ：

- `render_inline(out, indent, tag, text)`：เขียนป้ายและค่าบรรทัดเดียว; เมื่อ `text` มีการขึ้นบรรทัดใหม่หรือรายการที่มีรูปแบบ `key: val` จะแปลงเป็นบล็อก `>`
- `render_block(out, indent, text)`：เขียนเป็นบล็อก `>` หลายบรรทัด รวม `\r\n` และ `\r` เป็น `\n`
- `push_indent(out, indent)`：เขียนช่องว่างย่อหน้านำหน้าเป็นชุด

### SyntaxError และ Result

`SyntaxError` แบ่งเป็นข้อผิดพลาดทางไวยากรณ์ `Line { line_no, msg }` และการจำกัดชุดย่อย `Unsupported { line_no, msg }`

มีเมธอด `line`, `unsupported`, `is_unsupported` และ `dup_key`

`Result<T>` เป็นชื่อเรียกแทน `Result<T, SyntaxError>`

## ความหมายเชิงความหมาย (semantic)

- เครื่องจักรสถานะทำงานจำแนกบรรทัด ตรวจสอบการย่อหน้า ตรวจสอบคีย์ซ้ำ และสร้างแผนภูมิในการวนซ้ำครั้งเดียว; `validate` ใช้เครื่องจักรสถานะเดียวกันแต่ไม่จัดสรรคอนเทนเนอร์
- คีย์บรรทัดเดียวและค่าบรรทัดเดียวจะยืมสไลซ์อินพุต จัดสรรสตริงเฉพาะเมื่อรวมบล็อก `>` หลายบรรทัด
- ชุดทดสอบ NestedText ทางการทั้ง 148 กรณีผ่านทั้งหมด; 66 กรณี UTF-8 เปรียบเทียบข้อความและหมายเลขบรรทัดทีละรายการ อีก 2 กรณีที่ไม่ใช่ UTF-8 ถูกปฏิเสธที่ชั้นถอดรหัส
- ขีดจำกัดความลึกการซ้อน 256 เมื่อเกินจะคืนค่าข้อผิดพลาด ไม่ล้นสแตกของเธรดที่เรียก
- หลังจากตัดบรรทัดว่างและความคิดเห็นออก บรรทัด `>` ที่อยู่ติดกันซึ่งมีการย่อหน้าเดียวกันจะรวมเป็นค่าเดียว; `span` ของ `scan` ครอบคลุมบล็อกหลายบรรทัดทั้งหมด
- รองรับเพิ่มเติมการแมปแบบอินไลน์ในรายการ `- <key>: <value>` (คีย์จำกัดเฉพาะตัวอักษร ASCII ตัวเลข และ `_`/`-`/`.`); `parse_tree` และ `scan` ปฏิเสธรูปแบบนี้
