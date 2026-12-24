# anydb_pg_err

Informazioni diagnostiche di PostgreSQL 19, directory SQLSTATE e metadati sui tipi condivisi e sulle funzioni integrate presenti in `db/pg/*`.

## Struttura del modulo

- `pg_err`: `PgDiag` è il carico utile diagnostico per le connessioni PostgreSQL, con l'alias condiviso `anydb_base::SqlDiag`.
- `pg_err_gen`: genera le costanti SQLSTATE, i nomi delle condizioni e i modelli di messaggio; fornisce `SQLSTATE_*`, `lookup_sqlstate`, `lookup_condition` e `lookup_errmsg_sqlstate`.
- `oid`: `OidMap` gestisce gli OID e gli OID degli array provenienti da `pg_type`, fungendo da fonte unica per i numeri dei tipi PostgreSQL in tutto l'area di lavoro.
- `pg_type`: `PgTypeMeta` fornisce in modo unificato per ogni tipo `oid`, `typname`, `typlen`, `typalign`, `typbyval`, `typarray` e `typelem`, oltre alla mappatura dei nomi dei tipi estesi e alla risoluzione dei nomi dei tipi.
- `builtin`: registro completo dei nomi delle funzioni integrate, condiviso dal binder, dal deparser e dal dizionario `pg_proc`.

## Funzionalità

Per impostazione predefinita, nessuna funzionalità è abilitata. `errmsg-lookup` viene attivata solo quando lo strumento o i test necessitano di effettuare una ricerca inversa dei modelli di messaggio PostgreSQL tramite SQLSTATE; le immagini di produzione non includono per default questa tabella:

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## Metadati dei tipi

`OidMap` e `PgTypeMeta` sono condivisi da `db/pg/proto`, `db/pg/repl`, `db/pg/binder`, `db/pg/deparse`, `db/pg/plpgsql` e `db/pg/sysview`. I valori `typlen` presenti nelle righe della directory `pg_type` e nelle descrizioni delle righe, così come le dichiarazioni dei tipi estesi della replica logica, provengono tutti da qui, per evitare che ogni livello mantenga autonomamente le proprie tabelle numeriche.

I tipi estesi includono `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`, `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob` e `clob`. Gli OID sia degli scalari che degli array a una dimensione si trovano nell'intervallo riservato successivo a `OidMap::EXT_BASE`.
