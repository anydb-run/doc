# anydb_parser

PostgreSQL 19 SQL priekinys: vienkartinio skenavimo DFA žodžių analizatorius, plokščia `AstArena` ir nusileidimo žemyn analizatorius.

Apima užklausas, DML, DDL, teises, transakcijas, diagnostinius sakinysčius, daugiatenantiškumo plėtinius ir loginio kopijavimo komandas, taip pat pateikia išplėstinius sveikųjų skaičių tipus `i8`..`u128` bei parametrus `$n` ir `:name`.

Identifikatoriai ir literalai tiesiogiai perimami iš šaltinio kodo, o raktažodžiai klasifikuojami naudojant kompiliacijos metu apdorojamą `phf` lentelę; sakinių, išraiškų ir posakių mazgai laikomi vientisoje mazgų talpykloje ir adresuojami naudojant `StmtId`, `ExprAstId` bei `NodeList`, todėl atskiri mazgai nesukuria nei `Box`, nei įdėtų `Vec`.

## Naudojimas

Užklausos analizavimas ir CTE bei aibės operacijų patikrinimas:

```rust
use anydb_parser::{Node, SetExpr, parse};

fn main() -> anydb_parser::Result<()> {
  // Rekursyvios CTE analizavimas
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

DML analizavimas ir konfliktų apdorojimo bei `RETURNING` patikrinimas:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // Daugi-eilučių VALUES, ON CONFLICT ir RETURNING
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

Kai analizuojamos tik išraiškos, naudojamas `parse_expression`:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // Išplėstiniai tipai ir vardiniai parametrai
  let (arena, id) = parse_expression("a::u64 + :delta")?;
  let Expr::Binary { op, .. } = arena.expr(id) else {
    unreachable!();
  };
  assert_eq!(op.as_str(), "+");
  Ok(())
}
```

## Sakinių aprėptis

Užklausos ir duomenų operacijos:

- `SELECT`: `WITH [RECURSIVE]`, aibės operacijos, grupavimo aibės, langai, `ORDER BY`/`LIMIT`/`FETCH`, eilučių blokavimas, `FROM` funkcijos, `WITH ORDINALITY` ir `ROWS FROM`.
- Vektorių operatoriai `<->`, `<=>`, `<#>` ir `<+>` analizuojami pagal bendrą operatorių prioritetą ir gali būti naudojami tikslinių stulpelių, `WHERE` bei `ORDER BY` kontekstuose.
- `INSERT`: daugi-eilučių `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- PG 19 `DO SELECT` sintaksės kontrolė: jei trūksta `RETURNING`, trūksta sprendimo tikslo arba įvyksta `RETURNING WITH` aliaso konfliktas, analizavimo etape grąžomas kodas `42601`; pakeitus tik vieną pusę, aiškiai nurodytas aliasas, sutapdamas su kitos pusės numatytuoju `old`/`new`, taip pat sukelia klaidą.
- `UPDATE`: `SET` priskyrimai, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, jungiamasis šaltinis, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/kelias/`PROGRAM`, užklausos šaltinis ir visos parinkčių formos.

DDL ir teisės:

- `CREATE/ALTER/DROP TENANT`, `USE TENANT`, taip pat sesijos parametrai, tokie kaip `tenant`, per `SET`/`SHOW`/`RESET`.
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- Stulpelių apribojimai, lentelės apribojimai, pagrindiniai ir išoriniai raktai, `CHECK`, `DEFAULT`, `GENERATED ... AS (...)` su `STORED`/`VIRTUAL`, `UNIQUE NULLS [NOT] DISTINCT`, identifikaciniai stulpeliai.
- `INDEX`: `UNIQUE`, `CONCURRENTLY`, `INCLUDE`, daliniai indeksai ir prieigos metodai, įskaitant `hnsw`/`ivfflat` vektorių operatorių klases `vector_l2_ops`, `vector_cosine_ops`, `vector_ip_ops`.
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (stulpelių sąrašas ir `WHERE`), `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: jungties eilutė, publikacijų sąrašas, `REFRESH`, `ENABLE`/`DISABLE` ir parinktys.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- Eilučių lygio saugumas: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

Valdymas ir diagnostika:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- `EXPLAIN` parinktys: `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` ir `FORMAT`, taip pat `DO $$ ... $$`.
- Struktūriniai įrankio sakiniai: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

PostgreSQL instrukcijos, kurios nėra modeliuojamos atskirai (pvz., `REINDEX`), sėkmingai patikrinus skliaustų poravimą, išsaugomos kaip `Stmt::Generic` kartu su raktažodžiais ir jų apimtimi; netinkamos instrukcijos, prasidedančios nežinomu žodžiu arba skaičiumi, sukelia klaidą.

walsender tekstinio kopijavimo protokolas analizuojamas per atskirą įėjimo tašką, apeinant SQL žodžių analizatorių, ir apima `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` bei `START_REPLICATION`.

## Sąsajos

### Įėjimo taškai

- `parse`: analizuoja keliomis `;` atskirtas instrukcijas ir grąžina `Parsed` (`AstArena` ir viršutinio lygio `StmtId` sąrašą).
- `parse_with`: analizuoja kelias instrukcijas pagal `ParseOpt` ir leidžia sumažinti rekursijos gylio viršutinę ribą.
- `parse_expression`: analizuoja vieną išraišką ir grąžina areną bei `ExprAstId`.
- `parse_expression_with`: analizuoja vieną išraišką pagal `ParseOpt`.
- `parse_replication_cmd`: analizuoja vieną walsender kopijavimo komandą ir grąžina `ReplicationCmd`.
- `Lexer`: po vieną generuoja `Token`.
- `lookup`: atlieka paiešką kompiliacijos metu sudarytame raktažodžių sąraše.

### Mazgų baseinai

- `AstArena`: vienas mazgų baseinas ir vaizinių mazgų nuorodų baseinas; `push`, `push_expr`, `push_stmt`, `push_list`.
- `StmtId`, `ExprAstId`, `NodeId`: `u32` indekso rankenos; `Span` fiksuoja baitų intervalą.
- `NodeList`: gretimi vaizinių mazgų intervalai; `list_slice` ir `list_iter` nereikalauja atskyrimo.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseTenant`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` ir `Generic`.

### Išraiškos

- `Expr`: stulpelio nuoroda, literolas, parametras, vienarankis/dviejų rankų operacija, `IS` serijos predikatai, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, tipo konvertavimas, indeksas, lauko pasirinkimas, funkcijos kvietimas, `CASE`, masyvas, eilutės konstravimas, subklausimas, `EXISTS`, `COLLATE`, `AT TIME ZONE`, `DEFAULT`.
- `TypeName`: kvalifikuotas pavadinimas, tipo modifikatoriai, masyvo matmenys ir išanalizuotas `SqlType`.

### Diagnostika

- `Error`: kategorija, pranešimas, eilutė, stulpelis ir baitų poslinkis; `sqlstate` grąžina `42601`, `54001` arba `22025`, o `to_pg_diag` priduria vietą sistemoje.
- Įsiterpimo gylis, viršijantis `ParseOpt::max_depth` (numatytoji vertė 192, nulinė vertė atkuria numatytąją), grąžina `stack depth limit exceeded`.

## Regresinės patikros kontrolė

Integruotieji testai įkelia visus Tier-1 rinkinius iš `tool/pg_manifest.json` ir po vieną analizuoja `pg/src/test/regress/sql` esančias instrukcijas.

Praleidžiami tik neigiami pavyzdžiai, kurių `expected` žyma nurodo klaidą, taip pat psql kintamųjų išplėtimai (`:name`) ir `\p`/`\r` užklausų buferio fragmentai, kurie nesiunčiami į serverį; visos kitos Tier-1 instrukcijos analizuojamos be klaidų.
