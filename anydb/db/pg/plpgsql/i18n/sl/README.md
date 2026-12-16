# anydb_plpgsql

PL/pgSQL prevodnik, interpretator in podtranzakcijski izjemo-orientiran motor za PostgreSQL 19.

Prevodi bloke `CREATE FUNCTION`, `CREATE PROCEDURE` in anonimne bloke `DO` v indeksirano IR, ki se izvaja na lastniškem `hio` reaktorju; prostori za spremenljivke se ob prevajanju zapreštejajo in se ob izvajanju neposredno bereta po indeksu prek `Vec<OwnedDatum>`, brez iskanja po imenu.

## Uporaba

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

  // En predpomnilnik na jedro; pri zadetku se previrana IR neposredno znova uporabi.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// Pravi izvajalec poveže pripravo in izvajanje s TiKV transakcijami in katalogom.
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

## Zmožnosti

- Parametri in vrnitve: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, skalarni tipi, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- Krmiljenje toka: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, dinamično `EXECUTE ... USING`.
- Izjeme: vstop v blok z `EXCEPTION` potisne implicitno varovalno točko; po zajemu se povrnejo le zapisovanja in novi pesimistični zaklepi, narejeni v tem bloku, lokalne spremenljivke se ohranijo, transakcija ostane uporabna (brez vstopa v `25P02`), polnjeno pa je tudi `GET STACKED DIAGNOSTICS`.
- Nadzor transakcij: le najvišjo stopnjo neatomskega klica `CALL procedure()` dovoljuje `COMMIT`/`ROLLBACK`; eksplicitne transakcije, navadne funkcije, sprožilci in bloki `EXCEPTION` vrnejo `2D000`. Kazalnik `FOR rec IN SELECT`, ki prečka `COMMIT`, se materializira ob začetku zanke.
- `LANGUAGE sql` analiza vgradnje: `InlineEligibility` preveri nestalnost, ponovno oceno, usklajenost `STRICT`, `SECURITY DEFINER`, funkcijsko ravni `SET` in cikle rekurzivnih klicev.

## Semantika

- `DECLARE ... CONSTANT` mora imeti začetno vrednost; dodeljevanje konstanti se zavrne ob prevajanju; pisanje `NULL` v spremenljivko `NOT NULL` sproži `22004`.
- `GET CURRENT DIAGNOSTICS` sprejme samo `ROW_COUNT`; `GET STACKED DIAGNOSTICS` sprejme izjemna polja in sproži `0Z002`, ko aktivni obravnavalec ni prisoten.
- `AND` / `OR` prekrajšata izvajanje po SQL logiki treh vrednosti, zato `false AND expr` ne oceni `expr`.
- Vstop v blok ponastavi predmete, ki jih je izjavil; blok `DECLARE` znotraj zanke na vsaki iteraciji začne s praznimi spremenljivkami.
- Oznaka `END` se mora ujemati z oznako svojega bloka ali zanke; gnezdene bloke je treba zaključiti s podpičljajem.
- Funkcija `RETURNS SETOF record` s parametri `OUT` vrne vrstice s `RETURN NEXT;`; skalarna funkcija s parametri `OUT` vrne izhodno vrstico, ko izvedba doseže konec.

## Zasnova

`PlSqlHost` je lastnost `!Send` brez dodatnih stroškov; kličočki jo prenašajo s statičnim usmerjanjem znotraj enojega jedra. Interpretor gostitelju poda le SQL besedilo in parametre, klici funkcij in pretvorbe tipov v izrazih pa prav tako potekajo prek gostitelja, zato ta plast ni odvisna od katalogov ali vnosa/izhoda tipov.

`LoweredRoutine` je zamrznjena vhodna točka po spuščanju prevledega izhoda v `anydb_sql_vm`: shrani ime routine in vhodni blok skupne virtualne machine, `run` pa se izvede na klicajočem jedru s semantiko izrazov PostgreSQLa. Predstavitev prevajanja se lahko nadalje razvija, kličočki pa so odvisni le od tega enega podpisa.

Globina točk shranjevanja za `EXCEPTION` je izpostavljena prek `PlSqlHost::savepoint_depth`; ko je globina večja od nič, `TableStore` odloži optimistično `kv_flush`, da prepreči, da bi že trajno shranjeni ključi postali nemožni za lokalno izvlečenje.

Predpomnilnik funkcij je indeksiran po OID-u ali ključu izvornega besedila in vzdržuje LRU seznam s pomočjo intruzivne verige; poiski, napredovanja in izločitve so vsi `O(1)`.
