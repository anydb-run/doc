# anydb_plpgsql

PostgreSQL 19ರ PL/pgSQL ಕಂಪೈಲರ್, ಇಂಟರ್‌ಪ್ರಿಟರ್ ಮತ್ತು ಎಕ್ಸೆಪ್ಷನ್ ಸಬ್‌ಟ್ರಾಂಜೆಕ್ಷನ್ ಎಂಜಿನ್.

ಇದು `CREATE FUNCTION`, `CREATE PROCEDURE` ಮತ್ತು ಅನಾಮಧೇಯ `DO` ಬ್ಲಾಕ್‌ಗಳನ್ನು ಇಂಡೆಕ್ಸ್‌ಗೊಂಡ IR ಆಗಿ ಕಂಪೈಲ್ ಮಾಡಿ, ಸಂಬಂಧಿತ `hio` ರಿಯಾಕ್ಟರ್‌ನಲ್ಲಿ ನಿರ್ವಹಿಸುತ್ತದೆ; ವೇರಿಯಬಲ್ ಸ್ಲಾಟ್‌ಗಳಿಗೆ ಕಂಪೈಲ್ ಸಮಯದಲ್ಲೇ ಸಂಖ್ಯೆ ನೀಡಲಾಗುತ್ತದೆ ಮತ್ತು ರನ್‌ಟೈಮ್‌ನಲ್ಲಿ `Vec<OwnedDatum>` ಇಂಡೆಕ್ಸ್ ಮೂಲಕ ನೇರವಾಗಿ ಓದಲಾಗುತ್ತದೆ—ಹೆಸರು ಹುಡುಕಾಟ ನಡೆಯುವುದಿಲ್ಲ.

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

  // ಪ್ರತಿ ಕೋರ್‌ಗೆ ಒಂದು ಕ್ಯಾಶ್; ಹಿಟ್ ಆದರೆ ಈಗಾಗಲೇ ಕಂಪೈಲ್ ಆಗಿರುವ IR ಅನ್ನು ನೇರವಾಗಿ ಮರುಬಳಕೆ ಮಾಡುತ್ತದೆ.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// ವಾಸ್ತವದ ಎಕ್ಸೆಕ್ಯೂಟರ್ `prepare/execute` ಅನ್ನು TiKV ಟ್ರಾಂಜೆಕ್ಷನ್ ಮತ್ತು ಡೈರೆಕ್ಟರಿಗೆ ಜೋಡಿಸುತ್ತದೆ.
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

- ಪ್ಯಾರಾಮೀಟರ್‌ಗಳು ಮತ್ತು ರಿಟರ್ನ್ ಮೌಲ್ಯಗಳು: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`; ಸ್ಕೇಲರ್‌ಗಳು, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- ನಿಯಂತ್ರಣ ಹರಿವು: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, ಡೈನಾಮಿಕ್ `EXECUTE ... USING`.
- ಎಕ್ಸೆಪ್ಷನ್‌ಗಳು: `EXCEPTION` ಹೊಂದಿರುವ ಬ್ಲಾಕ್‌ಗೆ ಪ್ರವೇಶಿಸಿದಾಗ ಅದೃಶ್ಯ ಸೇವ್‌ಪಾಯಿಂಟ್ ಅನ್ನು ಸ್ಟ್ಯಾಕ್‌ಗೆ ಪುಷ್ ಮಾಡಲಾಗುತ್ತದೆ; ಕ್ಯಾಚ್ ಮಾಡಿದ ನಂತರ ಆ ಬ್ಲಾಕ್‌ನಲ್ಲಿ ಮಾಡಿದ ಬರಹಗಳು ಮತ್ತು ಹೊಸ ಪೆಸಿಮಿಸ್ಟಿಕ್ ಲಾಕ್‌ಗಳನ್ನು ಮಾತ್ರ ರೋಲ್‌ಬ್ಯಾಕ್ ಮಾಡಲಾಗುತ್ತದೆ. ಸ್ಥಳೀಯ ವೇರಿಯಬಲ್‌ಗಳು ಉಳಿದುಕೊಳ್ಳುತ್ತವೆ ಮತ್ತು ಟ್ರಾಂಜೆಕ್ಷನ್ ಮರುಬಳಕೆಗೆ ಸಿದ್ಧವಾಗುತ್ತದೆ (`25P02` ಸ್ಥಿತಿಗೆ ಹೋಗುವುದಿಲ್ಲ); ಜೊತೆಗೆ `GET STACKED DIAGNOSTICS` ಅನ್ನು ತುಂಬಲಾಗುತ್ತದೆ.
- ಟ್ರಾಂಜೆಕ್ಷನ್ ನಿಯಂತ್ರಣ: ಅಟಾಮಿಕ್ ಅಲ್ಲದ ಟಾಪ್-ಲೆವೆಲ್ `CALL procedure()` ಮಾತ್ರ `COMMIT`/`ROLLBACK` ಅನ್ನು ಅನುಮತಿಸುತ್ತದೆ; ಎಕ್ಸ್‌ಪ್ಲಿಸಿಟ್ ಟ್ರಾಂಜೆಕ್ಷನ್‌ಗಳು, ಸಾಮಾನ್ಯ ಫಂಕ್ಷನ್‌ಗಳು, ಟ್ರಿಗರ್‌ಗಳು ಮತ್ತು `EXCEPTION` ಬ್ಲಾಕ್‌ಗಳೊಳಗೆ ರಿಟರ್ನ್ ಮಾಡಿದಾಗ `2D000` ಸ್ಥಿತಿ ಮರಳುತ್ತದೆ. `COMMIT` ಅನ್ನು ದಾಟುವ `FOR rec IN SELECT` ಕರ್ಸರ್‌ಗಳು ಲೂಪ್‌ಗೆ ಪ್ರವೇಶಿಸುವಾಗಲೇ ಮೆಟರಿಯಲೈಸ್ ಆಗಿರುತ್ತವೆ.
- `LANGUAGE sql` ಇನ್‌ಲೈನ್ ವಿಶ್ಲೇಷಣೆ: `InlineEligibility` ಚರತೆ, ಪುನರಾವರ್ತಿತ ಮೌಲ್ಯೀಕರಣ, `STRICT` ಹೊಂದಾಣಿಕೆ, `SECURITY DEFINER`, ಫಂಕ್ಷನ್-ಲೆವೆಲ್ `SET` ಮತ್ತು ರಿಕರ್ಸಿವ್ ಕಾಲ್ ವೃತ್ತಗಳನ್ನು ಪರಿಶೀಲಿಸುತ್ತದೆ.

## ಅರ್ಥಶಾಸ್ತ್ರ

- `DECLARE ... CONSTANT` ಅನ್ನು ಆರಂಭಿಕ ಮೌಲ್ಯದೊಂದಿಗೆ ನಿರ್ದಿಷ್ಟಪಡಿಸಲೇಬೇಕು; ಸ್ಥಿರಾಂಕಗಳಿಗೆ ಮೌಲ್ಯ ನಿಯೋಜಿಸುವುದನ್ನು ಕಂಪೈಲ್ ಸಮಯದಲ್ಲೇ ತಿರಸ್ಕರಿಸಲಾಗುತ್ತದೆ; `NOT NULL` ವೇರಿಯಬಲ್‌ಗೆ `NULL` ಬರೆಯುವಾಗ `22004` ದೋಷ ಬರುತ್ತದೆ.
- `GET CURRENT DIAGNOSTICS` `ROW_COUNT` ಅನ್ನು ಮಾತ್ರ ಸ್ವೀಕರಿಸುತ್ತದೆ; `GET STACKED DIAGNOSTICS` ಎಕ್ಸೆಪ್ಷನ್ ಫೀಲ್ಡ್‌ಗಳನ್ನು ಸ್ವೀಕರಿಸುತ್ತದೆ ಮತ್ತು ಸಕ್ರಿಯ ಪ್ರೊಸೆಸರ್ ಇಲ್ಲದಿದ್ದರೆ `0Z002` ದೋಷ ನೀಡುತ್ತದೆ.
- `AND` / `OR` SQLನ ಮೂರು-ಮೌಲ್ಯ ತಾರ್ಕಿಕತೆಯಂತೆ ಶಾರ್ಟ್-ಸರ್ಕ್ಯೂಟ್ ಮಾಡುತ್ತವೆ; ಆದ್ದರಿಂದ `false AND expr` ಆಗಿದ್ದರೆ `expr` ಅನ್ನು ಮೌಲ್ಯೀಕರಿಸುವುದಿಲ್ಲ.
- ಬ್ಲಾಕ್‌ಗೆ ಪ್ರವೇಶಿಸಿದಾಗ ಆ ಬ್ಲಾಕ್‌ನಲ್ಲಿ ಘೋಷಿಸಿದ ಸ್ಲಾಟ್‌ಗಳನ್ನು ರೀಸೆಟ್ ಮಾಡಲಾಗುತ್ತದೆ; ಲೂಪ್‌ನೊಳಗಿನ `DECLARE` ಬ್ಲಾಕ್ ಪ್ರತಿ ಇಟರೇಷನ್‌ನಲ್ಲಿಯೂ ಖಾಲಿ ವೇರಿಯಬಲ್‌ಗಳಿಂದ ಆರಂಭವಾಗುತ್ತದೆ.
- `END` ಟ್ಯಾಗ್ ಬ್ಲಾಕ್ ಅಥವಾ ಲೂಪ್‌ನ ಟ್ಯಾಗ್‌ಗೆ ಹೊಂದಿಕೆಯಾಗಬೇಕು; ನೆಸ್ಟ್ ಮಾಡಿದ ಬ್ಲಾಕ್‌ಗಳು ಅಂತ್ಯವಿನ ಚಿಹ್ನೆಯೊಂದಿಗೆ ಮುಗಿಯಬೇಕು.
- `OUT` ಪ್ಯಾರಾಮೀಟರ್‌ಗಳನ್ನು ಹೊಂದಿರುವ `RETURNS SETOF record` ಫಂಕ್ಷನ್‌ಗಳು `RETURN NEXT;` ಮೂಲಕ ಸಾಲುಗಳನ್ನು ರಿಟರ್ನ್ ಮಾಡುತ್ತವೆ; `OUT` ಪ್ಯಾರಾಮೀಟರ್‌ಗಳನ್ನು ಹೊಂದಿರುವ ಸ್ಕೇಲರ್ ಫಂಕ್ಷನ್‌ಗಳು ಕೊನೆಗೆ ತಲುಪಿದಾಗ ಔಟ್‌ಪುಟ್ ಸಾಲನ್ನು ರಿಟರ್ನ್ ಮಾಡುತ್ತವೆ.

## ವಿನ್ಯಾಸ

`PlSqlHost` ಎಂಬುದು ಶೂನ್ಯ-ಓವರ್‌ಹೆಡ್‌ನ `!Send` ಟ್ರೇಟ್ ಆಗಿದ್ದು, ಕಾಲ್ ಮಾಡುವ ಪಕ್ಷವು ಒಂದೇ ಕೋರ್‌ನೊಳಗೆ ಸ್ಟ್ಯಾಟಿಕ್ ಡಿಸ್ಪ್ಯಾಚ್ ಮೂಲಕ ಇದನ್ನು ನೀಡುತ್ತದೆ. ಇಂಟರ್‌ಪ್ರಿಟರ್ SQL ಟೆಕ್ಸ್ಟ್ ಮತ್ತು ಪ್ಯಾರಾಮೀಟರ್‌ಗಳನ್ನು ಮಾತ್ರ ಹೋಸ್ಟ್‌ಗೆ ವಹಿಸುತ್ತದೆ; ಎಕ್ಸ್‌ಪ್ರೆಷನ್‌ಗಳಲ್ಲಿನ ಫಂಕ್ಷನ್ ಕಾಲ್‌ಗಳು ಮತ್ತು ಟೈಪ್ ಕನ್ವರ್ಷನ್‌ಗಳೂ ಹೋಸ್ಟ್ ಮೂಲಕವೇ ನಡೆಯುತ್ತವೆ. ಆದ್ದರಿಂದ ಇಲ್ಲಿ ಡೈರೆಕ್ಟರಿ ಅಥವಾ ಟೈಪ್ I/O ಅನ್ನು ಅವಲಂಬಿಸುವುದಿಲ್ಲ.

`LoweredRoutine` ಎಂಬುದು ಕಂಪೈಲ್ ಉತ್ಪನ್ನವನ್ನು `anydb_sql_vm`ಗೆ ಕಡಿಮೆ ಮಾಡಿ ಫ್ರೀಜ್ ಮಾಡಿದ ಎಂಟ್ರಿ ಪಾಯಿಂಟ್ ಆಗಿದೆ: ಇದು ರೂಟಿನ್ ಹೆಸರು ಮತ್ತು ಶೇರ್ಡ್ ವರ್ಚುವಲ್ ಮೆಷಿನ್‌ನ ಎಂಟ್ರಿ ಬ್ಲಾಕ್ ಅನ್ನು ಸಂಗ್ರಹಿಸುತ್ತದೆ; `run` PostgreSQL ಎಕ್ಸ್‌ಪ್ರೆಷನ್ ಅರ್ಥಶಾಸ್ತ್ರದೊಂದಿಗೆ ಕಾಲ್ ಮಾಡುವ ಕೋರ್‌ನಲ್ಲಿ ಅದನ್ನು ನಿರ್ವಹಿಸುತ್ತದೆ. ಕಂಪೈಲ್ ಪ್ರತಿನಿಧಿತ್ವವನ್ನು ಮುಂದುವರಿಸಿ ವಿಕಸಿಸಬಹುದಾದರೂ, ಕಾಲ್ ಮಾಡುವ ಪಕ್ಷವು ಈ ಒಂದೇ ಸಿಗ್ನೇಚರ್ ಅನ್ನು ಮಾತ್ರ ಅವಲಂಬಿಸುತ್ತದೆ.

`EXCEPTION` ಸೇವ್‌ಪಾಯಿಂಟ್‌ನ ಆಳವನ್ನು `PlSqlHost::savepoint_depth` ಮೂಲಕ ಬಹಿರಂಗಪಡಿಸಲಾಗುತ್ತದೆ; ಆಳ ಶೂನ್ಯಕ್ಕಿಂತ ಹೆಚ್ಚಿದ್ದರೆ `TableStore` ಆಪ್ಟಿಮಿಸ್ಟಿಕ್ `kv_flush` ಅನ್ನು ಮುಂದೂಡುತ್ತದೆ, ಇದರಿಂದ ಈಗಾಗಲೇ ಡಿಸ್ಕ್‌ಗೆ ಬರೆದ ಕೀಗಳನ್ನು ಸ್ಥಳೀಯವಾಗಿ ಪಾಪ್ ಮಾಡಲಾಗದ ಸ್ಥಿತಿ ತಪ್ಪುತ್ತದೆ.

ಫಂಕ್ಷನ್ ಕ್ಯಾಶ್ ಅನ್ನು OID ಅಥವಾ ಮೂಲ ಟೆಕ್ಸ್ಟ್ ಹ್ಯಾಶ್ ಮೂಲಕ ಇಂಡೆಕ್ಸ್ ಮಾಡಲಾಗುತ್ತದೆ ಮತ್ತು ಇನ್‌ವೇಸಿವ್ ಲಿಂಕ್ಡ್ ಲಿಸ್ಟ್ ಬಳಸಿ LRU ನಿರ್ವಹಿಸಲಾಗುತ್ತದೆ; ಹುಡುಕಾಟ, ಅಪ್‌ಲಿಫ್ಟ್ ಮತ್ತು ಎವಿಕ್ಷನ್ ಎಲ್ಲವೂ `O(1)` ಸಮಯದಲ್ಲಿ ನಡೆಯುತ್ತವೆ.
