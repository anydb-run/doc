# anydb_plpgsql

Kompilátor, interpretér a podprocesový mechanizmus výnimiek PL/pgSQL v PostgreSQL 19.

Prvky `CREATE FUNCTION`, `CREATE PROCEDURE` a anonymné bloky `DO` kompiluje do indexovanej medzi reprezentácie (IR), ktorá sa spúšťa v príslušnom reaktore `hio`; sloty premenných sa číslujú počas kompilácie a počas spúšťania sa priamo načítavajú podľa indexu pomocou `Vec<OwnedDatum>`, bez potreby vyhľadávania podľa mena.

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

  // Na každé jadro pripadá jedna vyrovnávacia pamäť; pri zásahu sa priamo opätovne použije už skompilovaná IR.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// Skutočný spúšťací mechanizmus prepája prepare/execute s transakciami a adresárom TiKV.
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

## Funkčné vlastnosti

- Parametre a návratové hodnoty: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, skalár, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- Riadenie toku: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, dynamický `EXECUTE ... USING`.
- Spracovanie výnimiek: pri vstupe do bloku s `EXCEPTION` sa vytvorí implicitný bod uloženia; po zachytení sa vrátia iba zápisy a nové pesimistické zámky vykonané v tomto bloku, lokálne premenné sa zachovajú a transakcia zostáva použiteľná (nedostane stav `25P02`), pričom sa vyplní `GET STACKED DIAGNOSTICS`.
- Správa transakcií: iba `CALL procedure()` na najvyššej úrovni, ktoré nie je atomické, povoľuje `COMMIT`/`ROLLBACK`; explicitné transakcie, bežné funkcie, spúšťače a bloky `EXCEPTION` vracajú `2D000`. Kurzor `FOR rec IN SELECT`, ktorý prebieha cez `COMMIT`, sa materializuje na začiatku cyklu.
- In-line analýza `LANGUAGE sql`: `InlineEligibility` overuje mutabilitu, opakované vyhodnocovanie, zarovnanie `STRICT`, `SECURITY DEFINER`, nastavenia na úrovni funkcie a cykly rekurzívnych volaní.

## Semantika

- `DECLARE ... CONSTANT` musí mať počiatočnú hodnotu; priradenie konštante sa odmietne už počas kompilácie; zápis hodnoty `NULL` do premennej `NOT NULL` spustí `22004`.
- `GET CURRENT DIAGNOSTICS` prijíma iba `ROW_COUNT`; `GET STACKED DIAGNOSTICS` prijíma polia výnimiek a pri neexistencii aktívneho procesora vyvolá `0Z002`.
- `AND` / `OR` dodržiavajú trojhodnotovú logiku SQL pri skracovanom vyhodnocovaní, takže `false AND expr` nevyhodnotí `expr`.
- Pri vstupe do bloku sa resetujú sloty premenných deklarovaných v tomto bloku; premenné v bloku `DECLARE` vnútri cyklu sú na začiatku každej iterácie prázdne.
- Štítok `END` sa musí zhodovať so štítkom bloku alebo cyklu, v ktorom sa nachádza; vnorené bloky sa musia končiť bodkočiarkou.
- Funkcia `RETURNS SETOF record` s parametrom `OUT` vracia riadky pomocou `RETURN NEXT;`; skalárna funkcia s parametrom `OUT` vracia výstupný riadok po dosiahnutí konca vykonávania.

## Dizajn

`PlSqlHost` je trait `!Send` s nulovými nákladmi; volajúca strana ho prenáša prostredníctvom statickej dispečerizácie v rámci jedného jadra. Interpretor odovzdáva hostiteľovi iba text SQL a parametre; volania funkcií a typové konverzie v výrazoch sa tiež realizujú cez hostiteľa, takže táto vrstva nie je závislá od adresára ani I/O typov.

`LoweredRoutine` je zmrazený vstupný bod po redukcii kompilačného výstupu na `anydb_sql_vm`: uchováva názov rutiny a vstupný blok zdieľaného virtuálneho stroja; `run` sa vykonáva na volajúcom jadre s výrazovou sém

Hĺbka ukladacieho bodu `EXCEPTION` je exponovaná cez `PlSqlHost::savepoint_depth`; keď je hĺbka väčšia ako nula, `TableStore` odloží optimistické `kv_flush`, aby sa predišlo nemožnosti lokálneho vypustenia perzistentných kľúčov.

Cache funkcií je indexovaná podľa OID alebo hášiku zdrojového textu a pomocou invazívneho viazaného zoznamu udržiava LRU zoznam; vyhľadávanie, zdvíhanie aj vypudzovanie sú `O(1)`.
