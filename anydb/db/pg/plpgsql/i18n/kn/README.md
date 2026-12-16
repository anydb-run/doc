# anydb_plpgsql

PostgreSQL 19ರ PL/pgSQL ಸಂಕಲಕ, ವಿವರಕ ಮತ್ತು ಅಪವಾದ ಉಪ-ಲಾಖ್ಯಾತಿ ಎಂಜಿನ್.

ಇದು `CREATE FUNCTION`, `CREATE PROCEDURE` ಮತ್ತು ಅನಾಮ್ಯ `DO` ಬ್ಲಾಕ್‌ಗಳನ್ನು ಇಂಡೆಕ್ಸ್‌ಡ್ IR ಆಗಿ ಸಂಕಲನ ಮಾಡುತ್ತದೆ; ಇದು ಧಾರಕ `hio` ರೀಯಾಕ್ಟರ್‌ನಲ್ಲಿ ಚಾಲನೆಯಾಗುತ್ತದೆ; ಫಲಕ ಸ್ಲಾಟ್‌ಗಳನ್ನು ಸಂಕಲನ ಕಾಲದಲ್ಲಿ ಸಂಖ್ಯೆ ನಂಬಲಾಗುತ್ತದೆ ಮತ್ತು ರನ್‌ಟೈಮ್‌ನಲ್ಲಿ `Vec<OwnedDatum>` ಮೂಲಕ ಇಂಡೆಕ್ಸ್‌ನಿಂದ ನೇರವಾಗಿ ಓದಲಾಗುತ್ತದೆ, ಹೆಸರು ಹುಡುಕಾಟವಿಲ್ಲದೆ.

## ಬಳಕೆ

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

  // ಪ್ರತಿ ಕೋರ್‌ಗೆ ಒಂದು ಕಾಶ್; ಹಿಟ್ ಆದಾಗ, ಸಂಕಲಿತ IR ನೇರವಾಗಿ ಪುನಃಬಳಕೆಯಾಗುತ್ತದೆ.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// ನಿಜವಾದ ಎಕ್ಸಿಯೂಟರ್ prepare/execute ಅನ್ನು TiKV ಲಾಖ್ಯಾತಿಗಳಿಗೆ ಮತ್ತು ಕ್ಯಾಟಲಾಗ್‌ಗೆ ಸಂಪರ್ಕಿಸುತ್ತದೆ.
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

## ಸಾಮರ್ಥ್ಯಗಳು

- ಪ್ಯಾರಾಮೀಟರ್‌ಗಳು ಮತ್ತು ಫಲಿತಾಂಶಗಳು: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, ಸ್ಕೇಲರ್‌ಗಳು, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- ನಿಯಂತ್ರಣ ಪ್ರವಾಹ: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, ಡೈನಾಮಿಕ್ `EXECUTE ... USING`.
- ಅಪವಾದಗಳು: `EXCEPTION` ಹೊಂದಿರುವ ಬ್ಲಾಕ್‌ಗೆ ಪ್ರವೇಶಿಸುವಾಗ ಒಂದು ಅಸ್ಪಷ್ಟ ಏಲ್ವ್‌ಪಾಯಿ
- ವ್ಯವಹರಣೆ ನಿಯಂತ್ರಣ: ಬಾಹ್ಯ ಮಟ್ಟದ, ಅ-ಅಟಾಮಿಕ್ `CALL procedure()` ಮಾತ್ರ `COMMIT`/`ROLLBACK` ಅನ್ನು ಅನುಮತಿಸುತ್ತದೆ; ಸ್ಪಷ್ಟ ವ್ಯವಹರಣೆಗಳು, ಸಾಮಾನ್ಯ ಕಾರ್ಯಗಳು, ಟ್ರಿಗ್‌ಗಳು ಮತ್ತು `EXCEPTION` ಬ್ಲಾಕ್‌ಗಳು `2D000` ಹಿಂತಿರುಗಿಸುತ್ತವೆ. `COMMIT` ಅನ್ನು ಕಾಟುವ `FOR rec IN SELECT` ಕರ್ಸರ್, ಲೂಪ್ ಆರಂಭವಾದಾಗ ವಸ್ತುರೂಪಗೊಳ್ಳುತ್ತದೆ.
- `LANGUAGE sql` ಇನ್‌ಲೈನ್ ವಿಶ್ಲೇಷಣೆ: `InlineEligibility` ಪ್ರಸರಣತೆ, ಪುನರಾವರ್ತಕ ಮೌಲ್ಯನ, `STRICT` ಸೊನ್ನೆ, `SECURITY DEFINER`, ಕಾರ್ಯ-ಮಟ್ಟದ `SET` ಮತ್ತು ಪುನರಾವರ್ತಕ ಕರೆ ವೃತ್ತಗಳನ್ನು ಪರೀಕ್ಷಿಸುತ್ತದೆ.

## ಅರ್ಥಶಾಸ್ತ್ರ

- `DECLARE ... CONSTANT` ಗೆ ಆರಂಭಿಕ ಮೌಲ್ಯವಿರಲೇಬೇಕು; ಸ್ಥಿರ ರಾಶಿಗೆ ನಿಯೋಜನೆಯು ಸಂಯೋಜನಾ ಸಮಯದಲ್ಲಿ ತಿರಸ್ಕರಿಸಲ್ಪಡುತ್ತದೆ; `NOT NULL` ಚರಕ್ಕೆ `NULL` ಬರೆಯುವುದು `22004` ಎಲೆವ್ ಮಾಡುತ್ತದೆ.
- `GET CURRENT DIAGNOSTICS` `ROW_COUNT` ಮಾತ್ರ ಒಪ್ಪಿಕೊಳ್ಳುತ್ತದೆ; `GET STACKED DIAGNOSTICS` ಅಪವ್ಯತಿರಕ್ಕಿನ ಕ್ಷೇತ್ರಗಳನ್ನು ಒಪ್ಪಿಕೊಳ್ಳುತ್ತದೆ ಮತ್ತು ಯಾವುದೊ ಸಕ್ರಿಯ ಹ್ಯಾಂಡಲರ್ ಇಲ್ಲದಿದ್ದಾಗ `0Z002` ಎಲೆವ್ ಮಾಡುತ್ತದೆ.
- SQL ತ್ರೀ-ಮೌಲ್ಯ ತರ್ಕದ ಪ್ರಕಾರ `AND` / `OR` ಕ್ಷಣ-ವಿಚ್ಛೇದನೆಯನ್ನು ಅನುಸರಿಸುತ್ತವೆ, ಆದ್ದರಿಂದ `false AND expr` `expr` ಅನ್ನು ಮೌಲ್ಯನ ಮಾಡುವುದಿಲ್ಲ.
- ಒಂದು ಬ್ಲಾಕ್‌ಗೆ ಪ್ರವೇಶಿಸುವಾಗ ಅದು ಘೋಷಿಸಿದ ಸ್ಲಾಟ್‌ಗಳು ಮರುಹೊಂದಿಸಲ್ಪಡುತ್ತವೆ; ಒಂದು ಲೂಪ್‌ನ ಒಳಗಿನ `DECLARE` ಬ್ಲಾಕ್ ಪ್ರತಿ ಇಟರೇಶನ್‌ನಲ್ಲಿ ಖಾಲಿ ಚರಗಳೊಂದಿಗೆ ಆರಂಭಿಸುತ್ತದೆ.
- ಒಂದು `END` ಲೇಬಲ್ ಅದರ ಬ್ಲಾಕ್ ಅಥವಾ ಲೂಪ್‌ನ ಲೇಬಲ್‌ಗೆ ಹೊಂದಿಕೆಯಾಗಿರಬೇಕು; ಒಳಗೊಳಗಿನ ಬ್ಲಾಕ್‌ಗಳು ಅರ್ಧ-ವ್ಯಾಸಂಕೆಯಿಂದ ಮುಗಿಯಬೇಕು.
- `OUT` ಅಂಶಗಳೊಂದಿರುವ `RETURNS SETOF record` ಕಾರ್ಯವು `RETURN NEXT;` ಮೂಲಕ ಸಾಲುಗಳನ್ನು ಹಿಂತಿರುಗಿಸುತ್ತದೆ; `OUT` ಅಂಶಗಳೊಂದಿರುವ ಸ್ಕೇಲಾರ್ ಕಾರ್ಯವು ನಡೆವಣಿಗೆ ಕೊನೆಯನ್ನು ತಲುಪಿದಾಗ ಅಸರಿಸೋ ಸಾಲನ್ನು ಹಿಂತಿರುಗಿಸುತ್ತದೆ.

## ವಿನ್ಯಾಸ

`PlSqlHost` ಎನ್ನುವುದೊಂದು ಶೂನ್ಯ-ಸವೆರಹದ `!Send` ಗುಣಲಕ್ಷಣ; ಕರೆಯುವವರು ಒಂದೇ ಕೋರ್‌ನೊಳಗೆ ಸ್ಟ್ಯಾಟಿಕ್ ಡಿಸ್ಪ್ಯಾಚ್ ಮೂಲಕ ಇದನ್ನು ಕಳುಹಿಸುತ್ತಾರೆ. ವ್ಯಾಖ್ಯಾನಕವು SQL ಪಠ್ಯ ಮತ್ತು 매ರಮೇತರಗಳನ್ನು ಮಾತ್ರ ಹೋಸ್ಟ್‌ಗೆ ಒಪ್ಪಿಸುತ್ತದೆ; ಪಠ್ಯರಚನೆಗಳಲ್ಲಿನ ಫಂಕ್ಷನ್ ಕರೆಯುಗಳು ಮತ್ತು ಪ್ರಕಾರ ಪರಿವರ್ತನೆಗಳು ಹೋಸ್ಟ್ ಮೂಲಕವೂ ಸಾಗುತ್ತವೆ, ಆದ್ದರಿಂದ ಈ ಪದರವು ಕ್ಯಾಟಲಾಗ್‌ಗಳು ಅಥವಾ ಪ್ರಕಾರ I/O ಮೇಲೆ ಅವಲಂಬಿಸಿಲ್ಲ.

`LoweredRoutine` ಎನ್ನುವುದು ಕಂಪೈಲ್ ಮಾಡಿದ ಫಲಿತಾಂಶವನ್ನು `anydb_sql_vm` ಗೆ ಕಡಿಮೆ ಮಾಡಿದ ನಂತರದ ಫ್ರೀಜ್ ಮಾಡಿದ ಎಂಟ್ರಿ ಪಾಯಿಂಟ್: ಇದು ರೂಟಿನ್ ಹೆಸರು ಮತ್ತು ಸಹಚಾರ ವರ್ಚುಯಲ್ ಮಷೀನ್‌ನ ಎಂಟ್ರಿ ಬ್ಲಾಕ್ ಅನ್ನು ಉಳಿಸಿಕೊಳ್ಳುತ್ತದೆ, ಮತ್ತು `run` ಪೋಸ್ಟ್‌ಗ್ರೆಸ್‌ನ ಪಠ್ಯರಚನೆ ಅರ್ಥವ್ಯಾಖ್ಯಾನದೊಂದಿಗೆ ಕರೆಯುವ ಕೋರ್‌ನಲ್ಲಿ ಚಲಿಸುತ್ತದೆ. ಕಂಪೈಲೇಶನ್ ಪ್ರತಿನಿಧಿಕತೆ ಮುಂದುವರಿಯುತ್ತಾ ಬದಲಾಗಬಹುದು, ಆದರೆ ಕರೆಯುವವರು ಈ ಒಂದೇ ಸಿಗ್ನೇಚರ್‌ಗೆ ಮಾತ್ರ ಅವಲಂಬಿಸಿದ್ದಾರೆ.

`EXCEPTION` ನ ಸೇವ್‌ಪಾಯಿಂಟ್ ಆಳವನ್ನು `PlSqlHost::savepoint_depth` ಮೂಲಕ ತೋರಿಸಲಾಗಿದೆ; ಆಳ ಶೂನ್ಯಕ್ಕಿಂತ ಹೆಚ್ಚಾಗಿದ್ದಲ್ಲಿ, `TableStore` ಈಗಾಗಲೇ ಸಂಗ್ರಹಿಸಲ್ಪಟ್ಟ ಕೀಗಳನ್ನು ಸ್ಥಳೀಯವಾಗಿ ಪಾಪ್ ಮಾಡಲು ಸಾಧ್ಯವಾಗದಂತೆ ಮಾಡದೆ ತಡೆಹಿಡಿಯಲು ಔಪಟಿಮಿಸ್ಟಿಕ್ `kv_flush` ಅನ್ನು ಮುಂದೂಡುತ್ತದೆ.

ಫಂಕ್ಷನ್ ಕ್ಯಾಶ್ ಅನ್ನು OID ಅಥವಾ ಮೂಲ-ಪಠ್ಯ ಹ್ಯಾಶ್ ರಿಂದ ಸೂಚಿಕ್ರಮಗೊಳಿಸಲಾಗಿದೆ ಮತ್ತು intrusive linked list ಮೂಲಕ LRU ಪಟ್ಟಿಯನ್ನು ನಿರ್ವಹಿಸುತ್ತದೆ; ಹುಡುಕಾಟಗಳು, ಪ್ರಮೋಶನ್‌ಗಳು, ಮತ್ತು ಏವಿಕ್ಷನ್‌ಗಳು ಎಲ್ಲವೂ `O(1)` ಆಗಿವೆ.
