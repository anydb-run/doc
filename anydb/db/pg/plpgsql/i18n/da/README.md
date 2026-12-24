# anydb_plpgsql

PostgreSQL 19s PL/pgSQL-kompiler, -fortolker og undtagelses-subtransaktionsmotor.

Den kompilerer `CREATE FUNCTION`, `CREATE PROCEDURE` og anonyme `DO`-blokke til en indekseret mellemrepræsentation (IR), som køres i den tilhørende `hio`-reaktor; variabelpladser nummerseres ved kompilering og læses direkte via indeks under kørsel med `Vec<OwnedDatum>`, uden behov for navnesøgning.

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

  // Én cache pr. kerne; ved træf genbruges den allerede kompilerede IR direkte.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// Den faktiske eksekutor kobler prepare/execute til TiKV-transaktioner og kataloger.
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
- Undtagelseshåndtering: Når en blok med `EXCEPTION` indledes, pushes et implicit savepoint; efter fangst rulles kun de skriveoperationer og nye pessimistiske lås tilbage, der blev udført inden for blokken. Lokale variable bevares, transaktionen forbliver brugbar (uden at gå ind i `25P02`-tilstanden), og `GET STACKED DIAGNOSTICS` udfyldes.
- Transaktionsstyring: Kun ikke-atomar `CALL procedure()` på topniveau tillader `COMMIT`/`ROLLBACK`; eksplícite transaktioner, almindelige funktioner, triggers og `EXCEPTION`-blokke returnerer alle `2D000`. En cursor som `FOR rec IN SELECT`, der strækker sig over en `COMMIT`, materialiseres ved loopstart.
- Inline-analyse for `LANGUAGE sql`: `InlineEligibility` kontrollerer mutabilitet, gentagen evaluering, `STRICT`-overensstemmelse, `SECURITY DEFINER`, funktionsspecifikke `SET`-indstillinger samt rekursive kaldesløjfer.

## Semantik

- `DECLARE ... CONSTANT` skal have en initialværdi; tildeling til konstanter afvises ved kompilering; skrivning af `NULL` til en `NOT NULL`-variabel udløser `22004`.
- `GET CURRENT DIAGNOSTICS` accepterer kun `ROW_COUNT`; `GET STACKED DIAGNOSTICS` accepterer undtagelsesfelter og kaster `0Z002`, hvis der ikke findes nogen aktiv processor.
- `AND` / `OR` følger SQLs treværdilogik ved kortslutningsevaluering, så `false AND expr` evaluerer ikke `expr`.
- Ved indledning af en blok nulstilles de variabler, der er deklareret i den; i en `DECLARE`-blok inde i en løkke er variablerne tomme ved begyndelsen af hver iteration.
- `END`-mærket skal matche mærket for den blok eller løkke, det befinder sig i; indlejrede blokke skal afsluttes med et semikolon.
- En funktion med `RETURNS SETOF record` og `OUT`-parametre returnerer rækker via `RETURN NEXT;`; en skalar funktion med `OUT`-parametre returnerer outputrækken, når eksekveringen når slutningen.

## Design

`PlSqlHost` er et zero-overhead `!Send`-trait; kaldende kode formidler det via statisk dispatch inden for en enkelt kerne. Fortolkeren sender kun SQL-tekst og parametre til værten; funktionskald og typekonverteringer i udtryk håndteres også gennem værten, så dette lag er ikke afhængigt af kataloger eller type-I/O.

`LoweredRoutine` er et frosset entry point, der reducerer kompileringens output til `anydb_sql_vm`: det lagrer rutinenavnet og entry-blokken for den delte virtuelle maskine, og `run` eksekverer det på den kaldende kerne med PostgreSQL-udtryksemantik. Kompileringens repræsentation kan fortsat udvikles, mens kaldende kode kun er afhængig af denne ene signatur.

Savepoint-dybden for `EXCEPTION` eksponeres via `PlSqlHost::savepoint_depth`; når dybden er større end nul, udskyder `TableStore` den optimistiske `kv_flush` for at sikre, at allerede persistente nøgler kan poppes lokalt.

Funktionscachen indekseres efter OID eller hash af kildeteksten og opretholder en LRU-liste med en invasiv linked-liste; søgning, oprykning og udskiftning er alle `O(1)`.
