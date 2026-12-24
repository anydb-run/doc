# anydb_parser

PostgreSQL 19 SQL-i esiosas: ühe läbimänguga DFA-leksikanalüsaator, lapik `AstArena` ning rekursiivse languse parser.

Kattab päringud, DML-i, DDL-i, õigused, transaktioonid, diagnostikaütlused, mitmeorganisatsiooni laiendused ja loogilise replikatsiooni käsud; toetab laiendatud täisarvutüüpe `i8`-st kuni `u128`-ni ning parameetreid `$n` / `:name`.

Identifikaatorid ja liitrid laenutatakse otse lähtekoodist; võimsõnad liigitatakse kompilatsiooniaegse `phf`-tabeli abil. Ütluste, avaldiste ja lauseteliste sõlmed paiknevad ühes järjestikus sõlmedepaagis ning neile viidatakse `StmtId`, `ExprAstId` ja `NodeList` kaudu; ühele sõlmemale ei eraldata `Box`-e ega kasutata pesastatud `Vec`-i.

## Kasutamine

Parsige päring ja kontrollige CTE-d ning hulgitegevusi:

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

Parsige DML ning kontrollige konfliktide käitlemist ja `RETURNING`-i:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // Mitmerida VALUES, ON CONFLICT ja RETURNING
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

Kasutage avaldiste ainult parsimiseks `parse_expression`-i:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // Laiendatud tüübid ja nimetatud parameetrid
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

- `SELECT`: `WITH [RECURSIVE]`, hulgitegevused, grupihulgad, aknad, `ORDER BY`/`LIMIT`/`FETCH`, ridade lukustamine, `FROM`-funktsioonid, `WITH ORDINALITY` ja `ROWS FROM`.
- Vektorioperaatorid `<->`, `<=>`, `<#>` ja `<+>` parsitakse üldiste operaatorite prioriteedireeglite kohaselt ning võivad esineda sihtveergudes, `WHERE`-osas ja `ORDER BY`-osas.
- `INSERT`: mitmeraudne `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- PG 19 `DO SELECT` süntaksivärav: puuduv `RETURNING`, puuduv arbitraažisurmärk või `RETURNING WITH`-i aliasite konflikt põhjustavad parsimisetapis veakoodi `42601`; kui ümberkirjutatakse ainult üht poolt, põhjustab vea ka selge alias, mis on vastuolus teise poole vaikimisi `old`/`new`-iga.
- `UPDATE`: `SET` määramine, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, ühendamise allikas, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/polüü/`PROGRAM`, päringu andmeallikas ning kõik valikuvormid.

DDL ja õigused:

- `CREATE/ALTER/DROP ORG`, `USE ORG` ning sessiooniparameetrid, mida seadistatakse `SET`/`SHOW`/`RESET` kaudu (nt `org`).
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- veerutingimused, tabelitingimused, põhivõti/võõrvõti, `CHECK`, `DEFAULT`, `GENERATED ... AS (...)` koos `STORED`/`VIRTUAL`-iga, `UNIQUE NULLS [NOT] DISTINCT` ning identifitseerimisveerud.
- `INDEX` koos `UNIQUE`-, `CONCURRENTLY`- ja `INCLUDE`-valikuga, osalised indeksid ning juurdepääsuviisid (sh `hnsw`/`ivfflat` operaatorklassid `vector_l2_ops`, `vector_cosine_ops` ja `vector_ip_ops`).
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (veeruloend ja `WHERE`) ning `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: ühendusstring, publikatsioonide loend, `REFRESH`, `ENABLE`/`DISABLE` ning valikud.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- Ridade tasemel turve: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

Juhtimine ja diagnostika:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- `EXPLAIN` koos valikutega `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` ja `FORMAT`, samuti `DO $$ ... $$`.
- kasutuslaused: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

PostgreSQLi laused, mida ei ole eraldi modelleeritud (nt `REINDEX`), säilitatakse sulgude sobituse kontrolli läbimisel oma võtmesõna ja ulatuse alusel kujul `Stmt::Generic`; kehtetud laused, mis algavad tundmatu sõna või numbriga, lükatakse veana tagasi.

walsenderi tekstikopeerimisprotokolli analüüsitakse spetsiaalse sisendpunkti kaudu, mis möödub SQL-i leksiksanalüüsist ja hõlmab `IDENTIFY_SYSTEM`i, `TIMELINE_HISTORY`i, `CREATE_REPLICATION_SLOT`i, `DROP_REPLICATION_SLOT`i ja `START_REPLICATION`i.

## Liidesed

### Sisendpunkt

- `parse`: analüüsib mitu `;`-ga eraldatud lauset ja tagastab ühe `Parsed` (mis sisaldab üht `AstArena`-d ning tipp-tasandi `StmtId`-de loendit).
- `parse_with`: analüüsib mitu lauset vastavalt `ParseOpt`-ile; võimaldab vähendada rekursioonisügavuse piirangut.
- `parse_expression`: analüüsib ühe avalduse ja tagastab areeni ning ühe `ExprAstId`-i.
- `parse_expression_with`: analüüsib ühe avalduse vastavalt `ParseOpt`-ile.
- `parse_replication_cmd`: analüüsib walsenderi replikatsioonikäsku ja tagastab `ReplicationCmd`.
- `Lexer`: väljastab `Token`i üks ühe järgi.
- `lookup`: Küsib koondamise aja märksõnataublit.

### Sõlme paakid

- `AstArena`: ühe sõlme puhver ja alamsõlmede lingipuhver; pakub meetodeid `push`, `push_expr`, `push_stmt`, `push_list`.
- `StmtId`, `ExprAstId`, `NodeId`: `u32` indeksi viited; `Span` registreerib baitide vahemiku.
- `NodeList`: järjestikuste alamsõlmede vahemik; `list_slice` ja `list_iter` ei vaja mäluallokeerimist.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseOrg`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` ja `Generic`.

### Avaldised

- `Expr`: veerusõlm, liiteraal, parameter, ühe- või kaearvutus, `IS`-rühma predikaadid, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, tüübi teisendamine, indeks, väljavalik, funktsioonikõne, `CASE`, massiiv, rea konstruktor, alampäring, `EXISTS`, `COLLATE`, `AT TIME ZONE` ja `DEFAULT`.
- `TypeName`: kvalifitseeritud nimi, tüübi modifikaatorid, massiivi mõõtmed ning parsitud `SqlType`.

### Diagnostika

- `Error`: kategooria, sõnum, read, veerg ja baitide offset; `sqlstate` tagastab `42601`, `54001` või `22025`; `to_pg_diag` sisaldab asukohateavet.
- Kui pesastumissügavus ületab `ParseOpt::max_depth`-i (vaikeväärtus 192; nulliväärtus taastab vaikeväärtuse), tagastatakse `stack depth limit exceeded`.

## Regressioonivärav

Integreerimistest laadib `tool/pg_manifest.json`-ist kõik esimese taseme testikomplektid ning parsib järjepidevalt iga lauset failis `pg/src/test/regress/sql`.

Jäetakse vahele ainult need negatiivsed näited, mis on `expected`-is märgitud vigadeks, samuti need fikstuuriosad, mida ei saadeta kunagi serverile (nt psql-i muutujate laienemised (`:name`) ja `\p`/`\r` päringupuhvri käsud); kõik ülejäänud esimese taseme laused peavad läbima parsimise ilma ühegi veata.
