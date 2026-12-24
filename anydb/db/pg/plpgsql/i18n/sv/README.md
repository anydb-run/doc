# anydb_plpgsql

PL/pgSQL-kompilatorn, tolkaren och undantags-subtransaktionsmotorn i PostgreSQL 19.

Den kompilerar `CREATE FUNCTION`, `CREATE PROCEDURE` och anonyma `DO`-block till en indexerad mellanrepresentation (IR) som körs i den tillhörande `hio`-reaktorn; variabelplatser numreras vid kompilering och läses vid körning direkt via index med `Vec<OwnedDatum>`, utan behov av namnsökning.

## Användning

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

  // En cache per kärna; vid träff återanvänds den redan kompilerade IR:n direkt.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// Den faktiska exekutorn kopplar prepare/execute till TiKV-transaktioner och katalogen.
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

- Parametrar och returvärden: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, skalärer, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- Strömstyrning: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, dynamisk `EXECUTE ... USING`.
- Undantagshantering: Vid inträde i ett block med `EXCEPTION` skickas en implicit sparpunkt; vid fångst rullas endast de skrivoperationer och nya pessimistiska lås som utförts inom blocket tillbaka. Lokala variabler bevaras, transaktionen förblir användbar (går inte in i tillståndet `25P02`) och `GET STACKED DIAGNOSTICS` fylls i.
- Transaktionskontroll: Endast den översta icke-atomära `CALL procedure()` tillåter `COMMIT`/`ROLLBACK`; explicita transaktioner, vanliga funktioner, triggers och `EXCEPTION`-block returnerar alla `2D000`. En `FOR rec IN SELECT`-cursor som sträcker sig över en `COMMIT` materialiseras vid början av varje iteration.
- Inline-analys för `LANGUAGE sql`: `InlineEligibility` kontrollerar volatilitet, upprepad utvärdering, `STRICT`-anpassning, `SECURITY DEFINER`, `SET` på funktionsnivå samt rekursiva anropsloopar.

## Semantik

- `DECLARE ... CONSTANT` måste ha ett initialvärde; tilldelning till en konstant avslås vid kompilering; att skriva `NULL` till en `NOT NULL`-variabel utlöser `22004`.
- `GET CURRENT DIAGNOSTICS` accepterar endast `ROW_COUNT`; `GET STACKED DIAGNOSTICS` accepterar undantagsfält och kastar `0Z002` om ingen aktiv hanterare finns.
- `AND` / `OR` följer SQL:s tervärdeslogik med kortslutningsutvärdering, så `false AND expr` utvärderar inte `expr`.
- Variabelplatser som deklarerats i ett block återställs vid blockets inträde; i ett `DECLARE`-block inom en loop är variablerna tomma vid början av varje iteration.
- `END`-etiketten måste matcha etiketten för det block eller den loop där den befinner sig; nästlade block måste avslutas med ett semikolon.
- En funktion med `RETURNS SETOF record` och `OUT`-parametrar returnerar rader med `RETURN NEXT;`; en skalärfunktion med `OUT`-parametrar returnerar utdataraden när exekveringen når slutet.

## Design

`PlSqlHost` är en nollkostnads-`!Send`-trait; anroparen skickar den via statisk dispatch inom en enskild kärna. Tolkaren skickar endast SQL-text och parametrar till värden; funktionsanrop och typomvandlingar i uttryck hanteras också av värden, så detta lager är oberoende av kataloger eller typ-I/O.

`LoweredRoutine` är en fryst ingångspunkt som reducerar kompileringens utdata till `anydb_sql_vm`: den lagrar rutinnamnet och ingångsblocket för den delade virtuella maskinen, och `run` exekverar den på anroparkärnan med PostgreSQL-uttryckssemantik. Kompileringens representation kan fortsätta utvecklas medan anroparen endast är beroende av denna enda signatur.

Sparpunktsdjupet för `EXCEPTION` exponeras via `PlSqlHost::savepoint_depth`; när djupet är större än noll fördröjer `TableStore` den optimistiska `kv_flush` för att undvika att redan persistenta nycklar inte längre kan poppas lokalt.

Funktionscachen indexeras efter OID eller hash av källtexten och underhåller en LRU-lista med en invasiv länkad lista; sökning, upplyftning och bortträngning sker alla i `O(1)`.
