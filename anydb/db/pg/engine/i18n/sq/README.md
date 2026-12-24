# anydb_pg_engine

Motori i integruar PostgreSQL 19. Ai integron katalogët, seancat, DDL-në, DML-në, rutinat, gjendjen dytësore dhe replikimin logjik në një modul statik të drejtuar nga serveri i protokollit të linjës.

## Problemet e zgjidhura

Stiva e ekzekutimit e PostgreSQL-ut është shumë më e madhe se vetë protokollin e linjës. Përzjerja e motorit me serverin e protokollit në të njëjtin crate të shtresës së aplikacionit do t'i detyronte edhe motorët e tjerë të lidheshin me këtë analizues dhe ekzekutues, duke shkaktuar një zgjerim të pandërprerë të shtresës së aplikacionit dhe duke e bërë atë të vështirë për t'u audituar.

Ky crate ruan vetëm pjesën e motorit PostgreSQL:

- Perdunimi i katalogëve, katalogu i organizimit dhe memoria e përkohshme e deskriptorëve
- Ekzekutimi i seancave: rrjedha e plotë `parser -> plan -> exec -> sysview -> gen`
- DDL, DML, ndarjet, indeksat, triggerat dhe rutinat PL/pgSQL
- Gjendja dytësore (HNSW, GIN, kërkimi me tekst të plotë, rrëzimi)
- Replikimi logjik dydrejtimësh dhe hosti i zgjerimeve të plugin-ëve

Keyspace-ja e pavarur nga protokolli, abonimet ndaj ndryshimeve të katalogëve, GC-ja dhe konfigurimi vijnë nga [`anydb_runtime`](https://crates.io/crates/anydb_runtime); serveri i protokollit të linjës vjen nga `anydb_pg_server`.

## Përdorimi

```rust
use anydb_engine_spi::EngineModuleSpi;
use anydb_pg_engine::PgModule;

assert_eq!(PgModule::KIND, anydb_base::EngineKind::Pg);
```

`PgModule` integron autentikimin e vërtetë të organizatës, replikimin hyrës, daljen përmes `pgoutput` dhe llojet e serverit të protokollit të linjës; shtresa e aplikacionit mund t'i regjistrojë drejtpërdrejt — pa pasur nevojë për kod stub.

## Karakteristikat

- Asnjë veçori nuk është aktivizuar: bërthama e motorit
- `mock`: aktivizon emuluesin e integruar TiKV/PD për testim dhe debugim në një nyje të vetme
- `pg_abi`: lidh hostin vendor të zgjerimeve C
- `builtin_all` dhe veçoritë e veçanta të zgjerimeve individuale (`pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore`): aktivizon zgjerimet e integruara

`mock` përjashtohet nga ndërtimet e publikuara.
