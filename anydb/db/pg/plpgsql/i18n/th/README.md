# anydb_plpgsql

คอมไพเลอร์ อินเทอร์พรีเตอร์ และเครื่องยนต์ธุรกรรมย่อยระดับข้อยกเว้นของ PL/pgSQL สำหรับ PostgreSQL 19.

คอมไพล์บล็อก `CREATE FUNCTION`, `CREATE PROCEDURE` และ `DO` แบบไม่ระบุชื่อ เป็น IR แบบมีดัชนี ซึ่งทำงานบนรีแอกเตอร์ `hio` ผู้เป็นเจ้าของ; สล็อตตัวแปรจะถูกกำหนดหมายเลข ณ ตอนคอมไพล์ และอ่านโดยตรงผ่านดัชนีด้วย `Vec<OwnedDatum>` ตอนรันแบบไม่มีการค้นหาค่าโดยชื่อ.

## การใช้งาน

```rust
use std::rc::Rc;

use anydb_base::OwnedDatum;
use anydb_plpgsql::{
  CallCfg, FnCache, PlSqlHost, Result, RetKind, SqlOutcome, compile_create, invoke, key_for_oid,
};

fn main() -> Result<()> {
  let src = r#"
    CREATE FUNCTION add(a int, b int) RETURNS int LANGUAGE plpgsql AS $$
    BEGIN
      RETURN a + b;
    END;
    $$;
  "#;
  let func = compile_create(src)?;
  assert_eq!(func.ret, RetKind::Scalar);

  // แคชหนึ่งตัวต่อคอร์; เมื่อค้นพบค่าในแคช จะนำ IR ที่คอมไพล์แล้วกลับมาใช้โดยตรง.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// ตัวจัดการรันจริงจะเชื่อมต่อ prepare/execute เข้ากับธุรกรรม TiKV และแคตตาล็อก.
struct MyHost;

impl PlSqlHost for MyHost {
  type Plan = u32;

  fn prepare(&mut self, _sql: &str) -> Result<u32> { Ok(0) }
  fn execute(&mut self, _plan: u32, _param_li: &[OwnedDatum]) -> Result<SqlOutcome> {
    Ok(SqlOutcome::tagged("OK"))
  }
  fn eval_expr(&mut self, _sql: &str, _param_li: &[OwnedDatum]) -> Result<OwnedDatum> {
    Ok(OwnedDatum::Null)
  }
  fn push_savepoint(&mut self) -> Result<()> { Ok(()) }
  fn release_savepoint(&mut self) -> Result<()> { Ok(()) }
  fn rollback_savepoint(&mut self) -> Result<()> { Ok(()) }
  fn savepoint_depth(&self) -> u32 { 0 }
  fn commit(&mut self) -> Result<()> { Ok(()) }
  fn rollback_txn(&mut self) -> Result<()> { Ok(()) }
}
```

## ความสามารถ

- พารามิเตอร์และการคืนค่า: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, สเกลาร์, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- การควบคุมการไหล: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, dynamic `EXECUTE ... USING`.
- ข้อยกเว้น: เมื่อเข้าสู่บล็อกที่มี `EXCEPTION` จะ push savepoint แบบ implicit; หลังการ catch จะ rollback เฉพาะการเขียนข้อมูลและ pessimistic lock ใหม่ที่ทำในบล็อกนั้นเท่านั้น ตัวแปรระดับท้องถิ่นจะยังคงอยู่ transaction ยังคงใช้งานได้อย่างปกติ (โดยไม่ต้องเข้าสู่ `25P02`) และ `GET STACKED DIAGNOSTICS` จะถูกตั้งค่า
- การควบคุมธุรกรรม: เฉพาะ `CALL procedure()` ระดับบนสุดที่ไม่เป็นอะตอมมิกเท่านั้นที่อนุญาตให้ใช้ `COMMIT`/`ROLLBACK`; ธุรกรรมแบบ explicit, ฟังก์ชันทั่วไป, ทริกเกอร์ และบล็อก `EXCEPTION` จะคืนค่า `2D000`. เคอร์เซอร์ `FOR rec IN SELECT` ที่ข้าม `COMMIT` จะถูก materialize เมื่อลูปเริ่มต้น
- การวิเคราะห์แบบ inline ของ `LANGUAGE sql`: `InlineEligibility` ตรวจสอบ volatility, การประเมินค่าซ้ำ, ความเข้ากันได้กับ `STRICT`, `SECURITY DEFINER`, `SET` ระดับฟังก์ชัน และวงจรการเรียกซ้ำ

## ความหมาย

- `DECLARE ... CONSTANT` ต้องมีค่าเริ่มต้นเสมอ; การกำหนดค่าให้ตัวคงที่จะถูกปฏิเสธในขั้นตอนการคอมไพล์; การเขียน `NULL` เข้าตัวแปร `NOT NULL` จะยก error `22004`
- `GET CURRENT DIAGNOSTICS` รับเฉพาะ `ROW_COUNT`; `GET STACKED DIAGNOSTICS` รับฟิลด์ของ exception และจะยก error `0Z002` เมื่อไม่มี handler ที่กำลังทำงาน
- `AND` / `OR` ทำงานแบบ short-circuit ตามตรรกะสามค่าของ SQL ดังนั้น `false AND expr` จะไม่ประเมินค่า `expr`
- การเข้าสู่บล็อกจะรีเซ็ต slots ที่ประกาศไว้; บล็อก `DECLARE` ที่อยู่ภายในลูปจะเริ่มต้นด้วยตัวแปรเปล่าในแต่ละรอบ
- เลเบล `END` ต้องตรงกับเลเบลของบล็อกหรือลูปที่สอดคล้องกัน; บล็อกที่ซ้อนกันต้องจบด้วย ;
- ฟังก์ชัน `RETURNS SETOF record` ที่มีพารามิเตอร์ `OUT` จะคืนแถวข้อมูลผ่าน `RETURN NEXT;`; ฟังก์ชันสเกลาร์ที่มีพารามิเตอร์ `OUT` จะคืนแถวเอาต์พุตเมื่อการรันไปถึงจุดจบ

## การออกแบบ

`PlSqlHost` เป็น trait `!Send` ที่ไม่มี overhead; ผู้เรียกส่งผ่าน static dispatch ภายใน core เดียว อินเทอร์พรีเตอร์ส่งเฉพาะข้อความ SQL และพารามิเตอร์ให้ host และทั้งการเรียกฟังก์ชันและการแปลงประเภทข้อมูลในนิพจน์ก็ผ่าน host เช่นกัน ทำให้เลเยอร์นี้ไม่ขึ้นกับ catalog หรือ type I/O

`LoweredRoutine` เป็นจุดเข้าที่ถูกล็อก (frozen) หลังการ lower ผลคอมไพล์ลง `anydb_sql_vm`: จัดเก็บชื่อ routine และบล็อกเข้าของ virtual machine แบบ shared และ `run` จะทำงานบน core ที่เรียกด้วย semantics ของนิพจน์ PostgreSQL การแทนค่าคอมไพล์สามารถพัฒนาต่อได้ แต่ผู้เรียกขึ้นอยู่กับ signature เดียวนี้เท่านั้น

ระดับความลึกของ savepoint สำหรับ `EXCEPTION` เผยผ่าน `PlSqlHost::savepoint_depth`; เมื่อความลึกมากกว่าศูนย์ `TableStore` จะเลื่อน optimistic `kv_flush` ออกไปเพื่อป้องกันไม่ให้ keys ที่ persist แล้วไม่สามารถ pop แบบ local ได้

function cache ดัชนีด้วย OID หรือ hash ของข้อความ source และรักษา LRU list ผ่าน intrusive linked list; การค้นหา การเลื่อนระดับ และการปัดออก ล้วนเป็น `O(1)`
