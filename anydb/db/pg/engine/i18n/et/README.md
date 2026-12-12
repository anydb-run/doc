# anydb_pg_engine

Protsessisisene PostgreSQL 19 mootor. See koondab kataloogid, seansid, DDL-i, DML-i, rutiinid, teise taseme oleku ja loogilise replikatsiooni staatiliseks mooduliks, mida saab juhtida jooneprotokollipõhise serveriga.

## Millise probleemi see lahendab

PostgreSQLi täitmishunnik on jooneprotokolli endast palju suurem. Mootori ja protokolli serveri segamine ühte rakenduskihi paketti sunniks teisi mootoreid selle analüsaatori ja täituri külge linkima ning paisutaks rakenduskihi nii suureks, et seda oleks raske läbi vaadata.

See crate hoiab alles ainult PostgreSQLi mootori osa:

- Kataloogide püsiv salvestamine, tenantide kataloogid ja deskriptorite vahemälu
- Seansi täitmise kogu ahel: `parser -> plan -> exec -> sysview -> gen`
- DDL, DML, partitsioneerimine, indeksid, käivitajad ja PL/pgSQLi rutiinid
- Teise taseme olek (HNSW, GIN, täistekstiuuring, ülevool)
- Kahepoolne loogiline replikatsioon ja pistikprogrammi laienduste host

Protokollisõltumatud Keyspace, kataloogimuutuste tellimused, GC ja konfiguratsioon pärinevad [`anydb_runtime`](https://crates.io/crates/anydb_runtime) moodulist; jooneprotokollipõhine server pärineb `anydb_pg_server` moodulist.

## Kasutusviis

```rust
use anydb_engine_spi::EngineModuleSpi;
use anydb_pg_engine::PgModule;

assert_eq!(PgModule::KIND, anydb_base::EngineKind::Pg);
```

`PgModule` seob tegeliku tenantide autentimise, sissetuleva replikatsiooni, `pgoutput` väljamineku ja jooneprotokollipõhise serveri tüübi; rakenduskiht registreerib selle otse, täiteid ei ole vaja.

## Omadused

- Puuduvad omadused: mootori põhiosa
- `mock`: aktiveerib protsessisisese TiKV/PD emulaatori testideks ja üksikmasina silumiseks
- `pg_abi`: linkib kohalike C-laienduste hostiga
- `builtin_all` ja üksikute laienduste omadused (`pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore`): aktiveerivad sisseehitatud laiendused

`mock` ei sisaldu avaldatud koostistes.
