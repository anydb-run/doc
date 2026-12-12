# anydb_parser

PostgreSQL 19 SQL interfazea: eskanaldi bakarreko DFA lexikogilea, `AstArena` laua eta beherakada errekurtsiboko analisatzailea.

Kontsultak, DML, DDL, baimenak, transakzioak, diagnostiko-esaldiak, multitenantzia-erlaxapenak eta erreplikazio logikoko aginduak biltzen ditu; halaber, `i8`..`u128` zenbaki oso mota gehigarriak eta `$n` zein `:name` parametroak eskaintzen ditu.

Identifikatzaileak eta literalak zuzenean maileguan hartzen dira kode iturritik, eta gako-hitzak konpilazio-denborako `phf` taularen bidez sailkatzen dira; esaldi-, adierazpen- eta klausula-nodoak nodo-puntu jarraitu batean gordetzen dira, eta `StmtId`, `ExprAstId` eta `NodeList` bidez helbideatzen dira; nodo bakar batek ez du `Box` edo `Vec` nestaturik sortzen.

## Erabilera

Kontsulta analizatu eta CTEak nahiz multzo-operazioak egiaztatu:

```rust
use anydb_parser::{Node, SetExpr, parse};

fn main() -> anydb_parser::Result<()> {
  // CTE errekurtsiboa analizatu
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

DMLa analizatu eta gatazken kudeaketa nahiz `RETURNING` egiaztatu:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // VALUES anitz, ON CONFLICT eta RETURNING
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

Adierazpenak soilik analizatzeko, erabili `parse_expression`:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // Mota gehituak eta izendatutako parametroak
  let (arena, id) = parse_expression("a::u64 + :delta")?;
  let Expr::Binary { op, .. } = arena.expr(id) else {
    unreachable!();
  };
  assert_eq!(op.as_str(), "+");
  Ok(())
}
```

## Esaldien estaldura

Kontsultak eta datuak manipulatzeko aginduak:

- `SELECT`: `WITH [RECURSIVE]`, multzo-operazioak, talde-bildumak, leihoak, `ORDER BY`/`LIMIT`/`FETCH`, lerro-lokalizazioak, `FROM` funtzioak, `WITH ORDINALITY` eta `ROWS FROM`.
- Bektore-operadoreak `<->`, `<=>`, `<#>` eta `<+>` operadore orokorren precedentziaren arabera analizatzen dira, eta helburuko zutabeetan, `WHERE`-an eta `ORDER BY`-an erabil daitezke.
- `INSERT`: an lerroko `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- PG 19 `DO SELECT` sintaxi-arkua: `RETURNING` falta, arbitraje-helburu falta edo `RETURNING WITH`-en alias gatazka, guztiak analisia-unean `42601` itzultzen dute; alde bakarra berridazten denean, alias esplizitua eta beste aldeko `old`/`new` lehenetsiekin izen-berdintasuna badu, akatsa ere ematen du.
- `UPDATE`: `SET` eslepenak, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, iturri-joinketa, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/bidea/`PROGRAM`, kontsulta-iturria eta aukera guztien formatuak.

DDL eta baimenak:

- `CREATE/ALTER/DROP TENANT`, `USE TENANT`, eta `SET`/`SHOW`/`RESET`-en `tenant` bezalako saio-parametroak.
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- Zutabe-murrizketak, taula-murrizketak, giltza primarioak eta kanpokoak, `CHECK`, `DEFAULT`, `GENERATED ... AS (...)`-ko `STORED`/`VIRTUAL`, `UNIQUE NULLS [NOT] DISTINCT`, identifikazio-zutabeak.
- `INDEX`-eko `UNIQUE`, `CONCURRENTLY`, `INCLUDE`, zati-indizeak eta sarbide-metodoak, `hnsw`/`ivfflat`-eko `vector_l2_ops`, `vector_cosine_ops`, `vector_ip_ops` eragile-klaseak barne.
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (zutabe-zerrenda eta `WHERE`), `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: konexio-katea, argitalpen-zerrenda, `REFRESH`, `ENABLE`/`DISABLE` eta aukerak.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- Lerro-mailako segurtasuna: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

Kontrola eta diagnostikoa:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- `EXPLAIN`-eko `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` eta `FORMAT` aukerak, eta `DO $$ ... $$`.
- Egitura-tresnen esaldiak: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

Banan-banan modelatu gabeko PostgreSQL adierazpenak (adibidez `REINDEX`) parentesi-bikoteen egiaztapena gainditu ondoren `Stmt::Generic` gisa gordetzen dira, gakoa eta eremua mantenduz; ezagutzen ez diren hitzekin edo zenbakiz hasten diren adierazpen baliogabeek zuzenean errorea ematen dute.

walsender protokoloaren testu-erreplikazioa sarbide independente batetik analizatzen da, SQL lexerailearen bidez igaro gabe, eta `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` eta `START_REPLICATION` estaltzen ditu.

## Interfazeak

### Sarbideak

- `parse`: `;` karaktereak bereizitako adierazpen anitzak analizatzen ditu, eta `Parsed` bat itzultzen du (`AstArena` bat eta goi-mailako `StmtId` zerrenda bat).
- `parse_with`: adierazpen anitzak `ParseOpt` arauari jarraituz analizatzen ditu, eta errekurtzio-sakoneraren goierria murriztu daiteke.
- `parse_expression`: adierazpen bakarra analizatzen du, eta arena bat eta `ExprAstId` bat itzultzen ditu.
- `parse_expression_with`: adierazpen bakarra `ParseOpt` arauari jarraituz analizatzen du.
- `parse_replication_cmd`: walsender-en erreplikazio-agindu bat analizatzen du, eta `ReplicationCmd` bat itzultzen du.
- `Lexer`: `Token` batzuka sortzen ditu, banan-banan.
- `lookup`: konpilazio-uneko gakoen taulan bilatzen du.

### Nodo-poolak

- `AstArena`: nodo-pool bakarra eta azpinodoen esteka-pool bat; `push`, `push_expr`, `push_stmt`, `push_list`.
- `StmtId`, `ExprAstId`, `NodeId`: `u32` indizeko heldulekuak; `Span` batek byte-tarte bat erregistratzen du.
- `NodeList`: azpinodoen tarte jarraitua; `list_slice` eta `list_iter` ez dute memoria-esleipen
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseTenant`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` eta `Generic`.

### Adierazpenak

- `Expr`: zutabe-erreferentziak, literalak, parametroak, operazio unarioak/binarioak, `IS` predikatu-saila, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, beharitako bihurketak, azpiindizeak, eremu-hautaketak, funtzio-deiak, `CASE`, arrayak, ilara-konstrukzioak, azpikontsultaak, `EXISTS`, `COLLATE`, `AT TIME ZONE` eta `DEFAULT`.
- `TypeName`: izen kualifikatuak, mota-modifikatzaileak, array-dimentsioak eta analizatutako `SqlType`.

### Diagnostikoa

- `Error`: kategoria, mezu, ilara, zutabe eta byte-desplazamendua; `sqlstate`-k `42601`, `54001` edo `22025` itzultzen du, eta `to_pg_diag`-k lerro-kokalekua gehitzen du.
- `ParseOpt::max_depth` (lehenetsia 192; balio nulua lehenetsia berreskuratzen du) gainditzen denean, `stack depth limit exceeded` itzultzen da.

## Regresio-atea

Proba integratuek `tool/pg_manifest.json`-eko Tier-1 suite guztiak irakurtzen dituzte, eta `pg/src/test/regress/sql`-ko esaldiak banan-banan analisatzen dituzte.

`expected`-ek erroreak markatzen dituzten kasu negatiboak soilik saltatzen dira, eta psql aldagai-hedapenak (`:name`), `\p`/`\r` kontsulta-buferrak eta zerbitzura ez bidaltzen diren gainerako fixture-atalak ere; gainerako Tier-1 esaldi guztiek zero analisatze-huts izan behar dute.
