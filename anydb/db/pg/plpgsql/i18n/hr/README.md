# anydb_plpgsql

PL/pgSQL kompajler, interpretator i mehanizam podtransakcija za iznimke za PostgreSQL 19.

Kompajlira `CREATE FUNCTION`, `CREATE PROCEDURE` i anonimne `DO` blokove u indeksirani IR te ih izvršava na pripadnom `hio` reaktoru; utori za varijable numeriraju se u fazi kompajliranja, a u fazi izvršavanja izravno se čitaju indeksiranjem preko `Vec<OwnedDatum>`, bez traženja po imenu.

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

  // Po jedno predmemoriranje po jezgri; nakon pogotka izravno se ponovno koristi već kompajlirani IR.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// Stvarni izvršitelj povezuje prepare/execute s TiKV transakcijama i katalogom.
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

- Parametri i povratne vrijednosti: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, skalari, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- Kontrolni tijek: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE` te dinamički `EXECUTE ... USING`.
- Iznimke: pri ulasku u blok s `EXCEPTION` stavlja se implicitna točka spremanja; nakon hvatanja povlače se samo zapisi tog bloka i nova pesimistička zaključavanja, lokalne varijable se zadržavaju, transakcija ostaje upotrebljiva (ne ulazi se u `25P02`), a popunjava se i `GET STACKED DIAGNOSTICS`.
- Kontrola transakcija: samo `CALL procedure()` na najvišoj razini koji nije atomski dopušta `COMMIT`/`ROLLBACK`; unutar eksplicitnih transakcija, običnih funkcija, okidača i blokova `EXCEPTION` vraća se `2D000`. Kurzor u `FOR rec IN SELECT` koji se proteže preko `COMMIT` već je materijaliziran pri ulasku u petlju.
- Inline analiza za `LANGUAGE sql`: `InlineEligibility` provjerava mutabilnost, ponovljeno izračunavanje, usklađenost s `STRICT`, `SECURITY DEFINER`, postavke na razini funkcije i cikluse rekurzivnih poziva.

## Semantika

- `DECLARE ... CONSTANT` mora imati početnu vrijednost; dodjela konstanti odbija se u fazi kompajliranja; upisivanje `NULL` u varijablu `NOT NULL` daje pogrešku `22004`.
- `GET CURRENT DIAGNOSTICS` prihvaća samo `ROW_COUNT`; `GET STACKED DIAGNOSTICS` prihvaća polja iznimke, a pri nepostojanju aktivnog rukovatelja daje pogrešku `0Z002`.
- `AND` / `OR` primjenjuju skraćeno izvršavanje prema SQL logici s tri vrijednosti, pa `false AND expr` neće izračunati `expr`.
- Pri ulasku u blok resetiraju se utori deklarirani u tom bloku; blokovi `DECLARE` unutar petlje pri svakoj iteraciji počinju s praznim skupom varijabli.
- Oznaka `END` mora se podudarati s oznakom bloka ili petlje, a ugniježdene blokove mora završiti točka-zarez.
- Funkcija `RETURNS SETOF record` s parametrima `OUT` vraća retke pomoću `RETURN NEXT;`; skalarna funkcija s parametrima `OUT` vraća izlazni redak kada izvršavanje dođe do kraja.

## Dizajn

`PlSqlHost` je `!Send` trait bez dodatnih troškova; pozivatelj ga unosi putem statičkog preusmjeravanja unutar jedne jezgre. Interpretator domaćinu predaje samo SQL tekst i parametre; pozivi funkcija i konverzije tipova unutar izraza također prolaze kroz domaćina, pa ovdje nema ovisnosti o katalogu ni o I/O tipova.

`LoweredRoutine` je zamrznuta ulazna točka u koju se kompajlirani rezultat reducira na `anydb_sql_vm`: čuva naziv rutine i ulazni blok zajedničkog virtualnog stroja, a `run` izvršava prema semantici PostgreSQLovih izraza na jezgri poziva. Kompajlirani prikaz može se dalje razvijati, a pozivatelj se oslanja samo na ovaj potpis.

Dubina točaka spremanja za `EXCEPTION` izlagana je putem `PlSqlHost::savepoint_depth`; `TableStore` odgađa optimistički `kv_flush` kada je dubina veća od nule, kako bi spriječio da se već zapisani ključevi ne mogu lokalno ukloniti.

Predmemorija funkcija indeksirana je prema OID-u ili hešu izvornog teksta, a LRU se održava upadljivim povezanim popisom; traženje, podizanje i izbacivanje imaju složenost `O(1)`.
