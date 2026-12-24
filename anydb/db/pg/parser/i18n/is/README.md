# anydb_parser

PostgreSQL 19 SQL-framendafl: einstaka skrun DFA-orðgreinir, flatur `AstArena` og endurkvæmur niðurfallsgreinir.

Þekking fyrir fyrirspurnir, DML, DDL, heimildir, viðskipti, greiningarsetningar, fjölstofnuðar víkkunir og rökfræðilegar afritunarskipanir; stuðningur við víkkaðar heiltölugerðir frá `i8` til `u128` og `$n` / `:name`-færibreytur.

Auðkenni og fastar eru lánaðir beint úr frumkóðanum; lykilorð eru flokkuð með `phf`-tafli á þýðingartíma. Setningar-, tjáningar- og liðhnútar dvelja í samfelldum hnútagagnsviði og eru greinilegir með `StmtId`, `ExprAstId` og `NodeList`; enginn einstakur hnútur fær `Box` eða innfelldan `Vec`.

## Notkun

Greinið fyrirspurn og athugið CTE og mengjaðrekstur:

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

Greinið DML og athugið árekstrarmeðferð og `RETURNING`:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // Fleirar VALUES-línur, ON CONFLICT og RETURNING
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

Þegar aðeins er greind tjáning er `parse_expression` notað:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // Víkkaðar gerðir og nafngreindar færibreytur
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

- `SELECT`: `WITH [RECURSIVE]`, mengjaðrekstur, hópasamsetningar, gluggur, `ORDER BY`/`LIMIT`/`FETCH`, línalás, `FROM`-fall, `WITH ORDINALITY` og `ROWS FROM`.
- Vigraðreiknimerkin `<->`, `<=>`, `<#>` og `<+>` eru greind samkvæmt forgangi almennra reiknimerkja og geta komið fyrir í úttakssúlum, `WHERE`-skilyrðum og `ORDER BY`.
- `INSERT`: fjölraðar `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- PG 19 `DO SELECT`-sníðmátsgátt: ef `RETURNING` vantar, ef miðlunarmiðill vantar eða ef `RETURNING WITH`-bókstafur stangast á, er `42601` skilað á greiningarstigi; þegar aðeins annar hliðin er endurskrifuð, veldur bókstafur sem stangast á við sjálfgefin `old`/`new` hinna hliðarinnar einnig villu.
- `UPDATE`: `SET`-tilvísun, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, tengingarefni, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/stígur/`PROGRAM`, gagnagjafi fyrirspurnar og allar formgerðir valkosta.

DDL og réttindi:

- `CREATE/ALTER/DROP ORG`, `USE ORG` og setningartengdir stiklar sem stillt eru með `SET`/`SHOW`/`RESET` (t.d. `org`).
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- Súlubundin skilyrði, töflubundin skilyrði, aðal- og framandi lyklar, `CHECK`, `DEFAULT`, `GENERATED ... AS (...)` með `STORED`/`VIRTUAL`, `UNIQUE NULLS [NOT] DISTINCT` og auðkennslínur.
- `INDEX` með `UNIQUE`, `CONCURRENTLY` og `INCLUDE`, hlutvísitölur og aðgangsaðferðir (þar á meðal `vector_l2_ops`, `vector_cosine_ops` og `vector_ip_ops`-reiknimerkjaflokkar fyrir `hnsw`/`ivfflat`).
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (súlulisti og `WHERE`) og `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: tengingarrásir, birtulistir, `REFRESH`, `ENABLE`/`DISABLE` og valkostir.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- Rótunaröryggi: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

Stjórntök og greining:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- `EXPLAIN` með `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` og `FORMAT`-valkostum, auk `DO $$ ... $$`.
- Yfirgripsbundnar setningar: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN` og `DISCARD`.

PostgreSQL-setningar sem eru ekki líknaðar sérstaklega (t.d. `REINDEX`) varðveitast sem `Stmt::Generic` eftir að staðfesting svigrúmsamsvörunar hefur gengið frá; ógildar setningar sem hefjast á óþekktu orði eða tölu eru hafnar sem villur.

Textaafritunarsniðmát walsender er greint með sérstakri aðgöngupunkti sem fer fram hjá SQL-orðgreininum og nær yfir `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` og `START_REPLICATION`.

## Iðnagrunnar

### Aðgöngupunktar

- `parse`: Greinir margar setningar aðskildar með `;` og skilar `Parsed` (sem inniheldur `AstArena` og lista yfir `StmtId` á efsta stigi).
- `parse_with`: Greinir margar setningar samkvæmt `ParseOpt`; hægt er að lækka hámark endurkvæmdardýptar.
- `parse_expression`: Greinir eina tjáningu og skilar vistareiga og `ExprAstId`.
- `parse_expression_with`: Greinir eina tjáningu samkvæmt `ParseOpt`.
- `parse_replication_cmd`: Greinir afritunarskipan walsender og skilar `ReplicationCmd`.
- `Lexer`: Skilar `Token` einum af öðrum.
- `lookup`: Skautnar samanstæðu lykilorðatöflu.

### Hnútabúðir

- `AstArena`: Einn hnútagagnsviður og undirhnútatengjaviður; býður aðferðirnar `push`, `push_expr`, `push_stmt` og `push_list`.
- `StmtId`, `ExprAstId`, `NodeId`: `u32`-vísaðir höndlur; `Span` skráir bætisbil.
- `NodeList`: Samfelld bil undirhnúta; `list_slice` og `list_iter` þurfa enga minnisúthlutun.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseOrg`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` og `Generic`.

### Uttalsmál

- `Expr`: dálarefni, litaútgöfn, stillar, eintaka-/tvöfalda reikniaðgerðir, `IS`-stófluflokkur, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, tegundarskipti, vísitölur, reitval, fallköll, `CASE`, listar, línuuppgerðir, undirspurnir, `EXISTS`, `COLLATE`, `AT TIME ZONE` og `DEFAULT`.
- `TypeName`: auðkenndar nafn, tegundarleiðir, listahæðir og skýrður `SqlType`.

### Skýringar

- `Error`: flokkur, skilaboð, línuþrautur, dálisþrautur og byltalokki; `sqlstate` skilar `42601`, `54001` eða `22025`; `to_pg_diag` inniheldur staðsetninguppgögn.
- Ef þurrkur fer yfir `ParseOpt::max_depth` (sjálfgefið gildi 192; núllgildi endurræði sjálfgefið gildi), þá skilað er með `stack depth limit exceeded`.

## `# Regressíugát`

Heildarprófunir hlaða öllum fyrstu stigs prófunarröðum úr `tool/pg_manifest.json` og skýra hvör frasa í `pg/src/test/regress/sql` í raðaðri röð.

Einungis sleppt er neikvæmum dæmum sem eru merkjuð sem villur í `expected`, og prófunareiningum sem aldrei sendast á vefþjón (t.d. psql-stillaþenslu (`:name`) og `\p`/`\r` spurnunarbuffertilskipanir); allir hinir fyrstu stigs frasar verða að skýrast, núll villur.
