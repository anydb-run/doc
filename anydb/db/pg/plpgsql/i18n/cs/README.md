# anydb_plpgsql

Kompilátor, interpretátor a podprocesový mechanismus výjimek PL/pgSQL v PostgreSQL 19.

Kompiluje `CREATE FUNCTION`, `CREATE PROCEDURE` a anonymní bloky `DO` do indexovaného IR, které se provádí v daném reaktoru `hio`; sloty proměnných jsou číslovány již při kompilaci a za běhu se čtou přímo přes index `Vec<OwnedDatum>`, bez vyhledávání podle názvu.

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

  // Na každé jádro jedna mezipaměť; po zásahu se přímo znovu použije již zkompilované IR.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// Skutečný exekutor propojuje prepare/execute s transakcemi a adresářem TiKV.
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

- Parametry a návratové hodnoty: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, skalární hodnoty, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- Řídicí struktury: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, dynamické `EXECUTE ... USING`.
- Výjimky: Při vstupu do bloku s `EXCEPTION` se vloží implicitní bod uložení; po zachycení se vrátí pouze změny provedené v tomto bloku a nové pesimistické zámky, lokální proměnné zůstanou zachovány a transakce je opět použitelná (bez přechodu do stavu `25P02`); zároveň se vyplní `GET STACKED DIAGNOSTICS`.
- Řízení transakcí: Pouze neatomický `CALL procedure()` na nejvyšší úrovni povoluje `COMMIT`/`ROLLBACK`; u explicitních transakcí, běžných funkcí, spouštěčů a uvnitř bloků `EXCEPTION` se vrací `2D000`. Kurzor `FOR rec IN SELECT` napříč `COMMIT` je při vstupu do cyklu již materializován.
- Inline analýza `LANGUAGE sql`: `InlineEligibility` ověřuje proměnlivost, opakované vyhodnocování, soulad s `STRICT`, `SECURITY DEFINER`, nastavení na úrovni funkce a cykly rekurzivních volání.

## Sémantika

- `DECLARE ... CONSTANT` musí mít počáteční hodnotu; přiřazení konstantě je odmítnuto již při kompilaci; zápis `NULL` do proměnné `NOT NULL` vyvolá chybu `22004`.
- `GET CURRENT DIAGNOSTICS` přijímá pouze `ROW_COUNT`; `GET STACKED DIAGNOSTICS` přijímá pole výjimky a při absenci aktivního zpracovatele vyvolá chybu `0Z002`.
- `AND` / `OR` zkracují vyhodnocování podle tříhodnotové logiky SQL, takže `false AND expr` nebude vyhodnocovat `expr`.
- Při vstupu do bloku se resetují sloty deklarované v tomto bloku; blok `DECLARE` uvnitř cyklu začíná při každé iteraci s prázdnou sadou proměnných.
- Štítek `END` musí odpovídat štítku bloku nebo cyklu a vnořené bloky musí končit středníkem.
- Funkce `RETURNS SETOF record` s parametry `OUT` vrací řádky pomocí `RETURN NEXT;`; skalární funkce s parametry `OUT` vrací výstupní řádek po dosažení konce provedení.

## Návrh

`PlSqlHost` je trait s nulovými náklady (`!Send`), který volající předává pomocí statické distribuce v rámci jednoho jádra. Interpret předává hostiteli pouze text SQL a parametry; volání funkcí i převody typů ve výrazech procházejí rovněž hostitelem, takže zde nevzniká závislost na adresáři ani na I/O typů.

`LoweredRoutine` je zmrazený vstupní bod, kterým se kompilační výsledek redukuje na `anydb_sql_vm`: uchovává název rutiny a vstupní blok sdíleného virtuálního stroje, přičemž `run` ji provede na volacím jádře dle sémantiky výrazů PostgreSQL. Kompilační reprezentace může být nadále rozvíjena, volající však závisí pouze na tomto jediném podpisu.

Hloubka záložních bodů `EXCEPTION` je zpřístupněna přes `PlSqlHost::savepoint_depth`; `TableStore` při hloubce větší než nula odkládá optimistické `kv_flush`, aby se zabránilo situaci, kdy již na disk zapsané klíče nelze lokálně odvinout.

Mezipaměť funkcí je indexována podle OID nebo hashu zdrojového textu; pořadí LRU se udržuje pomocí intruzivního řetězce – vyhledání, posunutí na začátek i vyřazení mají složitost `O(1)`.
