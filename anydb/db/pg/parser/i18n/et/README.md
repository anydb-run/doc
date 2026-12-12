# anydb_parser

PostgreSQL 19 SQL-i front-end: ühe läbikäiguga DFA-sõnamurdja, lame `AstArena` ja rekursiivse langemisega analüüsija.

Toetab päringuid, DML-i, DDL-i, õigusi, transaksioone, diagnostikalauseid, mitmekasutajalaiendusi ja loogilise replikatsiooni käske ning pakub `i8`..`u128` laiendatud täisarvutüüpe ja `$n` ning `:name` parameetreid.

Identifikaatorid ja literaalid laenatakse otse lähtekoodist, võtmesõnad liigitatakse kompileerimisaegse `phf` tabeli abil; lausete, avaldiste ja klauslite sõlmed paiknevad järjestikus sõlmepoolis ning neile viidatakse `StmtId`, `ExprAstId` ja `NodeList` abil, üksik sõlm ei tekita `Box` ega pesastatud `Vec`.

## Kasutamine

Päringu parsimine ning CTE-de ja hulgatehete kontrollimine:

```rust
use anydb_parser::{Node, SetExpr, parse};

fn main() -> anydb_parser::Result<()> {
  // Rekursiivse CTE parsimine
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

DML-i parsimine ning konfliktide käsitlemise ja `RETURNING`-i kontrollimine:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // Mitmerealised VALUES, ON CONFLICT ja RETURNING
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

Ainult avaldiste parsimisel kasutatakse `parse_expression`-it:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // Laiendatud tüübid ja nimelised parameetrid
  let (arena, id) = parse_expression("a::u64 + :delta")?;
  let Expr::Binary { op, .. } = arena.expr(id) else {
    unreachable!();
  };
  assert_eq!(op.as_str(), "+");
  Ok(())
}
```

## Lausete kaetus

Päringud ja andmetöötlus:

- `SELECT`: `WITH [RECURSIVE]`, hulgatehted, grupeerimishulgad, aknad, `ORDER BY`/`LIMIT`/`FETCH`, realukud, `FROM`-funktsioonid, `WITH ORDINALITY` ja `ROWS FROM`.
- Vektoroperaatorid `<->`, `<=>`, `<#>` ja `<+>` parsitakse üldiste operaatorite prioriteedi järgi ning neid saab kasutada sihtveerus, `WHERE`-is ja `ORDER BY`-s.
- `INSERT`: mitmerealised `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- PG 19 `DO SELECT` süntaksikontroll: puuduv `RETURNING`, puuduv vahekohtu sihtmärk või `RETURNING WITH` aliase konflikt tagastavad parsimise ajal `42601`; ainult ühe poole muutmisel tekib samuti viga, kui selgesõnaline alias kattub teise poole vaikimisi `old`/`new` nimega.
- `UPDATE`: `SET`-omistus, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, ühendusallikas, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/tee/`PROGRAM`, päringuallikas ja kõik valikuvormid.

DDL ja õigused:

- `CREATE/ALTER/DROP TENANT`, `USE TENANT` ning `SET`/`SHOW`/`RESET` sessiooniparameetrid, sealhulgas `tenant`.
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- Veerupiirangud, tabelipiirangud, primaar- ja võõrvõtmed, `CHECK`, `DEFAULT`, `GENERATED ... AS (...)` `STORED`/`VIRTUAL`, `UNIQUE NULLS [NOT] DISTINCT`, identiteediveerud.
- `INDEX`-i `UNIQUE`, `CONCURRENTLY`, `INCLUDE`, osaindeksid ja juurdepääsumeetodid, sealhulgas `hnsw`/`ivfflat` operaatoriklassid `vector_l2_ops`, `vector_cosine_ops`, `vector_ip_ops`.
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (veergude loend ja `WHERE`), `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: ühendusstring, publikatsioonide loend, `REFRESH`, `ENABLE`/`DISABLE` ja valikud.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- Reatasemeline turvalisus: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

Juhtimine ja diagnostika:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- `EXPLAIN`-i valikud `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` ja `FORMAT` ning `DO $$ ... $$`.
- Struktureeritud tööriistalaused: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

PostgreSQL-i laused, mida ei modelleerita üks-ühele (nt `REINDEX`), säilitavad pärast sulgude paarisuse kontrolli läbimist märksõna ja ulatuse vormis `Stmt::Generic`; tundmatu sõna või numbriga algav ebaseaduslik lause põhjustab otse vea.

walsenderi tekstikopeerimisprotokoll analüüsitakse eraldi sisendpunkti kaudu, möödudes SQL-i sõnatuvastajast, ning see hõlmab `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` ja `START_REPLICATION`.

## Liidesed

### Sisendpunktid

- `parse`: analüüsib `;`-ga eraldatud mitu lauset ja tagastab `Parsed` (`AstArena` ning tipp-tasandi `StmtId`-ide loend).
- `parse_with`: analüüsib mitu lauset vastavalt `ParseOpt`-ile; rekursiooni sügavuse ülempiiri saab vähendada.
- `parse_expression`: analüüsib ühe avaldise ja tagastab areeni ning `ExprAstId`.
- `parse_expression_with`: analüüsib ühe avaldise vastavalt `ParseOpt`-ile.
- `parse_replication_cmd`: analüüsib ühe walsenderi kopeerimiskäsu ja tagastab `ReplicationCmd`.
- `Lexer`: toodab ükshaaval `Token`-e.
- `lookup`: otsib kompilatsiooniaegsest märksõnaloendist.

### Sõlmede basseinid

- `AstArena`: üks sõlmede bassein ja alamsõlmede lingibassein; `push`, `push_expr`, `push_stmt`, `push_list`.
- `StmtId`, `ExprAstId`, `NodeId`: `u32`-indeksiga viited; `Span` salvestab baitide vahemiku.
- `NodeList`: järjestikuste alamsõlmede vahemik; `list_slice` ja `list_iter` ei vaja eraldamist.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseTenant`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` ja `Generic`.

### Avaldised

- `Expr`: veidi viide, liiteraal, parameeter, ühe- või kaheargumendiline operatsioon, `IS`-sarja predikaadid, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, tüübi sundimine, indeks, välja valimine, funktsioonikõne, `CASE`, massiiv, rea konstrueerimine, alampäring, `EXISTS`, `COLLATE`, `AT TIME ZONE`, `DEFAULT`.
- `TypeName`: kvalifitseeritud nimi, tüübimodifikaatorid, massiivi mõõtmed ja analüüsitud `SqlType`.

### Diagnostika

- `Error`: kategooria, sõnum, rida, veerg ja baitide nihe; `sqlstate` tagastab `42601`, `54001` või `22025`, `to_pg_diag` lisab riba asukoha.
- Kui pesastumissügavus ületab `ParseOpt::max_depth`-i (vaikeväärtus 192, null taastab vaikeväärtuse), tagastatakse `stack depth limit exceeded`.

## Regressiooniuksed

Integreerimistestid loevad failist `tool/pg_manifest.json` kõik Tier-1 komplektid ning analüüsivad ükshaaval laused failis `pg/src/test/regress/sql`.

Vahele jäetakse ainult negatiivsed näited, mille `expected` märgis näitab viga, ning psql-i muutujate laienemised (`:name`), `\p`/`\r` päringupuhvri fragmendid ja muud kliendipoolsed kattefragmentid, mida teenusele ei saadeta; kõik ülejäänud Tier-1 laused läbivad analüüsi ilma veata.
