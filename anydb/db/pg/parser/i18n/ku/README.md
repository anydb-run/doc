# anydb_parser

Pêşbûna SQL a PostgreSQL 19: lexera DFA yê skankirina yekcarî, `AstArena`-ya rast û analîzkera daxistina rekursîf.

Daxwazên veşartinê, DML, DDL, destûr, transaksiyon, daxuyaniyên teşhîsê, berfirehkirinên pir-takrî û fermanên kopîkirina lojîkî têne piştgirîkirin; herwiha cureyên hejmarên berfirehkirî yên `i8`..`u128` û parametrên `$n` û `:name` pêşkêş dibin.

Nasname û literalet rasterast ji koda çavkaniyê tên birîndankirin, lê peyvên sereke bi tabloya `phf` ya dem

## Bikaranîn

Vekolîna daxwazê û kontrolkirina CTE û operasyonên koma:

```rust
use anydb_parser::{Node, SetExpr, parse};

fn main() -> anydb_parser::Result<()> {
  // Vekolîna CTE-ya vegerrîner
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

Vekolîna DML û kontrolkirina çareserkirina kolîzyonê û `RETURNING`:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // VALUES-ê pir-rêzî, ON CONFLICT û RETURNING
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

Dema tenê îfadeyan vekolînin `parse_expression` bi kar bînin:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // Cureyên firehkirî û parametreyên navkirî
  let (arena, id) = parse_expression("a::u64 + :delta")?;
  let Expr::Binary { op, .. } = arena.expr(id) else {
    unreachable!();
  };
  assert_eq!(op.as_str(), "+");
  Ok(())
}
```

## Pêkanîna daxuyaniyê

Daxwaz û operasyonên daneyan:

- `SELECT`: `WITH [RECURSIVE]`, operasyonên koma, komên dabeşkêkirinê, pencere, `ORDER BY`/`LIMIT`/`FETCH`, qûftoka rêzê, fonksiyonên `FROM`, `WITH ORDINALITY` û `ROWS FROM`.
- Operatörên vektorî yên `<->`, `<=>`, `<#>`, `<+>` li gorî pêşengiya operatörên giştî tên vekolîn û di stûna armancê, `WHERE` û `ORDER BY` de tên bikaranîn.
- `INSERT`: `VALUES`-a pir-rêzî, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- Qapûya sîntaksê ya `DO SELECT` di PG 19 de: kêmasiya `RETURNING`, kêmasiya armanceka biryînê an kolîzyona navê `RETURNING WITH` hemû di dema vekolînê de `42601` vedigerînin; dema tenê aliyek were guhertin, navê eşkere û navê berdest yê aliyê din `old`/`new` jî heman xeletiyê dide.
- `UPDATE`: dayîna nirxê bi `SET`, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, çavkaniya girêdanê, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/rêç/`PROGRAM`, çavkaniya daxwazê û hemû forma vebijarkan.

DDL û destûr:

- `CREATE/ALTER/DROP TENANT`, `USE TENANT`, her wiha parametreyên civînê yên wekî `tenant` di `SET`/`SHOW`/`RESET` de.
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- Sînordariyên stûnê, sînordariyên tabloyê, mifteya sereke û derveyî, `CHECK`, `DEFAULT`, `STORED`/`VIRTUAL` di `GENERATED ... AS (...)` de, `UNIQUE NULLS [NOT] DISTINCT`, stûnên nîşander.
- `UNIQUE`, `CONCURRENTLY`, `INCLUDE` di `INDEX` de, indeksên qismî û rêbazên aksesê, tevî cureyên operatörên `hnsw`/`ivfflat` yên `vector_l2_ops`, `vector_cosine_ops`, `vector_ip_ops`.
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (lîsteya stûnan û `WHERE`), `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: rêzika girêdanê, lîsteya weşanan, `REFRESH`, `ENABLE`/`DISABLE` û vebijark.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- Ewlehiya asta rêzê: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

Kontrol û teşxîs:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- Vebijarkên `EXPLAIN` yên `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` û `FORMAT`, her wiha `DO $$ ... $$`.
- Daxuyaniyên amûrên avahîsaz: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

Gotarên PostgreSQL ên ku yek bi yek nehatine modelkirin (wek `REINDEX`) piştî derbasbûna kontrola hevgirtina parantezan bi `Stmt::Generic` wekî keyword û navbera wan tên parastin; gotarên neqanûnî yên bi peyvên nenas an hejmaran dest pê dikin rasterast xeletî didin.

Protokolê nivîsê yê kopiyê yê walsender ji xaleke têketinê ya serbixwe tê şîrovekirin, ji lexerê SQL derbas nabe û `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` û `START_REPLICATION` digire cihê wan.

## Navber

### Xalên têketinê

- `parse`: Gelek gotarên bi `;` veqetandî şîrove dike, `Parsed` (`AstArena` û lîsteya `StmtId`-ên asta jorîn) vedigerîne.
- `parse_with`: Li gorî `ParseOpt` gelek gotar şîrove dike; sînorê kûrahiya herikînê dikare were kêmkirin.
- `parse_expression`: Ekî ekspresyonê şîrove dike, arena û `ExprAstId` vedigerîne.
- `parse_expression_with`: Li gorî `ParseOpt` ekî ekspresyonê şîrove dike.
- `parse_replication_cmd`: Yek fermana kopiyê ya walsender şîrove dike, `ReplicationCmd` vedigerîne.
- `Lexer`: `Token` yek bi yek derdixe.
- `lookup`: Di tabloya keywordên dema derxistinê de lê digerin.

### Havîna nodan

- `AstArena`: Havîneke yekane ya nodan û havîna girêdanên nodên bin; `push`, `push_expr`, `push_stmt`, `push_list`.
- `StmtId`, `ExprAstId`, `NodeId`: Desthilatên indeksê yên `u32`; `Span` navbera byteyan tomar dike.
- `NodeList`: Navbereke berdewam a nodên bin; `list_slice` û `list_iter` hewcedarî veqetandina bîranînê nînin.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseTenant`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` û `Generic`.

### Ekspresyon

- `Expr`: referansa stûnê, literal, parametre, operasyonên yek-terî/du-terî, predîkatên rêza `IS`, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, veguherandina bi zorê, indeks, hilbijartina qadan, bangkirina fonksiyonan, `CASE`, rêze, avakirina rêzikê, jêrpirsiyên, `EXISTS`, `COLLATE`, `AT TIME ZONE`, `DEFAULT`.
- `TypeName`: navê sînorkirî, modîfîkerên cureyê, pîvanên rêzefîlmê û `SqlType`-a piştî şîrovekirinê.

### Teşhîs

- `Error`: kategorî, peyam, rêz, stûn û dûrahiya byteyan; `sqlstate` `42601`, `54001` an `22025` vedigerîne, `to_pg_diag` cihê serhêl jî pêşkêş dike.
- Heke kûrahiya navxweyî ji `ParseOpt::max_depth` (bi xwerû 192, nirxa sifirê nirxa xwerû vedigerîne) derbas bibe, `stack depth limit exceeded` vedigerîne.

## Kontrola vegeranê

Testên entegre hemû paketên Tier-1 ên di `tool/pg_manifest.json` de dixwînin, gotarên di `pg/src/test/regress/sql` de yek bi yek şîrove dikin.

Tenê mînakên neyînî yên ku di `expected` de wekî xeletî hatine nîşankirin, herwiha parçeyên testê yên wekî berfirehkirina guherokên psql (`:name`) û buffereyên jêpirsînê yên `\p`/`\r` ku nayên şandin ser xizmetê, derbas dikin; hemû gotarên din ên Tier-1 bêyî têkçûna şîrovekirinê derbas dibin.
