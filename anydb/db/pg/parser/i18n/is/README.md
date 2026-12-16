# anydb_parser

PostgreSQL 19 SQL framvista: DFA-orðtakari í einni ferli, flett `AstArena` og endurtekin niðurfallsgreining.

Umfangsemdin nær yfir fyrirspurnir, DML, DDL, heimildir, viðskipti, greiningarliyði, útpenningar yfir fleiri stofnanir og rökfræðilega endurgjöf, með stækkuðum heiltölutegundum frá `i8`..`u128` og `$n` / `:name` breytum.

Auðkenningar og fastgildi eru lánuð beint úr uppsjónum; lykilorð eru flokkuð með `phf` töflu í endurskriftartíma. Liðir fyrir fyrirspurnir, segðir og kláusulur liggja í samfelldum liðapóli sem er tilgreindur með `StmtId`, `ExprAstId` og `NodeList`; enginn lið á sér `Box` eða innilokkuðan `Vec`.

## Notkun

Greina fyrirspurn og skoða CTE og mengiátök:

```rust
use anydb_parser::{Node, SetExpr, parse};

fn main() -> anydb_parser::Result<()> {
  // Greina endurtekn CTE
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

Greina DML og skoða samrekjasvörun og `RETURNING`:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // Margraðar VALUES, ON CONFLICT og RETURNING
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

Notaðu `parse_expression` þegar aðeins segðir eru greindar:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // Útstæktar tegundir og nefndar stillingar
  let (arena, id) = parse_expression("a::u64 + :delta")?;
  let Expr::Binary { op, .. } = arena.expr(id) else {
    unreachable!();
  };
  assert_eq!(op.as_str(), "+");
  Ok(())
}
```

## Fjöldeiling fyrirfalla

Skipjunir og gagnvinnsla:

- `SELECT`: `WITH [RECURSIVE]`, mengjaaðgerðir, hópunarmengja, gluggar, `ORDER BY`/`LIMIT`/`FETCH`, línumörk, `FROM`-fall, `WITH ORDINALITY` og `ROWS FROM`.
- Vigraaðgerðir `<->`, `<=>`, `<#>`, `<+>` eru skýrðar með almennri aðgerðarforrétt og geta komið fyrir í markgildum, `WHERE` og `ORDER BY`.
- `INSERT`: fjölraðar `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- PG 19 `DO SELECT` mótunarreglur: þegar `RETURNING` vantar, skrifmarkmið vantar, eða heiti í `RETURNING WITH` streymir, er villunúmerið `42601` aflgað við skýringu; þegar aðeins eitt hlið er endurritað, krefur skilgreint heiti sem streymir við sjálfgefnu `old`/`new` á hinum hlið líka villu.
- `UPDATE`: `SET`-tilvísun, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, tengingarefni, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/slóð/`PROGRAM`, spurningarefni og allar valformir.

DDL og réttindi:

- `CREATE/ALTER/DROP ORG`, `USE ORG` og viðbótarstikur slíkt og `org` með `SET`/`SHOW`/`RESET`.
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- Stikuskilyrði, tafluskilyrði, megin- og utanskilastikur, `CHECK`, `DEFAULT`, `GENERATED ... AS (...)` með `STORED`/`VIRTUAL`, `UNIQUE NULLS [NOT] DISTINCT` og auðkennistak.
- `INDEX` með `UNIQUE`, `CONCURRENTLY`, `INCLUDE`, hlutskilgögn og aðgangaraðferðir, þar á meðal `vector_l2_ops`, `vector_cosine_ops` og `vector_ip_ops` aðgerðaflokkar fyrir `hnsw`/`ivfflat`.
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (stikulist og `WHERE`), `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: tengigreining, útgefnalisti, `REFRESH`, `ENABLE`/`DISABLE` og valmöguleikar.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- Rótunaröryggi: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

Stjórntök og greining:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- `EXPLAIN` með `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` og `FORMAT` valmöguleika, sem og `DO $$ ... $$`.
- Aðgerðarskrif: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

PostgreSQL-skipanir sem ekki eru einstaklega tilgreindar (t.d. `REINDEX`) varðveita lykilorðin og svið sitt sem `Stmt::Generic` eftir að hafa farið í gegnum klæmmaaukgreiðslu; ógildar skipanir sem byrja á óekku orði eða tölustaf er hikað við sem villur.

Walsender textupplýsna endurgreiningarsamningurinn er greindur í gegnum sérhæft inngangspunkt sem umgengir SQL-læserinn og tekur um `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` og `START_REPLICATION`.

## Iðnagrunnar

### Inngangspunktar

- `parse`: Greinir margar `;`-aðskildar skipanir og skilar `Parsed` (``AstArena`` og listann af efsta stigs `StmtId`-hlutum).
- `parse_with`: Greinir margar skipanir samkvæmt `ParseOpt`; endurgreiningargjáðarmörk geta verið lækkuð.
- `parse_expression`: Greinir eitt uttalsmál og skilar búnið og `ExprAstId`.
- `parse_expression_with`: Greinir eitt uttalsmál samkvæmt `ParseOpt`.
- `parse_replication_cmd`: Greinir walsender endurgreiningarskipun og skilar `ReplicationCmd`.
- `Lexer`: Gefur út `Token`-hluti einn í einu.
- `lookup`: Skautnar samanstæðu lykilorðatöflu.

### Hnútabúðir

- `AstArena`: Eitt hnútabúð og undirhnúta tengisafn; `push`, `push_expr`, `push_stmt`, `push_list`.
- `StmtId`, `ExprAstId`, `NodeId`: `u32` vísindamælar; `Span` skráa bytubil.
- `NodeList`: Samfelld undirhnútabil; `list_slice` og `list_iter` krefjast ekkert úthlutunar.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseOrg`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` og `Generic`.

### Uttalsmál

- `Expr`: dálkaviðburðir, fastanir, breytur, einni/greiddar aðgerðir, `IS`-greiningar, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, umritanir, undirvísar, reitval, fallakall, `CASE`, röð, línuskipanir, undirskautanir, `EXISTS`, `COLLATE`, `AT TIME ZONE` og `DEFAULT`.
- `TypeName`: skilgreind heiti, tegundarleiðanir, ródarmæðir og greindur `SqlType`.

### Skýringar

- `Error`: flokkur, skilaboð, lína, dálkur og bytuafstæða; `sqlstate` skilar `42601`, `54001` eða `22025`; `to_pg_diag` inniheldur netskipulögð stöðu.
- Ef vörpunargjáðin yfirskvar `ParseOpt::max_depth` (sjálfgefið 192; núllgildi endurheimtir sjálfgefið), er `stack depth limit exceeded` skilað.

## Tilbægingargáta

Samsörunartest hlaða allar flokk 1-testsuðir úr `tool/pg_manifest.json` og greina hverja yfirlausn í `pg/src/test/regress/sql` eina í einu.

Aðeins neikvæð dæmi sem merkt eru sem villur í `expected`, og prófunarhlutir sem sendir eru aldrei á þjón—til dæmis psql-breytileiddanir (`:name`) og `\p`/`\r` spurnarborfsskipanir—eru sleppt; allar aðrar flokk 1-yfirlausnir verða að greinast án villna.
