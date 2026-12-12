# anydb_parser

PostgreSQL 19 SQL priekšgals: DFA vārdšķirošanas modulis ar vienu skenēšanas ciklu, plakans `AstArena` un rekursīvs dilstošs parsētājs.

Atbalsta vaicājumus, DML, DDL, tiesības, darījumus, diagnostikas operatorus, daudzu nomaksātāju paplašinājumus un loģiskās replikācijas komandas, kā arī paplašinātos veselo skaitļu tipus no `i8` līdz `u128` un parametrus `$n` un `:name`.

Identifikatori un literāli tiek tieši aizizmantoti no avotkoda, bet atslēgvārdi tiek klasificēti ar kompilācijas laikā veidoto `phf` tabulu; operatoru, izteiksmju un apakšdarbību mezgli tiek glabāti nepārtrauktā mezglu pulkā un adresēti ar `StmtId`, `ExprAstId` un `NodeList`, un atsevišķs mezgls nerada ne `Box`, ne iekšā ievietotu `Vec`.

## Lietošana

Parsēt vaicājumu un pārbaudīt CTE un kopu operācijas:

```rust
use anydb_parser::{Node, SetExpr, parse};

fn main() -> anydb_parser::Result<()> {
  // Parsēt rekursīvu CTE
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

Parsēt DML un pārbaudīt konfliktu apstrādi un `RETURNING`:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // Vairāku rindu VALUES, ON CONFLICT un RETURNING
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

Ja parsē tikai izteiksmi, izmantojiet `parse_expression`:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // Paplašinātie tipi un nosauktie parametri
  let (arena, id) = parse_expression("a::u64 + :delta")?;
  let Expr::Binary { op, .. } = arena.expr(id) else {
    unreachable!();
  };
  assert_eq!(op.as_str(), "+");
  Ok(())
}
```

## Operatoru pārklāšana

Vaicājumi un datu manipulācija:

- `SELECT`: `WITH [RECURSIVE]`, kopu operācijas, grupēšanas kopa, logu funkcijas, `ORDER BY`/`LIMIT`/`FETCH`, rindu bloķēšana, `FROM` funkcijas, `WITH ORDINALITY` un `ROWS FROM`.
- Vektoru operatori `<->`, `<=>`, `<#>` un `<+>` tiek parsēti pēc vispārējās operatoru prioritātes un var tikt izmantoti mērķa kolonnās, `WHERE` un `ORDER BY`.
- `INSERT`: vairāku rindu `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- PG 19 `DO SELECT` sintakses ierobežojumi: ja trūkst `RETURNING`, trūkst arbitrācijas mērķa vai `RETURNING WITH` pseudonīmu konfliktu, parsēšanas laikā tiek atgriezta kļūda `42601`; ja tiek pārveidota tikai viena puse, skaidri norādītais pseudonīms, kas sakrīt ar otras puses noklusēto `old`/`new`, arī izraisa kļūdu.
- `UPDATE`: `SET` piešķirumi, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, savienojuma avots, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/ceļš/`PROGRAM`, vaicājuma avots un visas opciju formas.

DDL un tiesības:

- `CREATE/ALTER/DROP TENANT`, `USE TENANT`, kā arī sesijas parametri, piemēram, `tenant`, ar `SET`/`SHOW`/`RESET`.
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- Kolonnu ierobežojumi, tabulas ierobežojumi, primārās un ārējās atslēgas, `CHECK`, `DEFAULT`, `GENERATED ... AS (...)` ar `STORED`/`VIRTUAL`, `UNIQUE NULLS [NOT] DISTINCT` un identitātes kolonnas.
- `INDEX` opcijas `UNIQUE`, `CONCURRENTLY`, `INCLUDE`, daļējie indeksi un piekļuves metodes, tostarp `hnsw`/`ivfflat` ar `vector_l2_ops`, `vector_cosine_ops`, `vector_ip_ops` operatoru klasēm.
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (ar kolonnu sarakstu un `WHERE`), `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: savienojuma virkne, publikāciju saraksts, `REFRESH`, `ENABLE`/`DISABLE` un opcijas.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- Rindu līmeņa drošība: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

Vadība un diagnostika:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- `EXPLAIN` opcijas `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` un `FORMAT`, kā arī `DO $$ ... $$`.
- Strukturēti rīku operatori: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

PostgreSQL apgabali, kas nav modelēti pa vienam (piemēram, `REINDEX`), pēc iekavu pāru validācijas tiek saglabāti kā `Stmt::Generic`, turot kopā atslēgvārdus un diapazonus; nelikumīgi apgabali, kas sākas ar nezināmu vārdu vai ciparu, izraisa kļūdu.

walsender kopēšanas teksta protokolu analizē atsevišķs ieejas punkts, neizmantojot SQL leksisko analizatoru; tas pārklāj `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` un `START_REPLICATION`.

## Interfeisi

### Ieejas punkti

- `parse`: analizē vairākus apgabalus, ko nošķir `;`, un atgriež `Parsed` (`AstArena` un augstākā līmeņa `StmtId` sarakstu).
- `parse_with`: analizē vairākus apgabalus saskaņā ar `ParseOpt`, ļaujot samazināt rekursijas dziļuma robežu.
- `parse_expression`: analizē vienu izteiksmi un atgriež arēnu un `ExprAstId`.
- `parse_expression_with`: analizē vienu izteiksmi saskaņā ar `ParseOpt`.
- `parse_replication_cmd`: analizē vienu walsender kopēšanas komandu un atgriež `ReplicationCmd`.
- `Lexer`: secīgi rada `Token` objektus.
- `lookup`: meklē kompilācijas laika atslēgvārdu tabulā.

### Mezglu baseini

- `AstArena`: viens mezglu baseins un apakšmezglu saikņu baseins; `push`, `push_expr`, `push_stmt`, `push_list`.
- `StmtId`, `ExprAstId`, `NodeId`: `u32` indeksa rokturi; `Span` reģistrē baitu diapazonu.
- `NodeList`: nepārtraukts apakšmezglu diapazons; `list_slice` un `list_iter` neprasa atmiņas atvēlēšanu.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseTenant`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` un `Generic`.

### Izteiksmes

- `Expr`: kolonnas atsauce, literalis, parametrs, viena/dvīju operandu operācija, `IS` sērijas predikāti, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, tipa piespiedu pārveidošana, indekss, lauka izvēle, funkcijas izsaukums, `CASE`, masīvs, rindas konstrukcija, apakšapjautājums, `EXISTS`, `COLLATE`, `AT TIME ZONE`, `DEFAULT`.
- `TypeName`: kvalificēts nosaukums, tipa modifikators, masīva dimensijas un analizētais `SqlType`.

### Diagnostika

- `Error`: kategorija, ziņojums, rinda, kolonna un baitu nobīde; `sqlstate` atgriež `42601`, `54001` vai `22025`; `to_pg_diag` pievieno avota atrašanās vietu.
- Ja iekšējās ierakstīšanas dziļums pārsniedz `ParseOpt::max_depth` (noklusējuma vērtība 192; nulle atjauno noklusējumu), tiek atgriezta kļūda `stack depth limit exceeded`.

## Regresijas pārbaudes slieksnis

Integrācijas testi nolasīti visi Tier-1 komplekti no `tool/pg_manifest.json` un analizē katru apgabalu `pg/src/test/regress/sql` pa vienam.

Tik izlaiž negatīvos piemērus, kuru `expected` ir atzīmēts kā kļūda, kā arī fiksācijas fragmentus, kas netiek nosūtīti serverim, piemēram, psql mainīgo izvērsi (`:name`) un `\p`/`\r` apjautājuma bufera komandas; pārējiem Tier-1 apgabaliem nav nevienas analīzes kļūdas.
