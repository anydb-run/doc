# anydb_parser

PostgreSQL 19 SQL esiosa: ühe läbimise DFA lekser, tasane `AstArena` ja rekursiivse allatõmbamise parser.

Katab päringud, DML, DDL, õigused, transaktsioonid, diagnostikukahud, mitmeorganisatsiooni laiendused ja loogilise replikatsiooni käsud, laiendatud täisarvutüübid `i8`–`u128` vahemikus ning `$n` / `:name` parameetrid.

Tunnused ja literaalid laenatakse otse allikakoodist; võtсõnad klassifitseeritakse kümblaegse `phf` tabeli kaudu. Lause, avaldise ja klausli sõlmed asuvad pidevas sõlme massiivis, mida adresseeritakse `StmtId`, `ExprAstId` ja `NodeList` kaudu; üksik sõlm ei eralda `Box`-i ega sisestatud `Vec`-i.

## Kasutus

Parseeri päringu ja vaata CTE-sid ning hulgatoiminguid:

```rust
use anydb_parser::{Node, SetExpr, parse};

fn main() -> anydb_parser::Result<()> {
  // Parseeri rekursiivset CTE-d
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

Parseeri DML-i ja vaata konflikti käitlemist ning `RETURNING`-i:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // Mitmereahulised VALUES, ON CONFLICT ja RETURNING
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

Kasuta `parse_expression`-i, kui parseerid ainult avaldised:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // Laiendatud tüübid ja nimega parameetrid
  let (arena, id) = parse_expression("a::u64 + :delta")?;
  let Expr::Binary { op, .. } = arena.expr(id) else {
    unreachable!();
  };
  assert_eq!(op.as_str(), "+");
  Ok(())
}
```

## Lause kaetavus

Käsitlused ja andmete manipuleerimine:

- `SELECT`: `WITH [RECURSIVE]`, hulgatoperatsioonid, rühmitushulgad, aknad, `ORDER BY`/`LIMIT`/`FETCH`, ridade lukustamine, `FROM`-funktsioonid, `WITH ORDINALITY` ja `ROWS FROM`.
- Vektoroperatoreid `<->`, `<=>`, `<#>`, `<+>` tõlgendatakse üldise operatoori eelistusega ning need võivad esineda sihtmärgveergudes, `WHERE`-osas ja `ORDER BY`-osas.
- `INSERT`: mitmeraudne `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- PG 19 `DO SELECT` süntaksi piirangud: puuduolev `RETURNING`, puuduolev arbiteerimise siht või `RETURNING WITH` aliase konflikt tagastavad kõik parsimisel veakoodi `42601`; kui ümber kirjutatakse ainult üks pool, tekitab ka silmapaistev alias, mis kokku langeb teisel pool asuva vaikimisi `old`/`new`-ga, vea.
- `UPDATE`: `SET` määramine, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, ühendamise allikas, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/tee/`PROGRAM`, päringu allikas ja kõik valikute vormid.

DDL ja õigused:

- `CREATE/ALTER/DROP ORG`, `USE ORG` ja sessiooniparameetrid, nt `org`, `SET`/`SHOW`/`RESET` kaudu.
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- Veergude piirangud, tabeli piirangud, pea- ja võõrvõtmed, `CHECK`, `DEFAULT`, `GENERATED ... AS (...)` koos `STORED`/`VIRTUAL`-iga, `UNIQUE NULLS [NOT] DISTINCT` ja idendifikatsiooni veerud.
- `INDEX` koos `UNIQUE`, `CONCURRENTLY`, `INCLUDE`, osaindeksid ja juurdepääsiviisid, sealhulgas `vector_l2_ops`, `vector_cosine_ops` ja `vector_ip_ops` operaatoriklassid `hnsw`/`ivfflat` jaoks.
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (veergude nimekiri ja `WHERE`), `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: ühenduse sõne, avaldamiste nimekiri, `REFRESH`, `ENABLE`/`DISABLE` ja valikud.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- Ridade tasemel turve: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

Juhtimine ja diagnostika:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- `EXPLAIN` koos `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` ja `FORMAT` valikutega ning `DO $$ ... $$`.
- Tööriistade laused: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

PostgreSQLi laused, mida ei modelleerita eraldi (nt `REINDEX`), säilitavad oma märksõnad ja ulatusena `Stmt::Generic`-i pärast sulgude paariotsimise valideerimise läbimist; vigased laused, mis algavad tundmatu sõna või numbriga, tagasilülitakse vigadena.

Walsenderi tekstipõhine replikatsiooniprotokoll tõlgendatakse spetsiaalse sisendpunkti kaudu, mis jätab vahele SQL-iksleri, hõlmates `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` ja `START_REPLICATION`.

## Liidesed

### Sisendpunktid

- `parse`: Tõlgendab mitu `;`-märgiga eraldatud lauset ja tagastab `Parsed` (mis on `AstArena` pluss ülemiste taseme `StmtId`ide loetelu).
- `parse_with`: Tõlgendab mitu lauset vastavalt `ParseOpt`-ile; rekursiooni sügavuse piiri on võimalik langetada.
- `parse_expression`: Tõlgendab ühe avaldise ja tagastab areeni ning `ExprAstId`.
- `parse_expression_with`: Tõlgendab ühe avaldise vastavalt `ParseOpt`-ile.
- `parse_replication_cmd`: Tõlgendab walsenderi replikatsiooni käsu ja tagastab `ReplicationCmd`.
- `Lexer`: Väljastab `Token`-id ükshaaval.
- `lookup`: Küsib koondamise aja märksõnataublit.

### Sõlme paakid

- `AstArena`: Üksik sõlme paak ja alam-sõlme lingi paak; `push`, `push_expr`, `push_stmt`, `push_list`.
- `StmtId`, `ExprAstId`, `NodeId`: `u32` indeksi käsitlejad; `Span` salvestab baitide vahemiku.
- `NodeList`: järgnevate alamsõlmude vahemik; `list_slice` ja `list_iter` ei vaja mälu paigutamist.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseOrg`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` ja `Generic`.

### Avaldised

- `Expr`: veeruviited, literaalid, parameetrid, unaar- ja binaaroperatsioonid, `IS`-perekonna predikaadid, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, tüüpide teisendused, alindeksid, väljade valik, funktsioonide väljakutsed, `CASE`, massiivid, ridade konstruktorid, aluuringud, `EXISTS`, `COLLATE`, `AT TIME ZONE` ja `DEFAULT`.
- `TypeName`: kvalifitseeritud nimed, tüübi modifitseerijad, massiivi mõõtmed ja parsitud `SqlType`.

### Diagnostika

- `Error`: kategooria, sõnum, rida, veerg ja baidi nihke; `sqlstate` tagastab `42601`, `54001` või `22025`; `to_pg_diag` sisaldab voo positsiooni.
- Kui sisestussügavus ületab `ParseOpt::max_depth` (vaikimisi 192; nullväärtus taastab vaikimisi väärtuse), tagastatakse `pila sügavuse piir ületatud`.

## Regressiooni värav

Integratsioonitestid laadivad kõik Tier-1 komplektid asukohas `tool/pg_manifest.json` ja parsivad iga avalduse asukohas `pg/src/test/regress/sql` eraldi.

Ainult negatiivsed näited, mis on märgitud vigadena asukohas `expected`, ning testimadala fragmendid, mida kunagi serverile ei saada—nagu psql muutujate laiendused (`:name`) ja `\p`/`\r` päringubufri käsklused—jäetakse vahele; kõik ülejäänud Tier-1 avaldused peavad parsima vigadeta.
