# anydb_plpgsql

คอมไพเลอร์ PL/pgSQL ตัวตีความ และเอนจินธุรกรรมย่อยสำหรับข้อยกเว้นของ PostgreSQL 19

คอมไพล์ `CREATE FUNCTION`, `CREATE PROCEDURE` และบล็อก `DO` แบบไม่มีชื่อ ให้เป็นการแสดงแทนระหว่างกลางแบบทำดัชนี (IR) ซึ่งรันบน `hio` reactor ที่สังกัด; ช่องเก็บตัวแปรถูกกำหนดหมายเลขในขั้นตอนคอมไพล์ และเมื่อทำงานจะอ่านโดยตรงตามดัชนีผ่าน `Vec<OwnedDatum>` โดยไม่ต้องค้นหาจากชื่อ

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

  // แคชหนึ่งชุดต่อคอร์; เมื่อแคชヒットจะนำ IR ที่คอมไพล์ไว้แล้วกลับมาใช้ใหม่โดยตรง
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// ตัวดำเนินการจริงจะเชื่อมต่อ prepare/execute เข้ากับธุรกรรมและแคทาลอกของ TiKV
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

## คุณสมบัติ

- พารามิเตอร์และค่าส่งคืน: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, สเกลาร์, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`
- การควบคุมการไหล: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, dynamic `EXECUTE ... USING`.
- การจัดการข้อยกเว้น: เมื่อเข้าสู่บล็อกที่มี `EXCEPTION` จะผลักจุดบันทึกโดยนัย; เมื่อจับข้อยกเว้น จะย้อนกลับเฉพาะการเขียนและล็อกแบบ pessimistic ที่สร้างใหม่ภายในบล็อกนั้นเท่านั้น ตัวแปรเฉพาะที่คงอยู่ ธุรกรรมยังใช้งานได้ (ไม่เข้าสู่สถานะ `25P02`) และกรอกค่าผ่าน `GET STACKED DIAGNOSTICS`
- การควบคุมธุรกรรม: เฉพาะ `CALL procedure()` ที่ไม่เป็นอะตอมมิกในระดับบนสุดเท่านั้นที่อนุญาตให้ใช้ `COMMIT`/`ROLLBACK`; ธุรกรรมแบบชัดแจ้ง, ฟังก์ชันทั่วไป, ทริกเกอร์ และบล็อก `EXCEPTION` ทั้งหมดจะส่งคืน `2D000` เคอร์เซอร์ `FOR rec IN SELECT` ที่ข้าม `COMMIT` จะถูก materialize เมื่อเริ่มการวนซ้ำ
- การวิเคราะห์แบบฝังตัว `LANGUAGE sql`: `InlineEligibility` ตรวจสอบ volatility, การประเมินค่าซ้ำ, การจัดตำแหน่ง `STRICT`, `SECURITY DEFINER`, การตั้งค่าระดับฟังก์ชัน และวงจรการเรียกซ้ำ

## ความหมาย

- `DECLARE ... CONSTANT` ต้องมีค่าเริ่มต้น; การกำหนดค่าให้กับค่าคงที่จะถูกปฏิเสธในขั้นตอนคอมไพล์; การเขียน `NULL` ลงในตัวแปร `NOT NULL` จะทำให้เกิด `22004`
- `GET CURRENT DIAGNOSTICS` รับเฉพาะ `ROW_COUNT`; `GET STACKED DIAGNOSTICS` รับฟิลด์ข้อยกเว้น และจะโยน `0Z002` หากไม่มีตัวจัดการที่ทำงานอยู่
- `AND` / `OR` ใช้ตรรกะสามค่าของ SQL ในการประเมินแบบ short-circuit ดังนั้น `false AND expr` จะไม่ประเมินค่า `expr`
- เมื่อเข้าสู่บล็อก ช่องเก็บตัวแปรที่ประกาศไว้จะถูกรีเซ็ต; บล็อก `DECLARE` ภายในลูปจะมีตัวแปรว่างเปล่าเมื่อเริ่มแต่ละรอบ
- แท็ก `END` ต้องตรงกับแท็กของบล็อกหรือลูปที่มันอยู่; บล็อกที่ซ้อนกันต้องลงท้ายด้วยอัฒภาค
- ฟังก์ชัน `RETURNS SETOF record` ที่มีพารามิเตอร์ `OUT` จะส่งคืนแถวผ่าน `RETURN NEXT;`; ฟังก์ชันสเกลาร์ที่มีพารามิเตอร์ `OUT` จะส่งคืนแถวเอาต์พุตเมื่อการประมวลผลดำเนินไปถึงจุดสิ้นสุด

## การออกแบบ

`PlSqlHost` เป็น trait `!Send` ที่ไม่มีค่าใช้จ่าย; ฝั่งผู้เรียกส่งผ่านผ่านการจัดสรรแบบสถิตภายในคอร์เดียว ตัวตีความส่งเฉพาะข้อความ SQL และพารามิเตอร์ไปยังโฮสต์ การเรียกฟังก์ชันและการแปลงประเภทในนิพจน์ก็ดำเนินการผ่านโฮสต์เช่นกัน ดังนั้นชั้นนี้จึงไม่ขึ้นกับแคทาลอกหรือ I/O ของประเภท

`LoweredRoutine` คือจุดเข้าใช้งานแบบแช่แข็งหลังจากลดทอนผลลัพธ์การคอมไพล์ลงสู่ `anydb_sql_vm`: มันเก็บชื่อของรูทีนและบล็อกเริ่มต้นของ virtual machine ที่ใช้ร่วมกัน, `run` จะทำงานบนคอร์ที่เรียกใช้โดยใช้ความหมายของนิพจน์แบบ PostgreSQL การแสดงแทนที่ผ่านการคอมไพล์สามารถพัฒนาต่อไปได้ ในขณะที่ฝั่งผู้เรียกใช้เพียงพึ่งพาลายเซ็นเดียวนี้เท่านั้น

ความลึกของจุดบันทึกของ `EXCEPTION` เปิดเผยผ่าน `PlSqlHost::savepoint_depth`; เมื่อความลึกมากกว่าศูนย์ `TableStore` จะหน่วงการ `kv_flush` แบบ optimistic เพื่อป้องกันไม่ให้คีย์ที่ถูกบันทึกถาวรแล้วไม่สามารถ pop ออกจากสแต็กเฉพาะที่ได้

แคชฟังก์ชันจัดทำดัชนีตาม OID หรือแฮชของซอร์สโค้ด และใช้ linked list แบบ intrusive ในการดูแลรายการ LRU; การค้นหา, การเลื่อนชั้น และการคัดออกทั้งหมดใช้เวลา `O(1)`
