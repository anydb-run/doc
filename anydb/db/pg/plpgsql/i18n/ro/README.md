# anydb_plpgsql

Compilatorul, interpretorul și motorul de sub-tranzacții de excepții pentru PL/pgSQL din PostgreSQL 19.

Compilă blocurile `CREATE FUNCTION`, `CREATE PROCEDURE` și blocurile anonime `DO` într-o IR indexată, care rulează pe reactorul `hio` de bază; sloturile de variabile sunt numerotate la compilare și sunt citite direct pe index prin `Vec<OwnedDatum>` la runtime, fără căutare pe nume.

## Utilizare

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

  // Un singur cache pe nucleu; la un hit, IR-ul compilat este reutilizat direct.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// Executorul real leagă prepare/execute de tranzacțiile TiKV și de catalog.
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

## Capacități

- Parametri și returnări: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, scalari, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- Flux de control: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, `EXECUTE ... USING` dinamic.
- Excepții: intrarea într-un bloc cu `EXCEPTION` împinge un savepoint implicit; după o captură, doar scrierile și noile lock-uri pesimiste realizate în acel bloc sunt anulate, variabilele locale sunt păstrate, tranzacția rămâne utilizabilă (fără intrarea în `25P02`), iar `GET STACKED DIAGNOSTICS` este populat.
- Controlul tranzacțiilor: doar un `CALL procedure()` non-atomic de nivel superior permite `COMMIT`/`ROLLBACK`; tranzacțiile explicite, funcțiile obișnuite, declanșatoarele și blocurile `EXCEPTION` returnează `2D000`. Un cursor `FOR rec IN SELECT` care traversează un `COMMIT` este materializat la începutul buclei.
- Analiza inline a `LANGUAGE sql`: `InlineEligibility` verifică volatilitatea, evaluarea repetată, alinierea `STRICT`, `SECURITY DEFINER`, `SET` la nivel de funcție și cicletele de apel recursiv.

## Semantica

- `DECLARE ... CONSTANT` trebuie să aibă o valoare inițială; atribuirea către o constantă este respinsă la compilare; scrierea valorii `NULL` într-o variabilă `NOT NULL` declanșează `22004`.
- `GET CURRENT DIAGNOSTICS` acceptă doar `ROW_COUNT`; `GET STACKED DIAGNOSTICS` acceptă câmpuri de excepție și declanșează `0Z002` când nu există un gestionar activ.
- `AND` / `OR` funcționează prin short-circuit conform logicii pe trei valori din SQL, astfel că `false AND expr` nu evaluează `expr`.
- Intrarea într-un bloc resetează sloturile pe care le-a declarat; un bloc `DECLARE` din interiorul unei bucle pornește cu variabile goale la fiecare iterare.
- O etichetă `END` trebuie să corespundă etichetei blocului sau a buclei sale; blocurile imbricate trebuie să se termine cu un punct și virgulă.
- O funcție `RETURNS SETOF record` cu parametri `OUT` returnează rânduri prin `RETURN NEXT;`; o funcție scalară cu parametri `OUT` returnează rândul de ieșire când execuția ajunge la final.

## Proiectare

`PlSqlHost` este o trăsătură `!Send` fără suprasarcină; apelatorii o transmit prin distribuire statică într-un singur nucleu. Interpretatorul transmite gazdei doar textul SQL și parametrii, iar apelurile de funcții și conversiile de tip din expresii trec, de asemenea, prin gazdă, astfel încât această strată nu depinde de catalogi sau de I/O la nivel de tip.

`LoweredRoutine` este punctul de intrare înghețat după reducerea output-ului compilat în `anydb_sql_vm`: stochează numele rutinii și blocul de intrare al mașinii virtuale partajate, iar `run` se execută pe nucleul apelant cu semantica expresiilor PostgreSQL. Reprezentarea compilării poate continua să evolueze, în timp ce apelatorii depind doar de această singură semnătură.

Adâncimea punctului de salvare pentru `EXCEPTION` este expusă prin `PlSqlHost::savepoint_depth`; când adâncimea este mai mare decât zero, `TableStore` amână `kv_flush`-ul optimist pentru a evita ca cheile deja persistate să devină imposibil de extras local.

Cache-ul de funcții este indexat pe OID sau pe hash-ul textului sursă și menține o listă LRU printr-o listă legată intruzivă; căutările, promovările și evictările sunt toate `O(1)`.
