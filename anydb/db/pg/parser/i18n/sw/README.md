# anydb_parser

Mwiko wa mbele wa SQL wa PostgreSQL 19: lexer ya DFA ya safari moja, `AstArena` rasi, na kielezi cha kutambua kwa kurudi.

Inaunda uakilishi, DML, DDL, uhakika, michakato, vitamshi vya utambuzi, vipengele vya multi-org, na amri za replication ya mantiki, ikiwa na aina za integer zilizoongezwa kutoka `i8`..`u128` na vigezo vya `$n` / `:name`.

Idhini na namba zinachukuliwa moja kwa moja chini; maneno mengi yanakaguliwa kupitia chati cha `phf` cha wakati wa kukusanya. Noda za vitamshi, maelezi, na sehemu zinaishi katika mto wa noda uliojumuisha unaoelekezwa kwa `StmtId`, `ExprAstId`, na `NodeList`; hakuna noda yaliotengeneza `Box` au `Vec` iliyo ngumu.

## Matumizi

Tambua uakilishi na ukagudie CTEs na michakato ya seti:

```rust
use anydb_parser::{Node, SetExpr, parse};

fn main() -> anydb_parser::Result<()> {
  // Tambua CTE ya kurudi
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

Tambua DML na ukagudie usindikaji wa makini na `RETURNING`:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // VALUES ya mistari mingi, ON CONFLICT, na RETURNING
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

Tumia `parse_expression` unapotambua maelezi pekee:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // Aina zilizoongezwa na vigezo vinavyopewa jina
  let (arena, id) = parse_expression("a::u64 + :delta")?;
  let Expr::Binary { op, .. } = arena.expr(id) else {
    unreachable!();
  };
  assert_eq!(op.as_str(), "+");
  Ok(())
}
```

## Ufunuo wa Vitamshi

Uakilishi na usimamizi wa data:

- `SELECT`: `WITH [RECURSIVE]`, michakato ya seti, makundi ya seti, madirisha, `ORDER BY`/`LIMIT`/`FETCH`, ulinzi wa mstari, vitendo vya `FROM`, `WITH ORDINALITY`, na `ROWS FROM`.
- Opereta za vekta `<->`, `<=>`, `<#>`, `<+>` zinatambuliwa kwa utaratibu wa opereta za jumla na zinaweza kuonekana katika nguzo lengo, `WHERE`, na `ORDER BY`.
- `INSERT`: safari nyingi za `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- PG 19 `DO SELECT` udhibiti wa muundo: ukosefu wa `RETURNING`, ukosefu wa lengo la kurekebisha, au mgongano wa jina la kufupisha la `RETURNING WITH` zote zinarudisha `42601` wakati wa uchambuzi; ikinukodhiwa upande mmoja tu, jina la kufupisha kilichodidimishwa kinagongana na `old`/`new` chaguo-msingi upande mwingine pia hutoa kosa.
- `UPDATE`: uwandishaji wa `SET`, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, muungano wa chanzo, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/njia/`PROGRAM`, chanzo cha utafutisho, na umbo zote za chaguo.

DDL na haki:

- `CREATE/ALTER/DROP ORG`, `USE ORG`, na vigezo vya kikatiba kama `org` kupitia `SET`/`SHOW`/`RESET`.
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- Vidhibiti vya nguzo, vidhibiti vya jedwali, hisi kuu/hisi ya nje, `CHECK`, `DEFAULT`, `GENERATED ... AS (...)` yenye `STORED`/`VIRTUAL`, `UNIQUE NULLS [NOT] DISTINCT`, na nguzo za utambulisho.
- `INDEX` yenye `UNIQUE`, `CONCURRENTLY`, `INCLUDE`, indeksi sehemu, na njia za kufikia, ikiwa ni pamoja na vikundi vya vitambuzi vya `vector_l2_ops`, `vector_cosine_ops`, na `vector_ip_ops` vya `hnsw`/`ivfflat`.
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (orodha ya nguzo na `WHERE`), `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: mlongo wa uunganishaji, orodha ya utoaji, `REFRESH`, `ENABLE`/`DISABLE`, na chaguo.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- Usalama wa kiwango cha safu: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

Udhibiti na utambuzi:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- `EXPLAIN` yenye `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV`, na chaguo za `FORMAT`, pamoja na `DO $$ ... $$`.
- Amri za rasilimali: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

Vitambo vya PostgreSQL ambavyo havijundwa kwa upo mtu (k.m., `REINDEX`) hulinda maneno yao ya msingi na eneo lao kama `Stmt::Generic` baada ya kupita ukaguzi wa usawa wa mabano; vitambo visivyo sahiya yanayozinduliwa na neno lisilofahamika au namba hukiakishwa kama makosa.

Protokoli ya upitishaji wa walsender inachanganuliwa kupitia chanzo maalum cha kuingia kinachopitisha lexer ya SQL, ikiwa na `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT`, na `START_REPLICATION`.

## Vikao

### Vingira

- `parse`: Huchanganuza vitambo vingi vilivyotenganishwa na `;` na hurudusha `Parsed` (`AstArena` pamoja na orodha ya `StmtId` za kiwango cha juu).
- `parse_with`: Huchanganuza vitambo vingi kulingana na `ParseOpt`; kikomo cha kina cha rekursheni hupunguzwa.
- `parse_expression`: Huchanganuza mifumo moja na hurudusha arena na `ExprAstId`.
- `parse_expression_with`: Huchanganuza mifumo moja kulingana na `ParseOpt`.
- `parse_replication_cmd`: Huchanganuza agizo la upitishaji la walsender na hurudusha `ReplicationCmd`.
- `Lexer`: Hutolea `Token` moja kwa moja.
- `lookup`: Huchunguza jedwali la maneno ya msingi la wakati wa kusawazishia.

### Vikundi vya nodi

- `AstArena`: Kundi moja la nodi na kundi la viungo vya nodi ndogo; `push`, `push_expr`, `push_stmt`, `push_list`.
- `StmtId`, `ExprAstId`, `NodeId`: Mishale ya fahamu `u32`; `Span` huandika mada ya baiti.
- `NodeList`: Mada iliyoshikamana ya nodi ndogo; `list_slice` na `list_iter` havihitaji kugawa hifadhi.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseOrg`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify`, na `Generic`.

### Mifumo

- `Expr`: Maelfisho ya nguzo, halijadili, vipengele, vitendo vya mwanja mmoja/wili, vigezeko vya koo la `IS`, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, kubadilisha aina, viashiria vya chini, uchaguzi wa uga, vitegemeo vya kazi, `CASE`, mifupa, mjenzi wa safu, maswali ya chini, `EXISTS`, `COLLATE`, `AT TIME ZONE`, na `DEFAULT`.
- `TypeName`: Majina yaliyofafanuliwa, marekebisho ya aina, vipimo vya mifupa, na `SqlType` iliyochanganuliwa.

### Matoleo

- `Error`: Aina, ujumbe, mstari, nguzo, na nafasi ya baiti; `sqlstate` hurudusha `42601`, `54001`, au `22025`; `to_pg_diag` inajumuisha nafasi ya mtandaoni.
- Ikiwa kina cha kusongesha kizidi `ParseOpt::max_depth` (chaguo msingi 192; thamani ya sifuri inarejesha chaguo msingi), `stack depth limit exceeded` inarudishwa.

## Lile la marejeeshi

Vipimaji vya mwingiliano hukosa vitongozo vyote vya Tier-1 kutoka `tool/pg_manifest.json` na kuchambua sentensi zote kwenye `pg/src/test/regress/sql` kimvuti kimvuti.

Ni mifano hasi tu iliyowekwa alama kama kosa katika `expected`, pamoja na vipande vya fixture visivyotumwa kamari kwa server—kama vile kunusurisha vigezo vya psql (`:name`) na amri za bufa ya query `\p`/`\r`—inayopuuzwa; sentensi zote zilizobaki za Tier-1 lazima zichambuliwe bila kosa chochote.
