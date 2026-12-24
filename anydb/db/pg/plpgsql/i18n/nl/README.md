# anydb_plpgsql

De PL/pgSQL-compiler, -interpreter en het subtransactie-engine voor uitzonderingen van PostgreSQL 19.

Het compileert `CREATE FUNCTION`, `CREATE PROCEDURE` en anonieme `DO`-blokken naar een geïndexeerde tussenrepresentatie (IR), die wordt uitgevoerd op de bijbehorende `hio`-reactor. Variabele slots worden tijdens het compileren genummerd en tijdens de uitvoering rechtstreeks via index gelezen met `Vec<OwnedDatum>`, zonder dat naamopzoekingen nodig zijn.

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

  // Eén cache per core; bij een hit wordt de reeds gecompileerde IR direct hergebruikt.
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

## Functies

- Parameters en retourwaarden: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, scalaire waarden, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- Stromenbesturing: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, dynamische `EXECUTE ... USING`.
- Uitzonderingsafhandeling: bij het betreden van een blok met `EXCEPTION` wordt een impliciet spatiepunt gepusht. Na opvangen worden alleen de schrijfacties en nieuwe pessimistische locks die binnen dat blok zijn uitgevoerd teruggedraaid; lokale variabelen blijven behouden en de transactie blijft beschikbaar (zonder de status `25P02` te bereiken), waarbij `GET STACKED DIAGNOSTICS` wordt gevuld.
- Transactiecontrole: alleen niet-atomaire `CALL procedure()` op het hoogste niveau staat `COMMIT`/`ROLLBACK` toe. Explisiete transacties, gewone functies, triggers en `EXCEPTION`-blokken retourneren allemaal `2D000`. Een cursor `FOR rec IN SELECT` die over een `COMMIT` heen loopt, wordt aan het begin van elke iteratie gematerialiseerd.
- Inline-analyse voor `LANGUAGE sql`: `InlineEligibility` controleert op mutabiliteit, herhaalde evaluatie, `STRICT`-uitlijning, `SECURITY DEFINER`, `SET` op functieniveau en recursieve call-cycli.

## Semantiek

- `DECLARE ... CONSTANT` moet een initiële waarde hebben; toewijzingen aan constanten worden tijdens het compileren geweigerd. Het schrijven van `NULL` naar een `NOT NULL`-variabele veroorzaakt `22004`.
- `GET CURRENT DIAGNOSTICS` accepteert alleen `ROW_COUNT`; `GET STACKED DIAGNOSTICS` accepteert uitzonderingsvelden en werpt `0Z002` als er geen actieve processor is.
- `AND` / `OR` volgen de SQL-driewaardige logica voor kortsluitingsevaluatie; daarom wordt `false AND expr` niet geëvalueerd.
- Bij het betreden van een blok worden de daarin gedeclareerde variabele slots gereset. Variabelen in een `DECLARE`-blok binnen een lus zijn aan het begin van elke iteratie leeg.
- Het `END`-label moet overeenkomen met het label van het blok of de lus waarin het zich bevindt; geneste blokken moeten eindigen met een puntkomma.
- Een functie met `RETURNS SETOF record` en `OUT`-parameters retourneert rijen via `RETURN NEXT;`. Een scalaire functie met `OUT`-parameters retourneert de uitvoerrij wanneer de uitvoering het einde bereikt.

## Ontwerp

`PlSqlHost` is een zero-overhead `!Send`-trait. Binnen één core wordt deze via statische dispatching doorgegeven aan de aanroeper. De interpreter geeft alleen de SQL-tekst en parameters door aan de host; functieaanroepen en typeconversies in expressies worden eveneens via de host uitgevoerd. Deze laag is dus niet afhankelijk van de catalogus of type-I/O.

`LoweredRoutine` is een bevroren instappunt dat ontstaat na het reduceren van de compilatie-output tot `anydb_sql_vm`. Het slaat de routinenaam en het instapblok van de gedeelde virtuele machine op. `run` wordt uitgevoerd op de aanroepende core met de expressie-semantiek van PostgreSQL. De compilatie-representatie kan verder evolueren, terwijl de aanroeper enkel op deze enkele handtekening vertrouwt.

De diepte van de spatiepunten van `EXCEPTION` wordt blootgesteld via `PlSqlHost::savepoint_depth`. Wanneer deze diepte groter is dan nul, stelt `TableStore` de optimistische `kv_flush` uit om te voorkomen dat reeds persistente sleutels lokaal niet meer kunnen worden verwijderd.

De functiecache is geïndexeerd op OID of de hash van de broncode en onderhoudt een LRU-lijst met een invasieve gelinkte lijst. Zoeken, promoveren en verwijderen zijn allemaal `O(1)`.
