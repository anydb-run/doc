# anydb_parser

PostgreSQL 19 SQL tosaigh: brathaire focail DFA a scanann uair amháin, `AstArena` cothrom agus brathaire teacht anuas athchúrsach.

Clúdaíonn sé fiosrúcháin, DML, DDL, ceadanna, idirbhearta, ráitis diagnóstacha, sínteanna il-íocshláinte agus orduithe cóipeála loighciúil, agus soláthraíonn sé cineálacha slánuimhreacha sínte `i8`..`u128` agus paraiméadair `$n` agus `:name`.

Dírtear ar aithníodóirí agus litirleacáin go díreach ón gcód foinse; roghnaítear eochairfhocail trí tháblaí `phf` tráth comhdhéanta; stóráiltear nóid ráiteas, slonn agus fochla i bpoll nóid leanúnach, agus seoltaítear leo `StmtId`, `ExprAstId` agus `NodeList`; ní chruthaíonn aon nóid aon `Box` ná `Vec` neadaithe.

## Úsáid

Anailísigh fiosrúchán agus seiceáil CTEanna agus oibríochtaí tacair:

```rust
use anydb_parser::{Node, SetExpr, parse};

fn main() -> anydb_parser::Result<()> {
  // Anailísigh CTE athchúrsach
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

Anailísigh DML agus seiceáil láimhseáil choimhlintí agus `RETURNING`:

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

Nuair nach anailísíonn slonnanna amháin, úsáid `parse_expression`:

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

## Clúdach ráiteas

Fiosrúcháin agus athrú sonraí:

- `SELECT`: `WITH [RECURSIVE]`, oibríochtaí tacair, tacair ghrúpála, fuinneoga, `ORDER BY`/`LIMIT`/`FETCH`, glasána rónta, feidhmeanna `FROM`, `WITH ORDINALITY` agus `ROWS FROM`.
- Anailísítear oibreoirí veicteora `<->`, `<=>`, `<#>`, `<+>` de réir tosaíochta ghinearálta oibreoirí; féadtar iad a úsáid i gcolúin na dtorthaí, in `WHERE` agus in `ORDER BY`.
- `INSERT`: `VALUES` il-rónach, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- Srian sintéise `DO SELECT` i PG 19: má tá `RETURNING` ar iarraidh, má tá sprioc chomhréiteach ar iarraidh, nó má bhíonn coinbhleacht ainmneacha sa `RETURNING WITH`, filltear `42601` ag tráth anailíse; nuair athscríobhtar taobh amháin amháin, bíonn earráid freisin má bhíonn ainmneacha follasacha ag coinbhliú le `old`/`new` réamhshocraithe an taobh eile.
- `UPDATE`: luachuithe `SET`, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, foinse nasctha, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/conairí/`PROGRAM`, foinse fiosrúcháin agus gach foirm roghanna.

DDL agus ceadanna:

- `CREATE/ALTER/DROP TENANT`, `USE TENANT`, inas léir paraiméadair seisiúin `tenant` agus `SET`/`SHOW`/`RESET`.
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- Srianta colún, srianta táblaí, eochracha príomha agus eachtracha, `CHECK`, `DEFAULT`, `GENERATED ... AS (...)` le `STORED`/`VIRTUAL`, `UNIQUE NULLS [NOT] DISTINCT`, colúin aithíne.
- `UNIQUE`, `CONCURRENTLY`, `INCLUDE`, indexanna páirteacha agus modhanna rochtana i `INDEX`, lena n-áirítear catagóirí oibreoirí `vector_l2_ops`, `vector_cosine_ops`, `vector_ip_ops` do `hnsw`/`ivfflat`.
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (liosta colún agus `WHERE`), `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: teagmháil, liosta foilsitheachtaí, `REFRESH`, `ENABLE`/`DISABLE` agus roghanna.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- Sábháilteacht ar leibhéal rónta: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

Rialú agus diagnóstac:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- Roghanna `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` agus `FORMAT` i `EXPLAIN`, inas léir `DO $$ ... $$`.
- Ráitis uirlisí struchtúrtha: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

Ní mhúnlaítear ráiteas PostgreSQL aonraí (mar shampla `REINDEX`) go pearsanta; tar éis do sheiceáil péireála bréacán a shárú, coimeádtaar focail bhunúsacha agus raonta mar `Stmt::Generic`; earráid dhíreach i n-áit ráitis neamhbhailí nach bhfuil ar eolas nó a thosaíonn le huimhir.

Déantar prótacal téacs chóipeála walsender a pharsáil trí iontráil neamhspleách, gan dul trí fhocailí SQL, ag cur `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` agus `START_REPLICATION` san áireamh.

## Comhéadan

### Iontrálacha

- `parse`: Parsáiltear ilráiteas ar scaradh le `;`; tugtar `Parsed` (`AstArena` agus liosta `StmtId` barrleibhéil) ar ais.
- `parse_with`: Parsáiltear ilráiteas de réir `ParseOpt`; is féidir uasteorainn doimhneachta athchúrsachta a laghdú.
- `parse_expression`: Parsáiltear aon abairt; tugtar an árainn agus `ExprAstId` ar ais.
- `parse_expression_with`: Parsáiltear aon abairt de réir `ParseOpt`.
- `parse_replication_cmd`: Parsáiltear ordair chóipeála walsender amháin; tugtar `ReplicationCmd` ar ais.
- `Lexer`: Táirgtear `Token` ar aon dul.
- `lookup`: Cuardaítear i dtábla focail bhunúsacha an chomhchlárúcháin.

### Póilíní nóid

- `AstArena`: Póilín aonair nóid agus póilín naisc fhóinóid; `push`, `push_expr`, `push_stmt`, `push_list`.
- `StmtId`, `ExprAstId`, `NodeId`: Iompróirí innéacs `u32`; cláraíonn `Span` raon baithe.
- `NodeList`: Raon leanúnach fóinóid; ní gá leithdháileacht do `list_slice` ná do `list_iter`.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseTenant`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` agus `Generic`.

### Abairtí

- `Expr`: Tagairtí colúin, litirleabhair, paraiméadair, oibríochtaí aonair/dháile, brathair `IS`, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, castaí, innéacsú, roghnú réimse, glaoch ar fheidhm, `CASE`, arrachtaí, cruthaitheoirí sraithe, fo-fhosruithe, `EXISTS`, `COLLATE`, `AT TIME ZONE`, `DEFAULT`.
- `TypeName`: Ainmneacha srianta, modhnóirí cineáil, toisí arrachta agus an `SqlType` parsáilte.

### Taiscéalaíocht

- `Error`: Catagóir, teachtaireacht, líne, colún agus tarchur baithe; tugann `sqlstate` `42601`, `54001` nó `22025` ar ais; cuireann `to_pg_diag` suíomh ar líne leis.
- Má sháraíonn doimhneacht neadaithe `ParseOpt::max_depth` (réamhshocruithe 192; athchuireann nialas an réamhshocrú), tugtar `stack depth limit exceeded` ar ais.

## Geataí athbhreithniúcháin

Léann tástálacha comhtháite gach suite Tier-1 i `tool/pg_manifest.json` agus déanann siad gach ráiteas i `pg/src/test/regress/sql` a pharsáil ceann ar cheann.

Heitear amach aon sampla diúltach atá comharthaithe le `expected` mar earráid, agus codanna clibe nach seoltar chuig an bhfreastalaí mar leathnú athróg psql (`:name`) agus buiféar fiosrúcháin `\p`/`\r`; caithfidh gach ráiteas Tier-1 eile a bheith le teip pharsála nialasach.
