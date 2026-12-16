# anydb_parser

PostgreSQL 19 SQL priekinis langas: vieno eigos DFA žymuoja, plokščias `AstArena` ir rekursinio nusileidimo parseris.

Apima užklausas, DML, DDL, leidimus, transakcijas, diagnostikos teiginius, daugiapadinių organizacijų plėtinius ir loginių kopijavimo komandas, su išplėstais sveikojo skaičiaus tipais nuo `i8`..`u128` bei `$n` / `:name` parametrais.

Identifikatoriai ir reikšmės paimamos tiesiogiai iš šaltinio; raktiniai žodžiai klasifikuojami per kompiliavimo laiko `phf` lentelę. Teiginių, reiškinių ir sakinio mazgai yra tolygioje mazgų grupėje, adresuojamoje per `StmtId`, `ExprAstId` ir `NodeList`; nė vienas atskiras mazgas nepriskiria `Box` ar įdėto `Vec`.

## Naudojimas

Išskaidykite užklausą ir peržiūrėkite CTE bei aibės operacijas:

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

Išskaidykite DML ir peržiūrėkite konfliktų tvarkymą bei `RETURNING`:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // Daugiau eilučių VALUES, ON CONFLICT ir RETURNING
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

Naudokite `parse_expression`, kai skaidote tik reikšmenis:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // Išplėsti tipai ir pavadinti parametrai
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

- `SELECT`: `WITH [RECURSIVE]`, aibės operacijos, gruppavimo aibės, langai, `ORDER BY`/`LIMIT`/`FETCH`, eilutės blokavimas, `FROM` funkcijos, `WITH ORDINALITY` ir `ROWS FROM`.
- Vektoriniai operatoriai `<->`, `<=>`, `<#>`, `<+>` skaidomi su bendrąja operatorių prioriteto tvarka ir gali pasirodyti tikslinėse stulpečiuose, `WHERE` bei `ORDER BY`.
- `INSERT`: kelių eilučių `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- PG 19 `DO SELECT` sinтакsės tikrinimas: trūkstantis `RETURNING`, trūkstantis arbitražo taikinys ar `RETURNING WITH` pseudonimo konfliktas sinтакsės analizės metu grąžina `42601`; kai persirašoma tik viena pusė, eksplicitinis pseudonimas, besidūmantis su numatytąja `old`/`new` kitoje pusėje, taip pat sukelia klaidą.
- `UPDATE`: `SET` priskyrimas, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, sujungimo šaltinis, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/kelias/`PROGRAM`, užklausos šaltinis ir visos parinkčių formos.

DDL ir privilegijos:

- `CREATE/ALTER/DROP ORG`, `USE ORG` ir seanso parametrai, pvz., `org`, per `SET`/`SHOW`/`RESET`.
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- Stulpelio apribojimai, lentelės apribojimai, pirminiai/užsienio raktai, `CHECK`, `DEFAULT`, `GENERATED ... AS (...)` su `STORED`/`VIRTUAL`, `UNIQUE NULLS [NOT] DISTINCT` ir tapatybės stulpeliai.
- `INDEX` su `UNIQUE`, `CONCURRENTLY`, `INCLUDE`, daliniais indeksais ir prieigos metodais, įskaitant `vector_l2_ops`, `vector_cosine_ops` ir `vector_ip_ops` operatorių klases `hnsw`/`ivfflat`.
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (stulpelių sąrašas ir `WHERE`), `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: prisijungimo eilutė, publicacijų sąrašas, `REFRESH`, `ENABLE`/`DISABLE` ir parinktys.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- Eilutinės lygio saugumas: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

Valdymas ir diagnostika:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- `EXPLAIN` su `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` ir `FORMAT` parinktimis, taip pat `DO $$ ... $$`.
- Įrankio sakiniai: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

PostgreSQL sakiniai, kurie nėra individualiai modeliuojami (pvz., `REINDEX`), praėję skliausčių atitikimo patikrinimą, išlaiko savo raktinius žodžius ir apimtį kaip `Stmt::Generic`; netinkami sakiniai, prasidedantys nežinomu žodžiu ar skaičiumi, atmetami kaip klaidos.

walsender teksto replikacijos protokolas skaidomas per skirtą įėjimo tašką, apeinantį SQL leksinį skaituvą, apimantį `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` ir `START_REPLICATION`.

## Sąsajos

### Įėjimo taškai

- `parse`: Skaido kelis `;` atskirtus sakinius ir grąžina `Parsed` (`AstArena` bei aukščiausio lygio `StmtId` sąrašas).
- `parse_with`: Skaido kelis sakinius pagal `ParseOpt`; rekursijos gilio ribą galima sumažinti.
- `parse_expression`: Skaido vieną išraišką ir grąžina areną bei `ExprAstId`.
- `parse_expression_with`: Skaido vieną išraišką pagal `ParseOpt`.
- `parse_replication_cmd`: Skaido walsender replikacijos komandą ir grąžina `ReplicationCmd`.
- `Lexer`: Išveda `Token` elementus po vieną.
- `lookup`: Įkaroja suderinimo metu sukurtą raktinių žodžių lentelę.

### Mazgų pool'ai

- `AstArena`: Vienas mazgų poolas ir mazgelio ryšių poolas; `push`, `push_expr`, `push_stmt`, `push_list`.
- `StmtId`, `ExprAstId`, `NodeId`: `u32` indekso rankenėlės; `Span` fiksuoja baitų intervalą.
- `NodeList`: Nenukertamas mazgelio intervalas; `list_slice` ir `list_iter` nereikalauja paskyros.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseOrg`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` ir `Generic`.

### Išraiškos

- `Expr`: Stulpelio nuorodos, konstantos, parametrai, vienarės/binarinės operacijos, `IS` šeimos predikatai, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, tipų konversijos, indeksai, lauko atranka, funkcijų kvietimai, `CASE`, masyvai, eilučių konstructoriai, podėmenys, `EXISTS`, `COLLATE`, `AT TIME ZONE` ir `DEFAULT`.
- `TypeName`: Kvalifikuoti pavadinimai, tipų modifikatoriai, masyvo matmenys ir su skaidyta `SqlType`.

### Diagnostika

- `Error`: Kategorija, žinutė, eilutė, stulpelis ir baitų poslinkis; `sqlstate` grąžina `42601`, `54001` ar `22025`; `to_pg_diag` įtraukia poziciją tekste.
- Jei įdėmumo gylis viršija `ParseOpt::max_depth` (numatytasis 192; nulinė reikšmė atkuria numatytąją), grąžinama `stack depth limit exceeded`.

## Regresijos slenkstis

Integraciniai testai krauna visus Tier-1 testų rinkinius iš `tool/pg_manifest.json` ir atskirai analizuoja kiekvieną sakinį `pg/src/test/regress/sql`.

Tik neigiami pavyzdžiai, žymimi klaidomis `expected`, bei fiksavimo fragmentai, kurie niekada nėra siunčiami į serverį—pvz., psql kintamųjų išplėtimai (`:name`) ir `\p`/`\r` užlauskos buferio komandos—yra ignoruojami; visi likusieji Tier-1 sakiniai turi būti analizuojami be jokių klaidų.
