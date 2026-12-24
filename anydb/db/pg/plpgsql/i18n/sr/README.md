# anydb_plpgsql

PL/pgSQL компилатор, интерпретатор и механизам за изузетачке потпроцесе у PostgreSQL 19.

Компилира `CREATE FUNCTION`, `CREATE PROCEDURE` и анонимне `DO` блокове у индексирану посредну репрезентацију (IR), која се покреће на припадајућем `hio` реактору; слотови променљивих нумеришу се при компилацији, а током извршавања директно се читају по индексу преко `Vec<OwnedDatum>`, без потраге по имену.

## Употреба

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

  // По један кеш по језгру; при поготку се директно поново користи већ компилирана IR.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// Стварни извршни механизам повезује prepare/execute са TiKV трансакцијама и каталогом.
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

## Карактеристике

- Параметри и повратне вредности: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, скаларне вредности, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- Tok kontrole: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, dinamički `EXECUTE ... USING`.
- Обрада изузетака: при уласку у блок са `EXCEPTION` поставља се имплицитна тачка очувања; након хватања враћају се само уписи извршени унутар тог блока и нова песимистичка закључавања, док се локалне променљиве задржавају, а трансакција остаје доступна (не прелази у стање `25P02`), при чему се попуњавају подаци преко `GET STACKED DIAGNOSTICS`.
- Контрола трансакција: само `CALL procedure()` на највишем нивоу, који није атомаран, дозвољава `COMMIT`/`ROLLBACK`; експлицитне трансакције, обичне функције, тригери и блокови `EXCEPTION` враћају `2D000`. Курсор `FOR rec IN SELECT` који прелази `COMMIT` материјализује се на почетку циклуса.
- Инлайнова анализа за `LANGUAGE sql`: `InlineEligibility` проверава променљивост, вишеструко израчунавање, усклађеност са `STRICT`, `SECURITY DEFINER`, поставке `SET` на нивоу функције и циклусе рекурзивних позива.

## Семантика

- `DECLARE ... CONSTANT` мора имати почетну вредност; додела вредности константи одбија се при компилацији; уписивање `NULL` у променљиву `NOT NULL` изазива `22004`.
- `GET CURRENT DIAGNOSTICS` прихвата само `ROW_COUNT`; `GET STACKED DIAGNOSTICS` прихвата поља изузетка и, када нема активног процесора, изазива `0Z002`.
- `AND` / `OR` спроводе скраћено израчунавање у складу са SQL логиком са три вредности, па `false AND expr` не израчунава `expr`.
- При уласку у блок ресетују се слотови променљивих декларисаних у њему; у блоку `DECLARE` унутар циклуса променљиве су празне на почетку сваке итерације.
- `END` ознака мора се подударати са ознаком блока или циклуса у којем се налази; уложени блокови морају се завршити тачком са зарезом.
- Функција са `RETURNS SETOF record` и `OUT` параметрима враћа редове преко `RETURN NEXT;`; скаларна функција са `OUT` параметрима враћа излазни ред када извршавање дође до краја.

## Дизајн

`PlSqlHost` је `!Send` трајт без додатних трошкова; позивалац га преноси преко статичке диспаче у оквиру једног језгра. Интерпретатор хосту преноси само SQL текст и параметре, док се позиви функција и конверзије типова у изразима такође обављају преко хоста, па овај слој не зависи од каталога ни од уноса/износа типова.

`LoweredRoutine` је замрзнута улазна тачка добијена снижавањем компилираног излаза на `anydb_sql_vm`: чува име рутине и улазни блок заједничког виртуелног машина, а `run` се извршава на позиваном језгру уз семантику PostgreSQL израза. Компилацијска репрезентација може наставити да се развија, док се позивалац ослања искључиво на овај једини потпис.

Дубина тачака очувања за `EXCEPTION` доступна је преко `PlSqlHost::savepoint_depth`; када је дубина већа од нуле, `TableStore` одлаже оптимистички `kv_flush` да не би онемогућио локално скидање већ персистентних кључева.

Кеш функција индексиран је према OID-у или хешу изворног текста, а LRU листа се одржава помоћу инвазивног повезаног списка; потрага, померање на врх и избацивање имају сложеност `O(1)`.
