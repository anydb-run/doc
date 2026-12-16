# anydb_plpgsql

Kompajler, tumač i podtranzakcijski motor iznimaka PL/pgSQL-a za PostgreSQL 19.

Kompajlira blokove `CREATE FUNCTION`, `CREATE PROCEDURE` i anonimne `DO` blokove u indeksirani IR, koji se izvršava na pripadajućem `hio` reaktoru; slotovi varijabli dobivaju broj na vrijeme kompajliranja i čitaju se izravno po indeksu putem `Vec<OwnedDatum>` na vrijeme izvršavanja, bez traženja po imenu.

## Korištenje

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

  // Po jedan keš po jezgri; pri pogotka, kompajlirani IR se izravno ponovno koristi.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// Stvarni izvršitelj povezuje prepare/execute s TiKV tranzakcijama i katalogom.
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

## Mogućnosti

- Parametri i povraćanje: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, skalari, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- Tok izvršavanja: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, dinamički `EXECUTE ... USING`.
- Iznimke: ulazak u blok s `EXCEPTION`-om gura implicitni savepoint; nakon hvatanja, vraćaju se samo upisi i nove pesimističke zaključanja napravljene u tom bloku, lokalne varijable se čuvaju, tranzakcija ostaje upotrebljiva (bez ulaska u `25P02`), a `GET STACKED DIAGNOSTICS` se popunjava.
- Kontrola transakcija: samo vrhovna neatomarna `CALL procedure()` dopušta `COMMIT`/`ROLLBACK`; eksplicitne transakcije, obične funkcije, okidači i `EXCEPTION` blokovi vraćaju `2D000`. Kursor `FOR rec IN SELECT` koji obuhvaća `COMMIT` materijalizira se pri početku petlje.
- Analiza ugradnje `LANGUAGE sql`: `InlineEligibility` provjerava volatilnost, ponovljenu evaluaciju, usklađenost s `STRICT`, `SECURITY DEFINER`, razinu `SET` na razini funkcije i cikluse rekurzivnog poziva.

## Semantika

- `DECLARE ... CONSTANT` mora imati početnu vrijednost; dodjela konstanti odbija se u trenutku kompilacije; upisivanje `NULL` u varijablu `NOT NULL` izaziva `22004`.
- `GET CURRENT DIAGNOSTICS` prihvaća samo `ROW_COUNT`; `GET STACKED DIAGNOSTICS` prihvaća polja iznimki i izaziva `0Z002` kada ne postoji aktivni rukovatelj.
- `AND` / `OR` skraćuju evaluaciju prema SQL trostupanjskoj logici, pa `false AND expr` ne evaluira `expr`.
- Ulazak u blok poništava slotove koje je taj blok deklarirao; `DECLARE` blok unutar petlje počinje s praznim varijablama u svakoj iteraciji.
- Oznaka `END` mora odgovarati oznaki svog bloka ili petlje; ugniježdeni blokovi moraju se završavati točkom-zarezom.
- Funkcija `RETURNS SETOF record` s `OUT` parametrima vraća retke putem `RETURN NEXT;`; skalarna funkcija s `OUT` parametrima vraća izlazni redak kada se izvršenje dosegne do kraja.

## Dizajn

`PlSqlHost` je svojstvo `!Send` bez dodatnog troška; pozivači ga prosuđuju statičkom dispačom unutar jednog jezgra. Tumač hostu prosuđuje isključivo SQL tekst i parametre, a pozivi funkcija i konverzije tipova u izrazima također prolaze kroz host, pa taj sloj ne ovisi o katalogima niti o ulazu/izlazu tipova.

`LoweredRoutine` je fiksirana ulazna točka nakon snižavanja kompiliranih rezultata u `anydb_sql_vm`: pohranjuje naziv rutine i ulazni blok dijeljene virtualne mašine, a `run` se izvršava na pozivajućem jezgru semantikom izraza PostgreSQL-a. Reprezentacija kompilacije može i dalje evoluirati, dok pozivači ovise isključivo o ovom potpisu.

Dubina točke spremanja za `EXCEPTION` izložena je putem `PlSqlHost::savepoint_depth`; kada je dubina veća od nule, `TableStore` odgađa optimistički `kv_flush` kako bi se izbjeglo da već trajno pohranjeni ključevi postanu nemogući za lokalno ukloniti.

Predmemorija funkcija indeksira se po OID-u ili hešu izvornog teksta i održava LRU popis putem invazivno povezanog popisa; pretrage, promoviranja i evikcije su sve `O(1)`.
