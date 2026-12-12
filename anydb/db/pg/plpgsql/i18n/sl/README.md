# anydb_plpgsql

Kompilator, interpretator in podtransakcijski pogon izjem za PL/pgSQL v PostgreSQL 19.

Ukaze `CREATE FUNCTION`, `CREATE PROCEDURE` in anonsimne bloke `DO` prevede v indeksiran IR, ki se izvaja v pripadajočem reaktorju `hio`; reže za spremenljivke se dodelijo že med prevajanjem, med izvajanjem pa se neposredno berejo po indeksu iz `Vec<OwnedDatum>`, brez iskanja po imenu.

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

  // En predpomnilnik na jedro; po zadetku se neposredno ponovno uporabi že preveden IR.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// Pravi izvrševalec poveže prepare/execute s transakcijami in imenikom TiKV.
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

## Zmogljivosti

- Parametri in vračanje: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, skalarji, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- Nadzorni tok: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE` in dinamični `EXECUTE ... USING`.
- Izjeme: ob vstopu v blok z `EXCEPTION` se vstavi implicitna točka ohranjanja; po zajemu se razveljavi samo zapisovanje v tem bloku in nove pesimistične klavkule, lokalne spremenljivke pa ostanejo; transakcija je znova uporabna (ne pride do `25P02`), izpolni pa se tudi `GET STACKED DIAGNOSTICS`.
- Nadzor transakcij: samo neatomarni `CALL procedure()` na najvišji ravni dovoli `COMMIT`/`ROLLBACK`; v eksplicitnih transakcijah, običajnih funkcijah, sprožilcih in znotraj blokov `EXCEPTION` se vrne `2D000`. Kurilnik `FOR rec IN SELECT`, ki sega čez `COMMIT`, se ob vstopu v zanko materializira.
- Vstavljanje `LANGUAGE sql`: `InlineEligibility` preverja spremenljivost, ponovno ovrednotenje, usklajenost `STRICT`, `SECURITY DEFINER`, nastavke na ravni funkcije in kroge rekurzivnih klicev.

## Semantika

- `DECLARE ... CONSTANT` mora vsebovati začetno vrednost; dodeljevanje konstanti se zavrne že med prevajanjem; vpis `NULL` v spremenljivko `NOT NULL` povzroči napako `22004`.
- `GET CURRENT DIAGNOSTICS` sprejema samo `ROW_COUNT`; `GET STACKED DIAGNOSTICS` sprejema polja izjem, ob odsotnosti aktivnega obdelovalnika pa vrne `0Z002`.
- `AND` / `OR` uporabljata skrajšano ovrednotenje po logiki treh vrednosti SQL, zato `false AND expr` ne ovrednoti `expr`.
- Ob vstopu v blok se ponastavijo reže, deklarirane v njem; blok z `DECLARE` znotraj zanke se pri vsaki iteraciji začne s praznimi spremenljivkami.
- Oznaka `END` se mora ujemati z oznako bloka ali zanke, vloženi bloki pa se morajo končati s točko z vejico.
- Funkcija `RETURNS SETOF record` s parametri `OUT` vrne vrstice z `RETURN NEXT;`; skalarska funkcija s parametri `OUT` ob koncu izvajanja vrne izhodno vrstico.

## Zasnova

`PlSqlHost` je brezstroškovni vmesnik (trait) `!Send`, ki ga klicalec v okviru enega jedra preda s statično razporeditvijo. Interpretator gostu predaja samo SQL besedilo in parametre; klici funkcij in pretvorbe tipov v izrazih prav tako potekajo prek gosta, zato tu ni odvisnosti od imenika ali vhodno-izhodnih operacij za tipe.

`LoweredRoutine` je zamrznjena vhodna točka, v katero se prevedeni izdelek zmanjša na `anydb_sql_vm`: shrani ime rutine in vhodni blok skupne navidezne strojnice, `run` pa izvaja na kličujočem jedru po semantiki izrazov PostgreSQL. Predstavitev prevoda se lahko še razvija, klicalec pa je odvisen samo od tega podpisa.

Globina točk ohranjanja `EXCEPTION` je na voljo prek `PlSqlHost::savepoint_depth`; ko je globina večja od nič, `TableStore` odloži optimistični `kv_flush`, da se izogne temu, da bi že zapisani ključi ne bi bili mogoče lokalno odstraniti.

Predpomnilnik funkcij je indeksiran po OID-ju ali hešu izvornega besedila, LRU pa se vzdržuje z invazivno povezanim seznamom; iskanje, dvig prioritete in izločanje imajo vsi časovno zahtevnost `O(1)`.
