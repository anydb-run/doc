# anydb_parser

PostgreSQL-19-SQL-Frontend: Einmal-Scan-DFA-Lexer, flache `AstArena` und rekursiver Abstiegsparser.

Abdeckt Abfragen, DML, DDL, Berechtigungen, Transaktionen, Diagnoseanweisungen, Multi-Tenant-Erweiterungen und logische Replikationsbefehle; stellt erweiterte Ganzzahltypen `i8`..`u128` sowie die Parameter `$n` und `:name` bereit.

Identifizierer und Literale werden direkt aus dem Quellcode entlehnt, Schlüsselwörter werden über eine kompilierte `phf`-Tabelle klassifiziert; Anweisungs-, Ausdrucks- und Klauselknoten werden in einem zusammenhängenden Knotenpool abgelegt und über `StmtId`, `ExprAstId` sowie `NodeList` adressiert – ein einzelner Knoten erzeugt weder `Box` noch verschachtelte `Vec`.

## Verwendung

Abfrage parsen und CTE sowie Mengenoperationen prüfen:

```rust
use anydb_parser::{Node, SetExpr, parse};

fn main() -> anydb_parser::Result<()> {
  // Rekursives CTE parsen
  let parsed = parse(
    "WITH RECURSIVE t(n) AS \
     (SELECT 1 UNION ALL SELECT n + 1 FROM t WHERE n < 5) \
     SELECT * FROM t",
  )?;
  let stmt = parsed.stmt(parsed.stmt_li[0]).as_select().unwrap();
  assert!(stmt.with.as_ref().unwrap().recursive);

  let Node::SetExpr(SetExpr::SetOp { all, .. }) = parsed.arena.node(stmt.body) else {
    unreachable!();
  };
  assert!(all);
  Ok(())
}
```

DML parsen und Konfliktbehandlung sowie `RETURNING` prüfen:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // Mehrzeilige VALUES, ON CONFLICT und RETURNING
  let parsed = parse(
    "INSERT INTO t (a, b) VALUES (1, 2), (3, 4) \
     ON CONFLICT (a) DO UPDATE SET b = excluded.b RETURNING *",
  )?;
  let Stmt::Insert(insert) = parsed.stmt(parsed.stmt_li[0]) else {
    unreachable!();
  };
  assert!(insert.on_conflict.is_some());
  assert!(!parsed.arena.list_slice(insert.returning_li).is_empty());
  Ok(())
}
```

Nur zum Parsen von Ausdrücken: `parse_expression` verwenden:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // Erweiterte Typen und benannte Parameter
  let (arena, id) = parse_expression("a::u64 + :delta")?;
  let Expr::Binary { op, .. } = arena.expr(id) else {
    unreachable!();
  };
  assert_eq!(op.as_str(), "+");
  Ok(())
}
```

## Abgedeckte Anweisungen

Abfragen und Datenmanipulation:

- `SELECT`: `WITH [RECURSIVE]`, Mengenoperationen, Gruppierungsmengen, Fenster, `ORDER BY`/`LIMIT`/`FETCH`, Zeilensperren, `FROM`-Funktionen, `WITH ORDINALITY` und `ROWS FROM`.
- Vektoroperatoren `<->`, `<=>`, `<#>` und `<+>` werden nach der Priorität allgemeiner Operatoren geparst und können in Zielspalten, `WHERE` und `ORDER BY` verwendet werden.
- `INSERT`: mehrzeilige `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- PG-19-`DO SELECT`-Syntaxprüfung: Fehlendes `RETURNING`, fehlendes Schiedsziel oder ein Alias-Konflikt bei `RETURNING WITH` werden bereits während des Parsens als `42601` gemeldet; wird nur eine Seite umgeschrieben, führt ein expliziter Alias, der mit dem Standard-`old`/`new` der Gegenseite kollidiert, ebenfalls zu einem Fehler.
- `UPDATE`: `SET`-Zuweisungen, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, Quellverknüpfung, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/Pfad/`PROGRAM`, Abfragequelle und alle Optionsformen.

DDL und Berechtigungen:

- `CREATE/ALTER/DROP TENANT`, `USE TENANT` sowie `tenant` und andere Sitzungsparameter über `SET`/`SHOW`/`RESET`.
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- Spalteneinschränkungen, Tabelleneinschränkungen, Primär- und Fremdschlüssel, `CHECK`, `DEFAULT`, `STORED`/`VIRTUAL` bei `GENERATED ... AS (...)`, `UNIQUE NULLS [NOT] DISTINCT`, Identitätsspalten.
- `UNIQUE`, `CONCURRENTLY`, `INCLUDE` bei `INDEX`, partielle Indizes und Zugriffsmethoden, einschließlich der Operatorklassen `vector_l2_ops`, `vector_cosine_ops`, `vector_ip_ops` für `hnsw`/`ivfflat`.
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (Spaltenliste und `WHERE`), `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: Verbindungszeichenkette, Publikationsliste, `REFRESH`, `ENABLE`/`DISABLE` und Optionen.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- Zeilensicherheit: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

Steuerung und Diagnose:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` und `FORMAT`-Optionen bei `EXPLAIN` sowie `DO $$ ... $$`.
- Strukturierungstool-Anweisungen: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

PostgreSQL-Anweisungen, die nicht einzeln modelliert wurden (z. B. `REINDEX`), behalten nach bestandener Klammernpaarungsprüfung das Schlüsselwort und den Bereich als `Stmt::Generic` bei; ungültige Anweisungen, die mit unbekannten Wörtern oder Ziffern beginnen, lösen unmittelbar einen Fehler aus.

Das Textprotokoll für die walsender-Replikation wird über einen eigenständigen Einstiegspunkt geparst, ohne den SQL-Lexer zu durchlaufen, und umfasst `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` sowie `START_REPLICATION`.

## Schnittstellen

### Einstiegspunkte

- `parse`: Parst mehrere durch `;` getrennte Anweisungen und gibt `Parsed` zurück (`AstArena` und eine Liste von `StmtId` auf oberster Ebene).
- `parse_with`: Parst mehrere Anweisungen gemäß `ParseOpt`; die Obergrenze der Rekursionstiefe kann verkleinert werden.
- `parse_expression`: Parst einen einzelnen Ausdruck und gibt die Arena sowie eine `ExprAstId` zurück.
- `parse_expression_with`: Parst einen einzelnen Ausdruck gemäß `ParseOpt`.
- `parse_replication_cmd`: Parst einen walsender-Replikationsbefehl und gibt einen `ReplicationCmd` zurück.
- `Lexer`: Liefert `Token` nacheinander aus.
- `lookup`: Fragt die zur Kompilierzeit angelegte Schlüsselworttabelle ab.

### Knotenpools

- `AstArena`: Ein einziger Knotenpool sowie ein Pool für Unterknoten-Verknüpfungen; `push`, `push_expr`, `push_stmt`, `push_list`.
- `StmtId`, `ExprAstId`, `NodeId`: `u32`-Indizes als Handles; `Span` zeichnet den Bytebereich auf.
- `NodeList`: Ein zusammenhängender Bereich von Unterknoten; `list_slice` und `list_iter` erfordern keine Speicherallozierung.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseTenant`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` und `Generic`.

### Ausdrücke

- `Expr`: Spaltenreferenzen, Literale, Parameter, ein-/zweistellige Operationen, `IS`-Prädikate, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, Typumwandlungen, Indizierung, Feldzugriffe, Funktionsaufrufe, `CASE`, Arrays, Zeilenkonstrukte, Unterabfragen, `EXISTS`, `COLLATE`, `AT TIME ZONE`, `DEFAULT`.
- `TypeName`: Qualifizierter Name, Typmodifikatoren, Array-Dimensionen sowie der geparste `SqlType`.

### Diagnosen

- `Error`: Kategorie, Nachricht, Zeile, Spalte und Byte-Offset; `sqlstate` liefert `42601`, `54001` oder `22025` zurück, `to_pg_diag` fügt die Quellcode-Position hinzu.
- Wird die Verschachtelungstiefe von `ParseOpt::max_depth` überschritten (Standardwert 192, Null stellt den Standard wieder her), wird `stack depth limit exceeded` zurückgegeben.

## Regressionssicherung

Die Integrationstests lesen alle Tier-1-Suites aus `tool/pg_manifest.json` und parsen die Anweisungen in `pg/src/test/regress/sql` einzeln.

Nur Negativbeispiele, deren `expected`-Markierung einen Fehler anzeigt, sowie psql-Variablenerweiterungen (`:name`) und Testhilfen wie `\p`/`\r`-Abfragepuffer, die nicht an den Server gesendet werden, werden übersprungen; alle übrigen Tier-1-Anweisungen sind ohne Parsingfehler zu verarbeiten.
