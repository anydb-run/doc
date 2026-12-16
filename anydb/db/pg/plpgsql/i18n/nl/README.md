# anydb_plpgsql

De PL/pgSQL-compiler, -interpreter en uitzonderings-subtransactie-engine van PostgreSQL 19.

Het compileert `CREATE FUNCTION`, `CREATE PROCEDURE` en anonieme `DO`-blokken naar geïndexeerde IR, die wordt uitgevoerd op de bezittende `hio`-reactor; variabelen-slots worden genummerd tijdens de compilatietijd en rechtstreeks op index gelezen via `Vec<OwnedDatum>` op runtime, zonder naamopzoeking.

## Gebruik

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

  // Eén cache per kernel; bij een hit wordt de gecompileerde IR rechtstreeks hergebruikt.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// De echte executor koppel prepare/execute aan TiKV-transacties en de catalogus.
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

## Mogelijkheden

- Parameters en retourwaarden: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, scalars, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- Stromenbesturing: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, dynamische `EXECUTE ... USING`.
- Uitzonderingen: het betreden van een blok met `EXCEPTION` duwt een impliciete savepoint op; na een catch worden alleen schrijvingen en nieuwe pessimistische locks die in dat blok zijn gedaan teruggerollen, lokale variabelen worden behouden, de transactie blijft bruikbaar (zonder overgang naar `25P02`) en `GET STACKED DIAGNOSTICS` wordt ingevuld.
- Transactiebeheer: alleen een niet-atomaire topniveau-`CALL procedure()` staat `COMMIT`/`ROLLBACK` toe; expliciete transacties, gewone functies, triggers en `EXCEPTION`-blokken retourneren `2D000`. Een `FOR rec IN SELECT`-cursor die een `COMMIT` overspant, wordt gematerialiseerd bij het starten van de lus.
- Inlineanalyse van `LANGUAGE sql`: `InlineEligibility` controleert volatiliteit, herhaalde evaluatie, `STRICT`-uitlijning, `SECURITY DEFINER`, functie-`SET` op functieniveau en recursieve aanroepcycli.

## Semantiek

- `DECLARE ... CONSTANT` vereist een initiële waarde; toekenning aan een constante wordt op compileertijd afgewezen; het schrijven van `NULL` in een `NOT NULL`-variabele veroorzaakt `22004`.
- `GET CURRENT DIAGNOSTICS` accepteert alleen `ROW_COUNT`; `GET STACKED DIAGNOSTICS` accepteert uitzonderingsvelden en veroorzaakt `0Z002` wanneer er geen actieve handler bestaat.
- `AND` / `OR` kortsluiten volgens de drie-waardige logica van SQL, dus `false AND expr` evalueert `expr` niet.
- Het binnentreden van een blok reset de door het gedclareerde slots; een `DECLARE`-blok binnen een lus start bij elke iteratie met lege variabelen.
- Een `END`-label moet overeenkomen met het label van het betreffende blok of de lus; geneste blokken moeten afsluiten met een puntkomma.
- Een `RETURNS SETOF record`-functie met `OUT`-parameters retourneert rijen via `RETURN NEXT;`; een scalaire functie met `OUT`-parameters retourneert de uitvoerrij wanneer de uitvoering het einde bereikt.

## Ontwerp

`PlSqlHost` is een `!Send`-trait zonder overhead; aanroepers geven het door via statische dispatch binnen een enkele core. De interpreter geeft uitsluitend SQL-tekst en parameters door aan de host, en functieaanroepen en typeconversies in expressies verlopen eveneens via de host, zodat deze laag niet afhangt van catalogi of type-I/O.

`LoweredRoutine` is het bevroren ingangspunt na het verlagen van de gecompileerde uitvoer naar `anydb_sql_vm`: het slaat de routinenaam en het entrieblok van de gedeelde virtuele machine op, en `run` voert uit op de aanroepende core met de expressiesemantiek van PostgreSQL. De compilatierepresentatie kan blijven evolueren, terwijl aanroepers alleen van deze ene signatuur afhangen.

De savepointdiepte voor `EXCEPTION` is blootgesteld via `PlSqlHost::savepoint_depth`; wanneer de diepte groter is dan nul, stelt `TableStore` het optimistische `kv_flush` uit om te voorkomen dat al-gepersisteerde sleutels lokaal niet meer uit de stapel te halen zijn.

De functiecache is geïndexeerd op OID of een hash van de brontekst en onderhoudt een LRU-lijst via een intrusive linked list; opzoekingen, promoties en evicties zijn allemaal `O(1)`.
