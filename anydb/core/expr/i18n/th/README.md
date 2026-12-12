# anydb_expr

เคอร์เนลนิพจน์สเกลาร์เชิงคำนวณล้วนของ anydb

นิพจน์จะถูกคอมไพล์เป็นสไลซ์แบบแบน `ExprIr` โดย IR ชุดเดียวกันขับเคลื่อนทั้งการประเมินค่าแบบบรรทัดเดียวที่ไม่มีการจัดสรรหน่วยความจำและการประเมินค่าแบบไมโครแบตช์เชิงคอลัมน์บน `fearless_simd` ฟังก์ชันในตัวครอบคลุมสเกลาร์ที่ใช้บ่อยใน PostgreSQL 19 จำนวนเต็มส่วนขยาย และ JSONB

ไม่พึ่งพาตัวแยกส่วน แคตาล็อก และเอนจินจัดเก็บ จึงทำงานแบบออฟไลน์ได้โดยไม่ต้องเชื่อมต่อกับฐานข้อมูล

## การใช้งาน

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// นิพจน์ค่าคงที่: 2 + 3 จัดเก็บโดยตรงในส่วนอ่านอย่างเดียว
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

// การลดทอนค่าคงที่เสร็จในขั้นตอนคอมไพล์
const SUM_FOLDED: Option<i64> = SUM.fold_i64(ExprId(2));
assert_eq!(SUM_FOLDED, Some(5));

// การประเมินค่าแบบบรรทัดเดียว: ค่าในคอลัมน์มาจากบริบทการประเมิน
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

// การประเมินค่าแบบคอลัมน์: IR ชุดเดียวกันกรองไมโครแบตช์และอัปเดตเวกเตอร์การเลือก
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

ดูตัวอย่างฉบับสมบูรณ์ได้ที่ `examples/expr.rs`

## คุณสมบัติ

ค่าเริ่มต้นไม่เปิดใช้งานคุณสมบัติเฉพาะสำหรับ dialect ใด ๆ คอมไพล์เฉพาะเคอร์เนลสเกลาร์ที่ไม่ขึ้นกับ dialect และตรรกะของ PostgreSQL เท่านั้น

- `pg`: ตรรกะของ PostgreSQL และการตัดสินใจเรื่อง pushdown
- `mariadb`: การคำนวณทางคณิตศาสตร์ของ MariaDB, `ENUM`/`SET`, `YEAR`, การแปลงเวกเตอร์เป็นข้อความ, JSON และโมดูล `MATCH AGAINST`
- `oracle`: ฟังก์ชันเฉพาะของ Oracle ซึ่งรวมถึง `NVL`, `DECODE`, `TO_CHAR`, วันที่ และเงื่อนไข regex

แต่ละ crate ชั้นบนเปิดเฉพาะ dialect ที่ตนใช้ประเมินค่าจริงเท่านั้น ดังนั้น Valkey และการสร้าง control plane จึงไม่คอมไพล์นิพจน์ SQL dialect

## อินเทอร์เฟซ

- `ExprIr`, `ExprId`, `ExprNode`: โครงสร้างต้นไม้นิพจน์แบบแบน โหนดและพารามิเตอร์จัดเก็บแยกในสไลซ์สองชุด รองรับค่าคงที่แบบ `'static const` และการลดทอนในขั้นตอนคอมไพล์
- `EvalCtx`, `eval_row`: การประเมินค่าแบบบรรทัดเดียว ใช้สแต็กเฟรมขนาดคงที่วนซ้ำประมวลผล การคำนวณและการเปรียบเทียบไม่มีการจัดสรรหน่วยความจำ
- `eval_batch`, `eval_batch_project`: การประเมินค่าแบบไมโครแบตช์เชิงคอลัมน์ การกรองและการฉายภาพทางคณิตศาสตร์แบบ `int4` ใช้ SIMD อัปเดต `SelVec` ผลลัพธ์สอดคล้องกับการประเมินค่าแบบบรรทัดเดียว
- `can_cast`, `type_class`: เมทริกซ์การแปลงข้อมูลในขั้นตอนคอมไพล์ แยกแยะระหว่างการแปลงโดยนัย การกำหนดค่า และการแปลงอย่างชัดเจน
- `FuncId`, `FUNC_BY_NAME`: ตารางลงทะเบียนฟังก์ชันในตัวที่ใช้ perfect hash ของ `phf`
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: การตัดสินใจตรรกะ pushdown ของ TiKV โดยใช้ memoization สำหรับส่วนย่อยร่วมใน `ExprIr` ความซับซ้อน `O(V + E)`
- `SchemaHint`, `ColumnHint`: ประเภทสถิตของคอลัมน์และพารามิเตอร์ ความละเอียดของ `numeric` และ collation ของข้อความ

## ฟังก์ชันในตัว

- สตริง: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format` การค้นหาสตริงย่อยใช้ `memchr::memmem`
- Regex: เฉพาะตัวดำเนินการ regex ของผู้ใช้และฟังก์ชัน `regexp_*` เท่านั้นที่ใช้ `regex` และ `fancy-regex`
- เวลาและ UUID: `now`, `date_trunc`, `extract`, `age`, `timezone` รวมถึง `uuidv4`, `uuidv7`
- JSONB: ฟังก์ชันที่สอดคล้องกับ `->`, `->>`, `#>`, `#>>`, `@>`, `?` บนพื้นฐาน `sonic-rs`
- คณิตศาสตร์และแฮช: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32` และอื่น ๆ
- เวกเตอร์: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims` micro-kernel สอดคล้องกับ `VectorFloat32` ของ TiKV
- การตรวจสอบการล้นและหารด้วยศูนย์สำหรับจำนวนเต็มส่วนขยายตั้งแต่ `i8` ถึง `u128` ส่งต่อให้ `anydb_int`

## TiKV Pushdown

- `ExactPushable`: ตัวดำเนินการที่ตรรกะเทียบเท่ากันทุกประการ เช่น ตรรกะสามค่า, `IS NULL`, การเปรียบเทียบจำนวนเต็มและไบนารีความยาวคงที่, `vec_l2_norm` และ `vec_dims`
- `GuardPushable`: ต้องพิสูจน์เงื่อนไขจากชั้นประมวลผลก่อนจึงสามารถ pushdown ได้ ตัวดำเนินการ float กำหนดให้ตัวโอเปอเรนด์และผลลัพธ์ต้องมีค่าจำกัด การหารจำนวนเต็มกำหนดให้ตัวหารต้องไม่เป็นศูนย์และผลหารไม่ล้น ระยะทางเวกเตอร์กำหนดให้การบวกสะสม `f32` ไม่ล้น ระยะทางโคไซน์กำหนดให้เวกเตอร์ไม่เป็นศูนย์ `numeric` กำหนดให้ความละเอียดไม่เกิน 38
- `LocalOnly`: ตัวดำเนินการที่ไม่สามารถรักษาความสอดคล้องกับ TiKV ได้ เช่น การแปลง float เป็นจำนวนเต็ม, `numeric` ที่ไม่มีขีดจำกัดหรือเกิน 38 บิต, regex `~`/`~*`, collation ที่ไม่ใช่ C, `JSONB` และ `INET` รวมถึงค่าคงที่ `Int128`/`Uint128`/`Uuid` และพารามิเตอร์ที่ยังไม่ได้แทนที่ซึ่งตัวคอมไพล์ TiPB นำไปใช้ไม่ได้

## ตรรกะ

- ตรรกะสามค่า: `AND`, `OR` หยุดประมวลผลเมื่อทราบผลลัพธ์แล้ว ส่วน `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE`, `NULLIF` สอดคล้องกับ PostgreSQL
- การล้นคืนค่า `22003` การหารด้วยศูนย์คืนค่า `22012`
- การกรองแบบแบตช์คงไว้เฉพาะแถวที่มีผลลัพธ์เป็น `TRUE` และทำ AND แบบบิตกับเวกเตอร์การเลือกที่มีอยู่เดิม
