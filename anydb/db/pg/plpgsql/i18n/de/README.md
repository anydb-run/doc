# anydb_plpgsql

Der PL/pgSQL-Compiler, Interpreter und die Exception-Subtransaktions-Engine von PostgreSQL 19.

Es kompiliert `CREATE FUNCTION`, `CREATE PROCEDURE` und anonyme `DO`-Blöcke in indizierte IR und führt sie auf dem zugehörigen `hio`-Reactor aus; Variablen-Slots werden zur Kompilierzeit nummeriert und zur Laufzeit direkt über den Index von `Vec<OwnedDatum>` gelesen, ohne Namenssuche.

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

  // Ein Cache pro Kern; bei Treffer wird die bereits kompilierte IR direkt wiederverwendet.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// Der eigentliche Executor bindet prepare/execute an die Transaktionen und das Verzeichnis von TiKV.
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

## Fähigkeiten

- Parameter und Rückgabe: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, Skalare, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- Kontrollfluss: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, dynamisches `EXECUTE ... USING`.
- Exceptions: Beim Betreten eines Blocks mit `EXCEPTION` wird ein impliziter Savepoint auf den Stack gesetzt; nach dem Abfangen werden nur die innerhalb dieses Blocks vorgenommenen Schreibvorgänge und neu gesetzten pessimistischen Sperren zurückgerollt, lokale Variablen bleiben erhalten, die Transaktion ist wieder verfügbar (ohne Eintritt in `25P02`), und `GET STACKED DIAGNOSTICS` wird gefüllt.
- Transaktionssteuerung: Nur `CALL procedure()` auf oberster Ebene, das nicht atomar ist, erlaubt `COMMIT`/`ROLLBACK`; innerhalb expliziter Transaktionen, normaler Funktionen, Trigger und `EXCEPTION`-Blöcke wird `2D000` zurückgegeben. Ein `FOR rec IN SELECT`-Cursor, der über `COMMIT` hinwegreicht, wird beim Eintritt in die Schleife materialisiert.
- Inline-Analyse für `LANGUAGE sql`: `InlineEligibility` prüft Veränderlichkeit, wiederholte Auswertung, `STRICT`-Übereinstimmung, `SECURITY DEFINER`, `SET` auf Funktionsebene sowie rekursive Aufrufzyklen.

## Semantik

- `DECLARE ... CONSTANT` muss einen Anfangswert haben; Zuweisungen an Konstanten werden zur Kompilierzeit abgelehnt; das Schreiben von `NULL` in eine `NOT NULL`-Variable führt zu `22004`.
- `GET CURRENT DIAGNOSTICS` akzeptiert nur `ROW_COUNT`; `GET STACKED DIAGNOSTICS` akzeptiert Exception-Felder und gibt bei fehlendem aktivem Handler `0Z002` zurück.
- `AND` / `OR` nutzen die SQL-Dreiwertlogik mit Short-Circuit-Evaluation; daher wird bei `false AND expr` der Ausdruck `expr` nicht ausgewertet.
- Beim Betreten eines Blocks werden die in diesem Block deklarierten Slots zurückgesetzt; ein `DECLARE`-Block innerhalb einer Schleife beginnt bei jeder Iteration mit leeren Variablen.
- Das `END`-Tag muss mit dem Tag des Blocks oder der Schleife übereinstimmen; verschachtelte Blöcke müssen mit einem Semikolon enden.
- Eine Funktion mit `OUT`-Parametern und `RETURNS SETOF record` gibt Zeilen mit `RETURN NEXT;` zurück; eine skalare Funktion mit `OUT`-Parametern gibt beim Erreichen des Endes die Ausgabezeile zurück.

## Design

`PlSqlHost` ist ein overhead-freies `!Send`-Trait, das vom Aufrufer innerhalb eines Kerns mittels statischer Verteilung übergeben wird. Der Interpreter übergibt dem Host lediglich den SQL-Text und die Parameter; Funktionsaufrufe und Typumwandlungen innerhalb von Ausdrücken laufen ebenfalls über den Host, sodass hier weder auf das Verzeichnis noch auf Typ-I/O zurückgegriffen wird.

`LoweredRoutine` ist der eingefrorene Einstiegspunkt, bei dem das Kompilat auf `anydb_sql_vm` reduziert wird: Es speichert den Routinennamen und den Einstiegspunkt der gemeinsam genutzten virtuellen Maschine; `run` führt es mit der Ausdruckssemantik von PostgreSQL auf dem aufrufenden Kern aus. Die Kompilierungsrepräsentation kann weiterentwickelt werden, während sich der Aufrufer ausschließlich auf diese Signatur verlässt.

Die Savepoint-Tiefe von `EXCEPTION` wird über `PlSqlHost::savepoint_depth` exponiert; `TableStore` verzögert bei einer Tiefe größer als null den optimistischen `kv_flush`, um zu verhindern, dass bereits persistierte Schlüssel lokal nicht mehr entfernt werden können.

Der Funktionscache ist nach OID oder Hash des Quelltextes indiziert und verwendet eine intrusive verkettete Liste zur Verwaltung der LRU-Reihenfolge; Suche, Beförderung und Verdrängung erfolgen jeweils in `O(1)`.
