# anydb_plpgsql

Der PL/pgSQL-Compiler, Interpreter und Exception-Subtransaktions-Engine von PostgreSQL 19.

Es kompiliert `CREATE FUNCTION`, `CREATE PROCEDURE` und anonyme `DO`-Blöcke in eine indizierte Zwischendarstellung (IR), die auf dem zugehörigen `hio`-Reaktor ausgeführt wird; Variablen-Slots werden zur Kompilierzeit nummeriert und zur Laufzeit über `Vec<OwnedDatum>` direkt per Index gelesen, ohne Namensauflösung.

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

// Der eigentliche Executor koppelt prepare/execute an TiKV-Transaktionen und das Verzeichnis.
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

## Funktionsmerkmale

- Parameter und Rückgabewerte: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, Skalare, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- Kontrollfluss: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, dynamisches `EXECUTE ... USING`.
- Exception-Behandlung: Beim Betreten eines Blocks mit `EXCEPTION` wird ein impliziter Savepoint gesetzt; nach dem Abfangen werden nur die Schreibvorgänge und neu gesetzten pessimistischen Sperren innerhalb dieses Blocks zurückgerollt, lokale Variablen bleiben erhalten, die Transaktion bleibt verfügbar (kein Übergang in den Zustand `25P02`), und `GET STACKED DIAGNOSTICS` wird gefüllt.
- Transaktionssteuerung: Nur nicht atomares `CALL procedure()` auf oberster Ebene erlaubt `COMMIT`/`ROLLBACK`; explizite Transaktionen, gewöhnliche Funktionen, Trigger und `EXCEPTION`-Blöcke geben jeweils `2D000` zurück. Ein `FOR rec IN SELECT`-Cursor, der über einen `COMMIT` hinweg besteht, wird zu Beginn der Schleife materialisiert.
- Inline-Analyse für `LANGUAGE sql`: `InlineEligibility` prüft Flüchtigkeit, doppelte Auswertung, `STRICT`-Übereinstimmung, `SECURITY DEFINER`, funktionsweites `SET` sowie rekursive Aufrufzyklen.

## Semantik

- `DECLARE ... CONSTANT` muss einen Initialwert haben; Zuweisungen an Konstanten werden zur Kompilierzeit abgelehnt; das Schreiben von `NULL` in eine `NOT NULL`-Variable löst `22004` aus.
- `GET CURRENT DIAGNOSTICS` akzeptiert nur `ROW_COUNT`; `GET STACKED DIAGNOSTICS` akzeptiert Exception-Felder und wirft `0Z002`, wenn kein aktiver Handler vorhanden ist.
- `AND` / `OR` folgen der SQL-Dreiwertlogik bei der Kurzschlussauswertung, daher wird bei `false AND expr` nicht auf `expr` ausgewertet.
- Beim Betreten eines Blocks werden die dort deklarierten Variablen-Slots zurückgesetzt; in einer Schleife sind die Variablen eines `DECLARE`-Blocks zu Beginn jeder Iteration leer.
- Das `END`-Tag muss mit dem Tag des umgebenden Blocks oder der Schleife übereinstimmen; verschachtelte Blöcke müssen mit einem Semikolon enden.
- Funktionen mit `OUT`-Parametern und `RETURNS SETOF record` geben Zeilen über `RETURN NEXT;` zurück; skalare Funktionen mit `OUT`-Parametern geben beim Erreichen des Funktionsendes die Ausgabezeile zurück.

## Design

`PlSqlHost` ist ein null-Overhead-`!Send`-Trait; der Aufrufer übergibt ihn innerhalb eines einzelnen Kerns über statische Dispatch. Der Interpreter leitet lediglich SQL-Text und Parameter an den Host weiter; Funktionsaufrufe und Typumwandlungen in Ausdrücken werden ebenfalls über den Host ausgeführt, sodass diese Ebene weder Verzeichnis noch Typ-I/O benötigt.

`LoweredRoutine` ist ein eingefrorener Einstiegspunkt, der die Kompilierungsausgabe auf `anydb_sql_vm` herunterreduziert: Er speichert den Routinennamen und den Einstiegspunkt der geteilten virtuellen Maschine; `run` wird auf dem aufrufenden Kern mit PostgreSQL-Auswertungsssemantik ausgeführt. Die Kompilierungsdarstellung kann weiterentwickelt werden, während sich die Aufrufer ausschließlich auf diese eine Signatur stützen.

Die Savepoint-Tiefe von `EXCEPTION` wird über `PlSqlHost::savepoint_depth` offengelegt; ist die Tiefe größer als null, verzögert `TableStore` das optimistische `kv_flush`, um zu verhindern, dass bereits persistierte Schlüssel lokal nicht mehr entfernt werden können.

Der Funktions-Cache wird nach OID oder Quelltext-Hash indiziert und verwaltet die LRU-Liste über eine intrusive verkettete Liste; Suche, Beförderung und Verdrängung erfolgen jeweils in `O(1)`.
