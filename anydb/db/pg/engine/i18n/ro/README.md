# anydb_pg_engine

Motor PostgreSQL 19 în proces. Asamblează catalogul, sesiunile, DDL, DML, rutinele, starea de nivel doi și replicarea logică într-un modul static ce poate fi condus de un server de protocol wire.

## Ce problemă rezolvă

Stiva de execuție PostgreSQL este mult mai amplă decât protocolul wire în sine. Amestecarea motorului și a serverului de protocol într-un singur pachet de nivel aplicație ar obliga celelalte motoare să linkeze acest parser și executor, iar stratul aplicației s-ar umfla până ar deveni greu de auditat.

Acest crate păstrează doar partea de motor PostgreSQL:

- Persistența catalogului, cataloagele de tenanți și cache-ul de descriptori
- Execuția sesiunii pe întreg lanțul `parser -> plan -> exec -> sysview -> gen`
- DDL, DML, partiționare, indecși, trigger-e și rutine PL/pgSQL
- Stare de nivel doi (HNSW, GIN, căutare full-text, spill)
- Replicare logică bidirecțională și gazdă pentru extensii de tip plugin

Keyspace-ul independent de protocol, abonările la modificările catalogului, GC și configurarea provin din [`anydb_runtime`](https://crates.io/crates/anydb_runtime); serverul de protocol wire provine din `anydb_pg_server`.

## Mod de utilizare

```rust
use anydb_engine_spi::EngineModuleSpi;
use anydb_pg_engine::PgModule;

assert_eq!(PgModule::KIND, anydb_base::EngineKind::Pg);
```

`PgModule` leagă autentificarea reală a tenanților, replicarea inbound, outbound-ul `pgoutput` și tipul serverului de protocol wire; stratul aplicației îl înregistrează direct, fără implementări placeholder.

## Caracteristici

- Fără caracteristici: motorul propriu-zis
- `mock`: activează simulatorul TiKV/PD în proces, pentru teste și depanare pe o singură mașină
- `pg_abi`: linkează gazda de extensii C native
- `builtin_all` și caracteristicile pentru extensii individuale (`pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore`): activează extensiile încorporate

`mock` nu intră în build-urile de release.
