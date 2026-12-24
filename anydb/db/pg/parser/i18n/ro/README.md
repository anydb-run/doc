# anydb_parser

Interfață SQL pentru PostgreSQL 19: lexicograf DFA într-o singură trecere, `AstArena` plat și analizator recursiv-descendent.

Acoperă interogări, DML, DDL, permisiuni, tranzacții, instrucțiuni de diagnostic, extensii multi-organizaționale și comenzi de replicare logică; suportă tipuri de întregi extinse de la `i8` la `u128` și parametrii `$n` / `:name`.

Identificatorii și literele sunt împrumutate direct din codul sursă; cuvintele cheie sunt clasificate printr-o tabelă `phf` la compilare. Nodurile de instrucțiuni, expresii și clauze rezidă într-un singur șir continuu de noduri, adresate prin `StmtId`, `ExprAstId` și `NodeList`; niciun nod individual nu alocă `Box` sau `Vec` imbricate.

## Utilizare

Analizează interogări și verifică CTE-urile și operațiile pe seturi:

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

Folosiți `parse_expression` doar pentru a analiza expresii:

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

- `SELECT`: `WITH [RECURSIVE]`, operații pe seturi, grupări cu seturi, ferestre, `ORDER BY`/`LIMIT`/`FETCH`, blocare de rânduri, funcții în `FROM`, `WITH ORDINALITY` și `ROWS FROM`.
- Operatorii vectoriali `<->`, `<=>`, `<#>`, `<+>` sunt analizați conform priorității operatorilor generali și pot apărea în lista de rezultate, `WHERE` și `ORDER BY`.
- `INSERT`: `VALUES` multi-rând, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- Poarta sintactică `DO SELECT` din PG 19: absența lui `RETURNING`, absența unei ținte de arbitraj sau un conflict de aliasuri în `RETURNING WITH` vor returna `42601` în faza de analiză; atunci când se suprascrie doar o parte, aliasurile explicite care intră în conflict cu valorile implicite `old`/`new` ale celeilalte părți vor declanșa, de asemenea, o eroare.
- `UPDATE`: atribuire cu `SET`, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, sursa de alipire, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/căi/`PROGRAM`, surse de date din interogări și toate formele de opțiuni.

DDL și privilegii:

- `CREATE/ALTER/DROP ORG`, `USE ORG` și parametrii de sesiune setați prin `SET`/`SHOW`/`RESET` (cum ar fi `org`).
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- Restricții de coloană, restricții de tabel, chei primare/străine, `CHECK`, `DEFAULT`, `GENERATED ... AS (...)` cu `STORED`/`VIRTUAL`, `UNIQUE NULLS [NOT] DISTINCT` și coloane identitate.
- `INDEX` cu `UNIQUE`, `CONCURRENTLY`, `INCLUDE`, indici parțiali și metode de acces (inclusiv clasele de operatori `vector_l2_ops`, `vector_cosine_ops` și `vector_ip_ops` pentru `hnsw`/`ivfflat`).
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (cu listă de coloane și `WHERE`), `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: șiruri de conexiune, liste de publicații, `REFRESH`, `ENABLE`/`DISABLE` și opțiuni.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- Securitate la nivel de rând: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

Control și diagnostic:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- `EXPLAIN` cu opțiunile `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` și `FORMAT`, precum și `DO $$ ... $$`.
- Instrucțiuni utilitare: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

Instrucțiunile PostgreSQL care nu sunt modelate separat (de exemplu, `REINDEX`) sunt păstrate ca `Stmt::Generic` după verificarea corespondenței parantezelor, păstrând cuvântul cheie și domeniul de aplicare; instrucțiunile invalide care încep cu un cuvânt necunoscut sau cu o cifră vor fi respinse ca erori.

Protocolul de replicare text walsender este analizat printr-un punct de intrare dedicat, care ocolește lexicograful SQL, și acoperă `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` și `START_REPLICATION`.

## Interfețe

### Puncte de intrare

- `parse`: analizează mai multe instrucțiuni separate prin `;` și returnează un `Parsed` (care conține un `AstArena` și o listă de `StmtId` de nivel superior).
- `parse_with`: analizează mai multe instrucțiuni conform `ParseOpt`; poate reduce limita de adâncime recursivă.
- `parse_expression`: analizează o singură expresie și returnează un arena și un `ExprAstId`.
- `parse_expression_with`: analizează o singură expresie conform `ParseOpt`.
- `parse_replication_cmd`: analizează comenzi de replicare walsender și returnează un `ReplicationCmd`.
- `Lexer`: produce token-uri unul câte unul.
- `lookup`: Interoghează tabela de cuvinte-cheie definită la compilare.

### Pools de noduri

- `AstArena`: un singur șir de noduri și un șir de legături pentru nodurile copil; oferă metodele `push`, `push_expr`, `push_stmt` și `push_list`.
- `StmtId`, `ExprAstId`, `NodeId`: handle-uri indexate prin `u32`; `Span` înregistrează intervale de octeți.
- `NodeList`: un interval continuu de noduri copil; `list_slice` și `list_iter` nu necesită alocare de memorie.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseOrg`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` și `Generic`.

### Expresii

- `Expr`: referințe la coloane, literale, parametri, operații unare/binare, predicate din familia `IS`, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, conversii de tip, subindici, selecție de câmpuri, apeluri de funcții, `CASE`, array-uri, constructori de rânduri, interogări subordonate, `EXISTS`, `COLLATE`, `AT TIME ZONE` și `DEFAULT`.
- `TypeName`: nume calificate, modificatori de tip, dimensiuni de array și `SqlType`-ul rezolvat.

### Diagnosticare

- `Error`: categorie, mesaj, număr de linie, număr de coloană și deplasare în octeți; `sqlstate` returnează `42601`, `54001` sau `22025`; `to_pg_diag` conține informații de poziție.
- Dacă adâncimea de imbricare depășește `ParseOpt::max_depth` (valoarea implicită 192; valoarea zero restaurează valoarea implicită), se returnează `stack depth limit exceeded`.

## Porți de regresie

Testele de integrare încarcă toate suitele de testare de prim nivel din `tool/pg_manifest.json` și analizează sintactic fiecare enunț din `pg/src/test/regress/sql`.

Se ignoră doar exemplele negative marcate ca erori în `expected`, precum și fragmentele fixture care nu sunt trimise niciodată serverului (de exemplu extinderea variabilelor psql (`:name`) și comenzile de buffer de interogare `\p`/`\r`); toate celelalte enunțuri de prim nivel trebuie analizate cu succes, cu zero eșecuri.
