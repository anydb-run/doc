# anydb_parser

PostgreSQL 19 SQL tosaigh: focaire DFA aon-turas, `AstArena` flatach agus bréagnóir ísleachta athchúrsach.

Clúdaítear fiosrúcháin, DML, DDL, ceadanna, idirbhearta, ráitis thaiscéalaíochta, síneadh il-eagraíochta agus orduithe cóipeála loighciúla; tacaítear le cineálacha slánuimhreacha sínte ó `i8` go `u128` agus le paraiméadair `$n` / `:name`.

Urcharthaí agus litirleacáin urchartha go díreach ón gcód foinse; déantar eochairfhocail a rangú trí thábla `phf` ag am comhdhlúthaithe. Fanann nóid ráiteas, slonn agus cúpla i bpoll nóid leanúnach, agus rochtain orthu trí `StmtId`, `ExprAstId` agus `NodeList`; ní dhéantar aon `Box` ná `Vec` nestáilte a leithdháileadh do nós amháin.

## Úsáid

Bréagnaigh fiosrúchán agus seiceáil CTEanna agus oibríochtaí bailiúcháin:

```rust
use anydb_parser::{Node, SetExpr, parse};

fn main() -> anydb_parser::Result<()> {
  // Bréagnaigh CTE athchúrsach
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

Bréagnaigh DML agus seiceáil láimhseáil choimhlintí agus `RETURNING`:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // VALUES il-rónach, ON CONFLICT agus RETURNING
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

Úsáid `parse_expression` chun slonn amháin a bhréagnú:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // Cineálacha sínte agus paraiméadair ainmnithe
  let (arena, id) = parse_expression("a::u64 + :delta")?;
  let Expr::Binary { op, .. } = arena.expr(id) else {
    unreachable!();
  };
  assert_eq!(op.as_str(), "+");
  Ok(())
}
```

## Cumhdach Ráiteas

Ceisteanna agus láimhseáil sonraí:

- `SELECT`: `WITH [RECURSIVE]`, oibríochtaí bailiúcháin, bailiúcháin ghrúpa, fuinneoga, `ORDER BY`/`LIMIT`/`FETCH`, glasáil ró, feidhmeanna `FROM`, `WITH ORDINALITY` agus `ROWS FROM`.
- Bréagnaítear na hoibreoirí veicteora `<->`, `<=>`, `<#>` agus `<+>` de réir tosaíochta ghinearálta oibreoirí, agus is féidir iad a úsáid i gcolún sprioc, i `WHERE` agus in `ORDER BY`.
- `INSERT`: il-rlíne `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- Geata sintéise PG 19 `DO SELECT`: má tá `RETURNING` ar iarraidh, má tá sprioc árthacht ar iarraidh, nó má bhíonn coinbhleacht áiseamh le `RETURNING WITH`, cuirfear `42601` ar ais ag an gcéim bhréagnaithe; nuair nach ndéantar ach taobh amháin a athscríobh, spreagfaidh ainmneacha follasacha a choinníonn le `old`/`new` réamhshocraithe an taobh eile earráid freisin.
- `UPDATE`: deighltiú `SET`, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, foinse naisc, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/cosáin/`PROGRAM`, foinse sonraí fiosrúcháin, agus gach foirm roghanna.

DDL agus ceadanna:

- `CREATE/ALTER/DROP ORG`, `USE ORG`, agus paraiméadair seisiúin a shocraítear trí `SET`/`SHOW`/`RESET` (amhail `org`).
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- Sriananna colúin, sriananna tábla, eochracha príomha/eachtracha, `CHECK`, `DEFAULT`, `GENERATED ... AS (...)` le `STORED`/`VIRTUAL`, `UNIQUE NULLS [NOT] DISTINCT`, agus colúin shainaithint.
- `INDEX` le `UNIQUE`, `CONCURRENTLY` agus `INCLUDE`, innéacsanna páirteacha, agus modhanna rochtana (lena n-áirítear ranganna oibreoirí `vector_l2_ops`, `vector_cosine_ops` agus `vector_ip_ops` do `hnsw`/`ivfflat`).
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (le liosta colún agus `WHERE`), agus `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: sreang nasc, liosta foilsithe, `REFRESH`, `ENABLE`/`DISABLE`, agus roghanna.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- Sláinte leibhéal-rinnte: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

Rialú agus déanailíocht:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- `EXPLAIN` le roghanna `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` agus `FORMAT`, chomh maith le `DO $$ ... $$`.
- Ráitis úsáideacha: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

Coinnítear ráitis PostgreSQL nach bhfuil samhlaíte go aonair (amhail `REINDEX`) mar `Stmt::Generic` tar éis seiceáil mheaitseála bréacáin a dhéanamh; diúltófar do ráitis neamhbhailí a thosaíonn le focal nó uimhir anaithnid mar earráid.

Bréagnaítear prótacal cóipeála téacs walsender trí phointe iontrála ar leith a sheachnaíonn an focaire SQL; clúdaíonn sé `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` agus `START_REPLICATION`.

## Inneacháin

### Pointe iontrála

- `parse`: bréagnaigh ráitis iolracha a scartha le `;` agus tabhair ar ais `Parsed` (lena n-áirítear `AstArena` agus liosta `StmtId` barrleibhéil).
- `parse_with`: bréagnaigh ráitis iolracha de réir `ParseOpt`; féadfar an teorainn dhoimhneachta athchúrsach a ísliú.
- `parse_expression`: bréagnaigh slonn aonair agus tabhair ar ais an t-arena agus `ExprAstId`.
- `parse_expression_with`: bréagnaigh slonn aonair de réir `ParseOpt`.
- `parse_replication_cmd`: bréagnaigh orduithe cóipeála walsender agus tabhair ar ais `ReplicationCmd`.
- `Lexer`: aschuir `Token` ceann ar cheann.
- `lookup`: Fiairaíonn an tábla eochairfhocail ag am cóipeála.

### Poolaí nod

- `AstArena`: poll aonair nóid agus poll naisc fo-nóid; soláthraíonn sé na modhanna `push`, `push_expr`, `push_stmt` agus `push_list`.
- `StmtId`, `ExprAstId`, `NodeId`: láimhseálaithe innéacsaithe `u32`; cláraíonn `Span` raon baithe.
- `NodeList`: raon fo-nóid leanúnach; ní gá aon leithdháileadh cuimhne do `list_slice` ná do `list_iter`.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseOrg`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` agus `Generic`.

### Abairte

- `Expr`: tagairtí colúin, litiréil, paraiméadair, oibríochtaí aonair/dhúbailte, briathra na ngrúpa `IS`, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, tiontuithe cineáil, suirbhéanna, roghnú réimsí, glaochanna feidhme, `CASE`, arrachtaí, tógálaithe sraithe, focheisteanna, `EXISTS`, `COLLATE`, `AT TIME ZONE` agus `DEFAULT`.
- `TypeName`: ainm srianta, modhnóirí cineáil, toisí arrachta agus an `SqlType` parsaite.

### Diansaitic

- `Error`: catagóir, teachtaireacht, uimhir líne, uimhir cholúin agus t-aisiompú baithe; tugann `sqlstate` `42601`, `54001` nó `22025` ar ais; cuimsíonn `to_pg_diag` faisnéis suímh.
- Má sháraíonn doimhneacht neadaithe `ParseOpt::max_depth` (an luach réamhshocraithe 192; aisiompraíonn luach nialasach an luach réamhshocraithe), tugtar `stack depth limit exceeded` ar ais.

## Geata athfhillteach

Uaslódálann an tástáil chomhtháite na suíomhanna tástála den chéad leibhéal go léir ó `tool/pg_manifest.json`, agus parsálann gach ráiteas i `pg/src/test/regress/sql` ar bhealach aonair.

Ní heiteann sé ach na samplaí diúltacha a marcáiltear mar earráid in `expected`, chomh maith le codanna fixture nach seoltar riamh chuig an bhfreastalaí (amhail leathnú athróg psql (`:name`) agus orduithe buafaire ceiste `\p`/`\r`); ní mór do gach ráiteas eile den chéad leibhéal parsáil a chur trí, gan aon teip.
