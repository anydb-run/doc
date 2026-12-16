# anydb_pg_engine

Motor PostgreSQL 19 integrat în proces. Acesta asamblează catalogul, sesiunea, DDL, DML, rutinele, starea de nivel secundar și replicarea logică într-un modul static condus de serverul de protocol de rețea.

## Problema pe care o rezolvă

Stiva de execuție a PostgreSQL este mult mai mare decât protocolul de rețea în sine. Combinarea motorului cu serverul de protocol într-un singur crate de strat aplicațional obligă alte motoare să lege acest parser și executor, umflând stratul aplicațional până când devine dificil de auditat.

Acest crate păstrează doar partea de motor PostgreSQL:

- Persistența catalogului, catalogul organizațional și memoria cache a descriptorilor
- Execuția sesiunii: întregul pipeline `parser -> plan -> exec -> sysview -> gen`
- DDL, DML, partiționare, indici, declanșatori și rutine PL/pgSQL
- Starea de nivel secundar (HNSW, GIN, căutare text integral, spill)
- Replicare logică bidirecțională și gazda extensiilor de tip plugin

Keyspace-ul agnostic față de protocol, abonarea la modificările de catalog, GC și configurarea provin din [`anydb_runtime`](https://crates.io/crates/anydb_runtime); serverul de protocol de rețea provine din `anydb_pg_server`.

## Utilizare

```rust
use anydb_engine_spi::EngineModuleSpi;
use anydb_pg_engine::PgModule;

assert_eq!(PgModule::KIND, anydb_base::EngineKind::Pg);
```

`PgModule` configurează autentificarea reală a organizației, replicarea de intrare, ieșirea `pgoutput` și tipurile de server de protocol de rețea; stratul aplicațional îl înregistrează direct — nu sunt necesare stub-uri de tip placeholder.

## Funcționalități

- Fără funcționalități activate: nucleul motorului
- `mock`: activează un simulator TiKV/PD integrat în proces pentru testare și depanare pe un singur nod
- `pg_abi`: leagă gazda extensiilor native C
- `builtin_all` și funcționalitățile individuale ale extensiilor (`pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore`): activează extensiile încorporate

`mock` este exclus din build-urile de lansare.
