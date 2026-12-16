# anydb_plpgsql

Der PL/pgSQL-Compiler, -Interpreter und -Ausnahme-Subtransaktionsengine von PostgreSQL 19.

Es kompiliert `CREATE FUNCTION`, `CREATE PROCEDURE` und anonyme `DO`-Blöcke in indexiertes IR, das auf dem zuständigen `hio`-Reactor ausgeführt wird; Variable Slots werden zur Kompilierzeit nummeriert und zur Laufzeit direkt per Index über `Vec<OwnedDatum>` gelesen, ohne Namensaussuche.

## Verwendung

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

  // Ein Cache pro Kern; bei einem Treffer wird das kompilierte IR direkt wiederverwendet.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// Der eigentliche Executor verdrahtet prepare/execute mit TiKV-Transaktionen und dem Katalog.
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

## Funktionsumfang

- Parameter und Rückgabewerte: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, Skalare, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- Kontrollfluss: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, dynamisches `EXECUTE ... USING`.
- Ausnahmen: Das Betreten eines Blocks mit `EXCEPTION` legt einen impliziten Savepoint an; nach einem Catch werden lediglich die in diesem Block vorgenommenen Schreiboperationen und neuen pessimistischen Sperren zurückgerollt, lokale Variablen bleiben erhalten, die Transaktion bleibt verwendbar (ohne in den Zustand `25P02` zu wechseln), und `GET STACKED DIAGNOSTICS` wird befüllt.
- Transaktionssteuerung: Nur nicht-atomare `CALL procedure()`-Aufrufe auf oberster Ebene erlauben `COMMIT`/`ROLLBACK`; explizite Transaktionen, gewöhnliche Funktionen, Trigger und `EXCEPTION`-Blöcke geben `2D000` zurück. Ein `FOR rec IN SELECT`-Cursor, der einen `COMMIT` überschreitet, wird beim Beginn der Schleife materialisiert.
- Inline-Analyse von `LANGUAGE sql`: `InlineEligibility` prüft Volatilität, wiederholte Auswertung, `STRICT`-Übereinstimmung, `SECURITY DEFINER`, funktionsbezogene `SET`-Anweisungen und rekursive Aufrufzyklen.

## Semantik

- `DECLARE ... CONSTANT` erfordert einen Anfangswert; Zuweisungen zu einer Konstante werden zur Compile-Zeit abgelehnt; das Schreiben von `NULL` in eine `NOT NULL`-Variable löst `22004` aus.
- `GET CURRENT DIAGNOSTICS` akzeptiert nur `ROW_COUNT`; `GET STACKED DIAGNOSTICS` akzeptiert Ausnahmefelder und löst `0Z002` aus, wenn kein aktiver Handler vorhanden ist.
- `AND` / `OR` unterliegen einer Kurzauswertung gemäß der dreiwertigen Logik von SQL, sodass `false AND expr` den Ausdruck `expr` nicht auswertet.
- Das Betreten eines Blocks setzt die von ihm deklarierten Slots zurück; ein `DECLARE`-Block innerhalb einer Schleife beginnt in jeder Iteration mit leeren Variablen.
- Ein `END`-Label muss mit dem Label des zugehörigen Blocks oder der Schleife übereinstimmen; verschachtelte Blöcke müssen mit einem Semikolon enden.
- Eine `RETURNS SETOF record`-Funktion mit `OUT`-Parametern gibt Zeilen über `RETURN NEXT;` zurück; eine skalare Funktion mit `OUT`-Parametern gibt die Ausgabezeile zurück, wenn die Ausführung das Ende erreicht.

## Design

`PlSqlHost` ist ein overheat-freies `!Send`-Trait; Aufrufer übergeben es per statischem Dispatch innerhalb eines einzelnen Kerns. Der Interpreter übergibt dem Host ausschließlich SQL-Text und Parameter, und Funktionsaufrufe sowie Typumwandlungen in Ausdrücken laufen ebenfalls über den Host, sodass diese Schicht keine Abhängigkeit von Katalogen oder Typ-I/O aufweist.

`LoweredRoutine` ist der eingefrorene Einstiegspunkt nach dem Lowering des kompilierten Outputs in `anydb_sql_vm`: Es speichert den Routinenamen und den Einstiegsblock der gemeinsamen virtuellen Maschine, und `run` wird im aufrufenden Kern mit PostgreSQL-Ausdrucksssemantik ausgeführt. Die Kompilierungsrepräsentation kann sich weiterentwickeln, während Aufrufer ausschließlich von dieser einen Signatur abhängen.

Die Savepoint-Tiefe für `EXCEPTION` wird über `PlSqlHost::savepoint_depth` offengelegt; ist die Tiefe größer als null, verzögert `TableStore` das optimistische `kv_flush`, um zu vermeiden, dass bereits persistierte Schlüssel lokal nicht mehr entfernt werden können.

Der Funktionscache wird per OID oder Quelltext-Hash indiziert und unterhält eine LRU-Liste über eine intrusive verkettete Liste; Nachschlagen, Beförderung und Verdrängung sind sämtlich `O(1)`.
