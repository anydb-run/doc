# anydb_parser

Comhéadan SQL PostgreSQL 19: leiceannaí DFA aon-turais, `AstArena` cothrom, agus bréagnóir ísliú athchúrsach.

Cumhdaítear ceisteanna, DML, DDL, ceadanna, idirbhearta, ráitis dhiangnósaíochta, sínteanna il-eagraíochta, agus orduithe athrá loighciúil, le cineálacha slánuimhreacha leathnaithe ó `i8`..`u128` agus paraiméadair `$n` / `:name`.

Glactar le sainaitheantóirí agus litiréidí go díreach ón bhfoinse; roghnaithear eochairfhocail trí thábla `phf` ag am comhlíonta. Tá nóid ráiteas, slonn agus coinníle i bpoll nóid chomhleanúnach a n-adraítear trí `StmtId`, `ExprAstId`, agus `NodeList`; ní dhéanann aon nód aonair `Box` ná `Vec` neadaithe a leithdháileadh.

## Úsáid

Bréagnaigh ceist agus scrúdaithe CTEanna agus oibríochtaí tacair:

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

Bréagnaigh DML agus scrúdaithe láimhseáil choimhlintí agus `RETURNING`:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // VALUES il-rón, ON CONFLICT, agus RETURNING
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

Úsáid `parse_expression` nuair a bhreagnaítear slonnanna amháin:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // Cineálacha leathnaithe agus paraiméadair ainmnithe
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

- `SELECT`: `WITH [RECURSIVE]`, oibríochtaí tacair, tacair ghrúpála, fuinneoga, `ORDER BY`/`LIMIT`/`FETCH`, glasáil ró, feidhmeanna `FROM`, `WITH ORDINALITY`, agus `ROWS FROM`.
- Bréagnaítear oibreoirí veicteora `<->`, `<=>`, `<#>`, `<+>` le hord tosaigh oibreoirí ginearálaithe agus d'fhéadfadh siad le feiceáil i gcolúin sprioc, i `WHERE`, agus i `ORDER BY`.
- `INSERT`: il-rlíne `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- Géáit sheintice `DO SELECT` i nPG 19: a dtilleann imilleacht `RETURNING`, imilleacht sprioc réitithe, nó coinbhliú ailís `RETURNING WITH` gach ceann acu `42601` ag am an anailíse; nuair a athscríobhtar taobh amháin amháin, cuideann ailís shonrach a bhaineann le `old`/`new` réamhshocraithe ar an taobh eile le hearráid a thabhairt freisin.
- `UPDATE`: deighltiú `SET`, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, foinse naisc, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/cosán/`PROGRAM`, foinse iarrata, agus gach foirm rogha.

DDL agus ceadanna:

- `CREATE/ALTER/DROP ORG`, `USE ORG`, agus paraiméadair seisiúin ar nós `org` trí `SET`/`SHOW`/`RESET`.
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- Srianacha colúin, srianacha táblacha, eochracha príomha/coisianta, `CHECK`, `DEFAULT`, `GENERATED ... AS (...)` le `STORED`/`VIRTUAL`, `UNIQUE NULLS [NOT] DISTINCT`, agus colúin aitheantais.
- `INDEX` le `UNIQUE`, `CONCURRENTLY`, `INCLUDE`, innéacsanna páirteacha, agus modhanna rochtana, lena n-áirítear aicmeacha oibreoirí `vector_l2_ops`, `vector_cosine_ops`, agus `vector_ip_ops` do `hnsw`/`ivfflat`.
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (liosta cholúin agus `WHERE`), `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: sreang nasctha, liosta foilsithe, `REFRESH`, `ENABLE`/`DISABLE`, agus roghanna.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- Sláinte leibhéal-rinnte: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

Rialú agus déanailíocht:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- `EXPLAIN` le `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV`, agus roghanna `FORMAT`, chomh maith le `DO $$ ... $$`.
- Eatráin oibre: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

Ní mhodúláiltear stáitseachtaí PostgreSQL go heagraánach (m.sh., `REINDEX`); coinníonn siad a n-eochairfhocail agus a ngaird mar `Stmt::Generic` tar éis do sheiceáil idirmhalartacha a rathú; ghearrtar stáitseachtaí neamhghnách a luíonn le focal anaithnid nó le huimhir mar earráidí.

Déantar an prótacal atáirgthe téacs walsender a pharsáil tríd an bpointe iontrála tiúnta a dhéanann seachaint den léacsóir SQL, agus á gcuimsíonn `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT`, agus `START_REPLICATION`.

## Inneacháin

### Pointe iontrála

- `parse`: Parsáiltear stáitseachtaí iolracha scartha le `;` agus fágtar `Parsed` (`AstArena` in aghaidh liosta `StmtId`anna uachtairleibhéil).
- `parse_with`: Parsáiltear stáitseachtaí iolracha de réir `ParseOpt`; is féidir srian doimhne an athchúisigh a laghdú.
- `parse_expression`: Parsáiltear abairt amháin agus fágtar an arena agus `ExprAstId`.
- `parse_expression_with`: Parsáiltear abairt amháin de réir `ParseOpt`.
- `parse_replication_cmd`: Parsáiltear ordair atáirgthe walsender agus fágtar `ReplicationCmd`.
- `Lexer`: Soláthraítear `Token`anna ceann ar cheann.
- `lookup`: Fiairaíonn an tábla eochairfhocail ag am cóipeála.

### Poolaí nod

- `AstArena`: Pool nod amháin agus pool naisc fo-nod; `push`, `push_expr`, `push_stmt`, `push_list`.
- `StmtId`, `ExprAstId`, `NodeId`: láimhseálaithe innéacs `u32`; clárúnn `Span` raon beit.
- `NodeList`: Raon fo-nod leanúnach; ní gá alocáil do `list_slice` ná do `list_iter`.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseOrg`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify`, agus `Generic`.

### Abairte

- `Expr`: tagairtí colúin, litiréaltaí, paraiméadair, oibriúcháin aonair/daireachtacha, réamhfhigirí teaghlach `IS`, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, cáit, fo-noscuí, roghnú réimse, glaochanna feidhme, `CASE`, earráidí, fo-thógálaithe roinne, focheisteanna, `EXISTS`, `COLLATE`, `AT TIME ZONE`, agus `DEFAULT`.
- `TypeName`: ainmneacha cáilithe, modhnaitheoirí cineál, toisí earráid, agus an `SqlType` parsáilte.

### Diansaitic

- `Error`: catsa, teachtaireacht, líne, colún, agus díochomhaireadh beit; fágtar `42601`, `54001`, nó `22025` ag `sqlstate`; á gcuimsíonn `to_pg_diag` an suíomh ar líne.
- Mhaidir an doimhneacht nestáil a sháraíonn `ParseOpt::max_depth` (réamhshocrú 192; athchuireann luach nialasach an réamhshocrú), fágtar `stack depth limit exceeded`.

## Geata athruithe

Déanann tástálacha comhtháite gach suíte Tier-1 a lódáil ó `tool/pg_manifest.json` agus déanann siad gach ráiteas in `pg/src/test/regress/sql` a pharsáil go pearsanta.

Ní eisiúntar ach samplaí diúltacha a mharcáiltear mar earráidí in `expected` agus brící seostacha nach seoltar riamh chuig an bhfreastalaí—amhail leathnúcháin athróg psql (`:name`) agus orduithe buiféar ceiste `\p`/`\r`; caithfeadh gach ráiteas Tier-1 eile a bheith in ann pársáil gan aon theip.
