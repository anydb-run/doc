# anydb_parser

Pêş-biçana SQL ya PostgreSQL 19: lex-erê yek-pasê DFA, `AstArena`ya têk, û parzûvêrê daxolîna dubare.

Dorpêş dike pirsiyan, DML, DDL, mijûrî, karsaziyan, biyanînên teşhisê, berfirehkirinên pir-rêyên, û fermonên dûbarekirina mantiqî, bi tîpên hejmarî yên firehtir ji `i8` heta `u128` û parametreyên `$n` / `:name`.

Nîşanker û lîteral bi rasterî ji çavkaniyê tên hênan; kênwar bi tabloya `phf` ya dem-a komîlê tên dabeşkirin. Goşeyên biyanîn, îfade, û şertê di herêmeya goşeyan a berdewam de ne ku bi `StmtId`, `ExprAstId`, û `NodeList` tên nasîn; tu goşeyek neyînî `Box` an `Vec`ya nav-xwe naxuyê.

## Bikaranîn

Pirsê parzûke û CTE û karûbarên komê birûskirin:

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

DML parzûke û birêvebirina têkiliyê û `RETURNING` birûskirin:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // VALUES ya pir-rê, ON CONFLICT, û RETURNING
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

Dema ku tenê îfadan şirove bikî, `parse_expression` bikarîne:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // Cureyên berfirehkirî û parametre bi nav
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

- `SELECT`: `WITH [RECURSIVE]`, karûbarên komî, komên koma, pêncerên, `ORDER BY`/`LIMIT`/`FETCH`, qûlkirina rêyan, fonksiyonên `FROM`, `WITH ORDINALITY`, û `ROWS FROM`.
- Operatorên vektorî `<->`, `<=>`, `<#>`, `<+>` bi serê operatorên giştî tên şirovekirin û dikarin di stûnên armanc, `WHERE`, û `ORDER BY` de xuya bibin.
- `INSERT`: pir-rê `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- Kontrola sîntaksê ya `DO SELECT` a PG 19: kêmûtiya `RETURNING`, kêmûtiya armancê biryariyê, an kotiyê navêkî `RETURNING WITH` hemû dema analîzkirinê de `42601` vedigerînin; dema tena aliyekî nûve bike, navêkî rastînî ku bi `old`/`new` a bingehîn a li aliyê din re li hev dikeve, her wiha xelekek dide.
- `UPDATE`: danîna `SET`, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, çavkanîya yekkirinê, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/rê/`PROGRAM`, çavkanîya pirsê, û hemû şêweyên vebijarkan.

DDL û destûr:

- `CREATE/ALTER/DROP ORG`, `USE ORG`, û parametreên seansê wekî `org` bi `SET`/`SHOW`/`RESET`.
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- Sînorkerên stûnan, sînorkerên tabloyan, kîlîsên bingehîn/berevayî, `CHECK`, `DEFAULT`, `GENERATED ... AS (...)` bi `STORED`/`VIRTUAL`, `UNIQUE NULLS [NOT] DISTINCT`, û stûnên nasker.
- `INDEX` bi `UNIQUE`, `CONCURRENTLY`, `INCLUDE`, nîvek-idxan, û rêyên têkbirînê, lê di nav de pergalên operatorên `vector_l2_ops`, `vector_cosine_ops`, û `vector_ip_ops` ji bo `hnsw`/`ivfflat`.
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (lîsteya stûnan û `WHERE`), `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: rêya girêdanê, lîsteya weşandanan, `REFRESH`, `ENABLE`/`DISABLE`, û vebijark.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- Ewlehiya asta rêzê: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

Kontrol û teşhis:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- `EXPLAIN` bi `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV`, û vebijarkên `FORMAT`, her wiha `DO $$ ... $$`.
- Bêjeyên amûrî: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

Gotinên PostgreSQL ku bi awayekî veqetî nayên modelkirin (mînak, `REINDEX`) piştî derbasbûna peymana hevgirtina parêzan, kelimên xwe û qada xwe wek `Stmt::Generic` dihêlin; gotinên neasayî ku bi peyvek nezanî an hejmar dest pê dikin wek çewtî têne redkirin.

Protokolê replîkasyona metnî ya walsender ji bo analîzkirinê bi xaleke têketina taybet ve pêk tê ku ji leksara SQL derbasî dibe û `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT`, û `START_REPLICATION` vedigire.

## Rûber

### Xalên têketinê

- `parse`: Gotinên pir bi `;` veqetandî analîz dike û `Parsed` (yek `AstArena` û lîsteyek `StmtId` yên asta jorîn) vedigerîne.
- `parse_with`: Gotinên pir li gorî `ParseOpt` analîz dike; sînorê kûrahiya rekursiyonê kêm kirin dikare.
- `parse_expression`: Îfada yek analîz dike û arena û `ExprAstId` vedigerîne.
- `parse_expression_with`: Îfada yek li gorî `ParseOpt` analîz dike.
- `parse_replication_cmd`: Fermana replîkasyona walsender analîz dike û `ReplicationCmd` vedigerîne.
- `Lexer`: `Token` bi yekbiyek derdixe.
- `lookup`: Li tabloya kelimên sereke yên dema kompîlasyonê pirs dike.

### Havuzên noda

- `AstArena`: Havuzek yek noda û havuzê girêdana bin-noda; `push`, `push_expr`, `push_stmt`, `push_list`.
- `StmtId`, `ExprAstId`, `NodeId`: destên nîşankerê `u32`; `Span` rêzeya bêtan tomar dike.
- `NodeList`: Qeraxa li cem hev a bin-noda; `list_slice` û `list_iter` parvekirin naxwazin.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseOrg`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify`, û `Generic`.

### Îfade

- `Expr`: referansên stûn, literalan, parametreyên, operasyonên yekane/dûmane, pêşguyandina malbata `IS`, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, veguhastin, bin-nîşanker, hilbijartina qada, bixwendina fonksiyon, `CASE`, rêze, çêkerên rêze, bin-pirsîn, `EXISTS`, `COLLATE`, `AT TIME ZONE`, û `DEFAULT`.
- `TypeName`: Navên kalîtekirî, serûserên tipton, pîvana rêze, û `SqlType` ya analîzkirî.

### Dîqret

- `Error`: Kategorî, peyam, rêze, stûn, û niqûla bêt; `sqlstate` `42601`, `54001`, an `22025` vedigerîne; `to_pg_diag` cihê li ser metnê dihêje.
- Heke kûrahiya navberî ji `ParseOpt::max_depth` (bijare 192; nirxa sifir bijareyê vedigerîne) zêde bibe, `stack depth limit exceeded` vedigerîne.

## Girtoka regresyonê

Tetestên entegrasyonê hemû sûtên Tier-1 ji `tool/pg_manifest.json` debar dikin û her gotineke di `pg/src/test/regress/sql` de bi awayekî veqetandî analîz dikin.

Tenê mînakên negatîf ku wekî xeletî di `expected` de nîşankirî ne, û perçeyên fixture'ê ku qet li serwerê nayên şandin—wekî firehkirinên guherbarên psql (`:name`) û fermendên buffer-a pirsê `\p`/`\r`—sûrt dibin; hemû gotinên Tier-1 yên mayî divê bêyî xeletiyê analîz bibin.
