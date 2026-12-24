# anydb_parser

PostgreSQL 19 SQL priekšgala daļa: vienas gājiena DFA leksiskais analizators, plakans `AstArena` un rekursīvās lejupkārtas parsētājs.

Aptver vaicājumus, DML, DDL, tiesības, darījumus, diagnostikas operatorus, vairāku organizāciju paplašinājumus un loģiskās replikācijas komandas; atbalsta paplašinātus veselo skaitļu tipus no `i8` līdz `u128` kā arī `$n` / `:name` parametrus.

Identifikatori un literāli tiek tieši aizgūti no avotkoda; atslēgvārdi tiek klasificēti, izmanto

## Lietošana

Analizēt vaicājumus un pārbaudīt CTE un kopu operācijas:

```rust
use anydb_parser::{Node, SetExpr, parse};

fn main() -> anydb_parser::Result<()> {
  // Parsē rekur­sīvu CTE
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

Analizēt DML un pārbaudīt konfliktu apstrādi un `RETURNING`:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // Daudzrindu VALUES, ON CONFLICT un RETURNING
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

Izmantot `parse_expression`, analizējot tikai izteiksmes:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // Paplašinātie tipi un vārdotie parametri
  let (arena, id) = parse_expression("a::u64 + :delta")?;
  let Expr::Binary { op, .. } = arena.expr(id) else {
    unreachable!();
  };
  assert_eq!(op.as_str(), "+");
  Ok(())
}
```

## Darbību aptvere

Vaicājumi un datu manipulācija:

- `SELECT`: `WITH [RECURSIVE]`, kopu operācijas, grupējuma kopas, logi, `ORDER BY`/`LIMIT`/`FETCH`, rindu bloķēšana, `FROM` funkcijas, `WITH ORDINALITY` un `ROWS FROM`.
- Vektoru operatori `<->`, `<=>`, `<#>` un `<+>` tiek analizēti saskaņā ar vispārējo operatoru prioritāšu secību un var parādīties mērķa kolonnās, `WHERE` un `ORDER BY`.
- `INSERT`: daudzrindu `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- PG 19 `DO SELECT` sintakses vārteja: ja trūkst `RETURNING`, trūkst izšķirošā mērķa vai `RETURNING WITH` pseidonīms ir pretrunā ar citu, analizēšanas posmā tiek atgriezta kļūda `42601`; ja tiek pārrakstīta tikai viena puse, arī eksplīts pseidonīms, kas ir pretrunā ar otras puses noklusējuma `old`/`new`, izraisa kļūdu.
- `UPDATE`: `SET` piešķiršana, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, savienojuma avots, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/ceļš/`PROGRAM`, vaicājuma datu avots un visas opciju formas.

DDL un tiesības:

- `CREATE/ALTER/DROP ORG`, `USE ORG` un sesijas parametri, kas iestatīti ar `SET`/`SHOW`/`RESET` (piemēram, `org`).
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- Kolonnu ierobežojumi, tabulu ierobežojumi, primārie/ār
- `INDEX` ar `UNIQUE`, `CONCURRENTLY` un `INCLUDE`, daļējie indeksi, kā arī piekļuves metodes (tostarp `vector_l2_ops`, `vector_cosine_ops` un `vector_ip_ops` operatoru klases ar `hnsw`/`ivfflat`).
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (kolonnu saraksts un `WHERE`), `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: savienojuma virkne, publicējumu saraksts, `REFRESH`, `ENABLE`/`DISABLE` un opcijas.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- Drošība rindu līmenī: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

Kontrole un diagnostika:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- `EXPLAIN` ar opcijām `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` un `FORMAT`, kā arī `DO $$ ... $$`.
- Praktiskie operatori: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

PostgreSQL operatori, kas nav modelēti atsevišķi (piemēram, `REINDEX`), pēc atbilstības pārbaudes ar iekavām tiek saglabāti kā `Stmt::Generic`, izmantojot to atslēgvārdus un darbības jomu; nederīgi operatori, kas sākas ar nezināmu vārdu vai ciparu, tiek noraidīti kā kļūdas.

walsender teksta replikācijas protokols tiek analizēts, izmantojot īpašu ieejas punktu, kas apiet SQL leksisko analizatoru un aptver `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` un `START_REPLICATION`.

## Interfeisi

### Ieejas punkti

- `parse`: analizē vairākus ar `;` atdalītus operatorus un atgriež `Parsed` (kas satur `AstArena` un augstākā līmeņa `StmtId` sarakstu).
- `parse_with`: analizē vairākus operatorus saskaņā ar `ParseOpt`; var samazināt rekursijas dziļuma ierobežojumu.
- `parse_expression`: analizē vienu izteiksmi un atgriež arenu un `ExprAstId`.
- `parse_expression_with`: analizē vienu izteiksmi saskaņā ar `ParseOpt`.
- `parse_replication_cmd`: analizē walsender replikācijas komandu un atgriež `ReplicationCmd`.
- `Lexer`: secīgi izdod `Token`.
- `lookup`: Vaicā kompilācijas laika atslēgvārdu tabulu.

### Mezgla krājumi

- `AstArena`: viena mezglu pils un apakšmezglu saikņu pils; nodrošina metodes `push`, `push_expr`, `push_stmt` un `push_list`.
- `StmtId`, `ExprAstId`, `NodeId`: `u32` indeksa rokturi; `Span` reģistrē baitu diapazonu.
- `NodeList`: nepārtraukts apakšmezglu diapazons; `list_slice` un `list_iter` neprasa atmiņas piesaisti.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseOrg`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` un `Generic`.

### Izteiksmes

- `Expr`: kolonnu atsauces, literāles, parametri, unārie/binārie operatori, predikāts no `IS` ģimenes, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, tipu pārvēršana, indekss, lauka izvēle, funkcijas izsaukums, `CASE`, masīvi, rindu konstruktors, apakšapjautājums, `EXISTS`, `COLLATE`, `AT TIME ZONE` un `DEFAULT`.
- `TypeName`: kvalificēts nosaukums, tipa modifikators, masīva dimensijas un parsētais `SqlType`.

### Diagnostika

- `Error`: kategorija, ziņojums, rindas numurs, kolonnas numurs un baitu nobīde; `sqlstate` atgriež `42601`, `54001` vai `22025`; `to_pg_diag` ietver atrašanās vietas informāciju.
- Ja ielikumuma dziļums pārsniedz `ParseOpt::max_depth` (noklusēto vērtība 192; nulle atjauno noklusēto), tiek atgriezta kļūda `stack depth limit exceeded`.

## Reģresijas vārsts

Integrācijas tests no `tool/pg_manifest.json` ielādē visus pirmā līmeņa testu komplektus un pēc kārtas parsē katru atzīmi no `pg/src/test/regress/sql`.

Tikai tiek izlaisti negatīvie piemēri, kas failā `expected` atzīmēti kā kļūdas, un fiksatūru fragmenti, kas nekad netiek nosūtīti serverim (piem., psql mainīgo izvērtēšana (`:name`) un `\p`/`\r` jautājumu bufera komandas); visām pārējām pirmā līmeņa atzīmēm ir jāiziet parsēšana bez nevienas kļūdas.
