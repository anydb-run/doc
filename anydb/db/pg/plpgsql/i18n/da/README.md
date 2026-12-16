# anydb_plpgsql

PostgreSQL 19's PL/pgSQL-kompilator, fortolker og und-transaction-motor til undtagelser.

Den kompilierer `CREATE FUNCTION`, `CREATE PROCEDURE` og anonyme `DO`-blokke til indexeret IR, som kører på den ejsende `hio`-reaktor; variabelslotte nummereres ved kompileringstid og læses direkte via index gennem `Vec<OwnedDatum>` ved kørselstid, uden navnesøgning.

## Brug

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

  // Én cache pr. core; ved et hit genbruges den kompilierede IR direkte.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// Den reelle udføringsmotor kobler prepare/execute til TiKV-transaktioner og kataloget.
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

## Funktioner

- Parametre og returværdier: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, skalarer, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- Strømkontrol: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, dynamisk `EXECUTE ... USING`.
- Undtagelser: ved indtræden i en blok med `EXCEPTION` skubbes en implicit savepoint; efter en catch rulles kun skrivelser og nye pessimistiske låse, der er foretaget i den blok, tilbage, lokale variable bevares, transaktionen forbliver brugbar (uden at træde ind i `25P02`), og `GET STACKED DIAGNOSTICS` udfyldes.
- Transaktionsstyring: kun topniveau ikke-atomare `CALL procedure()` tillader `COMMIT`/`ROLLBACK`; eksplicitte transaktioner, almindelige funktioner, triggere og `EXCEPTION`-blokke returnerer `2D000`. En `FOR rec IN SELECT`-cursor, der spænder over en `COMMIT`, materialiseres, når loopet starter.
- `LANGUAGE sql`-inlineanalyse: `InlineEligibility` kontrollerer volatilitet, gentaget evaluering, `STRICT`-sammensætning, `SECURITY DEFINER`, funktionsniveauets `SET` og rekursive opkaldscyklusser.

## Semantik

- `DECLARE ... CONSTANT` skal have en startværdi; tildeling til en konstant afvises ved kompileringstid; skrivning af `NULL` til en `NOT NULL`-variabel udløser `22004`.
- `GET CURRENT DIAGNOSTICS` accepterer kun `ROW_COUNT`; `GET STACKED DIAGNOSTICS` accepterer undtagelsesfelter og udløser `0Z002`, når der ikke findes en aktiv handler.
- `AND` / `OR` kortslutter ifølge SQLs treværdilogik, så `false AND expr` evaluerer ikke `expr`.
- At gå ind i en blok nulstiller de slots, den har erklæret; en `DECLARE`-blok inde i et loop starter med tomme variabler ved hver iteration.
- En `END`-label skal matche labelen på dens blok eller loop; nestede blokke skal afsluttes med en semikolon.
- En `RETURNS SETOF record`-funktion med `OUT`-parametre returnerer rækker via `RETURN NEXT;`; en skalar funktion med `OUT`-parametre returnerer outputrækken, når eksekveringen når enden.

## Design

`PlSqlHost` er et nul-overhead-`!Send`-trait; kaldende overdrager det via statisk dispatch inden for en enkelt kerne. Tolkere giver kun SQL-tekst og parametre til værten, og funktionsopkald samt typekonversioner i udtryk går også gennem værten, så dette lag afhænger ikke af kataloger eller type-I/O.

`LoweredRoutine` er det fastfrosne indgangspunkt efter lowering af kompileret output til `anydb_sql_vm`: den gemmer rutinenavnet og indgangsblokken i den delte virtuelle maskine, og `run` eksekveres på den kaldende kerne med PostgreSQL-udtryksemantik. Kompilationsrepræsentationen kan fortsætte med at udvikle sig, mens kaldende kun afhænger af denne ene signatur.

Savepoint-dybden for `EXCEPTION` udstilles via `PlSqlHost::savepoint_depth`; når dybden er større end nul, udskyder `TableStore` optimistisk `kv_flush` for at undgå at gøre allerede persisterede nøgler umulige at poppe lokalt.

Funktionscache er indekseret med OID eller kilde-tekst-hash og vedligeholder en LRU-liste via en intrusive linked list; opslag, promotioner og eviktioner er alle `O(1)`.
