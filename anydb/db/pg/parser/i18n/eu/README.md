# anydb_parser

PostgreSQL 19 SQL aurrealdea: pasada-erdikoa DFA lexikoa, laukitxo `AstArena` eta deskentso rekurtsibo parseatzailea.

Kontsakatzen ditu kontsultak, DML, DDL, pribilegioak, transakzioak, diagnostiko-adierazpenak, multi-org hedapenak eta errepikazio logiko aginduak, `i8`..`u128` zenbaki oso mota hedatuak eta `$n` / `:name` parameteri batekin.

Identifikatzaileak eta literalak iturburutik zuzenean mailegaturik daude; gakoenak konpilazio-une `phf` taula bidez klasifikatzen dira. Azalpen-, adierazpen- eta klauzula-nodoak `StmtId`, `ExprAstId` eta `NodeList` bidez helbideztatutako nodo-pool jarraian daude; ez du nodo bategatik `Box` edo sartu `Vec` banatzen.

## Erabilera

Parseatu kontsulta bat eta begiratu CTEak eta multzo eragiketak:

```rust
use anydb_parser::{Node, SetExpr, parse};

fn main() -> anydb_parser::Result<()> {
  // Parseatu CTE rekurtsibo bat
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

Parseatu DML eta begiratu gatazka kudeaketa eta `RETURNING`:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // Lerro askoko VALUES, ON CONFLICT eta RETURNING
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

Erabili `parse_expression` adierazpenak soilik parseatzen direnean:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // Mota hedatuak eta izendatutako parameteriak
  let (arena, id) = parse_expression("a::u64 + :delta")?;
  let Expr::Binary { op, .. } = arena.expr(id) else {
    unreachable!();
  };
  assert_eq!(op.as_str(), "+");
  Ok(())
}
```

## Azalpen estalkia

Kontsultak eta datu manipulazioa:

- `SELECT`: `WITH [RECURSIVE]`, multzo eragiketak, talde-multzoak, leihoak, `ORDER BY`/`LIMIT`/`FETCH`, lerro-blokeoa, `FROM` funtzioak, `WITH ORDINALITY` eta `ROWS FROM`.
- Beztore eragileak `<->`, `<=>`, `<#>`, `<+>` eragile orokor ahalmena bidez parseatzen dira eta helburu-zutabeetan, `WHERE`-n eta `ORDER BY`-n agertu daitezke.
- `INSERT`: errenka anitzeko `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- PG 19 `DO SELECT` sintaxiaren kontrola: `RETURNING` falta bada, arbitzio-objetu falta bada edo `RETURNING WITH` alias-inposadua badu, denak `42601` itzultzen dute analisi-unean; alde bakarra berridatzi bada, beste aldeko lehenetsitako `old`/`new`-ekin bat etortzen den esplizitu aliasak ere akatsa eragiten du.
- `UPDATE`: `SET` esleipena, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, lotura-iturria, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/bidea/`PROGRAM`, kontsulta-iturria eta aukera guztien formak.

DDL eta baimenak:

- `CREATE/ALTER/DROP ORG`, `USE ORG`, eta saio-parametroak, adibidez `org`, `SET`/`SHOW`/`RESET` bidez.
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- Zutabe-murrizketak, taula-murrizketak, lehenengo/suizgo gakoiak, `CHECK`, `DEFAULT`, `STORED`/`VIRTUAL`-ekin `GENERATED ... AS (...)`, `UNIQUE NULLS [NOT] DISTINCT` eta identitate zutabeak.
- `UNIQUE`, `CONCURRENTLY`, `INCLUDE`, erakusle partzialak eta sarbide-metodoak dituen `INDEX`, `hnsw`/`ivfflat`-rako `vector_l2_ops`, `vector_cosine_ops` eta `vector_ip_ops` operadore-klaseak barne.
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (zutabe-zerrenda eta `WHERE`), `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: konektzio-katea, argitalpen-zerrenda, `REFRESH`, `ENABLE`/`DISABLE` eta aukerak.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- Lerro-mailako segurtasuna: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

Kontrola eta diagnostikak:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` eta `FORMAT` aukerekin `EXPLAIN`, eta `DO $$ ... $$` ere.
- Utiletza-igurrak: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

PostgreSQL-eko adierazpenak, banaka modelatzen ez direnak (adib., `REINDEX`), bere hitz-gakoak eta esparrua `Stmt::Generic` gisa mantendu egiten dituzte parentesi parekatze egiaztapena gainditu ondoren; hitz ezezagun edo zenbaki batekin hasten diren adierazpen baliogabeak errore gisa errefusatu egiten dira.

walsender testu bideratze protokoloa SQL lexikaria saltzen duen sarbide-puntu dedikatatu baten bidez analizatzen da, `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` eta `START_REPLICATION` estaltzen dituena.

## Interfazeak

### Sarbide-puntuak

- `parse`: `;`-banatutako adierazpen anitz analizatzen ditu eta `Parsed` itzen du (`AstArena` bat eta goi-mailako `StmtId` lista bat).
- `parse_with`: adierazpen anitz `ParseOpt` arauak jarraituz analizatzen ditu; errekurtsio sakonera muga jaitsi daiteke.
- `parse_expression`: adierazpen bakarra analizatzen du eta arena bat eta `ExprAstId` bat itzen du.
- `parse_expression_with`: adierazpen bakarra `ParseOpt` arauak jarraituz analizatzen du.
- `parse_replication_cmd`: walsender bideratze agindu bat analizatzen du eta `ReplicationCmd` itzen du.
- `Lexer`: `Token`ak bat-bat igortzen ditu.
- `lookup`: konpilazio-momentuko hitz-gako taula konsultatzen du.

### Nodo polak

- `AstArena`: nodo pool bakarra eta azpi-nodo lotura poola; `push`, `push_expr`, `push_stmt`, `push_list`.
- `StmtId`, `ExprAstId`, `NodeId`: `u32` indize-kudeatzaileak; `Span` byte-tarte bat erregistratzen du.
- `NodeList`: azpi-nodo tartea jarraian; `list_slice` eta `list_iter` ez dute eskuraketa eskatzen.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseOrg`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` eta `Generic`.

### Adierazpenak

- `Expr`: zutabe erreferentziak, literalak, parametroak, unario/binario eragiketak, `IS`-familia predikatuak, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, kastas, azpi-indizeak, eremu hautapena, funtzio deiek, `CASE`, matrizeak, ilara eraikitzaileak, azpi-erromatakiak, `EXISTS`, `COLLATE`, `AT TIME ZONE` eta `DEFAULT`.
- `TypeName`: izen kualifikatuak, mota aldagaiak, matrize dimentsioak eta aztertu den `SqlType`.

### Diagnostikoak

- `Error`: kategoria, mezu, ilara, zutabea eta byte- desplazamendua; `sqlstate` `42601`, `54001` edo `22025` itzen du; `to_pg_diag` lineako posizioa barne hartzen du.
- sakabanatze sakonera `ParseOpt::max_depth` gainditzen bada (lehenetsia 192; zero balioa lehenetsia berrezartzen du), `stack depth limit exceeded` itzen da.

## Erregresio ateak

Integrazio-probek `tool/pg_manifest.json`-tik Tier-1eko suite guztiak kargatzen dituzte eta `pg/src/test/regress/sql`-eko emakida bakoitza banaka analizatu egiten dute.

Bakarrik `expected`-ean akats gisa markatutako adibide negatiboak eta zerbitzarira inoiz ez litzateke bidaliko diren fixture fragmentuak—adibidez, psql aldagai hedapenak (`:name`) eta `\p`/`\r` kontsulta-bufel komandoak—saltzen dira; gainerako Tier-1eko emakida guztiek porraturik gabe analizatu behar dute.
