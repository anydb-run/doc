# anydb_pg_err

Diagnostica di PostgreSQL 19, la directory SQLSTATE e i metadati condivisi dei tipi e delle funzioni integrate in `db/pg/*`.

## Struttura del modulo

- `pg_err`: `PgDiag` è il payload diagnostico per le connessioni PostgreSQL, aliasizzato al tipo condiviso `anydb_base::SqlDiag`.
- `pg_err_gen`: Costanti SQLSTATE generate, nomi delle condizioni e modelli di messaggio; espone `SQLSTATE_*`, `lookup_sqlstate`, `lookup_condition` e `lookup_errmsg_sqlstate`.
- `oid`: `OidMap` gestisce gli OID e gli OID degli array da `pg_type`, fungendo da fonte unica per i numeri dei tipi PostgreSQL in tutto lo spazio di lavoro.
- `pg_type`: `PgTypeMeta` fornisce in modo uniforme l'`oid`, il `typname`, il `typlen`, la `typalign`, la `typbyval`, il `typarray` e il `typelem` di ogni tipo, offrendo anche le mappature dei nomi dei tipi di estensione e la risoluzione dei nomi dei tipi.
- `builtin`: Un registro completo dei nomi delle funzioni integrate, condiviso dal binder, dal deparser e dal dizionario `pg_proc`.

## Funzionalità

Nessuna funzionalità è abilitata per impostazione predefinita. `errmsg-lookup` è abilitata solo quando uno strumento o un test necessita di effettuare una ricerca inversa dei modelli di messaggio PostgreSQL tramite SQLSTATE; le immagini di produzione non includono questa tabella per impostazione predefinita:

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## Metadati dei tipi

`OidMap` e `PgTypeMeta` sono condivisi da `db/pg/proto`, `db/pg/repl`, `db/pg/binder`, `db/pg/deparse`, `db/pg/plpgsql` e `db/pg/sysview`. I valori `typlen` nelle righe della directory `pg_type` e nelle descrizioni delle righe, così come le dichiarazioni dei tipi di estensione per la replica logica, provengono tutti da qui, per evitare che ogni livello mantenga la propria tabella numerica.

I tipi di estensione coprono `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`, `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob` e `clob`. Gli OID sia per gli scalari che per gli array a una dimensione rientrano nell'intervallo riservato successivo a `OidMap::EXT_BASE`.
