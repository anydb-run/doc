# anydb_plpgsql

PostgreSQL 19 ರ PL/pgSQL ಕಂಪೈಲರ್, ಇಂಟರ್‌ಪ್ರಿಟರ್ ಮತ್ತು ಅಪವಾದ ಉಪ-ಲೇನ್‌ದಾರ ಎಂಜಿನ್.

ಇದು `CREATE FUNCTION`, `CREATE PROCEDURE` ಮತ್ತು ಗುರಾಣಿ `DO` ಬ್ಲಾಕ್‌ಗಳನ್ನು ಸೂಚ್ಯಂಕಿತ ಮಧ್ಯಂತರ ನಿರೂಪಣೆಗೆ (IR) ಕಂಪೈಲ್ ಮಾಡುತ್ತದೆ; ಆ IR ಅದಕ್ಕೆ ಸೇರಿದ `hio` ರಿಯಾಕ್ಟರ್‌ನಲ್ಲಿ ನಿರ್ವಹಿಸಲಾಗುತ್ತದೆ; ಚರಗಳ ಸ್ಲಾಟ್‌ಗಳಿಗೆ ಕಂಪೈಲ್ ಸಮಯದಲ್ಲಿ ಸಂಖ್ಯೆ ನೀಡಲಾಗುತ್ತದೆ ಮತ್ತು ರನ್‌ಟೈಮ್‌ನಲ್ಲಿ `Vec<OwnedDatum>` ಮೂಲಕ ಸೂಚ್ಯಂಕದ ಪ್ರಕಾರ ನೇರವಾಗಿ ಓದಲಾಗುತ್ತದೆ—ಹೆಸರು ಹುಡುಕಾಟದ ಅಗತ್ಯವಿಲ್ಲ.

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

  // ಪ್ರತಿ ಕೋರ್‌ಗೆ ಒಂದು ಕ್ಯಾಶ್; ಹಿಟ್ ಆದಾಗ ಈಗಾಗಲೇ ಕಂಪೈಲ್ ಮಾಡಿದ IR ಅನ್ನು ನೇರವಾಗಿ ಮರುಬಳಕೆ ಮಾಡಲಾಗುತ್ತದೆ.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// ವಾಸ್ತವದ ನಿರ್ವಾಹಕವು prepare/execute ಅನ್ನು TiKV ಲೇನ್‌ದಾರ ಮತ್ತು ಡೈರೆಕ್ಟರಿಗೆ ಜೋಡಿಸುತ್ತದೆ.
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

## ವೈಶಿಷ್ಟ್ಯಗಳು

- ಪ್ಯಾರಾಮೀಟರ್‌ಗಳು ಮತ್ತು ಮರುಪಾವತಿ ಮೌಲ್ಯಗಳು: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, ಸ್ಕೇಲರ್, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- ನಿಯಂತ್ರಣ ಪ್ರವಾಹ: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, ಡೈನಾಮಿಕ್ `EXECUTE ... USING`.
- ಅಪವಾದ ನಿರ್ವಹಣೆ: `EXCEPTION` ಹೊಂದಿರುವ ಬ್ಲಾಕ್‌ಗೆ ಪ್ರವೇಶಿಸಿದಾಗ ಅಂತರ್ಗತ ಸೇವ್‌ಪಾಯಿಂಟ್ ಅನ್ನು ಪುಷ್ ಮಾಡಲಾಗುತ್ತದೆ; ಹಿಡಿದ ನಂತರ, ಆ ಬ್ಲಾಕ್‌ನಲ್ಲಿ ನಡೆಸಿದ ಬರವಣಿಗೆ ಕಾರ್ಯಾಚರಣೆಗಳು ಮತ್ತು ಹೊಸ ಪೆಸಿಮಿಸ್ಟಿಕ್ ಲಾಕ್‌ಗಳನ್ನು ಮಾತ್ರ ರೋಲ್‌ಬ್ಯಾಕ್ ಮಾಡಲಾಗುತ್ತದೆ, ಸ್ಥಳೀಯ ಚರಗಳು ಉಳಿದುಕೊಳ್ಳುತ್ತವೆ, ಲೇನ್‌ದಾರವು ಸಕ್ರಿಯವಾಗಿಯೇ ಉಳಿಯುತ್ತದೆ (`25P02` ಸ್ಥಿತಿಗೆ ಹೋಗುವುದಿಲ್ಲ), ಮತ್ತು `GET STACKED DIAGNOSTICS` ತುಂಬಲಾಗುತ್ತದೆ.
- ಲೇನ್‌ದಾರ ನಿಯಂತ್ರಣ: ಅಟಾಮಿಕ್ ಅಲ್ಲದ ಟಾಪ್-ಲೆವೆಲ್ `CALL procedure()` ಮಾತ್ರ `COMMIT`/`ROLLBACK` ಅನ್ನು ಅನುಮತಿಸುತ್ತದೆ; ಸ್ಪಷ್ಟ ಲೇನ್‌ದಾರಗಳು, ಸಾಮಾನ್ಯ ಫಂಕ್ಷನ್‌ಗಳು, ಟ್ರಿಗರ್‌ಗಳು ಮತ್ತು `EXCEPTION` ಬ್ಲಾಕ್‌ಗಳು ಎಲ್ಲವೂ `2D000` ಅನ್ನು ಮರುಪಾವತಿಸುತ್ತವೆ. `COMMIT` ಅನ್ನು ದಾಟುವ `FOR rec IN SELECT` ಕರ್ಸರ್ ಪುನರಾವರ್ತನೆ ಆರಂಭವಾದಾಗ ಮ್ಯಾಟರಿಯಲೈಸ್ ಆಗುತ್ತದೆ.
- `LANGUAGE sql` ಇನ್‌ಲೈನ್ ವಿಶ್ಲೇಷಣೆ: `InlineEligibility` ವೋಲಾಟಿಲಿಟಿ, ಪುನರಾವರ್ತಿತ ಮೌಲ್ಯೀಕರಣ, `STRICT` ಹೊಂದಾಣಿಕೆ, `SECURITY DEFINER`, ಫಂಕ್ಷನ್-ಲೆವೆಲ್ `SET` ಮತ್ತು ಪುನರಾವರ್ತಿತ ಕರೆ ವಲಯಗಳನ್ನು ಪರಿಶೀಲಿಸುತ್ತದೆ.

## ಅರ್ಥಶಾಸ್ತ್ರ

- `DECLARE ... CONSTANT` ಗೆ ಆರಂಭಿಕ ಮೌಲ್ಯವಿರಲೇಬೇಕು; ಸ್ಥಿರಾಂಕಕ್ಕೆ ಮೌಲ್ಯ ನಿಯೋಜನೆಯನ್ನು ಕಂಪೈಲ್ ಸಮಯದಲ್ಲಿ ತಿರಸ್ಕರಿಸಲಾಗುತ್ತದೆ; `NOT NULL` ಚರಕ್ಕೆ `NULL` ಬರೆಯುವುದು `22004` ಅನ್ನು ಪ್ರಚೋದಿಸುತ್ತದೆ.
- `GET CURRENT DIAGNOSTICS` ಕೇವಲ `ROW_COUNT` ಅನ್ನು ಸ್ವೀಕರಿಸುತ್ತದೆ; `GET STACKED DIAGNOSTICS` ಅಪವಾದ ಕ್ಷೇತ್ರಗಳನ್ನು ಸ್ವೀಕರಿಸುತ್ತದೆ ಮತ್ತು ಸಕ್ರಿಯ ಪ್ರೊಸೆಸರ್ ಇಲ್ಲದಿದ್ದರೆ `0Z002` ಅನ್ನು ಹೊರಹಾಕುತ್ತದೆ.
- `AND` / `OR` SQL ಮೂರು-ಮೌಲ್ಯ ತರ್ಕವನ್ನು ಅನುಸರಿಸಿ ಶಾರ್ಟ್-ಸರ್ಕ್ಯೂಟ್ ಮೌಲ್ಯೀಕರಣ ಮಾಡುತ್ತವೆ; ಆದ್ದರಿಂದ `false AND expr` ಎಂಬುದು `expr` ಅನ್ನು ಮೌಲ್ಯೀಕರಿಸುವುದಿಲ್ಲ.
- ಬ್ಲಾಕ್‌ಗೆ ಪ್ರವೇಶಿಸಿದಾಗ ಅದು ಘೋಷಿಸಿದ ಚರಗಳ ಸ್ಲಾಟ್‌ಗಳನ್ನು ರೀಸೆಟ್ ಮಾಡಲಾಗುತ್ತದೆ; ಪುನರಾವರ್ತನೆಯೊಳಗಿನ `DECLARE` ಬ್ಲಾಕ್‌ನ ಚರಗಳು ಪ್ರತಿ ಇಟರೇಷನ್ ಆರಂಭದಲ್ಲಿ ಖಾಲಿಯಾಗಿರುತ್ತವೆ.
- `END` ಲೇಬಲ್ ಅದು ಸೇರಿರುವ ಬ್ಲಾಕ್ ಅಥವಾ ಪುನರಾವರ್ತನೆಯ ಲೇಬಲ್‌ಗೆ ಹೊಂದಬೇಕು; ನೆಸ್ಟ್ ಮಾಡಿದ ಬ್ಲಾಕ್‌ಗಳು ಅಂಕು-ವಿರಾಮದಿಂದ ಮುಗಿಯಬೇಕು.
- `OUT` ಪ್ಯಾರಾಮೀಟರ್‌ಗಳನ್ನು ಹೊಂದಿರುವ `RETURNS SETOF record` ಫಂಕ್ಷನ್ `RETURN NEXT;` ಮೂಲಕ ಸಾಲುಗಳನ್ನು ಮರುಪಾವತಿಸುತ್ತದೆ; `OUT` ಪ್ಯಾರಾಮೀಟರ್‌ಗಳನ್ನು ಹೊಂದಿರುವ ಸ್ಕೇಲರ್ ಫಂಕ್ಷನ್‌ಗಳು ನಿರ್ವಹಣೆ ಅಂತ್ಯಕ್ಕೆ ತಲುಪಿದಾಗ ಔಟ್‌ಪುಟ್ ಸಾಲನ್ನು ಮರುಪಾವತಿಸುತ್ತವೆ.

## ವಿನ್ಯಾಸ

`PlSqlHost` ಎಂಬುದು ಶೂನ್ಯ-ವೆಚ್ಚದ `!Send` ಟ್ರೇಟ್; ಕರಿಯವನು ಒಂದೇ ಕೋರ್‌ನೊಳಗೆ ಸ್ಟ್ಯಾಟಿಕ್ ಡಿಸ್ಪ್ಯಾಚ್ ಮೂಲಕ ಅದನ್ನು ಸಾಗಿಸುತ್ತಾನೆ. ಇಂಟರ್‌ಪ್ರಿಟರ್ SQL ಪಠ್ಯ ಮತ್ತು ಪ್ಯಾರಾಮೀಟರ್‌ಗಳನ್ನು ಮಾತ್ರ ಹೋಸ್ಟ್‌ಗೆ ಸಾಗಿಸುತ್ತದೆ; ಅಭಿವ್ಯಕ್ತಿಗಳಲ್ಲಿನ ಫಂಕ್ಷನ್ ಕರೆಗಳು ಮತ್ತು ಟೈಪ್ ಪರಿವರ್ತನೆಗಳೂ ಹೋಸ್ಟ್ ಮೂಲಕವೇ ನಡೆಯುತ್ತವೆ, ಆದ್ದರಿಂದ ಈ ಪದರವು ಡೈರೆಕ್ಟರಿ ಅಥವಾ ಟೈಪ್ I/O ಅನ್ನು ಅವಲಂಬಿಸುವುದಿಲ್ಲ.

`LoweredRoutine` ಎಂಬುದು ಕಂಪೈಲ್ ಔಟ್‌ಪುಟ್ ಅನ್ನು `anydb_sql_vm` ಗೆ ಕಡಿಮೆ ಮಾಡಿದ ನಂತರದ ಫ್ರೀಜ್ ಮಾಡಿದ ಎಂಟ್ರಿಪಾಯಿಂಟ್: ಇದು ರೂಟಿನ್ ಹೆಸರು ಮತ್ತು ಶೇರ್ ಮಾಡಿದ ವರ್ಚುವಲ್ ಮೆಷಿನ್‌ನ ಎಂಟ್ರಿ ಬ್ಲಾಕ್ ಅನ್ನು ಸಂಗ್ರಹಿಸುತ್ತದೆ; `run` ಕರಿಯ ಕೋರ್‌ನಲ್ಲಿ PostgreSQL ಅಭಿವ್ಯಕ್ತಿ ಅರ್ಥವಿಜ್ಞಾನದೊಂದಿಗೆ ನಿರ್ವಹಿಸಲಾಗುತ್ತದೆ. ಕಂಪೈಲ್ ನಿರೂಪಣೆ ಮುಂದುವರಿದು ವಿಕಸಿಸಬಹುದಾದರೂ, ಕರಿಯವನು ಈ ಏಕೈಕ ಸಹಿಗೆ ಮಾತ್ರ ಅವಲಂಬಿತನಾಗಿರುತ್ತಾನೆ.

`EXCEPTION` ಸೇವ್‌ಪಾಯಿಂಟ್ ಆಳವನ್ನು `PlSqlHost::savepoint_depth` ಮೂಲಕ ಬಹಿರಂಗಪಡಿಸಲಾಗುತ್ತದೆ; ಆಳವು ಶೂನ್ಯಕ್ಕಿಂತ ಹೆಚ್ಚಿದ್ದರೆ, `TableStore` ಆಪ್ಟಿಮಿಸ್ಟಿಕ್ `kv_flush` ಅನ್ನು ವಿಳಂಬಿಸುತ್ತದೆ—ಈಗಾಗಲೇ ಸ್ಥಾಯೀಕರಿಸಲಾದ ಕೀಗಳು ಸ್ಥಳೀಯವಾಗಿ ಪಾಪ್ ಮಾಡಲಾಗದ ಸ್ಥಿತಿ ಉಂಟಾಗದಂತೆ.

ಫಂಕ್ಷನ್ ಕ್ಯಾಶ್ ಅನ್ನು OID ಅಥವಾ ಮೂಲ ಪಠ್ಯದ ಹ್ಯಾಶ್ ಮೂಲಕ ಸೂಚ್ಯಂಕಿಸಲಾಗುತ್ತದೆ ಮತ್ತು ಇಂಟ್ರೂಸಿವ್ ಲಿಂಕ್ಡ್ ಲಿಸ್ಟ್ ಮೂಲಕ LRU ಪಟ್ಟಿಯನ್ನು ನಿರ್ವಹಿಸಲಾಗುತ್ತದೆ; ಹುಡುಕಾಟ, ಉನ್ನತೀಕರಣ ಮತ್ತು ಹೊರಹಾಕುವಿಕೆ ಎಲ್ಲವೂ `O(1)` ಆಗಿವೆ.
