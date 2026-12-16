# anydb_expr

เคอร์เนลสำหรับนิพจน์สเกลาร์ที่คำนวณแบบบริสุทธิ์ของ anydb

นิพจน์จะถูกคอมไพล์เป็นชิ้นส่วนเรียบของ `ExprIr` ซึ่ง IR เดียวกันนี้จะขับเคลื่อนทั้งการประเมินผลแบบแถวเดียวที่ไม่มีการจัดสรรหน่วยความจำ และการประเมินผลแบบไมโครแบตช์เชิงคอลัมน์โดยใช้ `fearless_simd` ฟังก์ชันในตัวครอบคลุมฟังก์ชันสเกลาร์ทั่วไปของ PostgreSQL 19, จำนวนเต็มแบบขยาย และ JSONB

ไม่มีการพึ่งพาตัวแยกส่วนคำสั่ง แคตตาล็อก หรือเอนจินจัดเก็บข้อมูล และสามารถทำงานแบบออฟไลน์ได้โดยไม่ต้องเชื่อมต่อกับฐานข้อมูล

## การใช้งาน

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// นิพจน์ค่าคงที่: 2 + 3 ซึ่งอยู่ในส่วนหน่วยความจำแบบอ่านอย่างเดียวโดยตรง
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

// การลดทอนค่าคงที่เสร็จสมบูรณ์ตั้งแต่ขั้นตอนคอมไพล์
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

// การประเมินผลเชิงคอลัมน์: IR เดียวกันนี้จะกรองไมโครแบตช์และอัปเดตเวกเตอร์การเลือก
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

## ฟีเจอร์

โดยค่าเริ่มต้น จะไม่มีการเปิดใช้งานฟีเจอร์เฉพาะไวยากรณ์ใดๆ จะมีการคอมไพล์เพียงเคอร์เนลสเกลาร์ที่ไม่ขึ้นกับไวยากรณ์และตรรกะของ PostgreSQL เท่านั้น

- `pg`: ตรรกะของ PostgreSQL และการตัดสินใจเรื่องการดันเงื่อนไขลงด้านล่าง
- `mariadb`: การคำนวณทางคณิตศาสตร์ของ MariaDB, `ENUM`/`SET`, `YEAR`, การแปลงข้อความแบบเวกเตอร์, JSON และโมดูล `MATCH AGAINST`
- `oracle`: ฟังก์ชันเฉพาะของ Oracle ซึ่งรวมถึง `NVL`, `DECODE`, `TO_CHAR` รวมถึงส่วนที่เกี่ยวข้องกับวันที่และนิพจน์ปกติ

แต่ละ crate ต้นน้ำจะเปิดใช้งานเฉพาะ dialect ที่มันประเมินผลจริงเท่านั้น ดังนั้นการสร้าง Valkey และ control-plane จึงไม่คอมไพล์นิพจน์ SQL dialect

## อินเทอร์เฟซ

- `ExprIr`, `ExprId`, `ExprNode`: โครงสร้างต้นไม้นิพจน์แบบแบนซึ่งจัดเก็บโหนดและอาร์กิวเมนต์ไว้ในสไลซ์แยกกันสองชุด รองรับค่าคงที่ `'static const` และการลดทอนค่าที่เวลาคอมไพล์
- `EvalCtx`, `eval_row`: การประเมินผลแบบแถวเดียวซึ่งทำงานวนซ้ำบนเฟรมสแต็กที่กำหนดไว้คงที่ การคำนวณทางคณิตศาสตร์และการเปรียบเทียบจะไม่มีการจัดสรรหน่วยความจำ
- `eval_batch`, `eval_batch_project`: การประเมินผลแบบไมโครแบตช์เชิงคอลัมน์ การกรองและการฉายภาพคณิตศาสตร์ `int4` ใช้ SIMD อัปเดต `SelVec` และให้ผลลัพธ์ที่สอดคล้องกับการประเมินผลแบบแถวเดียว
- `can_cast`, `type_class`: เมทริกซ์การแปลงชนิดที่คำนวณที่เวลาคอมไพล์ ซึ่งจำแนกการแปลงชนิดโดยนัย การกำหนดค่า และการแปลงชนิดโดยชัดแจ้ง
- `FuncId`, `FUNC_BY_NAME`: ระบบลงทะเบียนฟังก์ชันในตัวที่ใช้การแฮชสมบูรณ์แบบของ `phf`
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: การกำหนดความหมายของการดันเงื่อนไขลง TiKV ซึ่งจดจำผลลัพธ์ไว้สำหรับนิพจน์ย่อยที่ใช้ร่วมกันใน `ExprIr` ด้วยความซับซ้อน `O(V + E)`
- `SchemaHint`, `ColumnHint`: ข้อมูลชนิดแบบคงที่ ความละเอียด `numeric` และการจัดเรียงข้อความสำหรับคอลัมน์และพารามิเตอร์

## ฟังก์ชันในตัว

- สตริง: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`; การค้นหาสตริงย่อยใช้ `memchr::memmem` เป็นพื้นฐาน
- นิพจน์ปรกติ: มีเพียงตัวดำเนินการ regex ที่ผู้ใช้กำหนดและฟังก์ชัน `regexp_*` เท่านั้นที่ใช้ `regex` และ `fancy-regex`
- เวลาและ UUID: `now`, `date_trunc`, `extract`, `age`, `timezone` รวมถึง `uuidv4` และ `uuidv7`
- JSONB: ฟังก์ชันที่สอดคล้องกับ `->`, `->>`, `#>`, `#>>`, `@>`, และ `?` ซึ่งใช้ `sonic-rs` เป็นพื้นฐาน
- คณิตศาสตร์และการแฮช: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32` และอื่นๆ
- เวกเตอร์: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`; ไมโครเคอร์เนลสอดคล้องกับ `VectorFloat32` ของ TiKV
- การตรวจสอบการล้นและการหารด้วยศูนย์สำหรับจำนวนเต็มแบบขยาย (`i8` ถึง `u128`) ถูกส่งต่อไปยัง `anydb_int`

## การดันเงื่อนไขลง TiKV

- `ExactPushable`: ตัวดำเนินการที่ความหมายเทียบเท่ากับ TiKV ทั้งหมด ซึ่งรวมถึงตรรกะสามค่า, `IS NULL`, การเปรียบเทียบจำนวนเต็มและไบนารีความยาวคงที่, `vec_l2_norm` และ `vec_dims`
- `GuardPushable`: สามารถดันไปล่วงหน้าได้ก็ต่อเมื่อเลเยอร์การประมวลผลพิสูจน์แล้วว่าเป็นไปตามเงื่อนไขที่ต้องการ ตัวดำเนินการจุดทศนิยมเคลื่อนที่ต้องการให้ตัวแปรและผลลัพธ์มีค่าจำกัด การหารจำนวนเต็มต้องการตัวหารที่ไม่ใช่ศูนย์และผลหารที่ไม่ล้นค่า ตัวดำเนินการระยะเวกเตอร์ต้องการให้การสะสมค่า `f32` ไม่ล้นค่า ระยะโคไซน์ยังต้องการให้เวกเตอร์ไม่เป็นศูนย์ด้วย ส่วน `numeric` ต้องการความแม่นยำที่ไม่เกิน 38 หลัก
- `LocalOnly`: ตัวดำเนินการที่ไม่สามารถรักษาความสอดคล้องกับ TiKV ได้ เช่น การแปลงค่าทศนิยมเป็นจำนวนเต็ม ค่า `numeric` ที่ไม่มีขอบเขตหรือมีมากกว่า 38 หลัก regex `~`/`~*` การเทียบลำดับที่ไม่ใช่แบบ C, `JSONB` และ `INET` รวมถึงลิเทอรัล `Int128`/`Uint128`/`Uuid` และพารามิเตอร์ที่ยังไม่ถูกแทนที่ซึ่งคอมไพเลอร์ TiPB ไม่สามารถสร้างออกได้

## ความหมาย

- ตรรกะสามค่า: `AND` และ `OR` จะหยุดทำงานเมื่อทราบผลลัพธ์แล้ว ส่วน `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE` และ `NULLIF` เป็นไปตามความหมายของ PostgreSQL
- การล้นค่าจะคืน `22003` การหารด้วยศูนย์จะคืน `22012`
- การกรองแบบกลุ่มจะคงเฉพาะแถวที่ผลลัพธ์เป็น `TRUE` ไว้เท่านั้น โดยจะนำเวกเตอร์การเลือกที่มีอยู่ไปทำอันตรภาคแบบบิต
