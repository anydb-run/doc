# anydb_parser

PostgreSQL 19 SQL pêşdehalk: lexer-a DFA ya yekderbasî, `AstArena`-ya rast û parser-a daxistina rekursîf.

Pirsên serhêl, DML, DDL, destûr, tranzaksiyon, daxuyaniyên teşhîsî, berfirehkirina pir-organîzasyonî û fermanên kopîkirina lojîkî; piştgirî ji bo cureyên hejmarên berfirehkirî ji `i8` heta `u128` û parametrên `$n` / `:name`.

Nîşander û literal rasterast ji koda çavkanî tên deynkirin; peyvên sereke bi tabloya `phf` ya di dema kompîlasyonê de tên kategorîzekirin. Girêkên daxuyaniyan, îfadeyan û bendan di nav depoyeke girêkên berdewam de dimînin û bi `StmtId`, `ExprAstId` û `NodeList` tên nîşankirin; ji bo girêkên takekesî `Box` an `Vec`-a navxweyî nayê veqetandin.

## Bikaranîn

Pirsan parse bikin û CTE û operasyonên komelê kontrol bikin:

```rust
use anydb_parser::{Node, SetExpr, parse};

fn main() -> anydb_parser::Result<()> {
  // Pirsê dubare CTE parzûke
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

DML parse bikin û çareserkirina pevçûnan û `RETURNING` kontrol bikin:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // VALUES-a pir-rêz, ON CONFLICT û RETURNING
  let parsed = parse(
    "INSERT INTO t (a, b)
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

Dema tenê îfade tê parsekirin, `parse_expression` bi kar bînin:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // Cureyên berfirehkirî û parametrên navkirî
  let (arena, id) = parse_expression("a::u64 + :delta")?;
  let Expr::Binary { op, .. } = arena.expr(id) else {
    unreachable!();
  };
  assert_eq!(op.as_str(), "+");
  Ok(())
}
```

## Dorpêça Hevalan

Pirs û guhertina daneyan:

- `SELECT`: `WITH [RECURSIVE]`, operasyonên komelê, komkirinên komelî, pencere, `ORDER BY`/`LIMIT`/`FETCH`, qefla rêzan, fonksiyonên `FROM`, `WITH ORDINALITY` û `ROWS FROM`.
- Operatorên vektorî `<->`, `<=>`, `<#>` û `<+>` li gorî pêşîniyeta operatorên giştî tên parsekirin û dikarin di stûnên armancê, `WHERE` û `ORDER BY` de derkevin.
- `INSERT`: pir-rê `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- Kontrolkirina sintaksê ya `DO SELECT` a PG 19: kêmbûna `RETURNING`, kêmbûna armancê ya biryardanê, an pevçûna navên alternatîf ên `RETURNING WITH`, hemû di qonaxa parsekirinê de `42601` vedigerînin; dema tenê aliyek tê ji nû ve nivîsandin, navên alternatîf ên eşkere ku bi `old`/`new`-a standard a aliyê din re dikevin pevçûnê jî çewtiyê çêdikin.
- `UPDATE`: danîna `SET`, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, çavkanîya yekkirinê, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/riya dosyeyan/`PROGRAM`, çavkaniyên daneyên pirsan û hemû formên vebijarkan.

DDL û destûr:

- `CREATE/ALTER/DROP ORG`, `USE ORG` û parametrên civînê yên bi `SET`/`SHOW`/`RESET` tên danîn (wek `org`).
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- Sînordariyên stûnan, sînordariyên tabloyan, mifteyên sereke/mifteyên derveyî, `CHECK`, `DEFAULT`, `GENERATED ... AS (...)` bi `STORED`/`VIRTUAL`, `UNIQUE NULLS [NOT] DISTINCT` û stûnên nîşander.
- `INDEX` bi `UNIQUE`, `CONCURRENTLY` û `INCLUDE`, indeksên qismî û rêbazên aksesê (di nav de polên operatoran ên `vector_l2_ops`, `vector_cosine_ops` û `vector_ip_ops` ji bo `hnsw`/`ivfflat`).
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (lîsteya stûnan û `WHERE`) û `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: zincîra girêdanê, lîsteya weşanan, `REFRESH`, `ENABLE`/`DISABLE` û vebijarkan.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- Ewlehiya asta rêzê: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

Kontrol û teşhis:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- `EXPLAIN` bi vebijarkên `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` û `FORMAT`, herwiha `DO $$ ... $$`.
- Daxuyaniyên pratîkî: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN` û `DISCARD`.

Daxuyaniyên PostgreSQL ên ku bi awayekî cuda nayên modelkirin (wek `REINDEX`), piştî ku bi hevahengkirina kevanan tên piştrastkirin, bi peyva sereke û qada xwe wek `Stmt::Generic` tên parastin; daxuyaniyên nebaş ên ku bi peyv an hejmareke nenas dest pê dikin, wek çewtî tên redkirin.

Protokolê kopîkirina nivîsî yê walsender bi xaleke têketinê ya taybet tê parsekirin; ev xal lexer-a SQL derbas dike û `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` û `START_REPLICATION` dihewîne.

## Rûber

### Xalên têketinê

- `parse`: gelek daxuyaniyên bi `;` ji hev veqetandî parse dike û `Parsed`-ek vedigerîne (ku `AstArena` û lîsteyeke `StmtId`-ên asta herî bilind dihewîne).
- `parse_with`: li gorî `ParseOpt` gelek daxuyaniyan parse dike; dikare sînorê kûrahiya rekursiyonê kêm bike.
- `parse_expression`: îfadeyeke takekesî parse dike û arena û `ExprAstId`-ek vedigerîne.
- `parse_expression_with`: li gorî `ParseOpt` îfadeyeke takekesî parse dike.
- `parse_replication_cmd`: fermanên kopîkirinê yên walsender parse dike û `ReplicationCmd`-ek vedigerîne.
- `Lexer`: `Token`-an yek bi yek derdixe.
- `lookup`: Li tabloya kelimên sereke yên dema kompîlasyonê pirs dike.

### Havuzên noda

- `AstArena`: depoyeke yekane ya girêkan û depoyeke girêdanên bin-girêkan; rêbazên `push`, `push_expr`, `push_stmt` û `push_list` pêşkêş dike.
- `StmtId`, `ExprAstId`, `NodeId`: desthilatên indeksê yên `u32`; `Span` navbera byteyan tomar dike.
- `NodeList`: navbereke berdewam a bin-girêkan; `list_slice` û `list_iter` bêyî veqetandina bîranînê dixebitin.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseOrg`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` û `Generic`.

### Îfade

- `Expr`: referansa stûnan, literal, parametre, operasyonên yekane/dûcarî, pîdeyên malbatê `IS`, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, veguhertina tipê, bindest, hilbijartina qad, serbûnê fonksiyon, `CASE`, lîste, çêkerên rêz, pirsên bin, `EXISTS`, `COLLATE`, `AT TIME ZONE` û `DEFAULT`.
- `TypeName`: navê qeydkirî, guhêrên tipê, qatên lîsteyê û `SqlType` a piştra veşandinê.

### Dîqret

- `Error`: kateqorî, peyam, hejmara rêzê, hejmara stûnê û veqetandina baytê; `sqlstate` `42601`, `54001` an `22025` vedigerîne; `to_pg_diag` agahiyên cihê dihewîne.
- Ger kûrahiya veastinê ji `ParseOpt::max_depth` derbas bibe (nirxa bingehîn 192; nirxa sifirê nirxa bingehîn vedigerîne), wê demê `stack depth limit exceeded` vedigerîne.

## Kontrola Regresyonê

Testên entegrasyonê hemû rêze testên qata yekem ji `tool/pg_manifest.json` bar dikin, û yek bi yek hemû gotinên di `pg/src/test/regress/sql` de veşanîn.

Tenê mînakên negatîf ên ku di `expected` de wekî xelet nîşankirî ne, û parçeyên fixture yên ku qet nayne şandin ser serwerê (wekî vekirina guherînên psql (`:name`) û fermanên buffera pirsê `\p`/`\r`) derbas dibin; hemû gotinên din ên qata yekem divê bi serkeftî bên veşandin, sifir xeletî.
