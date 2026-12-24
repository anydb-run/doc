# anydb_parser

PostgreSQL 19 SQL front-endas: vieno praėjimo DFA leksikatorius, plokščia `AstArena` ir rekursyvio nusileidimo analizuotojas.

Apima užklausas, DML, DDL, teises, transakcijas, diagnostines instrukcijas, kelių organizacijų plėtinius ir loginio kopijavimo komandas; palaiko praplėstus sveikųjų skaičių tipus nuo `i8` iki `u128` bei `$n` / `:name` parametrus.

Identifikatoriai ir literalai tiesiogiai skolinami iš šaltinio kodo; raktažodžiai klasifikuojami naudojant kompiliacijos metu generuotą `phf` lentelę. Instrukcijų, išraiškų ir posakių mazgai laikomi vientisoje mazgų talpykloje ir adresuojami per `StmtId`, `ExprAstId` bei `NodeList`; atskiram mazgui neskiriamas `Box` ir nenaudojami įterpti `Vec`.

## Naudojimas

Analizuoti užklausą ir patikrinti CTE bei aibines operacijas:

```rust
use anydb_parser::{Node, SetExpr, parse};

fn main() -> anydb_parser::Result<()> {
  // Išskaidykite rekursinę CTE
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

Analizuoti DML ir patikrinti konfliktų apdorojimą bei `RETURNING`:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // Kelių eilučių VALUES, ON CONFLICT ir RETURNING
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

Analizuojant tik išraišką, naudoti `parse_expression`:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // Praplėsti tipai ir vardiniai parametrai
  let (arena, id) = parse_expression("a::u64 + :delta")?;
  let Expr::Binary { op, .. } = arena.expr(id) else {
    unreachable!();
  };
  assert_eq!(op.as_str(), "+");
  Ok(())
}
```

## Teiginių apimtis

Užklausos ir duomenų tvarkymas:

- `SELECT`: `WITH [RECURSIVE]`, aibinės operacijos, grupavimo aibės, langai, `ORDER BY`/`LIMIT`/`FETCH`, eilučių fiksavimas, `FROM` funkcijos, `WITH ORDINALITY` ir `ROWS FROM`.
- Vektoriniai operatoriai `<->`, `<=>`, `<#>`, `<+>` analizuojami pagal bendrą operatorių prioritetą ir gali būti naudojami rezultatų stulpeliuose, `WHERE` bei `ORDER BY`.
- `INSERT`: kelių eilučių `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- PG 19 `DO SELECT` sintaksinis valdymas: jei trūksta `RETURNING`, nenurodytas tikslas arba kyla `RETURNING WITH` aliaso konfliktas, analizuojant grąžinamas kodas `42601`; kai perrašoma tik viena pusė, aiškus aliasas, prieštaraujantis kitos pusės numatytajam `old`/`new`, taip pat sukelia klaidą.
- `UPDATE`: `SET` priskyrimas, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, sujungimo šaltinis, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/kelias/`PROGRAM`, duomenų šaltinis pagal užklausą ir visos parinkčių formos.

DDL ir privilegijos:

- `CREATE/ALTER/DROP ORG`, `USE ORG` bei per `SET`/`SHOW`/`RESET` nustatomi sesijos parametrai (pvz., `org`).
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- Stulpelių ir lentelių apribojimai, pagrindiniai/išoriniai raktai, `CHECK`, `DEFAULT`, `GENERATED ... AS (...)` su `STORED`/`VIRTUAL`, `UNIQUE NULLS [NOT] DISTINCT` bei identifikaciniai stulpeliai.
- `INDEX` su `UNIQUE`, `CONCURRENTLY`, `INCLUDE`, daliniai indeksai ir prieigos metodai (įskaitant `hnsw`/`ivfflat` operatorių klases `vector_l2_ops`, `vector_cosine_ops` bei `vector_ip_ops`).
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (stulpelių sąrašas ir `WHERE`), `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: ryšio eilutė, publikacijų sąrašas, `REFRESH`, `ENABLE`/`DISABLE` ir parinktys.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- Eilutinės lygio saugumas: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

Valdymas ir diagnostika:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- `EXPLAIN` su `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` ir `FORMAT` parinktimis, taip pat `DO $$ ... $$`.
- Praktinės instrukcijos: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

PostgreSQL instrukcijos, kurios nėra modeliuojamos atskirai (pvz., `REINDEX`), patikrinus skliaustų atitikmeningumą, išsaugomos kaip `Stmt::Generic` kartu su savo raktažodžiu ir apimtimi; negaliojančios instrukcijos, prasidedančios nežinomu žodžiu arba skaičiumi, atmetamos kaip klaida.

walsender tekstinio kopijavimo protokolas analizuojamas per specialų įėjimo tašką, kuris apeina SQL leksikatorių ir apima `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` bei `START_REPLICATION`.

## Sąsajos

### Įėjimo taškai

- `parse`: analizuojamos kelios semikolonu atskirtos instrukcijos, grąžinamas vienas `Parsed` (apimantis `AstArena` ir aukščiausio lygio `StmtId` sąrašą).
- `parse_with`: pagal `ParseOpt` analizuojamos kelios instrukcijos; galima sumažinti rekursijos gylio ribą.
- `parse_expression`: analizuojama viena išraiška, grąžinami arenos ir vienas `ExprAstId`.
- `parse_expression_with`: pagal `ParseOpt` analizuojama viena išraiška.
- `parse_replication_cmd`: analizuojama walsender kopijavimo komanda, grąžinamas vienas `ReplicationCmd`.
- `Lexer`: po vieną išveda `Token`.
- `lookup`: Įkaroja suderinimo metu sukurtą raktinių žodžių lentelę.

### Mazgų pool'ai

- `AstArena`: vientisa mazgų talpykla ir vaikinių mazgų nuorodų talpykla; teikia metodus `push`, `push_expr`, `push_stmt` ir `push_list`.
- `StmtId`, `ExprAstId`, `NodeId`: `u32` indekso rankenos; `Span` fiksuoja baitų intervalą.
- `NodeList`: vientisas vaikių mazgų intervalas; `list_slice` ir `list_iter` nereikalauja atminties skyrimo.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseOrg`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` ir `Generic`.

### Išraiškos

- `Expr`: stulpelio nuorodos, literalai, parametrai, vienarė / dvinarė aritmetika, `IS` šakos predikatai, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, tipų konvertavimas, indeksavimas, lauko pasirinkimas, funkcijų kvietimai, `CASE`, masyvai, eilučių konstruktoriai, paklausimai, `EXISTS`, `COLLATE`, `AT TIME ZONE` ir `DEFAULT`.
- `TypeName`: kvalifikuoti pavadinimai, tipo modifikatoriai, masyvų matmenys ir išanalizuotas `SqlType`.

### Diagnostika

- `Error`: kategorija, pranešimas, eilutės numeris, stulpelio numeris ir baitų poslinkis; `sqlstate` grąžina `42601`, `54001` arba `22025`; `to_pg_diag` apima vietos informaciją.
- Jei įterpimo gylis viršija `ParseOpt::max_depth` (numatytoji vertė – 192; nulinė vertė atkuria numatytąją vertę), grąžinama `stack depth limit exceeded`.

## Regreso vartai

Integruotasis testas iš `tool/pg_manifest.json` įkelia visus pirmojo lygio testų rinkinius ir po vieną išanalizuoja kiekvieną `pg/src/test/regress/sql` instrukciją.

Praleidžiami tik neigiami pavyzdžiai, pažymėti kaip klaidingi `expected`, bei tie fiksavimo fragmentai, kurie niekada nesiunčiami į serverį (pvz., psql kintamųjų išplėtimas (`:name`) ir `\p`/`\r` užklausų buferio komandos); visos kitos pirmojo lygio instrukcijos turi būti sėkmingai išanalizuotos – jokių klaidų.
