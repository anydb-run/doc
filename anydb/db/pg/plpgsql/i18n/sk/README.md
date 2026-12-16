# anydb_plpgsql

Kompilátor, interpretor a mechanizmus výnimočných podtransakcií PL/pgSQL pre PostgreSQL 19.

Kompiluje bloky `CREATE FUNCTION`, `CREATE PROCEDURE` a anonymné bloky `DO` do indexovaného IR, ktoré sa spúšťa na hostiteľskom reaktore `hio`; sloty premenných sa pri kompilácii číslovali a v čase spúšťania sa čítajú priamo podľa indexu cez `Vec<OwnedDatum>`, bez hľadania podľa mena.

## Použitie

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

  // Jeden cache na jadro; pri zásahu sa skompilované IR opäť použije priamo.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// Skutočný executor prepojí prepare/execute na transakcie TiKV a katalóg.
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

## Možnosti

- Parametre a návratové hodnoty: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, skalárne typy, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- Riadenie toku: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, dynamický `EXECUTE ... USING`.
- Výnimky: vstup do bloku s `EXCEPTION` vytlačí implicitný savepoint; po chytení sa odvolajú len zápisy a nové pesimistické zámky vykonané v danom bloku, lokálne premenné sa zachovajú, transakcia zostane použiteľná (bez vstupu do stavu `25P02`) a `GET STACKED DIAGNOSTICS` sa naplní.
- Ovládanie transakcií: len najvyššia úroveň neatomického `CALL procedure()` umožňuje `COMMIT`/`ROLLBACK`; explicitné transakcie, bežné funkcie, triggery a bloky `EXCEPTION` vrátilia `2D000`. Kursor `FOR rec IN SELECT`, ktorý prekročí `COMMIT`, sa materializuje pri začiatku slučky.
- Inline analýza `LANGUAGE sql`: `InlineEligibility` overuje volatilitu, opakované vyhodnocovanie, zarovnanie `STRICT`, `SECURITY DEFINER`, funkčné `SET` a rekurzívne cykly volania.

## Semantika

- `DECLARE ... CONSTANT` musí mať počiatočnú hodnotu; priradenie konštante sa odmieta v čase kompilácie; zápis `NULL` do premennej `NOT NULL` spustí chybu `22004`.
- `GET CURRENT DIAGNOSTICS` akceptuje len `ROW_COUNT`; `GET STACKED DIAGNOSTICS` akceptuje výnimkové polia a spustí chybu `0Z002`, keď neexistuje aktívny handler.
- `AND` / `OR` používajú short-circuit podla trojstavovej logiky SQL, preto `false AND expr` nevyhodnocuje `expr`.
- Vstúpenie do bloku resetuje sloty, ktoré deklaruje; blok `DECLARE` v slučke začína v každej iterácii s prázdnymi premennými.
- Označenie `END` sa musí zhodovať s označením príslušného bloku alebo slučky; vnorené bloky musia končiť bodka-čiarkou.
- Funkcia `RETURNS SETOF record` s parametrami `OUT` vráta riadky cez `RETURN NEXT;`; skalárna funkcia s parametrami `OUT` vráti výstupný riadok, keď sa vykonanie dostane na koniec.

## Dizajn

`PlSqlHost` je trait `!Send` s nulovými nákladmi; volajúci ho odovzdávajú cez statickú dispatch v rámci jedného jadra. Interpret prehostuje hostiteľovi iba SQL text a parametre, a volania funkcií aj konverzie typov v výrazoch tiež prechádzajú cez hostiteľa, takže táto vrstva nezávisí na katalógoch ani typovom I/O.

`LoweredRoutine` je zamrznutý vstupný bod po znížení kompilovaného výstupu do `anydb_sql_vm`: uchováva názov rutiny a vstupný blok zdieľaného virtuálneho stroja, a `run` sa spúšťa na volajúcom jadre so sémantikou výrazov PostgreSQL. Représentácia kompilácie môže pokračovať v vývoji, zatiaľ čo volajúci závisia len od tejto jednej signatúry.

Hĺbka savepointu pre `EXCEPTION` je dostupná cez `PlSqlHost::savepoint_depth`; keď je hĺbka väčšia ako nula, `TableStore` odkladá optimistické `kv_flush`, aby sa predišlo situácii, keď by boli už persistované kľúče lokálne neodobrateľné.

Keša funkcií je indexovaná OID alebo hashom zdrojového textu a udržiava zoznam LRU cez invazívny zviazaný zoznam; vyhľadávanie, prechody aj evikcie sú všetky `O(1)`.
