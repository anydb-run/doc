# anydb_plpgsql

PostgreSQL 19-ийн PL/pgSQL компилятор, тайлбарлагч болон онцгой нөхцөлийн дэд транзакцын движок.

Тэрээр `CREATE FUNCTION`, `CREATE PROCEDURE` болон аноним `DO` блокуудыг индексжүүлсэн IR болгон компиляцилаж, харьяалагдах `hio` реактор дээр гүйцэтгэнэ; хувьсагчийн слотыг компиляцийн үед дугаарлаж, гүйцэтгэлийн үед `Vec<OwnedDatum>`-ийн индексээр шууд уншиж, нэрээр хайлт хийхгүй.

## Хэрэглээ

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

  // Цөм бүрд нэг кэш; тааралдсан тохиолдолд компиляциласан IR-ийг шууд дахин ашиглана.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// Бодит гүйцэтгэгч prepare/execute-ийг TiKV транзакц болон каталогтэй холбодог.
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

## Боломжууд

- Параметр болон буцаах утга: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, скаляр, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- Удирдлагын урсгал: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, динамик `EXECUTE ... USING`.
- Онцгой нөхцөл: `EXCEPTION` бүхий блокт орохдоо далд хадгалах цэгийг шахна; баривчилсны дараа зөвхөн тухайн блокийн бичлэг болон шинэ пессимистик түгжээг буцааж сэргээж, локал хувьсагчдыг хадгална, транзакцийг ашиглах боломжтой болно (`25P02`-д орохгүй), мөн `GET STACKED DIAGNOSTICS`-ийг дүүргэнэ.
- Транзакцийн удирдлага: зөвхөн дээд түвшний атомын бус `CALL procedure()` нь `COMMIT`/`ROLLBACK`-ыг зөвшөөрнө; ил транзакц, энгийн функц, триггер болон `EXCEPTION` блокийн дотор `2D000` буцаана. `COMMIT`-ийн хөндлөн `FOR rec IN SELECT` курсор нь циклд орох үедээ аль хэдийн материаллагдсан байна.
- `LANGUAGE sql` доторх шугаман шинжилгээ: `InlineEligibility` нь өөрчлөг

## Утга зүй

- `DECLARE ... CONSTANT` заавал анхны утгатай байх ёстой; тогтмолд утга оноохыг компиляцийн үед татгалзана; `NOT NULL` хувьсагчид `NULL` бичихэд `22004` алдаа гарна.
- `GET CURRENT DIAGNOSTICS` зөвхөн `ROW_COUNT`-ыг хүлээн авна; `GET STACKED DIAGNOSTICS` харин онцгой нөхцөлийн талбаруудыг хүлээн авдаг бөгөөд идэвхтэй процессор байхгүй үед `0Z002` алдаа гаргана.
- `AND` / `OR` нь SQL-ийн гурван утгат логикийн богино холбоог дагадаг тул `false AND expr` үед `expr`-ийг үнэлэхгүй.
- Блокт орохдоо тухайн блокт зарлагдсан слотуудыг дахин тохируулна; давталтын доторх `DECLARE` блок итераци бүрд хувьсагчдыг хоосноос эхлүүлнэ.
- `END` шошго нь блок эсвэл давталтын шошготой давхцах ёстой бөгөөд дотор давхарласан блокуудыг заавал таслалтаар дуусгана.
- `OUT` параметртэй `RETURNS SETOF record` функц `RETURN NEXT;` ашиглан мөр буцаана; `OUT` параметртэй скаляр функц гүйцэтгэлээ дуусгах үед гаралтын мөрийг буцаана.

## Зохион бүтээл

`PlSqlHost` бол тэг зардлын `!Send` trait бөгөөд дуудлагч тал нэг цөмийн дотор статик тархалтаар дамжуулна. Тайллагч зөвхөн SQL текст болон параметрүүдийг хостод өгдөг; илэрхийлэл дэх функц дуудлага, төрөл хувиргалтууд ч хостоор дамждаг тул энд каталог болон төрлийн I/O-оос хамаарахгүй.

`LoweredRoutine` бол компиляцийн гарцыг `anydb_sql_vm` руу хэмжээсээр нь бууруулсан хөлдсөн оролтын цэг юм: энэ нь рутин нэр болон хуваалцсан виртуал машины оролтын блокийг хадгална; `run` нь PostgreSQL-ийн илэрхийллийн семантик дагуу дуудлагын цөм дээр гүйцэтгэнэ. Компиляцийн төлөвлөгөө цаашид хөгжих боломжтой бөгөөд дуудлагч тал зөвхөн энэ нэг гарын үсгээс хамаарна.

`EXCEPTION`-ийн хадгалалтын цэгийн гүнзгийлгийг `PlSqlHost::savepoint_depth` ашиглан ил гаргана; `TableStore` нь гүнзгийлэг тэгээс их үед оптимист `kv_flush`-ыг хойшлуулж, аль хэдийн дискэнд бичигдсэн түлхүүрүүдийг орондоо буцаан авах боломжгүй болохоос сэргийлнэ.

Функцийн кэш OID эсвэл эх текстийн хэшээр индекслэгдэж, халдагч холбоосон жагсаалт ашиглан LRU-г хадгална; хайлт, дэвшүүлэлт болон хасах үйлдэл бүгд `O(1)` байна.
