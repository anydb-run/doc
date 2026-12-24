# anydb_parser

PostgreSQL-19-SQL-Frontend: ein einläufiger DFA-Lexer, eine flache `AstArena` sowie ein rekursiver Abstiegsparser.

Abdeckt Abfragen, DML, DDL, Berechtigungen, Transaktionen, Diagnoseanweisungen, Multi-Organisationserweiterungen und Befehle für die logische Replikation; unterstützt erweiterte Ganzzahltypen von `i8` bis `u128` sowie `$n`- und `:name`-Parameter.

Bezeichner und Literale werden direkt aus dem Quellcode geliehen; Schlüsselwörter werden über eine zur Kompilierzeit erstellte `phf`-Tabelle klassifiziert. Knoten für Anweisungen, Ausdrücke und Klauseln sind in einem zusammenhängenden Knotenpool abgelegt und werden über `StmtId`, `ExprAstId` und `NodeList` adressiert; für einzelne Knoten werden weder `Box` noch verschachtelte `Vec` allokiert.

## Verwendung

Abfragen parsen und CTEs sowie Mengenoperationen prüfen:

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

DML parsen und Konfliktbehandlung sowie `RETURNING` prüfen:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // mehrzeilige VALUES, ON CONFLICT und RETURNING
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

`parse_expression` nur zum Parsen einzelner Ausdrücke verwenden:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // erweiterte Typen und benannte Parameter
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

- `SELECT`: `WITH [RECURSIVE]`, Mengenoperationen, Gruppierungssätze, Fenster, `ORDER BY`/`LIMIT`/`FETCH`, Zeilensperren, `FROM`-Funktionen, `WITH ORDINALITY` sowie `ROWS FROM`.
- Vektoroperatoren `<->`, `<=>`, `<#>` und `<+>` werden gemäß der Priorität allgemeiner Operatoren geparst und können in der Auswahlliste, in `WHERE` sowie in `ORDER BY` vorkommen.
- `INSERT`: mehrzeilige `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- PG-19-`DO SELECT`-Syntax-Gating: Fehlendes `RETURNING`, fehlendes Schiedsziel oder ein Namenskonflikt bei `RETURNING WITH` führen während des Parsens zu `42601`; wenn nur eine Seite überschrieben wird, löst auch ein expliziter Alias, der mit dem Standard-`old`/`new` der anderen Seite kollidiert, einen Fehler aus.
- `UPDATE`: `SET`-Zuweisung, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, JOIN-Quelle, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/Pfade/`PROGRAM`, Abfrage-Datenquellen sowie alle Optionssyntaxen.

DDL- und Berechtigungsanweisungen:

- `CREATE/ALTER/DROP ORG`, `USE ORG` sowie über `SET`/`SHOW`/`RESET` gesetzte Sitzungsparameter (z. B. `org`).
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- Spalten- und Tabelleneinschränkungen, Primär- und Fremdschlüssel, `CHECK`, `DEFAULT`, `GENERATED ... AS (...)` mit `STORED`/`VIRTUAL`, `UNIQUE NULLS [NOT] DISTINCT` sowie Identitätsspalten.
- `INDEX` mit `UNIQUE`, `CONCURRENTLY` und `INCLUDE`, partielle Indizes sowie Zugriffsmethoden (einschließlich der Operatorklassen `vector_l2_ops`, `vector_cosine_ops` und `vector_ip_ops` für `hnsw`/`ivfflat`).
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (Spaltenliste und `WHERE`), `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: Verbindungszeichenkette, Publikationsliste, `REFRESH`, `ENABLE`/`DISABLE` sowie Optionen.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- Zeilenbasierte Sicherheit: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

Steuerungs- und Diagnoseanweisungen:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- `EXPLAIN` mit den Optionen `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` und `FORMAT` sowie `DO $$ ... $$`.
- Praktische Anweisungen: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

PostgreSQL-Anweisungen, die nicht separat modelliert wurden (z. B. `REINDEX`), werden nach dem Klammerzuordnungscheck mit ihrem Schlüsselwort und Gültigkeitsbereich als `Stmt::Generic` beibehalten; ungültige Anweisungen, die mit unbekannten Wörtern oder Zahlen beginnen, werden als Fehler abgelehnt.

Das walsender-Textreplikationsprotokoll wird über einen dedizierten Einstiegspunkt geparst, der den SQL-Lexer umgeht und `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` sowie `START_REPLICATION` abdeckt.

## Schnittstellen

### Einstiegspunkte

- `parse`: Parst mehrere durch `;` getrennte Anweisungen und gibt ein `Parsed` zurück (enthält eine `AstArena` sowie eine Liste oberster `StmtId`-Elemente).
- `parse_with`: Parst mehrere Anweisungen gemäß `ParseOpt`; kann die Rekursionstiefenbeschränkung senken.
- `parse_expression`: Parst einen einzelnen Ausdruck und gibt eine Arena sowie eine `ExprAstId` zurück.
- `parse_expression_with`: Parst einen einzelnen Ausdruck gemäß `ParseOpt`.
- `parse_replication_cmd`: Parst einen walsender-Replikationsbefehl und gibt einen `ReplicationCmd` zurück.
- `Lexer`: Gibt `Token` einzeln aus.
- `lookup`: Fragt die Schlüsselworttabelle zur Kompilierzeit ab.

### Knotenpools

- `AstArena`: Ein einziger Knotenpool und ein Unterknoten-Verknüpfungspool; stellt die Methoden `push`, `push_expr`, `push_stmt`, `push_list` bereit.
- `StmtId`, `ExprAstId`, `NodeId`: `u32`-Index-Handles; `Span` erfasst den Bytebereich.
- `NodeList`: Zusammenhängender Bereich von Unterknoten; `list_slice` und `list_iter` erfordern keine Speicherzuweisung.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseOrg`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` und `Generic`.

### Ausdrücke

- `Expr`: Spaltenreferenzen, Literale, Parameter, unäre/binäre Operationen, Prädikate der `IS`-Familie, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, Typumwandlungen, Indexzugriffe, Feldauswahl, Funktionsaufrufe, `CASE`, Arrays, Zeilenkonstruktoren, Unterabfragen, `EXISTS`, `COLLATE`, `AT TIME ZONE` und `DEFAULT`.
- `TypeName`: qualifizierte Namen, Typmodifikatoren, Array-Dimensionen sowie der geparste `SqlType`.

### Diagnosen

- `Error`: Kategorie, Nachricht, Zeilennummer, Spaltennummer und Byte-Offset; `sqlstate` liefert `42601`, `54001` oder `22025`; `to_pg_diag` enthält Positionsinformationen.
- Übersteigt die Verschachtelungstiefe `ParseOpt::max_depth` (Standardwert 192; der Wert null stellt den Standardwert wieder her), wird `stack depth limit exceeded` zurückgegeben.

## Regressions-Gating

Der Integrationstest lädt aus `tool/pg_manifest.json` alle Test-Suites der ersten Ebene und parst dabei jede Anweisung in `pg/src/test/regress/sql` einzeln.

Übersprungen werden ausschließlich negative Beispiele, die in `expected` als Fehler markiert sind, sowie Fixture-Fragmente, die niemals an den Server gesendet werden (etwa psql-Variablenerweiterungen (`:name`) und die Query-Puffer-Befehle `\p`/`\r`); alle übrigen Anweisungen der ersten Ebene müssen erfolgreich geparst werden, null Fehlschläge.
