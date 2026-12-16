# anydb_pg_engine

Motore PostgreSQL 19 in-process. Riunisce catalogo, sessione, DDL, DML, routine, stato di secondo livello e replicazione logica in un modulo statico gestito dal server del protocollo wire.

## Il problema che risolve

Lo stack di esecuzione di PostgreSQL è molto più ampio del protocollo wire stesso. Unire il motore e il server del protocollo in un unico crate a livello applicativo costringe gli altri motori a collegare questo parser ed esecutore, ingombrando il livello applicativo fino a renderne difficile l'audit.

Questo crate conserva solo la parte relativa al motore PostgreSQL:

- Persistenza del catalogo, catalogo dell'organizzazione e cache dei descrittori
- Esecuzione della sessione: il pipeline completo `parser -> plan -> exec -> sysview -> gen`
- DDL, DML, partizionamento, indici, trigger e routine PL/pgSQL
- Stato di secondo livello (HNSW, GIN, ricerca full-text, spill)
- Replicazione logica bidirezionale e host per estensioni plugin

Keyspace agnostico rispetto al protocollo, sottoscrizione alle modifiche del catalogo, GC e configurazione provengono da [`anydb_runtime`](https://crates.io/crates/anydb_runtime); il server del protocollo wire proviene da `anydb_pg_server`.

## Utilizzo

```rust
use anydb_engine_spi::EngineModuleSpi;
use anydb_pg_engine::PgModule;

assert_eq!(PgModule::KIND, anydb_base::EngineKind::Pg);
```

`PgModule` configura l'autenticazione reale dell'organizzazione, la replicazione in entrata, l'outbound `pgoutput` e i tipi di server del protocollo wire; il livello applicativo lo registra direttamente, senza necessità di stub segnaposto.

## Funzionalità

- Nessuna funzionalità abilitata: il nucleo del motore
- `mock`: abilita un simulatore TiKV/PD in-process per test e debug su nodo singolo
- `pg_abi`: collega l'host nativo delle estensioni C
- `builtin_all` e singole funzionalità di estensione (`pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore`): abilita le estensioni integrate

`mock` è esclusa dalle build di rilascio.
