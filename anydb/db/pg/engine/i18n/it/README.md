# anydb_pg_engine

Motore PostgreSQL 19 in-process. Assembla cataloghi, sessioni, DDL, DML, routine, stato del secondo livello e replicazione logica in moduli statici pilotabili da un server del protocollo a riga.

## Quale problema risolve

Lo stack di esecuzione di PostgreSQL è molto più ampio del protocollo a riga stesso. Mescolare il motore e il server del protocollo in un unico pacchetto del livello applicativo costringerebbe altri motori a collegarsi a questo parser ed esecutore, gonfiando inoltre il livello applicativo fino a renderlo difficilmente ispezionabile.

Questo crate conserva solo la parte relativa al motore PostgreSQL:

- Persistenza dei cataloghi, cataloghi dei tenant e cache dei descrittori
- Esecuzione completa della sessione lungo l'intera pipeline `parser -> plan -> exec -> sysview -> gen`
- DDL, DML, partizionamento, indici, trigger e routine PL/pgSQL
- Stato del secondo livello (HNSW, GIN, ricerca full-text, spill)
- Replicazione logica bidirezionale e host per estensioni a plugin

Keyspace indipendente dal protocollo, sottoscrizioni alle modifiche dei cataloghi, GC e configurazione provengono da [`anydb_runtime`](https://crates.io/crates/anydb_runtime); il server del protocollo a riga proviene da `anydb_pg_server`.

## Modalità d'uso

```rust
use anydb_engine_spi::EngineModuleSpi;
use anydb_pg_engine::PgModule;

assert_eq!(PgModule::KIND, anydb_base::EngineKind::Pg);
```

`PgModule` si lega all'autenticazione reale dei tenant, alla replicazione in ingresso, all'output `pgoutput` e al tipo di server del protocollo a riga; il livello applicativo lo registra direttamente, senza necessità di implementazioni segnaposto.

## Funzionalità

- Nessuna funzionalità: il motore stesso
- `mock`: abilita l'emulatore in-process di TiKV/PD, per test e debug su singola macchina
- `pg_abi`: collega l'host nativo per le estensioni in C
- `builtin_all` e funzionalità di singole estensioni (`pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore`): abilita le estensioni integrate

`mock` non viene incluso nelle build di rilascio.
