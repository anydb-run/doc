# anydb_pg_err

Metadati condivisi per la diagnostica di PostgreSQL 19, il catalogo SQLSTATE e i tipi e le funzioni integrate in `db/pg/*`.

## Struttura dei moduli

- `pg_err`: `PgDiag` è il payload diagnostico della linea PostgreSQL, alias del condiviso `anydb_base::SqlDiag`.
- `pg_err_gen`: genera costanti SQLSTATE, nomi di condizione e template di messaggio; espone all'esterno `SQLSTATE_*`, `lookup_sqlstate`, `lookup_condition` e `lookup_errmsg_sqlstate`.
- `oid`: `OidMap` mantiene gli OID di `pg_type` e gli OID degli array; è l'unica fonte di numerazione dei tipi PostgreSQL in tutto il workspace.
- `pg_type`: `PgTypeMeta` fornisce in modo unificato `oid`, `typname`, `typlen`, `typalign`, `typbyval`, `typarray` e `typelem` per ciascun tipo, offrendo anche la mappatura dei nomi dei tipi estesi e la risoluzione dei nomi di tipo.
- `builtin`: tabella generale dei nomi delle funzioni integrate, consultata congiuntamente da binder, deparser e dizionario `pg_proc`.

## Caratteristiche

Le caratteristiche predefinite sono vuote. `errmsg-lookup` viene abilitata solo quando strumenti o test necessitano di risolvere i template di messaggio PostgreSQL tramite SQLSTATE; le immagini di produzione non la includono per impostazione predefinita:

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## Metadati dei tipi

`OidMap` e `PgTypeMeta` sono condivisi da `db/pg/proto`, `db/pg/repl`, `db/pg/binder`, `db/pg/deparse`, `db/pg/plpgsql` e `db/pg/sysview`. Le righe del catalogo `pg_type`, il `typlen` nelle descrizioni di riga e le dichiarazioni di tipi estesi nella replica logica attingono tutte da qui, evitando che ogni livello mantenga una propria tabella numerica.

I tipi estesi coprono `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`, `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob` e `clob`; gli OID degli scalari e degli array unidimensionali ricadono tutti nell'intervallo riservato successivo a `OidMap::EXT_BASE`.
