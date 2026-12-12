# anydb_parser

Interfaccia SQL per PostgreSQL 19: lessicatore DFA a scansione singola, `AstArena` piatto e parser ricorsivo discendente.

Copre query, DML, DDL, permessi, transazioni, istruzioni di diagnostica, estensioni multi-tenant e comandi di replica logica, e fornisce i tipi interi estesi `i8`..`u128` e i parametri `$n` e `:name`.

Identificatori e letterali vengono presi in prestito direttamente dal codice sorgente; le parole chiave sono classificate tramite una tabella `phf` a tempo di compilazione; i nodi di istruzioni, espressioni e clausole sono allocati in un pool di nodi contiguo e indirizzati tramite `StmtId`, `ExprAstId` e `NodeList`, senza che un singolo nodo produca un `Box` o un `Vec` annidato.

## Utilizzo

Analizza le query e controlla CTE e operazioni su insiemi:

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

Analizza il DML e controlla la gestione dei conflitti e `RETURNING`:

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

Per analizzare solo le espressioni, utilizzare `parse_expression`:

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

- `SELECT`: `WITH [RECURSIVE]`, operazioni su insiemi, insiemi di raggruppamento, finestre, `ORDER BY`/`LIMIT`/`FETCH`, blocco delle righe, funzioni in `FROM`, `WITH ORDINALITY` e `ROWS FROM`.
- Gli operatori vettoriali `<->`, `<=>`, `<#>` e `<+>` vengono analizzati secondo la precedenza degli operatori generici e possono essere utilizzati nelle colonne di destinazione, in `WHERE` e in `ORDER BY`.
- `INSERT`: `VALUES` a più righe, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- Gate sintattico di `DO SELECT` in PG 19: assenza di `RETURNING`, assenza di un obiettivo di arbitrato o conflitto di alias in `RETURNING WITH` restituiscono tutti `42601` in fase di analisi; se viene riscritta solo una parte, anche la coincidenza tra un alias esplicito e i nomi predefiniti `old`/`new` dell'altra parte genera un errore.
- `UPDATE`: assegnazioni `SET`, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, sorgente collegata, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/percorso/`PROGRAM`, sorgente tramite query e tutte le forme di opzioni.

DDL e permessi:

- `CREATE/ALTER/DROP TENANT`, `USE TENANT` e parametri di sessione come `tenant` tramite `SET`/`SHOW`/`RESET`.
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- Vincoli di colonna, vincoli di tabella, chiavi primarie ed esterne, `CHECK`, `DEFAULT`, `STORED`/`VIRTUAL` per `GENERATED ... AS (...)`, `UNIQUE NULLS [NOT] DISTINCT` e colonne identità.
- Opzioni di `INDEX` come `UNIQUE`, `CONCURRENTLY`, `INCLUDE`, indici parziali e metodi di accesso, incluse le classi di operatori `vector_l2_ops`, `vector_cosine_ops` e `vector_ip_ops` per `hnsw`/`ivfflat`.
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (elenco di colonne e `WHERE`), `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: stringa di connessione, elenco di pubblicazioni, `REFRESH`, `ENABLE`/`DISABLE` e opzioni.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- Sicurezza a livello di riga: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

Controllo e diagnostica:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- Opzioni di `EXPLAIN` come `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` e `FORMAT`, oltre a `DO $$ ... $$`.
- Istruzioni di utilità strutturate: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

Le istruzioni PostgreSQL non modellate singolarmente (ad esempio `REINDEX`) vengono conservate come `Stmt::Generic` con parola chiave e intervallo dopo il controllo della corrispondenza delle parentesi; le istruzioni non valide che iniziano con una parola sconosciuta o un numero generano un errore diretto.

Il protocollo di replica testuale walsender viene analizzato da un punto di ingresso indipendente, senza passare attraverso il lessicalizzatore SQL, e copre `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` e `START_REPLICATION`.

## Interfacce

### Punti di ingresso

- `parse`: analizza più istruzioni separate da `;` e restituisce `Parsed` (un `AstArena` e una lista di `StmtId` di livello superiore).
- `parse_with`: analizza più istruzioni secondo `ParseOpt`, consentendo di ridurre il limite massimo della profondità ricorsiva.
- `parse_expression`: analizza una singola espressione e restituisce l'arena e un `ExprAstId`.
- `parse_expression_with`: analizza una singola espressione secondo `ParseOpt`.
- `parse_replication_cmd`: analizza un comando di replica walsender e restituisce un `ReplicationCmd`.
- `Lexer`: produce un `Token` alla volta.
- `lookup`: interroga la tabella delle parole chiave a tempo di compilazione.

### Pool di nodi

- `AstArena`: pool unico di nodi e pool di collegamenti per nodi figli; `push`, `push_expr`, `push_stmt`, `push_list`.
- `StmtId`, `ExprAstId`, `NodeId`: handle di indice di tipo `u32`; `Span` registra l'intervallo di byte.
- `NodeList`: intervallo continuo di nodi figli; `list_slice` e `list_iter` non richiedono allocazione.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseTenant`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` e `Generic`.

### Espressioni

- `Expr`: riferimenti a colonne, letterali, parametri, operazioni unarie/binarie, predicati della famiglia `IS`, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, cast, indici, selezione di campi, chiamate a funzioni, `CASE`, array, costruttori di riga, sottoquery, `EXISTS`, `COLLATE`, `AT TIME ZONE`, `DEFAULT`.
- `TypeName`: nomi qualificati, modificatori di tipo, dimensioni degli array e `SqlType` analizzato.

### Diagnosi

- `Error`: categoria, messaggio, riga, colonna e offset in byte; `sqlstate` restituisce `42601`, `54001` o `22025`, mentre `to_pg_diag` include la posizione online.
- Se la profondità di annidamento supera `ParseOpt::max_depth` (valore predefinito 192; un valore zero ripristina il predefinito), viene restituito `stack depth limit exceeded`.

## Controllo di regressione

I test integrati leggono tutti i suite Tier-1 presenti in `tool/pg_manifest.json` e analizzano istruzione per istruzione quelle in `pg/src/test/regress/sql`.

Vengono saltati solo i casi negativi contrassegnati in `expected` come errore e i frammenti di fixture che non vengono inviati al server, come l'espansione delle variabili psql (`:name`) e i buffer di query `\p`/`\r`; tutte le altre istruzioni Tier-1 non producono alcun fallimento di analisi.
