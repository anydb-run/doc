# anydb_pg_engine

Motor brenda procesit PostgreSQL 19. Ai bashkon katalogun, sesionin, DDL-në, DML-në, rutinat, gjendjen e nivelit të dytë dhe replikimin logjik në një modul statik të drejtuar nga serveri i protokollit të rrjetit.

## Problemi që e zgjidh

Stiva e ekzekutimit e PostgreSQL-it është shumë më e madhe se vetë protokollin e rrjetit. Përzjerja e motorit me serverin e protokollit në një kuti të vetme të shtresës së aplikacionit i detyron motorët e tjerë të lidhin këtë parser dhe ekzekutues, duke e fryrë shtresën e aplikacionit derisa bëhet e vështirë të auditohet.

Kjo kuti ruan vetëm pjesën e motorit PostgreSQL:

- Persistimi i katalogut, katalogu i organizatës dhe memoria e përkohshme e deskriptorëve
- Ekzekutimi i sesionit: e gjithë prurja `parser -> plan -> exec -> sysview -> gen`
- DDL, DML, ndarja në pjesë, indeksat, triggerat dhe rutinat PL/pgSQL
- Gjendja e nivelit të dytë (HNSW, GIN, kërkimi i plotë i tekstit, spill)
- Replikimi logjik dydrejtimësh dhe hosti i zgjerimeve të plugin-ëve

Keyspace-ja e pavarur nga protokollin, abonimi ndaj ndryshimeve të katalogut, GC-ja dhe konfigurimi vijnë nga [`anydb_runtime`](https://crates.io/crates/anydb_runtime); serveri i protokollit të rrjetit vjen nga `anydb_pg_server`.

## Përdorimi

```rust
use anydb_engine_spi::EngineModuleSpi;
use anydb_pg_engine::PgModule;

assert_eq!(PgModule::KIND, anydb_base::EngineKind::Pg);
```

`PgModule` lidh autentikimin real të organizatës, replikimin hyrës, daljen me `pgoutput` dhe llojet e serverit të protokollit të rrjetit; shtresa e aplikacionit e regjistron drejtpërdrejt—pa pasur nevojë për stuba vendzëvendësues.

## Karakteristikat

- Pa asnjë karakteristikë të aktivizuar: bërthama e motorit
- `mock`: aktivizon një simulator TiKV/PD brenda procesit për testim dhe debugim në një nyje të vetme
- `pg_abi`: lidh hostin vendor të zgjerimeve C
- `builtin_all` dhe karakteristikat individuale të zgjerimeve (`pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore`): aktivizojnë zgjerimet e integruara

`mock` përjashtohet nga build-et e publikimit.
