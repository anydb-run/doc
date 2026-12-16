# anydb_pg_engine

Inneal PostgreSQL 19 a-staigh a' phròiseis. Tha e a' cruinneachadh clàr, seisean, DDL, DML, modhan, staid an dàrna ìre, agus reavachadh loidsigeach a-steach do mhodul stèidhichte a tha air a stiùireadh leis an fhrithealaiche pròtacail uèir.

## An Duilgheadas a Tha e A' Fuasgladh

Tha stac chuir an gnìomh PostgreSQL fada nas motha na am pròtacal uèir fhèin. Ma chuireas an t-inneal agus am frithealaiche pròtacail a-steach do aon chrate air an ìre aplacaid, thathar a' toirt air innealan eile am breacaire agus an giùlaiche seo a cheangal, agus tha sin a' meudachadh an ìre aplacaid gus nach eil e furasta a sgrùdadh.

Chan eil an crate seo a' cumail ach pàirt inneal PostgreSQL:

- Seasmhachd clàir, clàr eagrachaidh, agus tasgadh mìneachaidh
- Giùlan seisean: an slighe iomlan `parser -> plan -> exec -> sysview -> gen`
- DDL, DML, roinneadh, clàran-amais, brosnachaidhean, agus modhan PL/pgSQL
- Staid an dàrna ìre (HNSW, GIN, rannsachadh teacsa-iomlan, spill)
- Reavachadh loidsigeach dà-shligheach agus host leudachaidh plugan

Tha Keyspace neo-eisimeileach bho phròtacal, fo-sgrìobhadh air atharrachaidhean clàir, GC, agus suidheachadh a' tighinn bho [`anydb_runtime`](https://crates.io/crates/anydb_runtime); tha am frithealaiche pròtacail uèir a' tighinn bho `anydb_pg_server`.

## Cleachdadh

```rust
use anydb_engine_spi::EngineModuleSpi;
cleachd a’ chlas PgModule bho anydb_pg_engine;

dearbhail gu bheil PgModule::KIND co-ionann ri anydb_base::EngineKind::Pg;
```

`PgModule` a’ ceangal a-steach fìor dhearbhadh-inntrigidh eagrachaidh, ath-riochdachadh a-steach, `pgoutput` a-mach, agus seòrsaichean frithealaiche phròtacal ceangail; clàraichidh an t-sreath aplacaid e gu dìreach—gun fheum air stuban àiteachair;

## Feartan

- Chan eil feartan air an comasachadh: cridhe an einnsein
- `mock`: comasaicheas e samhladair TiKV/PD taobh a-staigh a’ phròiseis airson deuchainn agus mion-sgrùdadh aon-nod
- `pg_abi`: ceanglaicheas e host an leudachaidh C thùsail
- `builtin_all` agus feartan leudachaidh fa leth (`pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore`): comasaicheas iad leudachaidhean togte

Thathar a’ dùnadh a-mach `mock` bho thogail foillseachaidh.
