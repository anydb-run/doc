# anydb_plpgsql

Kompajler, tumač i mehanizam podtransakcija izuzetaka za PL/pgSQL u PostgreSQL 19.

Kompajlira `CREATE FUNCTION`, `CREATE PROCEDURE` i anonimne `DO` bloke u indeksirani IR, koji se izvršava na nadređenoj `hio` reaktori; slotovi promenljivih se numerišu u vreme kompajliranja i čitaju se direktno po indeksu preko `Vec<OwnedDatum>` u vreme rada, bez pretrage po imenu.

## Upotreba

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

  // Jedan keš po jezgru; pri pogotku, kompajlirani IR se direktno ponovo koristi.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// Stvarni izvršitelj povezuje prepare/execute sa TiKV transakcijama i katalogom.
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

## Mogućnosti

- Parametri i povraćaji: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, skolari, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- Tok kontrole: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, dinamički `EXECUTE ... USING`.
- Izuzeci: ulaskom u blok sa `EXCEPTION` dodaje se implicitni savepoint; nakon hvatanja, vršaju se samo upisi i nove pesimističke blokade napravljene u tom bloku, lokalne promenljive se zadržavaju, transakcija ostaje upotrebljiva (bez ulaska u `25P02`), a `GET STACKED DIAGNOSTICS` se popunjava.
- Управљање трансакцијама: само не-атомски `CALL procedure()` на вршном нивоу дозвољава `COMMIT`/`ROLLBACK`; експлицитне трансакције, обичне функције, тригери и `EXCEPTION` блокови враћају `2D000`. Курсор `FOR rec IN SELECT` који претича `COMMIT` материјализује се при почетку циклa.
- `LANGUAGE sql` инлајн анализа: `InlineEligibility` проверава волатилност, поновну процену, `STRICT` поравнање, `SECURITY DEFINER`, функцијски ниво `SET` и циклусе рекурзивних позива.

## Семантика

- `DECLARE ... CONSTANT` мора имати почетну вредност; додела константи одбија се у фази компилације; уписивање `NULL` у `NOT NULL` променљиву изазива `22004`.
- `GET CURRENT DIAGNOSTICS` прихвата само `ROW_COUNT`; `GET STACKED DIAGNOSTICS` прихвата поља изајекције и изазива `0Z002` када не постоји активни обрађивач.
- `AND` / `OR` корате скраћено крозење у складу са тро-вредносном логиком SQL-а, па `false AND expr` не процењује `expr`.
- Улазак у блок ресетује слотове које је тај блок декларирао; `DECLARE` блок у циклусу почиње са празним променљивим у свакој итерацији.
- Ознака `END` мора се поклапати са ознаком свог блока или циклуса; угнежђени блокови морају завршавати тачком са зарезом.
- `RETURNS SETOF record` функција са `OUT` параметрима враћа редове преко `RETURN NEXT;`; скаларна функција са `OUT` параметрима враћа излазни ред када извршавање стигне до краја.

## Дизајн

`PlSqlHost` је траjt нултог трошка `!Send`; позивачи га прослеђују преко статичког диспатча унутар једног језгра. Интерпретер предаје домаћину само SQL текст и параметре, а позиви функција и конверзије типова у изразима такође пролазе кроз домаћина, па овај слој не зависи ни од каталога ни од У/И типова.

`LoweredRoutine` је фиксна тачка улаза након спуштања компилираног излаза у `anydb_sql_vm`: чува назив рутине и улазни блок заједничке виртуелне машине, а `run`

Dubina čvora za čuvanje za `EXCEPTION` izložena je putem `PlSqlHost::savepoint_depth`; kada je dubina veća od nule, `TableStore` odlaga optimistički `kv_flush` kako ne bi ključevi koji su već perzistentovani postali nemogući za lokalno uklanjanje.

Keš funkcija indeksiran je po OID-u ili hešu izvornog teksta i održava LRU listu putem intruzivnog isprepletenog popisa; pretrage, unapređenja i isključenja su sva `O(1)`.
