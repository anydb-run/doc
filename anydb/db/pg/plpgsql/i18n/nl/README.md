# anydb_plpgsql

De PL/pgSQL-compiler, -interpreter en de subtransactie-engine voor uitzonderingen in PostgreSQL 19.

Het compileert `CREATE FUNCTION`, `CREATE PROCEDURE` en anonieme `DO`-blokken naar geïndexeerde IR, die wordt uitgevoerd op de bijbehorende `hio`-reactor. Variabele slots worden op compileertijd genummerd en op draaitijd rechtstreeks gelezen via indexering op `Vec<OwnedDatum>`, zonder naamopslag.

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

  // Eén cache per kern; na een hit wordt de reeds gecompileerde IR direct hergebruikt.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// De daadwerkelijke executor koppelt prepare/execute aan de transacties en het catalogus van TiKV.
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

- Parameters en retourwaarden: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, scalairen, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- Stroombesturing: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, dynamische `EXECUTE ... USING`.
- Uitzonderingen: bij het betreden van een blok met `EXCEPTION` wordt een impliciet herstelpunt op de stack geplaatst. Na opvangen worden alleen de schrijfacties en nieuwe pessimistische locks van dat blok teruggedraaid; lokale variabelen blijven behouden en de transactie blijft bruikbaar (zonder overgang naar `25P02`), en `GET STACKED DIAGNOSTICS` wordt ingevuld.
- Transactiebesturing: alleen niet-atomaire `CALL procedure()` op het hoogste niveau staat `COMMIT`/`ROLLBACK` toe; binnen expliciete transacties, gewone functies, triggers en `EXCEPTION`-blokken wordt `2D000` geretourneerd. Een cursor in `FOR rec IN SELECT` die een `COMMIT` overspant, wordt bij het betreden van de lus al gematerialiseerd.
- Inline-analyse voor `LANGUAGE sql`: `InlineEligibility` controleert op mutabiliteit, herhaalde evaluatie, `STRICT`-uitlijning, `SECURITY DEFINER`, `SET` op functieniveau en recursieve call-cycli.

## Semantiek

- `DECLARE ... CONSTANT` vereist een initiële waarde; toewijzing aan constanten wordt op compileertijd geweigerd; het schrijven van `NULL` naar een `NOT NULL`-variabele levert `22004` op.
- `GET CURRENT DIAGNOSTICS` accepteert alleen `ROW_COUNT`; `GET STACKED DIAGNOSTICS` accepteert uitzonderingsvelden en levert `0Z002` op als er geen actief verwerkingsblok is.
- `AND` / `OR` gebruiken kortsluiting volgens de drierwaardelogica van SQL; daarom wordt `expr` niet geëvalueerd bij `false AND expr`.
- Bij het betreden van een blok worden de slots die in dat blok zijn gedeclareerd gereset; een `DECLARE`-blok binnen een lus start bij elke iteratie met lege variabelen.
- Het `END`-label moet overeenkomen met het label van het blok of de lus; geneste blokken moeten eindigen met een puntkomma.
- Een functie met `OUT`-parameters en `RETURNS SETOF record` retourneert rijen met `RETURN NEXT;`; een scalaire functie met `OUT`-parameters retourneert bij het bereiken van het einde de uitvoerrij.

## Ontwerp

`PlSqlHost` is een zero-overhead `!Send`-trait; de aanroeper levert deze via statische dispatch binnen één kern. De interpreter geeft alleen de SQL-tekst en parameters door aan de host; functieaanroepen en typeconversies in expressies worden eveneens via de host afgehandeld, waardoor hier geen afhankelijkheid ontstaat van de catalogus of type-I/O.

`LoweredRoutine` is een bevroren instappunt waarin het compilerresultaat wordt gereduceerd tot `anydb_sql_vm`: het bewaart de routinenaam en het instapblok van de gedeelde virtuele machine, en `run` voert deze uit op de aanroepende kern volgens de expressiesemantiek van PostgreSQL. De compilatierepresentatie kan verder evolueren; de aanroeper vertrouwt uitsluitend op deze handtekening.

De diepte van de herstelpunten van `EXCEPTION` wordt blootgesteld via `PlSqlHost::savepoint_depth`; `TableStore` stelt bij een diepte groter dan nul de optimistische `kv_flush` uit, om te voorkomen dat reeds op schijf geschreven sleutels lokaal niet meer kunnen worden verwijderd.

De functiecaché wordt geïndexeerd op OID of de hash van de brontekst en onderhoudt LRU met een invasieve gelinkte lijst; zoeken, promoveren en verwijderen zijn allemaal `O(1)`.
