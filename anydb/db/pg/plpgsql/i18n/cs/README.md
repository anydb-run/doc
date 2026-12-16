# anydb_plpgsql

Kompilátor, interpret a engine výjimek a podtransakcí PL/pgSQL v PostgreSQL 19.

Kompiluje `CREATE FUNCTION`, `CREATE PROCEDURE` a anonymní bloky `DO` do indexovaného IR, které běží na vlastnickém reaktoru `hio`; proměnné sloty jsou číslovány v čase kompilace a v runtime se čtou přímo indexem přes `Vec<OwnedDatum>`, bez vyhledávání jmen.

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

  // Jeden cache na jádro; při trefě se kompilované IR používá přímo.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// Skutečný executor propojuje prepare/execute s transakcemi TiKV a katalogem.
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

## Vlastnosti

- Parametry a návratové hodnoty: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, skaláry, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- Řízení toku: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, dynamické `EXECUTE ... USING`.
- Výjimky: vstoupení do bloku s `EXCEPTION` vytlačí implicitní savepoint; po zachycení se zpětně zruší pouze zápisy a nové pesimistické zámky provedené v tomto bloku, lokální proměnné se zachovají, transakce zůstává použitelná (bez vstupu do stavu `25P02`) a `GET STACKED DIAGNOSTICS` se vyplní.
- Ovládání transakcí: pouze vrcholné neatomární `CALL procedure()` umožňuje `COMMIT`/`ROLLBACK`; explicitní transakce, obyčejné funkce, triggery a bloky `EXCEPTION` vrací `2D000`. Kursor `FOR rec IN SELECT`, který překračuje `COMMIT`, se materializuje při začátku smyčky.
- Inline analýza `LANGUAGE sql`: `InlineEligibility` kontroluje volatilitu, opakované vyhodnocení, shodu s `STRICT`, `SECURITY DEFINER`, `SET` na úrovni funkce a cykly rekurzivních volání.

## Semantika

- `DECLARE ... CONSTANT` musí mít počáteční hodnotu; přiřazení k konstantě je v čase kompilace odmítnuto; zápis `NULL` do proměnné `NOT NULL` vyvolá `22004`.
- `GET CURRENT DIAGNOSTICS` přijímá pouze `ROW_COUNT`; `GET STACKED DIAGNOSTICS` přijímá pole výjimek a vyvolá `0Z002`, pokud neexistuje žádný aktivní obsahovač.
- `AND` / `OR` se zkracují podle trojstavové logiky SQL, takže `false AND expr` nevyhodnocuje `expr`.
- Vstup do bloku resetuje sloty, které deklaroval; blok `DECLARE` uvnitř smyčky začíná v každé iteraci s prázdnými proměnnými.
- Štítek `END` musí odpovídat štítku příslušného bloku nebo smyčky; vnořené bloky musí končit středíkem.
- Funkce `RETURNS SETOF record` s parametry `OUT` vrací řádky přes `RETURN NEXT;`; skalární funkce s parametry `OUT` vrací výstupní řádek, když provedení dosáhne konce.

## Design

`PlSqlHost` je trait s nulovou režijnou přirážkou `!Send`; volající ho předávají pomocí statické dispatch v rámci jednoho jádra. Interpret předává hostiteli pouze SQL text a parametry a volání funkcí i převody typů v výrazech také procházejí hostitelem, takže tato vrstva nezávisí na katalozích ani na I/O typů.

`LoweredRoutine` je zmrazený vstupní bod po snížení kompilovaného výstupu do `anydb_sql_vm`: ukládá název rutiny a vstupní blok sdíleného virtuálního stroje a `run` se provádí na volajícím jádru s sémantikou výrazů PostgreSQL. Reprezentace kompilace se může dál vyvíjet, přičemž volající závisí pouze na této jediné signatuře.

Hloubka savepointu pro `EXCEPTION` je odhalena přes `PlSqlHost::savepoint_depth`; když je hloubka větší než nula, `TableStore` odkládá optimistické `kv_flush`, aby se předešlo situaci, kdy by lokálně nešlo odebírat již perzistované klíče.

Funkční cache je indexována podle OID nebo hash zdrojového textu a udržuje LRU seznam prostřednictvím intruzivního spojeného seznamu; vyhledávání, povyšení i vyřazování jsou všechna `O(1)`.
