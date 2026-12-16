# anydb_parser

PostgreSQL 19 SQL priekšpuse: vienreizējās ielases DFA leksijs, plakana `AstArena` un rekur­sīvā noskāšanās parsērs.

Aptver vaicājumus, DML, DDL, tiesības, transakcijas, diagnostikas darbības, daudzu organizāciju paplašinājumus un loģiskās replikācijas komandas, ar paplašinātiem veselo skaitļu tipiem no `i8` līdz `u128` un `$n` / `:name` parametru.

Identifikatori un literāli tiek aizņemti tieši no avota; atslēgvārdi tiek klasificēti, izmantojot kompilācijas laika `phf` tabulu. Darbības, izteiksmes un klauzlu mezgli atrodas nepārtrauktā mezglu pulkā, uz kuru norāda `StmtId`, `ExprAstId` un `NodeList`; neviens mezgls atsevišķi nealokē `Box` vai iekļautu `Vec`.

## Lietošana

Parsējiet vaicājumu un apskatiet CTE un kopas operācijas:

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

Parsējiet DML un apskatiet konfliktu apstrādi un `RETURNING`:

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

Lietojiet `parse_expression`, kad parsējat tikai izteiksmes:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // Paplašināti tipi un nosaukti parametri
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

- `SELECT`: `WITH [RECURSIVE]`, kopas operācijas, grupēšanas kopas, logi, `ORDER BY`/`LIMIT`/`FETCH`, rindu bloķēšana, `FROM` funkcijas, `WITH ORDINALITY` un `ROWS FROM`.
- Vektoru operatori `<->`, `<=>`, `<#>`, `<+>` tiek parsēti ar vispārīgu operatoru prioritāti un var parādīties mērķa kolonnās, `WHERE` un `ORDER BY`.
- `INSERT`: daudzrindu `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- PG 19 `DO SELECT` sintakses pārbaude: trūkstošs `RETURNING`, trūkstošs arbitrācijas mērķis vai `RETURNING WITH` aliasa konflikti visi atgriež `42601` parsēšanas laikā; kad tiek pārrakstīta tikai viena puse, skaidri norādīts alias, kas saskaras ar pretējās puses noklusēto `old`/`new`, arī izraisa kļūdu.
- `UPDATE`: `SET` piešķiršana, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, savienojuma avots, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/ceļš/`PROGRAM`, vaicājuma avots un visi opciju formāti.

DDL un tiesības:

- `CREATE/ALTER/DROP ORG`, `USE ORG` un sesijas parametri, piemēram, `org`, ar `SET`/`SHOW`/`RESET`.
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- Kolonnu ierobežojumi, tabulas ierobežojumi, galvenās/ārējās atslēgas, `CHECK`, `DEFAULT`, `GENERATED ... AS (...)` ar `STORED`/`VIRTUAL`, `UNIQUE NULLS [NOT] DISTINCT` un identitātes kolonnas.
- `INDEX` ar `UNIQUE`, `CONCURRENTLY`, `INCLUDE`, daļējie indeksi un piekļuves metodes, ieskaitot `vector_l2_ops`, `vector_cosine_ops` un `vector_ip_ops` operatora klases, kas paredzētas `hnsw`/`ivfflat`.
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (kolonnu saraksts un `WHERE`), `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: savienojuma virkne, publicēto saraksts, `REFRESH`, `ENABLE`/`DISABLE` un opcijas.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- Drošība rindu līmenī: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

Kontrole un diagnostika:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- `EXPLAIN` ar `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` un `FORMAT` opcijām, kā arī `DO $$ ... $$`.
- Utilitāšu komandas: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

PostgreSQL darbības, kas nav individuāli modelētas (piem., `REINDEX`), saglabā savus atslēgvārdus un apgabalu kā `Stmt::Generic` pēc līkstenīšu saskaņošanas validācijas; nederīgas darbības, kas sākas ar nezināmu vārdi vai skaitli, tiek noraidītas kā kļūdas.

Walsender teksta replikācijas protokols tiek parsēts caur veltītu iešanas punktu, kas apiet SQL leksiku, aptverot `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` un `START_REPLICATION`.

## Interfeisi

### Iešanas punkti

- `parse`: Parsē vairākas ar `;` atdalītas darbības un atgriež `Parsed` (`AstArena` un augstākā līmeņa `StmtId` sarakstu).
- `parse_with`: Parsē vairākas darbības atbilstoši `ParseOpt`; rekursijas dziļuma ierobežojumu var samazināt.
- `parse_expression`: Parsē vienu izteiksmi un atgriež arenu un `ExprAstId`.
- `parse_expression_with`: Parsē vienu izteiksmi atbilstoši `ParseOpt`.
- `parse_replication_cmd`: Parsē walsender replikācijas komandu un atgriež `ReplicationCmd`.
- `Lexer`: Izdala `Token` vienu pa vienam.
- `lookup`: Vaicā kompilācijas laika atslēgvārdu tabulu.

### Mezgla krājumi

- `AstArena`: Viena mezgla krājums un apakšmezgla saites krājums; `push`, `push_expr`, `push_stmt`, `push_list`.
- `StmtId`, `ExprAstId`, `NodeId`: `u32` indeksu apvali; `Span` reģistrē baitu diapazonu.
- `NodeList`: Nepārtraukts apakšmezgla diapazon; `list_slice` un `list_iter` neprasa piešķiršanu.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseOrg`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` un `Generic`.

### Izteiksmes

- `Expr`: Kolonnu atsauces, konstantes, parametri, vienloka/ divloka operācijas, `IS` ģimenes predikāti, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, pārvēršanas, apakšindeksi, lauku izvēle, funkciju izsaukumi, `CASE`, masīvi, rindu konstruktori, apakšvaicājumi, `EXISTS`, `COLLATE`, `AT TIME ZONE` un `DEFAULT`.
- `TypeName`: Qualificēti nosaukumi, tipa modificatori, masīva dimensijas un parsētais `SqlType`.

### Diagnostika

- `Error`: Kategorija, ziņa, rinda, kolonna un baitu nobīde; `sqlstate` atgriež `42601`, `54001` vai `22025`; `to_pg_diag` ietver teksta pozīciju.
- Ja iegarošanas dziļums pārsniedz `ParseOpt::max_depth` (noklusējumā 192; nulle atjauno noklusējumu), tiek atgriezta kļūda `stack depth limit exceeded`.

## Regresijas vārta

Integrācijas testi ielādē visas 1. līmeņa (Tier-1) testu kopas no `tool/pg_manifest.json` un atsevišķi parsē katru teikumu `pg/src/test/regress/sql`.

Tikai negatīvie piemēri, kas `expected` atlasē atzīmēti kā kļūdas, un fixture fragmenti, kas nekad netiek sūtīti uz serveri — piemēram, psql mainīgo izvirzīšana (`:name`) un `\p`/`\r` vaicājuma bufera komandas — tiek izlaisti; visiem pārējiem 1. līmeņa (Tier-1) teikumiem ir jāparsē ar nulli kļūdām.
