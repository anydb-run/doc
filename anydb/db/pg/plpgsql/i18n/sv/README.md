# anydb_plpgsql

PostgreSQL 19:s PL/pgSQL-kompilator, tolk och undantagsmotor för deltransaktioner.

Den kompilerar `CREATE FUNCTION`, `CREATE PROCEDURE` och anonyma `DO`-block till indexerad IR som körs i den tillhörande `hio`-reaktorn. Variabelplatser numreras vid kompilering och läses vid körning direkt med index i `Vec<OwnedDatum>`, utan namnsökning.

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

  // En cache per kärna; vid träff återanvänds den kompilerade IR:n direkt.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// Den verkliga exekutorn kopplar prepare/execute till TiKV-transaktioner och katalogen.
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
- Kontrollflöde: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE` samt dynamisk `EXECUTE ... USING`.
- Undantag: När ett block med `EXCEPTION` påbörjas läggs en implicit sparposition på stacken. Vid fångst rullas endast de skrivningar och nya pessimistiska lås som gjorts inom blocket tillbaka; lokala variabler bevaras och transaktionen kan återupptas (utan att gå in i `25P02`), och `GET STACKED DIAGNOSTICS` fylls i.
- Transaktionskontroll: Endast den yttersta icke-atomära `CALL procedure()` tillåter `COMMIT`/`ROLLBACK`; inom explicita transaktioner, vanliga funktioner, triggers och `EXCEPTION`-block returneras `2D000`. En `FOR rec IN SELECT`-kursor som sträcker sig över en `COMMIT` materialiseras när loopen påbörjas.
- Inline-analys för `LANGUAGE sql`: `InlineEligibility` kontrollerar volatilitet, upprepad utvärdering, `STRICT`-anpassning, `SECURITY DEFINER`, `SET` på funktionsnivå samt rekursiva anropsloopar.

## Semantik

- `DECLARE ... CONSTANT` måste ha ett initialvärde; tilldelning till en konstant nekas vid kompilering; att skriva `NULL` till en `NOT NULL`-variabel ger felet `22004`.
- `GET CURRENT DIAGNOSTICS` accepterar endast `ROW_COUNT`; `GET STACKED DIAGNOSTICS` accepterar undantagsfält och ger felet `0Z002` om ingen aktiv hanterare finns.
- `AND` / `OR` kortsluter enligt SQL:s trefaldiga logik, så `false AND expr` utvärderar inte `expr`.
- Vid inträde i ett block återställs de platser som deklarerats i blocket; ett `DECLARE`-block inom en loop startar med tomma variabler vid varje iteration.
- Etiket i `END` måste matcha etiketten för blocket eller loopen, och nästlade block måste avslutas med ett semikolon.
- En funktion med `RETURNS SETOF record` och `OUT`-parametrar returnerar rader med `RETURN NEXT;`; en skalärfunktion med `OUT`-parametrar returnerar utdataraden när exekveringen når slutet.

## Design

`PlSqlHost` är en nollkostnads-`!Send`-trait som anroparen skickar vidare med statisk dispatch inom en enda kärna. Tolkaren överlämnar endast SQL-text och parametrar till värden; funktionsanrop och typomvandlingar i uttryck hanteras också av värden, så här finns inget beroende av katalogen eller typ-I/O.

`LoweredRoutine` är en nedbantad, fryst instigningspunkt för kompileringens resultat till `anydb_sql_vm`: den sparar rutinnamnet och instigningsblocket för den delade virtuella maskinen, och `run` exekverar den med PostgreSQL-uttryckssemantik på anroparkärnan. Kompileringens representation kan fortsätta utvecklas; anroparen är endast beroende av denna signatur.

Sparpositionsdjupet för `EXCEPTION` exponeras via `PlSqlHost::savepoint_depth`; när djupet är större än noll skjuter `TableStore` upp optimistisk `kv_flush` för att förhindra att redan skrivna nycklar inte kan tas bort lokalt.

Funktionscachen indexeras efter OID eller hash av källtexten och använder en invasiv länkad lista för att upprätthålla LRU; sökning, uppflyttning och eliminering är alla `O(1)`.
