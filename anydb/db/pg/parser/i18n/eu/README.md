# anydb_parser

PostgreSQL 19 SQL aurrealde-a: pas bakarreko DFA lexikaria, `AstArena` laua eta beherakada errekurtsiboko analisatzailea.

Kontsultak, DML, DDL, baimenak, transakzioak, diagnostiko-esaldiak, erakunde anitzeko hedapenak eta erreplikazio logikoko aginduak estutzen ditu; `i8`-tik `u128`-ra bitarteko zenbaki osoko mota hedatuak eta `$n` / `:name` parametroak onartzen ditu.

Identifikatzaileak eta literalak zuzenean mailegu hartzen dira iturri-kodeetik; gako-hitzak konpilazio-denborako `phf` taula baten bidez sailkatzen dira. Esaldi-, adierazpen- eta klausula-nodoak nodo-puntu jarraitu batean bizi dira, eta `StmtId`, `ExprAstId` eta `NodeList` bidez helbideratzen dira; nodo bakar bati ez zaio `Box` bat esleitzen, ezta `Vec` nestaturik ere.

## Erabilera

Kontsulta analisatu eta CTEak eta multzo-operazioak egiaztatu:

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

DML analisatu eta gatazken kudeaketa eta `RETURNING` egiaztatu:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // VALUES anitz-lerrokoak, ON CONFLICT eta RETURNING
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

Adierazpenak soilik analisatzeko `parse_expression` erabili:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // Motak eta izendatutako parametroak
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

- `SELECT`: `WITH [RECURSIVE]`, multzo-operazioak, multzo-bildumak, leihoak, `ORDER BY`/`LIMIT`/`FETCH`, lerroen blokeoa, `FROM` funtzioak, `WITH ORDINALITY` eta `ROWS FROM`.
- Bektore-operadoreak `<->`, `<=>`, `<#>` eta `<+>` operadoreen lehentasun orokorraren arabera analizatzen dira; helburu-zutabeetan, `WHERE`-n eta `ORDER BY`-n ager daitezke.
- `INSERT`: errenka anitzeko `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- PG 19ko `DO SELECT` sintaxiaren atalasea: `RETURNING` falta denean, arbitraje-helbururik ez dagoenean edo `RETURNING WITH`-ren aliasak gatazka duenean, `42601` itzuliko da analisi-fasean; alde bat bakarrik berridaztean, beste aldeko `old`/`new` lehenetsiekin gatazka duten alias esplizituak ere akatsa eragingo dute.
- `UPDATE`: `SET` esleipena, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, lotura-iturria, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/bideak/`PROGRAM`, datu-iturriak kontsultatzea eta aukera guztien formatuak.

DDL eta baimenak:

- `CREATE/ALTER/DROP ORG`, `USE ORG` eta `SET`/`SHOW`/`RESET` bidez ezarritako saio-parametroak (adibidez, `org`).
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- Zutabe-murrizketak, taula-murrizketak, giltza nagusiak/kanpoko giltzak, `CHECK`, `DEFAULT`, `GENERATED ... AS (...)` `STORED`/`VIRTUAL` aukerekin, `UNIQUE NULLS [NOT] DISTINCT` eta identifikazio-zutabeak.
- `INDEX` `UNIQUE`, `CONCURRENTLY` eta `INCLUDE` aukerekin, indize partzialak eta sarbide-metodoak (`hnsw`/`ivfflat`-eko `vector_l2_ops`, `vector_cosine_ops` eta `vector_ip_ops` operadore-klaseak barne).
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (zutabe-zerrenda eta `WHERE`), eta `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: konexio-kateak, argitalpen-zerrendak, `REFRESH`, `ENABLE`/`DISABLE` eta aukerak.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- Lerro-mailako segurtasuna: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

Kontrola eta diagnostikak:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- `EXPLAIN` `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` eta `FORMAT` aukerekin, eta `DO $$ ... $$`.
- Esaldi erabilgarriak: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN` eta `DISCARD`.

Modu independentean modelatu gabeko PostgreSQL esaldiak (adibidez, `REINDEX`) parentesiak parekatuz egiaztatu ondoren, haien gako-hitza eta eskualdearekin `Stmt::Generic` gora gordetzen dira; ezagutzen ez diren hitzekin edo zenbakiekin hasten diren esaldi baliogabeak akats gisa baztertzen dira.

walsender protokoloaren erreplikazio testua sarrera berezi baten bidez analizatzen da; sarrera horrek SQL lexikaria inguratzen du, eta `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` eta `START_REPLICATION` hartzen ditu barne.

## Interfazeak

### Sarrerak

- `parse`: `;` bidez bereizitako esaldi anitz analizatzen ditu, eta `Parsed` bat itzultzen du (`AstArena` bat eta goi-mailako `StmtId` zerrenda bat barne).
- `parse_with`: esaldi anitz analizatzen ditu `ParseOpt` arabera; errekurtsio-sakonera-muga jaits daiteke.
- `parse_expression`: adierazpen bakarra analizatzen du, eta arena bat eta `ExprAstId` bat itzultzen ditu.
- `parse_expression_with`: adierazpen bakarra analizatzen du `ParseOpt` arabera.
- `parse_replication_cmd`: walsender erreplikazio-aginduak analizatzen ditu, eta `ReplicationCmd` bat itzultzen du.
- `Lexer`: `Token` banakaba ematen du.
- `lookup`: konpilazio-momentuko hitz-gako taula konsultatzen du.

### Nodo polak

- `AstArena`: nodo-puntu bakarra eta azpinozoen esteka-puntua; `push`, `push_expr`, `push_stmt` eta `push_list` metodoak eskaintzen ditu.
- `StmtId`, `ExprAstId` eta `NodeId`: `u32` indizeko heldulekuak; `Span` batek byte-tartea erregistratzen du.
- `NodeList`: azpinozoen tarteen jarraitua; `list_slice` eta `list_iter` memoria-esleipenik gabe erabil daitezke.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseOrg`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` eta `Generic`.

### Adierazpenak

- `Expr`: zutabe-erreferentziak, literalak, parametroak, eragiketa unarioak/binarioak, `IS` familiako predikatuak, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, mota-eraldaketak, azpiindizeak, eremuen hautaketak, funtzio-deiturak, `CASE`, arrayak, ilara-egileak, azpikontsultak, `EXISTS`, `COLLATE`, `AT TIME ZONE` eta `DEFAULT`.
- `TypeName`: izen kualifikatuak, mota-modifikatzaileak, array-dimentsioak eta analisatutako `SqlType`.

### Diagnostikoak

- `Error`: kategoria, mezua, lerro-zenbakia, zutabe-zenbakia eta byte-desplazamendua; `sqlstate`-k `42601`, `54001` edo `22025` itzultzen du; `to_pg_diag`-k kokapen-informazioa barne hartzen du.
- Nestaketa-sakonerak `ParseOpt::max_depth` gainditzen badu (balio lehenetsia 192 da; zero balioak lehenetsia berreskuratzen du), `stack depth limit exceeded` itzultzen da.

## Erregresio-gatea

Integrazio-probak `tool/pg_manifest.json`-tik lehen mailako proba-suite guztiak kargatzen ditu, eta `pg/src/test/regress/sql`-ko esaldi bakoitza banan-banan analisatzen du.

`expected`-en akats gisa markatutako adibide negatiboak soilik saltatzen dira, baita inoiz zerbitzariari bidaliko ez diren fixture-zatiak ere (adib., psql-en aldagaien hedapena (`:name`) eta `\p`/`\r` kontsulta-buferraren aginduak); gainerako lehen mailako esaldi guztiek analisi-proba gainditu behar dute, hutsikerarik gabe.
