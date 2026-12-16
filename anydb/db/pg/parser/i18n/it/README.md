# anydb_parser

Frontend SQL per PostgreSQL 19: lessing DFA a passaggio singolo, `AstArena` piatta e parser a discesa ricorsiva.

Copre query, DML, DDL, privilegi, transazioni, istruzioni diagnostiche, estensioni multi-org e comandi di replica logica, con tipi interi estesi da `i8`..`u128` e parametri `$n` / `:name`.

Identificatori e letterali sono presi direttamente dalla sorgente; le parole chiave sono classificate tramite una tabella `phf` a tempo di compilazione. I nodi di istruzioni, espressioni e clausole risiedono in un pool di nodi contiguo, indirizzato da `StmtId`, `ExprAstId` e `NodeList`; nessun nodo individuale alloca un `Box` o un `Vec` annidato.

## Utilizzo

Analizzare una query e ispezionare CTE e operazioni insiemistiche:

```rust
use anydb_parser::{Node, SetExpr, parse};

fn main() -> anydb_parser::Result<()> {
  // Analizza una CTE ricorsiva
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

Analizzare DML e ispezionare la gestione dei conflitti e `RETURNING`:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // VALUES a più righe, ON CONFLICT e RETURNING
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

Usare `parse_expression` quando si analizzano solo espressioni:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // Tipi estesi e parametri nominati
  let (arena, id) = parse_expression("a::u64 + :delta")?;
  let Expr::Binary { op, .. } = arena.expr(id) else {
    unreachable!();
  };
  assert_eq!(op.as_str(), "+");
  Ok(())
}
```

## Copertura delle istruzioni

Query e manipolazione dei dati:

- `SELECT`: `WITH [RECURSIVE]`, operazioni insiemistiche, insiemi di raggruppamento, finestre, `ORDER BY`/`LIMIT`/`FETCH`, blocco delle righe, funzioni in `FROM`, `WITH ORDINALITY` e `ROWS FROM`.
- Gli operatori vettoriali `<->`, `<=>`, `<#>`, `<+>` vengono analizzati secondo la precedenza generica degli operatori e possono comparire nelle colonne di destinazione, in `WHERE` e in `ORDER BY`.
- `INSERT`: multi-riga `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- Gate sintattico della `DO SELECT` in PG 19: l'assenza di `RETURNING`, l'assenza di un target di arbitrato o un conflitto di alias in `RETURNING WITH` restituiscono tutti il codice `42601` in fase di analisi; quando viene riscritta solo una delle due parti, un alias esplicito che entra in conflitto con i valori predefiniti `old`/`new` sull'altro lato genera anch'esso un errore.
- `UPDATE`: assegnazione `SET`, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, sorgente di join, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/percorso/`PROGRAM`, sorgente di query e tutte le forme di opzione.

DDL e privilegi:

- `CREATE/ALTER/DROP ORG`, `USE ORG` e parametri di sessione come `org` tramite `SET`/`SHOW`/`RESET`.
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- Vincoli di colonna, vincoli di tabella, chiavi primarie/estere, `CHECK`, `DEFAULT`, `GENERATED ... AS (...)` con `STORED`/`VIRTUAL`, `UNIQUE NULLS [NOT] DISTINCT` e colonne di identità.
- `INDEX` con `UNIQUE`, `CONCURRENTLY`, `INCLUDE`, indici parziali e metodi di accesso, incluse le classi di operatore `vector_l2_ops`, `vector_cosine_ops` e `vector_ip_ops` per `hnsw`/`ivfflat`.
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (elenco colonne e `WHERE`), `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: stringa di connessione, elenco delle pubblicazioni, `REFRESH`, `ENABLE`/`DISABLE` e opzioni.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- Sicurezza a livello di riga: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

Controllo e diagnostica:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- `EXPLAIN` con `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` e opzioni `FORMAT`, nonché `DO $$ ... $$`.
- Istruzioni di servizio: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

Le istruzioni PostgreSQL non modellate individualmente (ad es. `REINDEX`) mantengono le proprie parole chiave e il proprio ambito come `Stmt::Generic` dopo aver superato la convalida della corrispondenza delle parentesi; le istruzioni non valide che iniziano con una parola sconosciuta o un numero vengono rifiutate come errori.

Il protocollo di replica testuale walsender viene analizzato tramite un punto di ingresso dedicato che aggira il lessicatore SQL, coprendo `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` e `START_REPLICATION`.

## Interfacce

### Punti di ingresso

- `parse`: Analizza più istruzioni separate da `;` e restituisce un `Parsed` (un `AstArena` più una lista di `StmtId` di livello superiore).
- `parse_with`: Analizza più istruzioni secondo `ParseOpt`; il limite di profondità di ricorsione può essere ridotto.
- `parse_expression`: Analizza una singola espressione e restituisce l'arena e un `ExprAstId`.
- `parse_expression_with`: Analizza una singola espressione secondo `ParseOpt`.
- `parse_replication_cmd`: Analizza un comando di replica walsender e restituisce un `ReplicationCmd`.
- `Lexer`: Emette i `Token` uno alla volta.
- `lookup`: Interroga la tabella delle parole chiave a tempo di compilazione.

### Pool di nodi

- `AstArena`: Un unico pool di nodi e pool di collegamenti tra sotto-nodi; `push`, `push_expr`, `push_stmt`, `push_list`.
- `StmtId`, `ExprAstId`, `NodeId`: gestori di indici `u32`; `Span` registra un intervallo di byte.
- `NodeList`: Un intervallo contiguo di sotto-nodi; `list_slice` e `list_iter` non richiedono allocazioni.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseOrg`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` e `Generic`.

### Espressioni

- `Expr`: riferimenti a colonne, letterali, parametri, operazioni unarie/binarie, predicati della famiglia `IS`, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, cast, indici, selezione di campi, chiamate a funzioni, `CASE`, array, costruttori di righe, sottoquery, `EXISTS`, `COLLATE`, `AT TIME ZONE` e `DEFAULT`.
- `TypeName`: nomi qualificati, modificatori di tipo, dimensioni degli array e il `SqlType` analizzato.

### Diagnostica

- `Error`: categoria, messaggio, riga, colonna e offset in byte; `sqlstate` restituisce `42601`, `54001` o `22025`; `to_pg_diag` include la posizione online.
- Se la profondità di annidamento supera `ParseOpt::max_depth` (predefinito 192; un valore zero ripristina il predefinito), viene restituito `stack depth limit exceeded`.

## Gate di regressione

I test di integrazione caricano tutte le suite Tier-1 da `tool/pg_manifest.json` ed eseguono il parsing di ogni istruzione in `pg/src/test/regress/sql` individualmente.

Vengono saltati solo gli esempi negativi contrassegnati come errori in `expected` e i frammenti di fixture che non vengono mai inviati al server—come le espansioni di variabili psql (`:name`) e i comandi del buffer di query `\p`/`\r`—; tutte le restanti istruzioni Tier-1 devono essere analizzate senza alcun fallimento.
