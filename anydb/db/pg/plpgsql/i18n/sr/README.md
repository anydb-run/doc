# anydb_plpgsql

PL/pgSQL компилатор, интерпретатор и подтранзакциони механизам за обраду изузетака у PostgreSQL 19.

Компилира `CREATE FUNCTION`, `CREATE PROCEDURE` и анонимне `DO` блокове у индексирани IR који се извршава на одговарајућем `hio` реактору; слотови променљивих се нумеришу у фази компилације, а у фази извршавања се читају директно индексирањем `Vec<OwnedDatum>`, без тражења по имену.

## Коришћење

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

  // По један кеш по језгру; након поготка, већ компилирани IR се директно поново користи.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// Стварни извршилац повезује prepare/execute са TiKV транзакцијама и директоријумом.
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

## Могућности

- Параметри и повратне вредности: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, скаларне вредности, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- Ток контроле: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, динамички `EXECUTE ... USING`.
- Изузетци: при уласку у блок са `EXCEPTION` уноси се имплицитна тачка очувања; након хватања враћају се само записи и нова песимистичка закључавања из тог блока, локалне променљиве се чувају, транзакција је поново доступна (не улази се у `25P02`), а попуњава се и `GET STACKED DIAGNOSTICS`.
- Контрола транзакција: само `CALL procedure()` на највишем нивоу који није атомаран дозвољава `COMMIT`/`ROLLBACK`; у оквиру експлицитне транзакције, обичне функције, тригера и блока `EXCEPTION` враћа се `2D000`. Курсор у `FOR rec IN SELECT` који прелази `COMMIT` већ је материјализован при уласку у петљу.
- Интегрисана анализа за `LANGUAGE sql`: `InlineEligibility` проверава променљивост, поновљено израчунавање, усклађеност са `STRICT`, `SECURITY DEFINER`, поставке на нивоу функције и циклусе рекурзивних позива.

## Семантика

- `DECLARE ... CONSTANT` мора имати почетну вредност; додељивање вредности константи одбија се у фази компилације; уписивање `NULL` у променљиву `NOT NULL` доводи до грешке `22004`.
- `GET CURRENT DIAGNOSTICS` прихвата само `ROW_COUNT`; `GET STACKED DIAGNOSTICS` прихвата поља изузетка, а при одсуству активног обрађивача враћа грешку `0Z002`.
- `AND` / `OR` скраћују израчунавање према SQL логици са три вредности, па `false AND expr` не израчунава `expr`.
- При уласку у блок ресетују се слотови проглашени у том блоку; `DECLARE` блокови унутар петље при свакој итерацији почињу са празним скупом променљивих.
- Ознака `END` мора се подударати са ознаком блока или петље, а угнежђени блокови морају се завршити тачком са зарезом.
- Функција са `OUT` параметрима и повратном вредношћу `RETURNS SETOF record` враћа редове помоћу `RETURN NEXT;`; скаларна функција са `OUT` параметрима враћа излазни ред када извршавање стигне до краја.

## Дизајн

`PlSqlHost` је `!Send` трајт без додатних трошкова; позивалац га прослеђује статичком диспачом унутар једног језгра. Интерпретатор хосту предаје само SQL текст и параметре; позиви функција и конверзије типова у изразима такође пролазе кроз хост, па овде нема зависности од директоријума ни I/O-а типова.

`LoweredRoutine` је замрзнута улазна тачка на коју се резултат компилације своди на `anydb_sql_vm`: чува име рутине и улазни блок заједничког виртуелног машина, а `run` га извршава на позивном језгру у складу са семантиком PostgreSQL израза. Компилациони приказ може се даље развијати, док позивалац зависи искључиво од овог једног потписа.

Дубина тачке очувања за `EXCEPTION` доступна је преко `PlSqlHost::savepoint_depth`; `TableStore` када је дубина већа од нуле одлаже оптимистички `kv_flush`, да се избегне да већ сачувани кључеви не могу локално да се уклоне.

Кеш функција индексиран је према OID-у или хешу изворног текста; LRU се одржава инвазивном повезаном листом; претрага, унапређење и избацивање имају сложеност `O(1)`.
