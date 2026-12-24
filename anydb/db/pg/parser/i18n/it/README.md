# anydb_parser

Frontend SQL per PostgreSQL 19: lessicalizzatore DFA a singolo passaggio, `AstArena` piatto e parser ricorsivo discendente.

Copre query, DML, DDL, permessi, transazioni, istruzioni di diagnostica, estensioni multi-organizzazione e comandi di replica logica; supporta tipi interi estesi da `i8` a `u128` e parametri `$n` / `:name`.

Identificatori e letterali vengono direttamente presi in prestito dal codice sorgente; le parole chiave vengono classificate tramite una tabella `phf` a tempo di compilazione. I nodi di istruzioni, espressioni e clausole risiedono in un'unica area contigua, indirizzati tramite `StmtId`, `ExprAstId` e `NodeList`; nessun nodo singolo assegna `Box` o annida `Vec`.

## Utilizzo

Analizzare una query e verificare CTE e operazioni di insieme:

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

Analizzare DML e verificare la gestione dei conflitti e `RETURNING`:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // VALUES su più righe, ON CONFLICT e RETURNING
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

Utilizzare `parse_expression` solo per analizzare espressioni:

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

- `SELECT`: `WITH [RECURSIVE]`, operazioni di insieme, insiemi di raggruppamento, finestre, `ORDER BY`/`LIMIT`/`FETCH`, blocco delle righe, funzioni in `FROM`, `WITH ORDINALITY` e `ROWS FROM`.
- Gli operatori vettoriali `<->`, `<=>`, `<#>`, `<+>` vengono analizzati secondo la precedenza degli operatori generici e possono comparire nelle colonne di destinazione, in `WHERE` e in `ORDER BY`.
- `INSERT`: multi-riga `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- Porta sintattica per `DO SELECT` di PG 19: l'assenza di `RETURNING`, l'assenza di un obiettivo di arbitraggio o un conflitto di alias in `RETURNING WITH` restituiscono `42601` durante l'analisi; quando viene riscritta solo una parte, anche un alias esplicito in conflitto con i valori predefiniti `old`/`new` dell'altra parte genera un errore.
- `UPDATE`: assegnazione `SET`, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, sorgente di join, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/percorso/`PROGRAM`, sorgenti di dati tramite query e tutte le forme di opzioni.

DDL e privilegi:

- `CREATE/ALTER/DROP ORG`, `USE ORG` e parametri di sessione impostati tramite `SET`/`SHOW`/`RESET` (ad esempio `org`).
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- Vincoli di colonna, vincoli di tabella, chiavi primarie/esterne, `CHECK`, `DEFAULT`, `GENERATED ... AS (...)` con `STORED`/`VIRTUAL`, `UNIQUE NULLS [NOT] DISTINCT` e colonne identità.
- `INDEX` con `UNIQUE`, `CONCURRENTLY`, `INCLUDE`, indici parziali e metodi di accesso (incluse le classi di operatore `vector_l2_ops`, `vector_cosine_ops` e `vector_ip_ops` per `hnsw`/`ivfflat`).
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (con elenco di colonne e `WHERE`) e `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: stringa di connessione, elenco di pubblicazioni, `REFRESH`, `ENABLE`/`DISABLE` e opzioni.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- Sicurezza a livello di riga: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

Controllo e diagnostica:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- `EXPLAIN` con le opzioni `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` e `FORMAT`, nonché `DO $$ ... $$`.
- Istruzioni utility: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

Le istruzioni PostgreSQL non modellate separatamente (ad esempio `REINDEX`) vengono conservate come `Stmt::Generic` dopo la verifica tramite corrispondenza delle parentesi; le istruzioni non valide che iniziano con una parola o un numero sconosciuto vengono rifiutate come errori.

Il protocollo di replica testuale di walsender viene analizzato tramite un punto di ingresso dedicato che aggira il lessicalizzatore SQL e copre `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` e `START_REPLICATION`.

## Interfacce

### Punti di ingresso

- `parse`: analizza più istruzioni separate da `;` e restituisce un `Parsed` (contenente un `AstArena` e un elenco di `StmtId` di livello superiore).
- `parse_with`: analizza più istruzioni secondo `ParseOpt`; può ridurre il limite di profondità ricorsiva.
- `parse_expression`: analizza una singola espressione e restituisce un'arena e un `ExprAstId`.
- `parse_expression_with`: analizza una singola espressione secondo `ParseOpt`.
- `parse_replication_cmd`: analizza i comandi di replica di walsender e restituisce un `ReplicationCmd`.
- `Lexer`: emette i `Token` uno alla volta.
- `lookup`: Interroga la tabella delle parole chiave a tempo di compilazione.

### Pool di nodi

- `AstArena`: un'unica area per i nodi e per i collegamenti tra nodi figli; fornisce i metodi `push`, `push_expr`, `push_stmt` e `push_list`.
- `StmtId`, `ExprAstId`, `NodeId`: handle indicizzati tramite `u32`; `Span` registra l'intervallo di byte.
- `NodeList`: intervallo contiguo di nodi figli; `list_slice` e `list_iter` non richiedono allocazione di memoria.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseOrg`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` e `Generic`.

### Espressioni

- `Expr`: riferimenti a colonne, letterali, parametri, operazioni unarie/binarie, predicati della famiglia `IS`, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, conversioni di tipo, indici, selezione di campi, chiamate a funzioni, `CASE`, array, costruttori di riga, sottocquery, `EXISTS`, `COLLATE`, `AT TIME ZONE` e `DEFAULT`.
- `TypeName`: nomi qualificati, modificatori di tipo, dimensioni degli array e `SqlType` risolto.

### Diagnostica

- `Error`: categoria, messaggio, numero di riga, numero di colonna e offset in byte; `sqlstate` restituisce `42601`, `54001` o `22025`; `to_pg_diag` include informazioni sulla posizione.
- Se la profondità di annidamento supera `ParseOpt::max_depth` (valore predefinito 192; un valore pari a zero ripristina il predefinito), viene restituito `stack depth limit exceeded`.

## Gate di regressione

I test di integrazione caricano tutte le suite di test di primo livello da `tool/pg_manifest.json` e analizzano singolarmente ogni istruzione in `pg/src/test/regress/sql`.

Vengono saltati solo gli esempi negativi contrassegnati come errati in `expected` e i frammenti di fixture che non vengono mai inviati al server (ad esempio l'espansione delle variabili psql (`:name`) e i comandi del buffer di interrogazione `\p`/`\r`); tutte le altre istruzioni di primo livello devono superare l'analisi, con zero fallimenti.
