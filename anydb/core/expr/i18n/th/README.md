# anydb_expr

เคอร์เนลสำหรับนิพจน์สเกลาร์ที่คำนวณแบบบริสุทธิ์ของ anydb

นิพจน์จะถูกคอมไพล์เป็นสไลซ์แบนของ `ExprIr` ตัวแทนระดับกลางเดียวกันนี้ขับเคลื่อนทั้งการประเมินค่าแบบบรรทัดเดียวที่ไม่มีการจัดสรรหน่วยความจำ และการประเมินค่าแบบไมโครแบตช์เชิงคอลัมน์ที่ใช้ `fearless_simd` ฟังก์ชันในตัวครอบคลุมสเกลาร์ทั่วไปของ PostgreSQL 19 จำนวนเต็มส่วนขยาย และ JSONB

ไม่พึ่งพาตัวแยกส่วน ตัวชี้ข้อมูล หรือเอนจินจัดเก็บข้อมูล สามารถทำงานแบบออฟไลน์ได้โดยไม่ต้องเชื่อมต่อกับฐานข้อมูล

## การใช้งาน

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// นิพจน์ค่าคงที่: 2 + 3 เก็บไว้โดยตรงในส่วนที่อ่านอย่างเดียว
const SUM_NODE_LI: &[ExprNode] = &[
  ExprNode::Int4(2),
  ExprNode::Int4(3),
  ExprNode::Binary {
    op: BinaryOp::Add,
    left: ExprId(0),
    right: ExprId(1),
  },
];
const SUM: ExprIr<'static> = ExprIr::from_node_li(SUM_NODE_LI);

// การลดทอนค่าคงที่ดำเนินการในขั้นตอนคอมไพล์
const SUM_FOLDED: Option<i64> = SUM.fold_i64(ExprId(2));
assert_eq!(SUM_FOLDED, Some(5));

// การประเมินผลแบบแถวเดียว: ค่าในคอลัมน์จะถูกส่งมาจากบริบทการประเมินผล
const ROW_NODE_LI: &[ExprNode] = &[
  ExprNode::Column(0),
  ExprNode::Int4(3),
  ExprNode::Binary {
    op: BinaryOp::Add,
    left: ExprId(0),
    right: ExprId(1),
  },
];
let row = [Datum::Int4(7)];
let ctx = EvalCtx::new(&row, &[]);
let row_expr = ExprIr::from_node_li(ROW_NODE_LI);
assert_eq!(eval_row(&row_expr, ExprId(2), &ctx)?, Datum::Int4(10));

// การประเมินค่าเชิงคอลัมน์: ตัวแทนระดับกลางเดียวกันนี้กรองไมโครแบตช์และอัปเดตเวกเตอร์การเลือก
const FILTER_NODE_LI: &[ExprNode] = &[
  ExprNode::Column(0),
  ExprNode::Int4(5),
  ExprNode::Binary {
    op: BinaryOp::Gt,
    left: ExprId(0),
    right: ExprId(1),
  },
];
let mut batch = BatchChunk::new(&[SqlType::Int4])?;
batch.push_row(&[Datum::Int4(3)])?;
batch.push_row(&[Datum::Int4(9)])?;
batch.push_row(&[Datum::Null])?;

let filter = ExprIr::from_node_li(FILTER_NODE_LI);
eval_batch(&filter, ExprId(2), &mut batch, &[])?;
assert_eq!(batch.selected().collect::<Vec<_>>(), vec![1]);
# Ok::<(), anydb_expr::Error>(())
```

ดูตัวอย่างฉบับเต็มได้ที่ `examples/expr.rs`

## ฟีเจอร์

โดยค่าเริ่มต้นจะไม่เปิดใช้งานคุณสมบัติ dialect ใด ๆ จะคอมไพล์เฉพาะเคอร์เนลสเกลาร์ที่ไม่ขึ้นกับ dialect และตรรกะของ PostgreSQL เท่านั้น

- `pg`: ตรรกะของ PostgreSQL และการตัดสินใจเรื่องการผลักดันเงื่อนไข
- `mariadb`: การคำนวณทางคณิตศาสตร์ของ MariaDB, `ENUM`/`SET`, `YEAR`, การแปลงข้อความแบบเวกเตอร์, JSON และโมดูล `MATCH AGAINST`
- `oracle`: ฟังก์ชันเฉพาะของ Oracle ซึ่งรวมถึง `NVL`, `DECODE`, `TO_CHAR`, วันที่ และส่วนขยายสำหรับนิพจน์ปรกติ

แต่ละ crate ต้นน้ำจะเปิดใช้งานเฉพาะ dialect ที่ใช้ในการประเมินค่าจริงเท่านั้น ดังนั้น Valkey และการสร้างคอนโทรลเพลนจึงไม่ได้คอมไพล์นิพจน์ SQL dialect

## อินเทอร์เฟซ

- `ExprIr`, `ExprId`, `ExprNode`: โครงสร้างต้นไม้นิพจน์แบบแบนซึ่งเก็บโหนดและพารามิเตอร์ไว้ในสไลซ์แยกกัน รองรับค่าคงที่ `'static const` และการลดทอนค่าในขั้นตอนคอมไพล์
- `EvalCtx`, `eval_row`: การประเมินค่าแบบบรรทัดเดียวที่ทำงานวนซ้ำบนสแต็กเฟรมขนาดคงที่ การดำเนินการทางคณิตศาสตร์และการเปรียบเทียบจะไม่มีการจัดสรรหน่วยความจำ
- `eval_batch`, `eval_batch_project`: การประเมินค่าแบบไมโครแบตช์เชิงคอลัมน์ การกรองและการฉายภาพการคำนวณแบบ `int4` ใช้ SIMD เพื่ออัปเดต `SelVec` และสร้างผลลัพธ์ที่สอดคล้องกับการประเมินค่าแบบบรรทัดเดียว
- `can_cast`, `type_class`: เมทริกซ์การแปลงในขั้นตอนคอมไพล์ที่ใช้จำแนกการแปลงโดยนัย การแปลงแบบกำหนดค่า และการแปลงแบบชัดเจน
- `FuncId`, `FUNC_BY_NAME`: ตารางลงทะเบียนฟังก์ชันในตัวที่ใช้ perfect hashing ของ `phf`
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: ตัวตัดสินตรรกะการผลักดันเงื่อนไขของ TiKV ซึ่งทำแคชผลลัพธ์สำหรับนิพจน์ย่อยที่ใช้ร่วมกันใน `ExprIr` โดยมีความซับซ้อนอยู่ที่ `O(V + E)`
- `SchemaHint`, `ColumnHint`: ประเภทสถิตของคอลัมน์และพารามิเตอร์ ความละเอียดของ `numeric` และกฎการเรียงลำดับข้อความ

## ฟังก์ชันในตัว

- สตริง: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format` การค้นหาสตริงย่อยได้รับการสนับสนุนโดย `memchr::memmem`
- นิพจน์ปรกติ: มีเพียงตัวดำเนินการ regex ที่ผู้ใช้กำหนดและฟังก์ชัน `regexp_*` เท่านั้นที่ใช้ `regex` และ `fancy-regex`
- เวลาและ UUID: `now`, `date_trunc`, `extract`, `age`, `timezone` รวมถึง `uuidv4` และ `uuidv7`
- JSONB: ฟังก์ชันที่สอดคล้องกับ `->`, `->>`, `#>`, `#>>`, `@>` และ `?` ซึ่งได้รับการสนับสนุนโดย `sonic-rs`
- คณิตศาสตร์และแฮช: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32` และอื่น ๆ
- เวกเตอร์: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims` ซึ่งไมโครเคอร์เนลสอดคล้องกับ `VectorFloat32` ของ TiKV
- การตรวจสอบการล้นและหารด้วยศูนย์สำหรับจำนวนเต็มส่วนขยาย (ตั้งแต่ `i8` ถึง `u128`) จะถูกส่งต่อไปยัง `anydb_int`

## การดันเงื่อนไขลง TiKV

- `ExactPushable`: ตัวดำเนินการที่มีตรรกะเทียบเท่ากับ TiKV อย่างสมบูรณ์ ซึ่งรวมถึงตรรกะสามค่า, `IS NULL`, การเปรียบเทียบจำนวนเต็มและไบนารีความยาวคงที่, `vec_l2_norm` และ `vec_dims`
- `GuardPushable`: สามารถผลักดันเงื่อนไขได้ก็ต่อเมื่อชั้นการทำงานพิสูจน์แล้วว่าเงื่อนไขที่ต้องการเป็นจริงเท่านั้น ตัวดำเนินการเลขทศนิยมจุดลอยตัวกำหนดให้ตัวดำเนินการและผลลัพธ์ต้องเป็นค่าจำกัด การหารจำนวนเต็มกำหนดให้ตัวหารต้องไม่เป็นศูนย์และผลหารต้องไม่ล้น ตัวดำเนินการระยะทางเวกเตอร์กำหนดให้การบวกสะสมของ `f32` ต้องไม่ล้น ระยะทางโคไซน์ยังกำหนดให้เวกเตอร์ต้องไม่เป็นศูนย์ และ `numeric` กำหนดให้ความละเอียดต้องไม่เกิน 38 หลัก
- `LocalOnly`: ตัวดำเนินการที่ไม่สามารถรักษตรรกะให้สอดคล้องกับ TiKV ได้ เช่น การแปลงเลขทศนิยมจุดลอยตัวเป็นจำนวนเต็ม, ค่า `numeric` ที่ไม่มีขีดจำกัดหรือเกิน 38 หลัก, นิพจน์ปรกติ `~`/`~*`, การเรียงลำดับที่ไม่ใช่ C, `JSONB` และ `INET` รวมถึงค่าลิเทอรัล `Int128`/`Uint128`/`Uuid` และพารามิเตอร์ที่ยังไม่ถูกแทนที่ซึ่งตัวคอมไพล์ TiPB ไม่สามารถสร้างได้

## ความหมาย

- ตรรกะสามค่า: `AND` และ `OR` รองรับการประเมินค่าแบบลัดวงจร ส่วน `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE` และ `NULLIF` เป็นไปตามตรรกะของ PostgreSQL
- การล้นจะคืนค่า `22003` การหารด้วยศูนย์จะคืนค่า `22012`
- การกรองแบบแบตช์จะคงไว้เฉพาะแถวที่มีผลลัพธ์เป็น `TRUE` เท่านั้น และเวกเตอร์การเลือกที่มีอยู่จะถูกดำเนินการ AND แบบบิตต่อบิต
