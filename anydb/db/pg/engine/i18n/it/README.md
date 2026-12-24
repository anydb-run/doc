# anydb_pg_engine

Motore PostgreSQL 19 incorporato. Integra directory, sessioni, DDL, DML, routine, stato secondario e replica logica in un unico modulo statico guidato da un server per il protocollo wire.

## Problemi risolti

Lo stack di esecuzione di PostgreSQL è molto più ampio del protocollo wire stesso. Mescolare il motore e il server del protocollo nello stesso crate di livello applicativo costringerebbe anche gli altri motori a collegare questo parser e questo esecutore, causando un'espansione continua del livello applicativo e rendendolo difficile da sottoporre ad audit.

Questo crate conserva solo la parte relativa al motore PostgreSQL:

- Persistenza delle directory, organizzazione delle directory e cache dei descrittori
- Esecuzione delle sessioni: pipeline completa `parser -> plan -> exec -> sysview -> gen`
- DDL, DML, partizionamento, indici, trigger e routine PL/pgSQL
- Stato secondario (HNSW, GIN, ricerca full-text, spill)
- Replicazione logica bidirezionale e host per estensioni plugin

Keyspace indipendente dal protocollo, sottoscrizioni alle modifiche delle directory, GC e configurazioni provengono da [`anydb_runtime`](https://crates.io/crates/anydb_runtime); il server per il protocollo wire proviene da `anydb_pg_server`.

## Utilizzo

```rust
use anydb_engine_spi::EngineModuleSpi;
use anydb_pg_engine::PgModule;

assert_eq!(PgModule::KIND, anydb_base::EngineKind::Pg);
```

`PgModule` integra l'autenticazione organizzativa reale, la replica in ingresso, l'uscita tramite `pgoutput` e i tipi di server per il protocollo wire; il livello applicativo può registrarli direttamente, senza codice placeholder.

## Funzionalità

- Nessuna feature abilitata: nucleo del motore
- `mock`: abilita l'emulatore TiKV/PD incorporato per test e debug su singolo nodo
- `pg_abi`: collega l'host nativo delle estensioni C
- `builtin_all` e le singole feature di estensione (`pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore`): abilita le estensioni integrate

`mock` viene escluso nelle build di rilascio.
