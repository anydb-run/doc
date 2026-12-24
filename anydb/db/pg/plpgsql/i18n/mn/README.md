# anydb_plpgsql

PostgreSQL 19-ийн PL/pgSQL компилятор, тайлбарлагч болон онцгой нөхцөлийн дэд гүйлгээний движок.

Тэрээр `CREATE FUNCTION`, `CREATE PROCEDURE` болон аноним `DO` блокуудыг индексжүүлсэн дундын дүрслэлд (IR) компиляцилана. Уг IR нь харьяалах `hio` реактор дээр ажиллана; хувьсагчийн слотуудыг компиляцийн үед дугаарлана, гүйлгээний үед нэрийн хайлт шаардлагагүйгээр `Vec<OwnedDatum>`-ээр шууд индексээр уншна.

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

  // Цөм бүрт нэг кэш; тааралдсан тохиолдолд компиляцилагдсан IR-ийг шууд дахин ашиглана.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// Бодит гүйцэтгэгч prepare/execute-ийг TiKV-ийн гүйлгээ болон каталогтой холбонө.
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

## Функционал шинжүүд

- Параметр болон буцаах утга: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, скаляр, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- Урсгалын удирдлага: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, динамик `EXECUTE ... USING`.
- Онцгой нөхцөлийн боловсруулалт: `EXCEPTION` бүхий блокт орохдоо далд хадгалах цэг илгээнэ; баривчилсны дараа зөвхөн тухайн блок дотор гүйцэтгэсэн бичлэгүүд болон шинэ пессимистик түгжээг буцаан хасна, локал хувьсагчид хадгалагдана, гүйлгээ ашиглах боломжтой хэвээр байна (`25P02` төлөвт орохгүй), мөн `GET STACKED DIAGNOSTICS`-ийг дүүргэнэ.
- Гүйлгээний удирдлага: зөвхөн дээд түвшний атомын бус `CALL procedure()` нь `COMMIT`/`ROLLBACK`-ийг зөвшөөрнө; ил гүйлгээ, энгийн функц, триггер болон `EXCEPTION` блок бүх нь `2D000` буцаана. `COMMIT`-ийн хөндлөн `FOR rec IN SELECT` курсорыг цикл эхлэхэд материалчилна.
- `LANGUAGE sql` дотоод шинжилгээ: `InlineEligibility` нь өөрчлөгдөх чанар, давтан тооцоолол, `STRICT` нийцэл, `SECURITY DEFINER`, функц түвшний `SET` болон рекурсив дуудлагын мөрийг шалгана.

## Семантик

- `DECLARE ... CONSTANT` нь заавал анхны утгатай байх ёстой; константад утга тохируулахыг компиляцийн үед татан хаяна; `NOT NULL` хувьсагчид `NULL` бичих нь `22004` алдаа үүсгэнэ.
- `GET CURRENT DIAGNOSTICS` нь зөвхөн `ROW_COUNT`-ийг хүлээн авна; `GET STACKED DIAGNOSTICS` нь онцгой нөхцөлийн талбаруудыг хүлээн авдаг бөгөөд идэвхтэй процессор байхгүй бол `0Z002` алдаа гаргана.
- `AND` / `OR` нь SQL-ийн гурван утгат логикийн дагуу богино холбоотой тооцоолол хийх тул `false AND expr` нь `expr`-ийг тооцоолохгүй.
- Блокт орохдоо түүнд зарлагдсан хувьсагчийн слотуудыг дахин тохируулна; цикл доторх `DECLARE` блок итераци бүрийн эхэнд хувьсагчид хоосон байна.
- `END` шошго нь өөрийн блок эсвэл циклийн шошготой заавал тохирох ёстой; дотор давхарласан блокуудыг заавал ташуу тэмдэгээр дуусгана.
- `OUT` параметртэй `RETURNS SETOF record` функц `RETURN NEXT;` аргаар мөр буцаана; `OUT` параметртэй скаляр функц гүйлгээ дуусахад гаралтын мөрийг буцаана.

## Дизайн

`PlSqlHost` нь нөлөөгүй `!Send` trait юм; дуудлагч нэг цөмийн дотор статик диспетчерчлал ашиглан дамжуулна. Тайлбарлагч зөвхөн SQL текст болон параметрүүдийг хост руу дамжуулдаг; илэрхийлэл дэх функц дуудлага болон төрөл хувиргалтыг ч хостоор гүйцэтгэдэг тул энэ давхарга каталог эсвэл төрлийн I/O-оос хамаардаггүй.

`LoweredRoutine` нь компиляцийн гаралтыг `anydb_sql_vm`-д бууруулсны дараах хөлдсөн эхлэх цэг юм: тэрээр рутин нэр болон хуваалцсан виртуал машины эхлэх блокийг хадгална; `run` нь дуудлагын цөм дээр PostgreSQL-ийн илэрхийллийн семантикээр гүйцэтгэнэ. Компиляцийн дүрслэл цаашид хөгжиж болох ч дуудлагч тал зөвхөн энэ ганц гарын үсгээс хамаарна.

`EXCEPTION`-ийн хадгалах цэгийн гүнзгийлтийг `PlSqlHost::savepoint_depth` аргаар ил гаргана; гүнзгийлэг нь тэгээс их бол `TableStore` нь аль хэдийн тогтворжуулсан түлхүүрүүд локалаар буцааж хасигдахгүй байхын тулд оптимистик `kv_flush`-ыг хойшлуулна.

Функцийн кэшийг OID эсвэл эх текстийн хэшээр индексэлдэг бөгөөд интерактив холбогсон жагсаалтаар LRU жагсаалтыг хадгална; хайлт, дэвшүүлэлт болон хасах бүгд `O(1)` байна.
