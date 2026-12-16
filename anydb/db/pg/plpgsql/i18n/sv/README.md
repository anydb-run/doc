# anydb_plpgsql

PostgreSQL 19:s PL/pgSQL-kompilerare, tolk och motor för undantagsundertransaktioner.

Den kompilerar `CREATE FUNCTION`, `CREATE PROCEDURE` och anonyma `DO`-block till indexerat IR, som körs på den tillhörande `hio`-reaktorn; variabelslot numreras vid kompileringsfasen och läses direkt via index genom `Vec<OwnedDatum>` vid körning, utan namnslaget.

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

  // En cache per kärna; vid träff återanvänds det kompilerade IR:et direkt.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// Den riktiga exekutorn ansluter prepare/execute till TiKV-transaktioner och katalogen.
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

## Funktionalitet

- Parametrar och returer: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, skalärdata, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- Strömstyrning: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, dynamisk `EXECUTE ... USING`.
- Undantag: när man går in i ett block med `EXCEPTION` skapas en implicit savepoint; efter fångst återställs endast skrivelser och nya pessimistiska lås som gjorts i det blocket, lokala variabler bevaras, transaktionen förblir användbar (utan att gå in i `25P02`) och `GET STACKED DIAGNOSTICS` fylls i.
- Transaktionshantering: endast top-nivåns icke-atomära `CALL procedure()` tillåter `COMMIT`/`ROLLBACK`; explicit transaktioner, vanliga funktioner, triggers och `EXCEPTION`-block returnerar `2D000`. En `FOR rec IN SELECT`-pekare som sträcker sig över en `COMMIT` materialiseras när loopen inleds.
- Inlinjeanalys av `LANGUAGE sql`: `InlineEligibility` kontrollerar volatilitet, upprepad utvärdering, `STRICT`-samstämmning, `SECURITY DEFINER`, funktionsnivåns `SET` samt rekursiva anropscykler.

## Semantik

- `DECLARE ... CONSTANT` måste ha ett initialvärde; tilldelning till en konstant avvisas på kompileringsstadiet; att skriva `NULL` till en `NOT NULL`-variabel utlöser undantaget `22004`.
- `GET CURRENT DIAGNOSTICS` accepterar endast `ROW_COUNT`; `GET STACKED DIAGNOSTICS` accepterar undantagsfält och utlöser `0Z002` när ingen aktiv hanterare finns.
- `AND` / `OR` kortsluts enligt SQL:s trevärdig logik, så `false AND expr` utvärderar inte `expr`.
- Inträde i ett block nollställer de spår det deklarerat; ett `DECLARE`-block inuti en loop startar med tomma variabler vid varje iteration.
- En `END`-etikett måste matcha det tillhörande blockets eller loops etikett; nästlade block måste avslutas med en semikolon.
- En `RETURNS SETOF record`-funktion med `OUT`-parametrar returnerar rader via `RETURN NEXT;`; en skalär funktion med `OUT`-parametrar returnerar utdataraden när exekveringen når slutet.

## Design

`PlSqlHost` är en nollöverhead-`!Send`-trait; anropare lämnar vidare den via statisk dispatch inom en enda kärna. Tolkaren levererar endast SQL-text och parametrar till värdet, och funktionsanrop samt typkonverteringar i uttryck går också via värdet, så detta lager är inte beroende av kataloger eller typ-I/O.

`LoweredRoutine` är den frusna infogångspunkten efter nedvandling av kompilerad utdata till `anydb_sql_vm`: den lagrar rutinens namn samt infogångsblocket i den delade virtuella maskinen, och `run` exekveras på den anropande kärnan med PostgreSQls uttryckssemantik. Kompilationsrepresentationen kan fortsätta att utvecklas, medan anropare endast är beroende av denna enda signatur.

Säkringspunktens djup för `EXCEPTION` exponeras via `PlSqlHost::savepoint_depth`; när djupet är större än noll skjuter `TableStore` upp den optimistiska `kv_flush` för att undvika att redan persistierade nycklar blir omöjliga att popa lokalt.

Funktionscachet indexeras efter OID eller källtextens hash och underhåller en LRU-lista via en invasiv länkad lista; sökningar, framryckningar och utkastningar är alla `O(1)`.
