# anydb_plpgsql

Kompilatori, interpretuesi dhe motori i nëntransaksioneve për përjashtimet i PL/pgSQL në PostgreSQL 19.

Ai kompton `CREATE FUNCTION`, `CREATE PROCEDURE` dhe blloqet anonime `DO` në IR me indeksim dhe i ekzekuton në reaktorin `hio` përkatës; vendet e ndryshoreve numërohen gjatë fazës së komptimit, ndërsa gjatë kohës së ekzekutimit lexohen drejtpërdrejt me indeksin e `Vec<OwnedDatum>`, pa bërë kërkim sipas emrit.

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

  // Një kashe për çdo bërthamë; pas goditjes, IR-i i komptuar ripërdoret drejtpërdrejt.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// Ekzekutuesi real lidh prepare/execute me transaksionet dhe katalogun e TiKV.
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

## Aftësitë

- Parametrat dhe kthimet: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, skalarë, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- Fluksi i kontrollit: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, `EXECUTE ... USING` dinamik.
- Përjashtimet: kur hyhet në një bllok me `EXCEPTION`, shtypet një pikë ruajtjeje e fshehur; pas kapjes, zhbëhen vetëm shkrimet e këtij blloku dhe kyçjet pesimiste të reja, ndryshoret vendore ruhen dhe transaksioni rifiton disponueshmërinë (pa hyrë në `25P02`), ndërsa plotësohet `GET STACKED DIAGNOSTICS`.
- Kontrolli i transaksioneve: vetëm `CALL procedure()` joatomik në nivelin më të lartë lejon `COMMIT`/`ROLLBACK`; transaksionet e shprehura, funksionet e zakonshme, trigger-at dhe brenda blloqeve `EXCEPTION` kthejnë `2D000`. Kurset `FOR rec IN SELECT` që shkojnë përtej `COMMIT`-it janë materializuar tashmë kur hyhet në cikël.
- Analiza e brendshme e `LANGUAGE sql`: `InlineEligibility` kontrollon ndryshueshmërinë, vlerësimin e përsëritur, përputhjen `STRICT`, `SECURITY DEFINER`, `SET` në nivel funksioni dhe ciklethë të thirrjeve rekursive.

## Semantika

- `DECLARE ... CONSTANT` duhet të ketë një vlerë fillestare; caktimi i vlerave ndaj konstanteve refuzohet gjatë fazës së komptimit; shkrimi i `NULL` në një ndryshore `NOT NULL` shkakton `22004`.
- `GET CURRENT DIAGNOSTICS` pranon vetëm `ROW_COUNT`; `GET STACKED DIAGNOSTICS` pranon fushat e përjashtimeve dhe, kur nuk ka procesor aktiv, shkak
- `AND` / `OR` zbatojnë shkurtim sipas logjikës me tre vlera të SQL-it, prandaj `false AND expr` nuk e vleron `expr`.
- Kur hyhet në një bllok, rindërtohen slloqet e deklaruara në atë bllok; blloqet `DECLARE` brenda cikleve fillojnë me ndryshore të zbrazeta në çdo përsëritje.
- Etiketa `END` duhet të përputhet me etiketën e bllokut ose të ciklit; blloqet e ndërthurura duhet të përfundojnë me pikëpresje.
- Funksionet `RETURNS SETOF record` me parametrat `OUT` kthejnë rreshta me `RETURN NEXT;`; funksionet skalare me parametrat `OUT` kthejnë rreshtin e daljes kur arrijnë në fund të ekzekutimit.

## Projektim

`PlSqlHost` është trait `!Send` me kosto zero; ana thirrëse e kalon me shpërndarje statike brenda të njëjtës bërthame. Interpretuesi i dorëzon hostit vetëm tekstin SQL dhe parametrat; thirrjet e funksioneve dhe shndërrimet e llojeve në shprehje kalojnë gjithashtu përmes hostit, prandaj këtu nuk ka varësi nga katalogu ose I/O-ja e llojeve.

`LoweredRoutine` është hyrja e ngrehte ku produkti i kompilimit ulet në `anydb_sql_vm`: ruan emrin e rutinës dhe bllokun hyrës të makinës virtuale të përbashkët, `run` ekzekutohet në bërthamën e thirrëse sipas semantikës së shprehjeve të PostgreSQL. Përfaqësimi i kompilimit mund të vazhdojë të evolucionoj, ana thirrëse mbahet vetëm te ky nënshkrim.

Thellësia e pikave të ruajtjes së `EXCEPTION` zbulohet përmes `PlSqlHost::savepoint_depth`; `TableStore` e vonon `kv_flush`-in optimist kur thellësia është më e madhe se zero, për të shmangur që çelësat e shqitur në disk të mos mund të hiqen lokalisht.

Kasheja e funksioneve indeksohet sipas OID ose hash-it të tekstit burimor; përdor listë të lidhur intrusive për të ruajtur rendin LRU, kërkimi, ngritja dhe eliminimi janë të gjitha `O(1)`.
