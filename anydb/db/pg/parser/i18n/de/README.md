# anydb_parser

SQL-Frontend für PostgreSQL 19: Ein-Durchlauf-DFA-Lexer, flache `AstArena` und rekursiver Absteiger-Parser.

Deckt Abfragen, DML, DDL, Berechtigungen, Transaktionen, Diagnoseanweisungen, Multi-Organisation-Erweiterungen und logische Replikationsbefehle ab, mit erweiterten Ganzzahltypen von `i8`..`u128` sowie `$n`- und `:name`-Parametern.

Bezeichner und Literale werden direkt aus dem Quelltext entliehen; Schlüsselwörter werden über eine zur Kompilierzeit erstellte `phf`-Tabelle klassifiziert. Anweisungs-, Ausdrucks- und Klauselknoten befinden sich in einem zusammenhängenden Knotenpool, der über `StmtId`, `ExprAstId` und `NodeList` adressiert wird; kein einzelner Knoten allokiert ein `Box` oder eine verschachtelte `Vec`.

## Verwendung

Eine Abfrage parsen und CTEs sowie Mengenoperationen untersuchen:

```rust
use anydb_parser::{Node, SetExpr, parse};

fn main() -> anydb_parser::Result<()> {
  // Eine rekursive CTE parsen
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

DML parsen und die Konfliktbehandlung sowie `RETURNING` untersuchen:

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

`parse_expression` verwenden, wenn nur Ausdrücke geparst werden sollen:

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

## Abdeckung der Anweisungen

Abfragen und Datenmanipulation:

- `SELECT`: `WITH [RECURSIVE]`, Mengenoperationen, Gruppierungsmengen, Fenster, `ORDER BY`/`LIMIT`/`FETCH`, Zeilensperren, `FROM`-Funktionen, `WITH ORDINALITY` und `ROWS FROM`.
- Vektoroperatoren `<->`, `<=>`, `<#>`, `<+>` werden mit generischer Operatorpräzedenz geparst und können in Zielspalten, `WHERE` sowie `ORDER BY` vorkommen.
- `INSERT`: mehrzeilige `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- PG 19 `DO SELECT`-Syntaxprüfung: Ein fehlendes `RETURNING`, ein fehlendes Arbitrierungsziel oder ein Alias-Konflikt in `RETURNING WITH` liefern zur Parsezeit `42601`; wenn nur eine Seite umgeschrieben wird, löst ein expliziter Alias, der auf der anderen Seite mit dem Standard-`old`/`new` kollidiert, ebenfalls einen Fehler aus.
- `UPDATE`: `SET`-Zuweisung, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, JOIN-Quelle, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/Pfad/`PROGRAM`, Abfragequelle und alle Optionsvarianten.

DDL- und Berechtigungsanweisungen:

- `CREATE/ALTER/DROP ORG`, `USE ORG` und Sitzungsparameter wie `org` über `SET`/`SHOW`/`RESET`.
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- Spalteneinschränkungen, Tabelleneinschränkungen, primäre/fremde Schlüssel, `CHECK`, `DEFAULT`, `GENERATED ... AS (...)` mit `STORED`/`VIRTUAL`, `UNIQUE NULLS [NOT] DISTINCT` und Identitätsspalten.
- `INDEX` mit `UNIQUE`, `CONCURRENTLY`, `INCLUDE`, Teilindizes und Zugriffsmethoden, einschließlich der Operatorklassen `vector_l2_ops`, `vector_cosine_ops` und `vector_ip_ops` für `hnsw`/`ivfflat`.
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (Spaltenliste und `WHERE`), `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: Verbindungszeichenkette, Publikationsliste, `REFRESH`, `ENABLE`/`DISABLE` und Optionen.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- Zeilenbasierte Sicherheit: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

Steuerungs- und Diagnoseanweisungen:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- `EXPLAIN` mit `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` und `FORMAT`-Optionen sowie `DO $$ ... $$`.
- Dienstbefehle: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

PostgreSQL-Anweisungen, die nicht einzeln modelliert sind (z. B. `REINDEX`), behalten ihre Schlüsselwörter und ihren Geltungsbereich als `Stmt::Generic` bei, nachdem sie die Klammernabgleich-Validierung bestanden haben; ungültige Anweisungen, die mit einem unbekannten Wort oder einer Zahl beginnen, werden als Fehler abgelehnt.

Das walsender-Textreplikationsprotokoll wird über einen dedizierten Einstiegspunkt geparst, der den SQL-Lexer umgeht und `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` sowie `START_REPLICATION` abdeckt.

## Schnittstellen

### Einstiegspunkte

- `parse`: Parst mehrere durch `;` getrennte Anweisungen und gibt ein `Parsed` (eine `AstArena` plus eine Liste von übergeordneten `StmtId`s) zurück.
- `parse_with`: Parst mehrere Anweisungen gemäß `ParseOpt`; die Rekursionstiefenbegrenzung kann gesenkt werden.
- `parse_expression`: Parst einen einzelnen Ausdruck und gibt die Arena sowie eine `ExprAstId` zurück.
- `parse_expression_with`: Parst einen einzelnen Ausdruck gemäß `ParseOpt`.
- `parse_replication_cmd`: Parst einen walsender-Replikationsbefehl und gibt einen `ReplicationCmd` zurück.
- `Lexer`: Gibt `Token`s nacheinander aus.
- `lookup`: Fragt die Schlüsselworttabelle zur Kompilierzeit ab.

### Knotenpools

- `AstArena`: Ein einzelner Knotenpool und ein Subknoten-Verknüpfungspool; `push`, `push_expr`, `push_stmt`, `push_list`.
- `StmtId`, `ExprAstId`, `NodeId`: `u32`-Index-Handles; `Span` zeichnet einen Byte-Bereich auf.
- `NodeList`: Ein zusammenhängender Subknoten-Bereich; `list_slice` und `list_iter` erfordern keine Speicherzuweisung.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseOrg`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` und `Generic`.

### Ausdrücke

- `Expr`: Spaltenreferenzen, Literale, Parameter, unäre/binäre Operationen, `IS`-Familien-Prädikate, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, Casts, Indizes, Feldauswahl, Funktionsaufrufe, `CASE`, Arrays, Zeilenkonstruktoren, Unterabfragen, `EXISTS`, `COLLATE`, `AT TIME ZONE` und `DEFAULT`.
- `TypeName`: Qualifizierte Namen, Typmodifikatoren, Array-Dimensionen und der geparste `SqlType`.

### Diagnosen

- `Error`: Kategorie, Nachricht, Zeile, Spalte und Byte-Offset; `sqlstate` gibt `42601`, `54001` oder `22025` zurück; `to_pg_diag` enthält die Online-Position.
- Wenn die Verschachtelungstiefe `ParseOpt::max_depth` (Standard 192; ein Wert von Null stellt den Standard wieder her) überschreitet, wird `stack depth limit exceeded` zurückgegeben.

## Regressions-Gate

Integrations-Tests laden alle Tier-1-Suites aus `tool/pg_manifest.json` und analysieren jede Anweisung in `pg/src/test/regress/sql` einzeln.

Nur negative Beispiele, die in `expected` als Fehler markiert sind, sowie Fixture-Fragmente, die niemals an den Server gesendet werden—wie psql-Variablenerweiterungen (`:name`) und `\p`/`\r`-Befehle zum Abfragepuffer—werden übersprungen; alle übrigen Tier-1-Anweisungen müssen fehlerfrei geparst werden.
