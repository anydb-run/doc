# anydb_plpgsql

Kompajler, interpreter i mehanizam podtransakcija za iznimke u PL/pgSQL-u za PostgreSQL 19.

Kompajlira `CREATE FUNCTION`, `CREATE PROCEDURE` i anonimne blokove `DO` u indeksirani međuprikaz (IR) koji se izvršava na pripadnom `hio` reaktoru; pozicije varijabli numeriraju se tijekom kompajliranja, a tijekom izvršavanja izravno se čitaju po indeksu putem `Vec<OwnedDatum>`, bez traženja po imenu.

## Upotreba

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

  // Po jedno predmemoriranje po jezgri; pri pogotku izravno se ponovno upotrebljava već kompajlirani IR.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// Stvarni izvršavač povezuje prepare/execute s transakcijama i katalogom TiKVa.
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

## Značajke

- Parametri i povratne vrijednosti: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, skalarne vrijednosti, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- Tok izvršavanja: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, dinamički `EXECUTE ... USING`.
- Obrada iznimki: pri ulasku u blok s `EXCEPTION` umetne se implicitna točka spremanja; nakon zahvata vraćaju se samo zapisi izvršeni unutar tog bloka i nova pesimistička zaključavanja, lokalne varijable zadržavaju se, transakcija ostaje upotrebljiva (ne ulazi u stanje `25P02`) te se popunjava `GET STACKED DIAGNOSTICS`.
- Upravljanje transakcijama: samo `CALL procedure()` na najvišoj razini koji nije atomičan dopušta `COMMIT`/`ROLLBACK`; eksplicitne transakcije, obične funkcije, okidači i blokovi `EXCEPTION` vraćaju `2D000`. Kursori `FOR rec IN SELECT` koji se protežu preko `COMMIT` materijaliziraju se na početku iteracije.
- Analiza ugrađenog `LANGUAGE sql`: `InlineEligibility` provjerava promjenjivost, ponovljeno izračunavanje, usklađenost s `STRICT`-om, `SECURITY DEFINER`, postavke `SET` na razini funkcije te cikluse rekurzivnih poziva.

## Semantika

- `DECLARE ... CONSTANT` mora imati početnu vrijednost; dodjeljivanje vrijednosti konstanti odbija se tijekom kompajliranja; upisivanje `NULL` u varijablu `NOT NULL` pokreće `22004`.
- `GET CURRENT DIAGNOSTICS` prihvaća samo `ROW_COUNT`; `GET STACKED DIAGNOSTICS` prihvaća polja iznimke, a ako nema aktivnog procesora, baca `0Z002`.
- `AND` / `OR` provode skraćeno izračunavanje prema SQL-ovoj trovrijednoj logici, pa `false AND expr` ne izračunava `expr`.
- Pri ulasku u blok resetiraju se pozicije varijabli deklariranih u njemu; varijable u bloku `DECLARE` unutar petlje prazne su na početku svake iteracije.
- Oznaka `END` mora se podudarati s oznakom bloka ili petlje u kojem se nalazi; ugniježđeni blokovi moraju se završiti točkom s zarezom.
- Funkcija `RETURNS SETOF record` s parametrima `OUT` vraća retke putem `RETURN NEXT;`; skalarne funkcije s parametrima `OUT` vraćaju izlazne retke kada izvršavanje dosegne kraj.

## Dizajn

`PlSqlHost` je `!Send` trait bez dodatnih troškova; pozivatelj ga prenosi statičkom dispečerizacijom unutar jedne jezgre. Interpreter hostu prenosi samo SQL tekst i parametre, dok se pozivi funkcija i pretvaranja tipova u izrazima također obavljaju preko hosta, pa taj sloj ne ovisi o katalogu ni o ulazu/izlazu tipova.

`LoweredRoutine` je zamrznuta ulazna točka dobivena reduciranjem kompajliranog izlaza na `anydb_sql_vm`: pohranjuje naziv rutine i ulazni blok dijeljenog virtualnog stroja, a `run` se izvršava na pozvanoj jezgri sa semantikom PostgreSQLovih izraza. Kompajlirani prikaz može se i dalje razvijati, dok pozivatelj ovisi samo o ovom jedinstvenom potpisu.

Dubina točke spremanja za `EXCEPTION` izložena je putem `PlSqlHost::savepoint_depth`; kada je dubina veća od nule, `TableStore` odgađa optimistički `kv_flush`, čime se izbjegava da se već trajno spremljeni ključevi ne mogu lokalno ukloniti.

Predmemorija funkcija indeksirana je po OID-u ili hešu izvornog teksta, a LRU-lista održava se putem intruzivno povezanog popisa; pretraga, podizanje i izbacivanje imaju složenost `O(1)`.
