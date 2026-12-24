# anydb_pg_engine

Injini ya PostgreSQL 19 iliyojengewa ndani. Hujumuisha direktori, vikao, DDL, DML, rutin, hali ya kiwango cha pili na nakala ya kimantiki katika moduli isiyobadilika moja inayoendeshwa na seva ya protokoli ya mistari.

## Matatizo yaliyotatuliwa

Stack ya utekelezaji ya PostgreSQL ni kubwa zaidi kuliko protokoli ya mistari yenyewe. Kuchanganya injini na seva ya protokoli katika crate moja ya tabaka la programu kunalazimisha injini nyingine pia zimeunganishwa na parser na utekelezaji huu, jambo linalosababisha tabaka la programu kuendelea kukua na kuwa gumu kukaguliwa.

crate hii hudumisha sehemu ya injini ya PostgreSQL pekee:

- uhifadhi wa direktori, uundaji wa direktori na hifadhidata ya desipeta
- utekelezaji wa vikao: mtiririko kamili wa `parser -> plan -> exec -> sysview -> gen`
- DDL, DML, vipande, fahirisi, vitendaji na rutin za PL/pgSQL
- hali ya kiwango cha pili (HNSW, GIN, utafutaji wa maandishi yote, uandikaji wa ziada)
- Uigaji wa kimantiki wa pande mbili na mahali pa upanuzi wa plugin

Keyspace isiyotegemea protokoli, usajili wa mabadiliko ya direktori, GC na mipangilio hutolewa kutoka [`anydb_runtime`](https://crates.io/crates/anydb_runtime); seva ya protokoli ya mistari hutolewa kutoka `anydb_pg_server`.

## Matumizi

```rust
use anydb_engine_spi::EngineModuleSpi;
use anydb_pg_engine::PgModule;

assert_eq!(PgModule::KIND, anydb_base::EngineKind::Pg);
```

`PgModule` huingiza uthibitishaji halisi wa shirika, nakala inayoingia, `pgoutput` inayotoka na aina za seva ya protokoli ya mistari; tabaka la programu linaweza kujiandikisha moja kwa moja—bila kuhitaji msimbo wa kuingiza kama kizingiti.

## Sifa

- hakuna kipengele kilichowashwa: kiini cha injini
- `mock`: huwasha kifaa cha kuiga cha TiKV/PD kilichojengewa ndani, kwa ajili ya majaribio na utatuzi wa hitilafu kwenye nodi moja
- `pg_abi`: hufunga mahali pa upanuzi wa C asili
- `builtin_all` na vipengele mbalimbali vya upanuzi (`pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore`): huwasha upanuzi uliojengewa ndani

`mock` haijumuishwi katika ujenzi wa toleo rasmi.
