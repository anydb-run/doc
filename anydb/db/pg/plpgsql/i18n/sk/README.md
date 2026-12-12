# anydb_plpgsql

Kompilátor, interpretér a mechanizmus výnimiek s podtransakciami PL/pgSQL v PostgreSQL 19.

Kompiluje `CREATE FUNCTION`, `CREATE PROCEDURE` a anonymné bloky `DO` do indexovaného IR, ktoré sa vykonáva v príslušnom reaktore `hio`; sloty premenných sa číslujú v čase kompilácie a počas behu sa načítavajú priamo indexovaním `Vec<OwnedDatum>`, bez vyhľadávania podľa mena.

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

  // Na každé jadro pripadá jedna vyrovnávacia pamäť; po zásahu sa priamo opätovne použije už skompilované IR.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// Skutočný vykonávač prepája prepare/execute s transakciami a adresárom TiKV.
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

- Parametre a návratové hodnoty: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, skaláre, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- Riadenie toku: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, dynamické `EXECUTE ... USING`.
- Výnimky: Pri vstupe do bloku s `EXCEPTION` sa vytvorí implicitný záložný bod; po zachytení sa vrátia iba zápisy a nové pesimistické zámky vykonané v tomto bloku, lokálne premenné sa zachovajú a transakcia zostáva použiteľná (bez vstupu do `25P02`), pričom sa vyplní `GET STACKED DIAGNOSTICS`.
- Riadenie transakcií: `COMMIT`/`ROLLBACK` povoľuje iba neatomický `CALL procedure()` na najvyššej úrovni; v rámci explicitných transakcií, bežných funkcií, spúšťačov a blokov `EXCEPTION` sa vracia `2D000`. Kurzor `FOR rec IN SELECT` prechádzajúci cez `COMMIT` sa materializuje už pri vstupe do cyklu.
- Inline analýza `LANGUAGE sql`: `InlineEligibility` overuje mutabilu, opätovné vyhodnocovanie, zhodu s `STRICT`, `SECURITY DEFINER`, nastavenia na úrovni funkcie a cykly rekurzívnych volaní.

## Sémantika

- `DECLARE ... CONSTANT` musí mať počiatočnú hodnotu; priraďovanie konštantám sa odmieta v čase kompilácie; zápis `NULL` do premennej `NOT NULL` vyvolá chybu `22004`.
- `GET CURRENT DIAGNOSTICS` prijíma iba `ROW_COUNT`; `GET STACKED DIAGNOSTICS` prijíma polia výnimiek a pri neprítomnosti aktívneho spracovateľa vyvolá chybu `0Z002`.
- `AND` / `OR` využívajú skracovanie podľa trojhodnotovej logiky SQL, preto sa pri `false AND expr` výraz `expr` nevyhodnocuje.
- Pri vstupe do bloku sa resetujú sloty deklarované v tomto bloku; blok `DECLARE` v rámci cyklu sa pri každej iterácii začína s prázdnou sadou premenných.
- Štítok `END` musí zodpovedať štítku bloku alebo cyklu a vnorené bloky sa musia končiť bodkočiarkou.
- Funkcia `RETURNS SETOF record` s parametrom `OUT` vracia riadky pomocou `RETURN NEXT;`; skalárna funkcia s parametrom `OUT` po dosiahnutí konca vykonávania vracia výstupný riadok.

## Návrh

`PlSqlHost` je beznákladný trait `!Send`, ktorý volajúci odovzdáva pomocou statickej distribúcie v rámci jedného jadra. Interpretor odovzdáva hostiteľovi iba text SQL a parametre; volania funkcií a konverzie typov v výrazoch tiež prebiehajú cez hostiteľa, takže tu nie je závislosť od adresára ani od I/O typov.

`LoweredRoutine` je zmrazený vstupný bod, ktorým sa výsledok kompilácie redukuje na `anydb_sql_vm`: uchováva názov rutiny a vstupný blok zdieľaného virtuálneho stroja, `run` vykonáva na volajúcom jadre podľa sémantiky výrazov PostgreSQL. Kompilačná reprezentácia môže ďalej napredovať a volajúci sa spolieha iba na tento jediný podpis.

Hĺbka záložných bodov `EXCEPTION` sa odhaľuje prostredníctvom `PlSqlHost::savepoint_depth`; `TableStore` pri hĺbke väčšej než nula odkladá optimistické `kv_flush`, aby sa zabránilo tomu, že by sa už zapísané kľúče nedali lokálne odstrániť.

Vyrovnávacia pamäť funkcií je indexovaná podľa OID alebo hashu zdrojového textu a pomocou intruzívneho zoznamu udržiava poradie LRU; vyhľadávanie, posúvanie na začiatok aj vyradzovanie prebiehajú v čase `O(1)`.
