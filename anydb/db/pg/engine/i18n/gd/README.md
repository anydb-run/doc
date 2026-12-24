# anydb_pg_engine

Inneal PostgreSQL 19 air a ghabhail a-steach. Bidh e a' co-aonadh clàran, seiseanan, DDL, DML, ro-ràdhain, staid dàrna ìre agus lethbhreacadh loidsigeach ann an aon mhodul stèidhichte air a stiùireadh le frithealaiche pròtacail loidhne.

## Duilgheadasan air am fuasgladh

Tha stac giùlain PostgreSQL fada nas motha na am pròtacal loidhne fhèin. Ma chuirear an t-inneal agus frithealaiche a' phròtacail anns an aon crate air ìre an aplacaid, sparraidh e innealan eile gus an luchd-mion-sgrùdaidh agus an luchd-giùlain seo a cheangal cuideachd, rud a dh'adhbhraicheas fàs leantainneach anns an ìre aplacaid agus duilgheadas auditadh.

Chan eil an crate seo a' cumail ach pàirt inneal PostgreSQL:

- Maireachd chlàran, eagrachadh clàran agus tasgan deaschuraidhean
- Giùlan seisean: sreath-obrach iomlan `parser -> plan -> exec -> sysview -> gen`
- DDL, DML, pàirteachadh, clàran-amais, brosnachaidhean agus ro-ràdhain PL/pgSQL
- Staid dàrna ìre (HNSW, GIN, lorg teacsa slàn, sgrìobhadh a-mach)
- Reavachadh loidsigeach dà-shligheach agus host leudachaidh plugan

Tha Keyspace neo-eisimeileach bho phròtacal, fo-sgrìobhaidhean airson atharrachaidhean clàran, GC agus rèiteachadh a' tighinn bho [`anydb_runtime`](https://crates.io/crates/anydb_runtime); tha frithealaiche pròtacail loidhne bho `anydb_pg_server`.

## Cleachdadh

```rust
use anydb_engine_spi::EngineModuleSpi;
cleachd a’ chlas PgModule bho anydb_pg_engine;

dearbhail gu bheil PgModule::KIND co-ionann ri anydb_base::EngineKind::Pg;
```

Tha `PgModule` a' ceangal dearbhadh eagrachaidh fìor, lethbhreacadh a-steach, `pgoutput` a-mach agus seòrsaichean frithealaiche pròtacail loidhne; faodaidh an ìre aplacaid a chlàradh gu dìreach—gun chòd-stùilean riatanach.

## Feartan

- Gun fheart sam bith air a chur air: cridhe an inneil
- `mock`: Cuir air emulair TiKV/PD air a ghabhail a-steach, airson deuchainnean agus deasachadh aon-nod
- `pg_abi`: ceanglaicheas e host an leudachaidh C thùsail
- `builtin_all` agus gach feart leudachaidh fa leth (`pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore`): Cuir air leudachaidhean togte

Thathar a' seachnadh `mock` ann an togail foillseachaidh.
