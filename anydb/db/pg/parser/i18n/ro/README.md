# anydb_parser

Interfață SQL pentru PostgreSQL 19: lexicograf DFA pentru o singură parcurgere, `AstArena` plat și parser recursiv-descendent.

Acoperă interogări, DML, DDL, permisiuni, tranzacții, instrucțiuni de diagnostic, extensii multi-tenant și comenzi de replicare logică, oferind tipuri întregi extinse `i8`..`u128` și parametri `$n` și `:name`.

Identificatorii și literele sunt preluate direct din codul sursă, iar cuvintele cheie sunt clasificate printr-o tabelă `phf` la compilare; nodurile de instrucțiuni, expresii și clauze sunt stocate într-o piscină continuă de noduri, adresate prin `StmtId`, `ExprAstId` și `NodeList`, fără ca un singur nod să genereze `Box` sau `Vec` imbricate.

## Utilizare

Analizează interogarea și verifică CTE-urile și operațiile pe mulțimi:

```rust
use anydb_parser::{Node, SetExpr, parse};

fn main() -> anydb_parser::Result<()> {
  // Analizează CTE-uri recursive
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

Analizează DML și verifică gestionarea conflictelor și `RETURNING`:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // VALUES pe mai multe rânduri, ON CONFLICT și RETURNING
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

Când se analizează doar expresii, se folosește `parse_expression`:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // Tipuri extinse și parametri numiți
  let (arena, id) = parse_expression("a::u64 + :delta")?;
  let Expr::Binary { op, .. } = arena.expr(id) else {
    unreachable!();
  };
  assert_eq!(op.as_str(), "+");
  Ok(())
}
```

## Acoperirea instrucțiunilor

Interogări și operații asupra datelor:

- `SELECT`: `WITH [RECURSIVE]`, operații pe mulțimi, seturi de grupare, ferestre, `ORDER BY`/`LIMIT`/`FETCH`, blocarea rândurilor, funcții în `FROM`, `WITH ORDINALITY` și `ROWS FROM`.
- Operatorii vectoriali `<->`, `<=>`, `<#>` și `<+>` sunt analizați conform priorității operatorilor generali și pot fi utilizați în coloanele țintă, `WHERE` și `ORDER BY`.
- `INSERT`: `VALUES` pe mai multe rânduri, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- Verificarea sintaxei `DO SELECT` din PG 19: lipsa lui `RETURNING`, lipsa unei ținte de arbitraj sau un conflict de aliasuri în `RETURNING WITH` returnează `42601` în timpul analizei; la rescrierea unei singure părți, un alias explicit care se suprapune cu `old`/`new` implicit al celeilalte
- `UPDATE`: `SET` pentru atribuire, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, sursa de conectare, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/cale/`PROGRAM`, sursa de interogare și toate formele de opțiuni.

DDL și permisiuni:

- `CREATE/ALTER/DROP TENANT`, `USE TENANT`, precum și parametrii de sesiune precum `tenant` din `SET`/`SHOW`/`RESET`.
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- Constrângeri de coloană, constrângeri de tabel, chei primare și externe, `CHECK`, `DEFAULT`, `STORED`/`VIRTUAL` în `GENERATED ... AS (...)`, `UNIQUE NULLS [NOT] DISTINCT`, coloane de identificare.
- `UNIQUE`, `CONCURRENTLY`, `INCLUDE` pentru `INDEX`, indici parțiali și metode de acces, inclusiv clasele de operatori `vector_l2_ops`, `vector_cosine_ops`, `vector_ip_ops` pentru `hnsw`/`ivfflat`.
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (listă de coloane și `WHERE`), `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: șirul de conectare, lista de publicații, `REFRESH`, `ENABLE`/`DISABLE` și opțiuni.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- Securitate la nivel de rând: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

Control și diagnosticare:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- Opțiunile `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` și `FORMAT` pentru `EXPLAIN`, precum și `DO $$ ... $$`.
- Instrucțiuni de instrumente structurale: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

Instrucțiunile PostgreSQL care nu sunt modelate individual (cum ar fi `REINDEX`) păstrează cuvântul cheie și intervalul ca `Stmt::Generic` după ce trec verificarea potrivirii parantezelor; instrucțiunile invalide care încep cu un cuvânt necunoscut sau cu o cifră generează direct o eroare.

Protocolul de replicare text walsender este analizat de un punct de intrare independent, fără a trece prin analizorul lexical SQL, acoperind `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` și `START_REPLICATION`.

## Interfață

### Puncte de intrare

- `parse`: analizează mai multe instrucțiuni separate prin `;` și returnează `Parsed` (`AstArena` și o listă de `StmtId` de nivel superior).
- `parse_with`: analizează mai multe instrucțiuni conform `ParseOpt` și permite ajustarea limitei superioare a adâncimii recursive.
- `parse_expression`: analizează o singură expresie și returnează arena și `ExprAstId`.
- `parse_expression_with`: analizează o singură expresie conform `ParseOpt`.
- `parse_replication_cmd`: analizează o comandă de replicare walsender și returnează `ReplicationCmd`.
- `Lexer`: produce token-uri unul câte unul sub formă de `Token`.
- `lookup`: interoghează tabelul de cuvinte cheie la compilare.

### Pool de noduri

- `AstArena`: un singur pool de noduri și un pool de legături între nodurile copil; `push`, `push_expr`, `push_stmt`, `push_list`.
- `StmtId`, `ExprAstId`, `NodeId`: handle-uri de indexare de tip `u32`; `Span` înregistrează un interval de octeți.
- `NodeList`: un interval continuu de noduri copil; `list_slice` și `list_iter` nu necesită alocare.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseTenant`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` și `Generic`.

### Expresii

- `Expr`: referințe la coloane, literale, parametri, operații unare/binare, predicate din seria `IS`, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, conversii forțate, indici, selecții de câmpuri, apeluri de funcții, `CASE`, tablouri, construcții de rânduri, subinterogări, `EXISTS`, `COLLATE`, `AT TIME ZONE`, `DEFAULT`.
- `TypeName`: nume calificate, modificatori de tip, dimensiuni ale tablourilor și `SqlType` analizat.

### Diagnosticare

- `Error`: categorie, mesaj, rând, coloană și decalaj în octeți; `sqlstate` returnează `42601`, `54001` sau `22025`, iar `to_pg_diag` include poziția în sursă.
- Dacă adâncimea imbricării depășește `ParseOpt::max_depth` (implicit 192; valoarea zero readuce valoarea implicită), se returnează `stack depth limit exceeded`.

## Control al regresiei

Testele de integrare citesc toate suitele Tier-1 din `tool/pg_manifest.json` și analizează pe rând instrucțiunile din `pg/src/test/regress/sql`.

Se omit doar cazurile negative marcate cu `expected` ca fiind erori, precum și fragmentele de test care nu sunt trimise către server, cum ar fi extinderea variabilelor psql (`:name`) și bufferele de interogare `\p`/`\r`; toate celelalte instrucțiuni Tier-1 sunt analizate fără nicio eroare.
