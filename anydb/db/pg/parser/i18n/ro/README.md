# anydb_parser

Interfață SQL pentru PostgreSQL 19: lexicograf DFA într-o singură trecere, `AstArena` plat și parser recursiv-descendent.

Cuprinde interogări, DML, DDL, privilegii, tranzacții, instrucțiuni de diagnostic, extensii multi-organizaționale și comenzi de replicare logică, cu tipuri întregi extinse de la `i8`..`u128` și parametri `$n` / `:name`.

Identificatorii și literalele sunt împrumutate direct din sursă; cuvintele cheie sunt clasificate printr-o tabelă `phf` la compilare. Nodurile de instrucțiuni, expresii și clauze se află într-un grup contiguu de noduri, adresat prin `StmtId`, `ExprAstId` și `NodeList`; niciun nod individual nu alocă un `Box` sau un `Vec` imbricat.

## Utilizare

Analizați o interogare și inspectați CTE-urile și operațiile pe seturi:

```rust
use anydb_parser::{Node, SetExpr, parse};

fn main() -> anydb_parser::Result<()> {
  // Analizați un CTE recursiv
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

Analizați DML și inspectați gestionarea conflictelor și `RETURNING`:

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

Folosiți `parse_expression` când analizați doar expresii:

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

Interogări și manipulare de date:

- `SELECT`: `WITH [RECURSIVE]`, operații pe seturi, seturi de grupare, ferestre, `ORDER BY`/`LIMIT`/`FETCH`, blocarea rândurilor, funcții `FROM`, `WITH ORDINALITY` și `ROWS FROM`.
- Operatorii vectoriali `<->`, `<=>`, `<#>`, `<+>` sunt analizați conform precedenței generice a operatorilor și pot apărea în coloanele țintă, `WHERE` și `ORDER BY`.
- `INSERT`: `VALUES` multi-rând, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- Restricții de sintaxă pentru `DO SELECT` în PG 19: un `RETURNING` lipsă, o țintă de arbitraj lipsă sau o coliziune de alias la `RETURNING WITH` returnează toate `42601` la momentul analizării; când doar o parte este rescrisă, un alias explicit care intră în coliziune cu valoarea implicită `old`/`new` de pe cealaltă parte declanșează de asemenea o eroare.
- `UPDATE`: atribuire cu `SET`, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, sursa de alipire, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/cale/`PROGRAM`, sursa de interogare și toate formele de opțiuni.

DDL și privilegii:

- `CREATE/ALTER/DROP ORG`, `USE ORG` și parametrii de sesiune, precum `org`, prin intermediul `SET`/`SHOW`/`RESET`.
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- Constrângeri de coloană, constrângeri de tabel, chei primare/străine, `CHECK`, `DEFAULT`, `GENERATED ... AS (...)` cu `STORED`/`VIRTUAL`, `UNIQUE NULLS [NOT] DISTINCT` și coloane de identitate.
- `INDEX` cu `UNIQUE`, `CONCURRENTLY`, `INCLUDE`, indecși parțiali și metode de acces, inclusiv clasele de operatori `vector_l2_ops`, `vector_cosine_ops` și `vector_ip_ops` pentru `hnsw`/`ivfflat`.
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (listă de coloane și `WHERE`), `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: șirul de conexiune, lista de publicații, `REFRESH`, `ENABLE`/`DISABLE` și opțiuni.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- Securitate la nivel de rând: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

Control și diagnostic:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- `EXPLAIN` cu opțiunile `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` și `FORMAT`, precum și `DO $$ ... $$`.
- Instrucțiuni de utilitar: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

Enunțurile PostgreSQL care nu sunt modelate individual (de ex. `REINDEX`) își păstrează cuvintele-cheie și domeniul ca `Stmt::Generic` după validarea potrivirii parantezelor; enunțurile invalide care încep cu un cuvânt necunoscut sau un număr sunt respinse ca erori.

Protocolul de replicare textuală walsender este analizat printr-un punct de intrare dedicat care ocolește analizatorul lexical SQL, acoperind `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` și `START_REPLICATION`.

## Interfețe

### Puncte de intrare

- `parse`: Analizează mai multe enunțuri separate prin `;` și returnează un `Parsed` (un `AstArena` plus o listă de `StmtId`-uri de nivel superior).
- `parse_with`: Analizează mai multe enunțuri conform `ParseOpt`; limita de adâncime a recursivității poate fi redusă.
- `parse_expression`: Analizează o singură expresie și returnează arena și un `ExprAstId`.
- `parse_expression_with`: Analizează o singură expresie conform `ParseOpt`.
- `parse_replication_cmd`: Analizează o comandă de replicare walsender și returnează un `ReplicationCmd`.
- `Lexer`: Emite `Token`-uri câte unul pe rând.
- `lookup`: Interoghează tabela de cuvinte-cheie definită la compilare.

### Pools de noduri

- `AstArena`: Un singur pool de noduri și un pool de legături ale sub-nodurilor; `push`, `push_expr`, `push_stmt`, `push_list`.
- `StmtId`, `ExprAstId`, `NodeId`: manege de index de tip `u32`; `Span` înregistrează un interval de octeți.
- `NodeList`: Un interval contiguu de sub-noduri; `list_slice` și `list_iter` nu necesită alocare.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseOrg`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` și `Generic`.

### Expresii

- `Expr`: referințe la coloane, literaluri, parametri, operații unar/binar, predicat din familia `IS`, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, casturi, subindici, selecție de câmpuri, apeluri de funcții, `CASE`, matrice, constructori de rând, subinterogări, `EXISTS`, `COLLATE`, `AT TIME ZONE` și `DEFAULT`.
- `TypeName`: nume calificate, modificatori de tip, dimensiuni ale matricei și `SqlType` analizat.

### Diagnosticare

- `Error`: categorie, mesaj, linie, coloană și deplasare de octeți; `sqlstate` returnează `42601`, `54001` sau `22025`; `to_pg_diag` include poziția în șir.
- Dacă adâncimea de imbricare depășește `ParseOpt::max_depth` (valoare implicită 192; o valoare zero restaură valoarea implicită), se returnează `stack depth limit exceeded`.

## Poartă de regresie

Testele de integrare încarcă toate suiturile din Tier-1 din `tool/pg_manifest.json` și parsează individual fiecare instrucțiune din `pg/src/test/regress/sql`.

Se omit doar exemplele negative marcate ca erori în `expected` și fragmentele de fixture care nu sunt niciodată trimise către server—cum ar fi extensiile de variabile psql (`:name`) și comenzile de buffer de interogare `\p`/`\r`; toate celelalte instrucțiuni Tier-1 trebuie parsezate cu zero eșecuri.
