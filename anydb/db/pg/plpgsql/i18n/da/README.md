# anydb_plpgsql

PostgreSQL 19s PL/pgSQL-kompilerer, -fortolker og undtagelses-subtransaktionsmotor.

Den kompilerer `CREATE FUNCTION`, `CREATE PROCEDURE` og anonyme `DO`-blokke til indekseret IR, som udføres på den tilhørende `hio`-reaktor; variabelslot nummereres under kompilering og læses direkte ved runtime via indeks på `Vec<OwnedDatum>` uden navnesøgning.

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

  // Én cache pr. kerne; efter et hit genbruges den allerede kompilerede IR direkte.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// Den faktiske executor kobler prepare/execute til TiKV-transaktioner og kataloger.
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

- Parametre og returnering: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, skalarer, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- Kontrolflow: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE` og dynamisk `EXECUTE ... USING`.
- Undtagelser: Når en blok med `EXCEPTION` indledes, push'es et implicit savepoint; efter fangst rulles kun skriverier og nye pessimistiske låse i denne blok tilbage, lokale variable bevares, transaktionen er igen tilgængelig (uden at gå ind i `25P02`), og `GET STACKED DIAGNOSTICS` udfyldes.
- Transaktionsstyring: Kun ikke-atomar `CALL procedure()` på topniveau tillader `COMMIT`/`ROLLBACK`; eksplicitte transaktioner, almindelige funktioner, triggers og `EXCEPTION`-blokke returnerer `2D000`. En cursor i `FOR rec IN SELECT`, der strækker sig over en `COMMIT`, materialiseres ved indgang til cyklussen.
- `LANGUAGE sql`-inlineanalyse: `InlineEligibility` kontrollerer mutabilitet, gentagen evaluering, `STRICT`-overensstemmelse, `SECURITY DEFINER`, funktionsspecifikke `SET`-indstillinger og rekursive kaldesløjfer.

## Semantik

- `DECLARE ... CONSTANT` skal have en initialværdi; tildeling til konstanter afvises under kompilering; skrivering af `NULL` til en `NOT NULL`-variabel giver `22004`.
- `GET CURRENT DIAGNOSTICS` accepterer kun `ROW_COUNT`; `GET STACKED DIAGNOSTICS` accepterer undtagelsesfelter og giver `0Z002`, hvis der ikke er nogen aktiv handler.
- `AND` / `OR` kortslutter efter SQLs treværdilogik, så `false AND expr` evaluerer ikke `expr`.
- Ved indgang til en blok nulstilles de slot, der er deklareret i den blok; en `DECLARE`-blok inde i en cyklus starter med tomme variabler ved hver iteration.
- Et `END`-label skal svare til blokkens eller cyklussens label, og indlejrede blokke skal afsluttes med semikolon.
- En `RETURNS SETOF record`-funktion med `OUT`-parametre returnerer rækker med `RETURN NEXT;`; en skalarfunktion med `OUT`-parametre returnerer outputrækken ved eksekveringens afslutning.

## Design

`PlSqlHost` er en omkostningsfri `!Send`-trait, som kaldende kode sender ind via statisk dispatch inden for én kerne. Fortolkeren overlader kun SQL-tekst og parametre til værten; funktionskald og typekonversioner i udtryk går også gennem værten, så der er ingen afhængighed af kataloger eller type-I/O her.

`LoweredRoutine` er et frossent indgangspunkt for at nedskalere kompileringsoutput til `anydb_sql_vm`: Det gemmer rutinenavnet og indgangsblokken for den delte virtuelle maskine, og `run` udfører det på kaldendekerne med PostgreSQL-udtryksemantik. Kompileringsrepræsentationen kan fortsat udvikles, mens kaldende kode kun afhænger af denne signatur.

Savepoint-dybden for `EXCEPTION` eksponeres via `PlSqlHost::savepoint_depth`; når dybden er større end nul, udskyder `TableStore` optimistisk `kv_flush` for at undgå, at allerede persisterede nøgler ikke kan pop'es lokalt.

Funktionscachen indekseres efter OID eller hash af kildeteksten og bruger en invasiv linklist til at opretholde LRU; søgning, forfremmelse og udkastning er alle `O(1)`.
