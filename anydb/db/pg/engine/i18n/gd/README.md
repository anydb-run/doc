# anydb_pg_engine

Inneal PostgreSQL 19 taobh a-staigh a' phròiseis. Bidh e a' togail stiùiridh, seiseanan, DDL, DML, rutin, staid dàrna ìre is lethbhreacadh loidsigeach gu modailean stèidhichte a ghabhas stiùireadh le frithealaiche pròtacail loidhne.

## Dè an duilgheadas a tha e a' fuasgladh?

Tha stac giùlain PostgreSQL fada nas motha na am pròtacal loidhne fhèin. Ma mheasgaicheas tu am modh-obrach is an frithealaiche pròtacail ann an aon phacad còmhdhail, bheir sin air innealan eile a cheangal ris an luchd-mion-sgrùdaidh is an luchd-giullaidh seo, agus fàsaidh an còmhdhail cho mòr 's nach eil e furasta a sgrùdadh.

Chan eil an crate seo a' cumail ach pàirt inneal PostgreSQL:

- Stèidheachd stiùiridh, stiùiridhean sealbhadairean is tasgadan deasachaidhean
- Giùlan iomlan nan seiseanan `parser -> plan -> exec -> sysview -> gen`
- DDL, DML, roinneadh, clàran-amais, trigeran is rutin PL/pgSQL
- Staid dàrna ìre (HNSW, GIN, lorg teacsa slàn, sgrìobhadh a-mach)
- Lethbhreacadh loidsigeach dà-thaobhach is taigh-òsta leudachaidhean plugan

Tha Keyspace neo-eisimeileach bho phròtacal, fo-sgrìobhaidhean airson atharrachaidhean stiùiridh, GC is rèiteachadh bho [`anydb_runtime`](https://crates.io/crates/anydb_runtime); tha frithealaiche pròtacail loidhne bho `anydb_pg_server`.

## Mar a chleachdar e

```rust
use anydb_engine_spi::EngineModuleSpi;
use anydb_pg_engine::PgModule;

assert_eq!(PgModule::KIND, anydb_base::EngineKind::Pg);
```

Nasgaichidh `PgModule` dearbhadh sealbhadairean fìor, lethbhreacadh a-steach, `pgoutput` a-mach is seòrsaichean frithealaiche pròtacail loidhne; clàraichidh an còmhdhail gu dìreach gun luachan àiteachaidh a bhith a dhìth.

## Feartan

- Gun fheart: am modh-obrach fhèin
- `mock`: cuiridh air dòigh emuladair TiKV/PD taobh a-staigh a' phròiseis airson deuchainnean is deasachadh air inneal aonaranach
- `pg_abi`: ceanglaicheas taigh-òsta leudachaidhean C thùsail
- `builtin_all` is feartan leudachaidh fa leth (`pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore`): cuiridh air dòigh leudachaidhean togte

Nì `mock` a dhol a-steach do thogail foillseachaidh.
