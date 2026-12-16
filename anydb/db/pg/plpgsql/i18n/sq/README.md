# anydb_plpgsql

Kompilatori, interpretuesi dhe motori i nën-транзaksioneve të përjashtimeve PL/pgSQL për PostgreSQL 19.

AI kompilon bllokat `CREATE FUNCTION`, `CREATE PROCEDURE` dhe bllokat anonime `DO` në IR të indeksuar, i cili ekzekutohet në reaktorin `hio` pronësi; vendet e variablave numerohen në kohën e kompilimit dhe lexohen drejt sipas indeksi përmes `Vec<OwnedDatum>` në kohën e ekzekutimit, pa kërkim emri.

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

  // Një kesh per bërthorë; në goditje, IR-i i kompiluar ripërdoret drejt.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// Ekzekutori i vërtetë lidh prepare/execute me TRANSAKSIONET TiKV dhe katalogun.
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

- Parametrat dhe kthimet: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, skalare, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- Rrjedha e kontrollit: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, dinamike `EXECUTE ... USING`.
- Përjashtimet: hyrja në një bllok me `EXCEPTION` shton një pikë ruajtjeje impliqite; pas kapjes, vetëm shkrimet dhe kyçjet e reja pesimiste të bërë në atë bllok kthehen mbrapsht, ndryshoret lokale ruhen, TRANSAKSIONI mbetet i përdorshëm (pa hyrjen në `25P02`), dhe `GET STACKED DIAGNOSTICS` mbushet.
- Kontrolli i transaksioneve: vetëm `CALL procedure()` joatomike në nivelin kryesor lejon `COMMIT`/`ROLLBACK`; transaksionet eksplicitë, funksionet e zakonshme, trigger-et dhe bllokët `EXCEPTION` kthejnë `2D000`. Një kursor `FOR rec IN SELECT` që përban një `COMMIT` materializohet kur fillon cikli.
- Analiza inline e `LANGUAGE sql`: `InlineEligibility` kontrollon volatilitetin, vlerësimin e përsëritur, përputhjen me `STRICT`, `SECURITY DEFINER`, `SET` në nivel funksioni dhe ciklet e thirrjeve rekursive.

## Semantika

- `DECLARE ... CONSTANT` duhet të ketë një vlerë fillestare; caktimi te një konstantë refuzohet në kohën e kompilimit; shkrimi i `NULL` te një ndryshore `NOT NULL` ngrin `22004`.
- `GET CURRENT DIAGNOSTICS` pranon vetëm `ROW_COUNT`; `GET STACKED DIAGNOSTICS` pranon fushat e përjashtimeve dhe ngrin `0Z002` kur nuk ekziston asnjë trajtor aktiv.
- `AND` / `OR` aplikon shkurtim sipas logjikës me tre vlera në SQL, prandaj `false AND expr` nuk e vlereson `expr`.
- Hyjra në një bllok e riçon slotet që ai deklaroi; një bllok `DECLARE` brenda një cikli fillon me ndryshore të zbrazëta në çdo përsëritje.
- Etiketa `END` duhet të përputhet me etiketën e bllokut ose ciklit përkatës; bllokat e mbivendosura duhet të përfundojnë me pikë-pesht.
- Një funksion `RETURNS SETOF record` me parametra `OUT` kthen rreshtat përmes `RETURN NEXT;`; një funksion skalar me parametra `OUT` kthen rreshtin e daljes kur ekzekutimi arrin në fund.

## Dizajn

`PlSqlHost` është një veti `!Send` pa koste shtesë; thirrësit e kalojnë përmes dispatcherit statik brenda një bërës të vetëm. Interpretuesi i dorëzon vetëm tekstin SQL dhe parametrat host-it, dhe thirrjet e funksioneve si dhe konversionet e tipeve në shprehjet kalojnë gjithashtu përmes host-it, prandaj ky shtresë nuk varet nga kataloget ose I/O i tipeve.

`LoweredRoutine` është pika e ngritur e hyrjes pas uljes së daljes së kompiluar në `anydb_sql_vm`: ruaj emrin e rutinës dhe bllokin hyrës të makinës virtuale të përbashkët, dhe `run` ekzekutohet në bërësin thirrës me semantikat e shprehjeve PostgreSQL. Paraqitja e kompilimit mund të vazhdojë të evoluojë, ndërsa thirrësit varen vetëm nga ky nënshkrim.

Thellësia e savepoint-it për `EXCEPTION` exponohet përmes `PlSqlHost::savepoint_depth`; kur thellësia është më e madhe se zero, `TableStore` vónon `kv_flush` optimist për të shmangur që çelësit e tashmë persistuar të bëhen të pamundshëm për t'u hequr lokalisht.

Keshi i funksioneve indeksohet sipas OID ose hash-it të tekstit burimor dhe mbajnë një listë LRU përmes një liste të lidhur intrusive; kërkimet, promovimet dhe evikcionet janë të gjitha `O(1)`.
