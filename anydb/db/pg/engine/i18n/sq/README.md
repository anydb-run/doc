# anydb_pg_engine

Motori PostgreSQL 19 brenda procesit. Ai mblidh direktorët, seancat, DDL-në, DML-në, rutinat, gjendjen e nivelit të dytë dhe replikimin logjik në një modul statik që mund të drejtohet nga serveri i protokollit të linjës.

## Çfarë problemi zgjidh?

Stiva e ekzekutimit e PostgreSQL-it është shumë më e madhe se vetë protokollin e linjës. Përzjerja e motorit me serverin e protokollit në një paketë të vetme të shtresës së aplikacionit do t'i detyronte motorët e tjerë të lidheshin me këtë analizues dhe ekzekutues, duke e fryrë shtresën e aplikacionit deri në pikën e pamundësisë së auditimit.

Ky crate mban vetëm pjesën e motorit PostgreSQL:

- Perdurimi i direktorëve, direktorët e qirëtarëve dhe keshi i deskriptorëve
- Zinxhiri i plotë i ekzekutimit të seancës: `parser -> plan -> exec -> sysview -> gen`
- DDL, DML, particionet, indekset, triggerat dhe rutinat PL/pgSQL
- Gjendja e nivelit të dytë (HNSW, GIN, kërkimi i plotë i tekstit, shkarkimi)
- Replikimi logjik dydrejtimësh dhe mikpritësi i zgjerimeve me pluginë

Keyspace-ja e pavarur nga protokollin, abonimet ndaj ndryshimeve të direktorëve, GC-ja dhe konfigurimi vijnë nga [`anydb_runtime`](https://crates.io/crates/anydb_runtime); serveri i protokollit të linjës vjen nga `anydb_pg_server`.

## Mënyra e përdorimit

```rust
use anydb_engine_spi::EngineModuleSpi;
use anydb_pg_engine::PgModule;

assert_eq!(PgModule::KIND, anydb_base::EngineKind::Pg);
```

`PgModule` lidhet me autentikimin real të qirëtarëve, replikimin hyrës, daljen `pgoutput` dhe llojin e serverit të protokollit të linjës; shtresa e aplikacionit e regjistron drejtpërdrejt, pa nevojë për implementime zëvendësuese.

## Karakteristikat

- Karakteristika bosh: vetë motori
- `mock`: Aktivizon emuluesin TiKV/PD brenda procesit, për testim dhe debugim në makinë të vetme
- `pg_abi`: Lidh mikpritësin e zgjerimeve C origjinale
- `builtin_all` dhe karakteristikat e zgjerimeve individuale (`pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore`): Aktivizon zgjerimet e integruara

`mock` nuk përfshihet në ndërtimet e publikuara.
