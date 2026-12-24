# anydb_plpgsql

Kompilátor, interpretátor a podtransakční mechanismus výjimek PL/pgSQL v PostgreSQL 19.

Kompiluje `CREATE FUNCTION`, `CREATE PROCEDURE` a anonymní bloky `DO` do indexované mezipodoby (IR), která běží na příslušném reaktoru `hio`; sloty proměnných jsou při kompilaci očíslovány a během běhu se přímo načítají podle indexu prostřednictvím `Vec<OwnedDatum>`, bez vyhledávání podle názvu.

## Použití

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

  // Pro každé jádro jedna mezipaměť; při zásahu se přímo znovu použije již zkompilovaná IR.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// Skutečný spouštěč propojí prepare/execute s transakcemi a adresářem TiKV.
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

## Funkční vlastnosti

- Parametry a návratové hodnoty: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, skalární hodnoty, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- Řízení toku: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, dynamické `EXECUTE ... USING`.
- Zpracování výjimek: Při vstupu do bloku s `EXCEPTION` se vloží implicitní záložní bod; po zachycení se vrátí pouze zápisy a nová pesimistická zámky provedené v tomto bloku, lokální proměnné zůstanou zachovány a transakce zůstane použitelná (nedojde ke stavu `25P02`), přičemž se vyplní `GET STACKED DIAGNOSTICS`.
- Řízení transakcí: Pouze neatomární `CALL procedure()` na nejvyšší úrovni povoluje `COMMIT`/`ROLLBACK`; explicitní transakce, běžné funkce, spouštěče a bloky `EXCEPTION` vracejí `2D000`. Kurzor `FOR rec IN SELECT` napříč `COMMIT` se při začátku cyklu materializuje.
- Inline analýza `LANGUAGE sql`: `InlineEligibility` ověřuje proměnlivost, opakované vyhodnocování, soulad s `STRICT`, `SECURITY DEFINER`, nastavení na úrovni funkce a cykly rekurzivních volání.

## Semantika

- `DECLARE ... CONSTANT` musí mít výchozí hodnotu; přiřazení konstantě je při kompilaci odmítnuto; zápis `NULL` do proměnné `NOT NULL` vyvolá `22004`.
- `GET CURRENT DIAGNOSTICS` přijímá pouze `ROW_COUNT`; `GET STACKED DIAGNOSTICS` přijímá pole výjimek a při absenci aktivního zpracovatele vyvolá `0Z002`.
- `AND` / `OR` dodržují tříhodnotovou logiku SQL a provádějí zkrácené vyhodnocování, takže `false AND expr` `expr` nevyhodnocuje.
- Při vstupu do bloku se resetují sloty proměnných deklarovaných v tomto bloku; proměnné v bloku `DECLARE` uvnitř cyklu jsou na začátku každé iterace prázdné.
- Štítek `END` musí odpovídat štítku bloku nebo cyklu, v němž se nachází; vložené bloky musí končit středníkem.
- Funkce `RETURNS SETOF record` s parametry `OUT` vrací řádky prostřednictvím `RETURN NEXT;`; skalární funkce s parametry `OUT` vrací výstupní řádek po dosažení konce provádění.

## Design

`PlSqlHost` je beznákladový trait `!Send`; volající jej předává prostřednictvím statické dispečerové tabulky v rámci jednoho jádra. Interpretátor předává hostiteli pouze text SQL a parametry; volání funkcí a převody typů v výrazech rovněž provádí hostitel, takže tato vrstva není závislá na adresáři ani na I/O typů.

`LoweredRoutine` je zmrazený vstupní bod vzniklý po redukci kompilačního výstupu na `anydb_sql_vm`: ukládá název rutiny a vstupní blok sdíleného virtuálního stroje; `run` jej provádí na volajícím jádře podle sémantiky výrazů PostgreSQL. Kompilační reprezentace se může dále vyvíjet, zatímco volající se spoléhá pouze na tento jediný podpis.

Hloubka záložních bodů `EXCEPTION` je zpřístupněna prostřednictvím `PlSqlHost::savepoint_depth`; je-li hloubka větší než nula, `TableStore` oddaluje optimistické `kv_flush`, aby již trvale uložené klíče nebylo možné místně odstranit.

Funkční mezipaměť je indexována podle OID nebo hashe zdrojového textu a prostřednictvím intruzivního řetězcového seznamu udržuje seznam LRU; vyhledávání, posunutí na začátek i vyřazení probíhají v čase `O(1)`.
