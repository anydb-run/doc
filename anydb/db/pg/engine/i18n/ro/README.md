# anydb_pg_engine

Motor PostgreSQL 19 încorporat. Acesta integrează directoarele, sesiunile, DDL, DML, rutinele, starea secundară și replicarea logică într-un modul static condus de un server de protocol wire.

## Probleme rezolvate

Stiva de execuție a PostgreSQL este mult mai extinsă decât protocolul wire în sine. Amestecarea motorului cu serverul de protocol în același crate de nivel aplicațional ar forța și alte motoare să se lege de acest analizor și executor, determinând o umflare continuă a nivelului aplicațional și dificultăți de audit.

Acest crate păstrează doar componenta de motor PostgreSQL:

- Persistența directoarelor, organizarea directoarelor și memoria cache pentru descriptori
- Execuția sesiunilor: pipeline-ul complet `parser -> plan -> exec -> sysview -> gen`
- DDL, DML, partiționare, indici, declanșatori și rutine PL/pgSQL
- Stare secundară (HNSW, GIN, căutare full-text, spill)
- Replicare logică bidirecțională și gazda extensiilor de tip plugin

Keyspace independent de protocol, abonamente la modificările directoarelor, GC și configurarea provin din [`anydb_runtime`](https://crates.io/crates/anydb_runtime); serverul de protocol wire provine din `anydb_pg_server`.

## Utilizare

```rust
use anydb_engine_spi::EngineModuleSpi;
use anydb_pg_engine::PgModule;

assert_eq!(PgModule::KIND, anydb_base::EngineKind::Pg);
```

`PgModule` se conectează la autentificarea organizațională reală, replicarea de intrare, ieșirea `pgoutput` și tipurile de server de protocol wire; nivelul aplicațional le poate înregistra direct — fără cod stub.

## Funcționalități

- Fără nicio funcționalitate activată: nucleul motorului
- `mock`: activează emulatorul încorporat TiKV/PD, pentru testare și depanare pe un singur nod
- `pg_abi`: leagă gazda extensiilor native C
- `builtin_all` și fiecare funcționalitate de extensie individuală (`pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore`): activează extensiile încorporate

`mock` este exclus din build-urile de producție.
