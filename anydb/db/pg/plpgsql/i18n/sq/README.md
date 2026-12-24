# anydb_plpgsql

Kompilatori, interpretuesi dhe motori i nëntransaksioneve të përjashtimeve i PL/pgSQL për PostgreSQL 19.

Ai i kompilon `CREATE FUNCTION`, `CREATE PROCEDURE` dhe blloqet anonime `DO` në një përfaqësim të ndërmjetshëm (IR) të indeksuar, i cili ekzekutohet në reaktorin përkatës `hio`; pozicionet e ndryshoreve numërohen gjatë komplementimit, ndërsa gjatë ekzekutimit lexohen drejtpërdrejt sipas indeksit përmes `Vec<OwnedDatum>`, pa pasur nevojë për kërkim sipas emrit.

## Përdorimi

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

  // Një keshë për çdo bërthamë; kur përputhet, IR-i i komplementuar ripërdoret drejtpërdrejt.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// Ekzekutuesi aktual lidh prepare/execute me transaksionet dhe katalogun e TiKV.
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

## Karakteristikat funksionale

- Parametrat dhe vlerat e kthimit: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, skalarë, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- Rrjedha e kontrollit: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, dinamike `EXECUTE ... USING`.
- Përpunimi i përjashtimeve: kur hyhet në një bllok me `EXCEPTION`, shtohet një pikë ruajtjeje e fshehur; pas kapjes, rikthehen vetëm operacionet e shkrimit dhe kyçjet e reja pesimiste të kryera brenda atij blloku, ndryshoret vendore ruhen dhe transaksioni mbetet i disponueshëm (pa hyrë në gjendjen `25P02`), ndërsa mbushet `GET STACKED DIAGNOSTICS`.
- Kontrolli i transaksioneve: vetëm `CALL procedure()` jo-atomike në nivelin më të lartë lejon `COMMIT`/`ROLLBACK`; transaksionet e shprehura, funksionet e zakonshme, triggerat dhe blloqet `EXCEPTION` kthejnë të gjithë `2D000`. Kursorët `FOR rec IN SELECT` që shkojnë përtej një `COMMIT` materializohen në fillim të cikli.
- Analiza inline e `LANGUAGE sql`: `InlineEligibility` kontrollon ndryshueshmërinë, vlerësimin e përsëritur, përputhjen `STRICT`, `SECURITY DEFINER`, `SET` në nivel funksioni dhe ciklet e thirrjeve rekursive.

## Semantika

- `DECLARE ... CONSTANT` duhet të ketë një vlerë fillestare; caktimi i vlerave ndaj konstanteve refuzohet gjatë komplementimit; shkrimi i `NULL` në një ndryshore `NOT NULL` shkakton `22004`.
- `GET CURRENT DIAGNOSTICS` pranon vetëm `ROW_COUNT`; `GET STACKED DIAGNOSTICS` pranon fushat e përjashtimit dhe, kur nuk ka procesor aktiv, nxjerr `0Z002`.
- `AND` / `OR` ndjekin logjikën me tri vlera të SQL-it për vlerësimin me shkurtim, prandaj `false AND expr` nuk e vlerëson `expr`.
- Pozicionet e ndryshoreve të deklaruar në një bllok rishalohen kur hyhet në të; në blloqet `DECLARE` brenda cikleve, ndryshoret janë bosh në fillim të çdo iteracioni.
- Etiketa `END` duhet të përputhet me etiketën e bllokut ose të ciklit ku ndodhet; blloqet e ngulitura duhet të përfundojnë me pikëkoma.
- Funksionet `RETURNS SETOF record` me parametra `OUT` kthejnë rreshta përmes `RETURN NEXT;`; funksionet skalarë me parametra `OUT` kthejnë rreshtin e daljes kur ekzekutimi arrin fundin.

## Dizajn

`PlSqlHost` është një trait `!Send` pa kosto shtesë; palët thirrëse e përcjellin përmes shpërndarjes statike brenda një bërthame të vetme. Interpretuesi i përcjell hostit vetëm tekstin SQL dhe parametrat; thirrjet e funksioneve dhe shndërrimet e llojeve në shprehje gjithashtu kryhen përmes hostit, prandaj ky shtresë nuk varet nga katalogu apo I/O-ja e llojeve.

`LoweredRoutine` është pika hyrëse e ngrirë pas reduktimit të daljes së komplementimit në `anydb_sql_vm`: ajo ruan emrin e rutinës dhe bllokun hyrës të makinës virtuale të përbashkët; `run` ekzekutohet në bërthamën thirrëse sipas semantikës së shprehjeve të PostgreSQL. Përfaqësimi i komplementimit mund të vazhdojë të evoluojë, ndërsa palët thirrëse mbështeten vetëm në këtë nënshkrim të vetëm.

Thellësia e pikave të ruajtjes të `EXCEPTION` zbulohet përmes `PlSqlHost::savepoint_depth`; kur thellësia është më e madhe se zero, `TableStore` vonon `kv_flush` optimist, për të shmangur që çelësat tashmë të persistuar të mos mund të hiqen lokalisht.

Keshja e funksioneve indeksohet sipas OID-it ose hash-it të kodit burimor dhe mban listën LRU me anë të një lidhjeje intruzive; kërkimi, ngritja dhe nxjerrja janë të gjitha `O(1)`.
