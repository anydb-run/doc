# anydb_plpgsql

ตัวคอมไพล์ ตัวแปลคำสั่ง และเอนจินธุรกรรมย่อยข้อยกเว้นของ PL/pgSQL ใน PostgreSQL 19

จะคอมไพล์ `CREATE FUNCTION`, `CREATE PROCEDURE` และบล็อก `DO` แบบไม่มีชื่อให้เป็น IR ที่มีดัชนี แล้วรันบนฮีป `hio` ที่เกี่ยวข้อง; ช่องตัวแปรจะถูกกำหนดหมายเลขตั้งแต่ตอนคอมไพล์ เมื่อรันจะอ่านโดยใช้ดัชนีกับ `Vec<OwnedDatum>` โดยตรง โดยไม่มีการค้นหาชื่อ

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

  // แคชหนึ่งชุดต่อคอร์; เมื่อพบข้อมูลในแคชแล้วจะนำ IR ที่คอมไพล์ไว้กลับมาใช้ใหม่โดยตรง
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// ตัวรันจริงจะเชื่อมต่อ prepare/execute เข้ากับธุรกรรมและไดเรกทอรีของ TiKV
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

- พารามิเตอร์และค่าส่งคืน: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, สเกลาร์, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`
- การควบคุมโฟลว์: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, `EXECUTE ... USING` แบบไดนามิก
- ข้อยกเว้น: เมื่อเข้าสู่บล็อกที่มี `EXCEPTION` จะดันจุดบันทึกโดยนัยเข้าไป; เมื่อจับข้อยกเว้นได้ จะย้อนกลับเฉพาะการเขียนและล็อกแบบมองโลกในแง่ร้ายใหม่ที่เกิดขึ้นในบล็อกนั้นเท่านั้น ตัวแปรเฉพาะที่จะยังคงอยู่ ธุรกรรมกลับมาใช้งานได้ (ไม่เข้าสู่สถานะ `25P02`) และจะกรอกข้อมูลผ่าน `GET STACKED DIAGNOSTICS`
- การควบคุมธุรกรรม: มีเพียง `CALL procedure()` ที่ไม่เป็นอะตอมมิกในระดับบนสุดเท่านั้นที่อนุญาตให้ใช้ `COMMIT`/`ROLLBACK` ได้; ธุรกรรมแบบชัดเจน, ฟังก์ชันทั่วไป, ทริกเกอร์ และการส่งคืนภายในบล็อก `EXCEPTION` จะส่งคืน `2D000` เคอร์เซอร์ `FOR rec IN SELECT` ที่ข้าม `COMMIT` จะถูกสร้างเป็นข้อมูลจริงแล้วเมื่อเข้าสู่ลูป
- การวิเคราะห์แบบอินไลน์ของ `LANGUAGE sql`: `InlineEligibility` จะตรวจสอบความเปลี่ยนแปลงได้, การประเมินค่าซ้ำ, การจัดเรียง `STRICT`, `SECURITY DEFINER`, `SET` ในระดับฟังก์ชัน และวงจรการเรียกซ้ำ

## ความหมาย

- `DECLARE ... CONSTANT` ต้องมีค่าเริ่มต้น; การกำหนดค่าให้กับค่าคงที่จะถูกปฏิเสธตั้งแต่ตอนคอมไพล์; การเขียน `NULL` ลงในตัวแปร `NOT NULL` จะรายงานข้อผิดพลาด `22004`
- `GET CURRENT DIAGNOSTICS` รับได้เฉพาะ `ROW_COUNT`; `GET STACKED DIAGNOSTICS` รับฟิลด์ข้อยกเว้นได้ และจะรายงานข้อผิดพลาด `0Z002` หากไม่มีตัวจัดการที่ทำงานอยู่
- `AND` / `OR` จะตัดการประเมินค่าตามตรรกะสามค่าของ SQL ดังนั้น `false AND expr` จะไม่ประเมินค่า `expr`
- เมื่อเข้าสู่บล็อก จะรีเซ็ตช่องที่ประกาศไว้ในบล็อกนั้น ส่วนบล็อก `DECLARE` ภายในลูปจะเริ่มต้นจากตัวแปรที่ว่างเปล่าทุกครั้งที่วนซ้ำ
- แท็ก `END` ต้องตรงกับแท็กของบล็อกหรือลูป บล็อกที่ซ้อนกันต้องลงท้ายด้วยอัฒภาค
- ฟังก์ชัน `RETURNS SETOF record` ที่มีพารามิเตอร์ `OUT` จะส่งคืนแถวโดยใช้ `RETURN NEXT;` ส่วนฟังก์ชันสเกลาร์ที่มีพารามิเตอร์ `OUT` จะส่งคืนแถวเอาต์พุตเมื่อรันจนสุด

## การออกแบบ

`PlSqlHost` เป็น trait `!Send` ที่ไม่มีค่าใช้จ่าย ผู้เรียกจะส่งข้อมูลเข้ามาผ่านการกระจายแบบสถิตภายในคอร์เดียว ตัวแปลคำสั่งจะส่งเพียงข้อความ SQL และพารามิเตอร์ให้กับโฮสต์ การเรียกฟังก์ชันและการแปลงประเภทในนิพจน์ก็ส่งผ่านโฮสต์เช่นกัน ดังนั้นจึงไม่ต้องพึ่งพาไดเรกทอรีและ I/O ของประเภทข้อมูล

`LoweredRoutine` คือจุดเข้าใช้งานแบบแช่แข็งที่ผลลัพธ์จากการคอมไพล์ถูกลดรูปให้เหลือเพียง `anydb_sql_vm`: จะเก็บชื่อของรูทีนและบล็อกจุดเข้าใช้งานของ virtual machine ที่ใช้ร่วมกัน เมื่อเรียกใช้ `run` จะทำงานบนคอร์ที่เรียกโดยใช้ความหมายเชิงนิพจน์ของ PostgreSQL การแสดงการคอมไพล์สามารถพัฒนาต่อไปได้ ขณะที่ผู้เรียกจะพึ่งพาเพียงลายเซ็นนี้เท่านั้น

ความลึกของจุดบันทึกของ `EXCEPTION` จะถูกเปิดเผยผ่าน `PlSqlHost::savepoint_depth`; เมื่อความลึกมากกว่าศูนย์ `TableStore` จะเลื่อนการ `kv_flush` แบบมองโลกในแง่ดีออกไป เพื่อป้องกันไม่ให้คีย์ที่ลงดิสก์แล้วไม่สามารถถูกนำออกในเครื่องได้

แคชฟังก์ชันใช้ดัชนีตาม OID หรือแฮชของซอร์สโค้ด และใช้ linked list แบบแทรกแซงเพื่อดูแลรักษา LRU ทำให้การค้นหา, การเลื่อนลำดับขึ้น และการคัดออกใช้เวลา `O(1)` ทั้งหมด
