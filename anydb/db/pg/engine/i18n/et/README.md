# anydb_pg_engine

Manustatud PostgreSQL 19 mootor. See ühendab kataloogid, seansid, DDL, DML, rutiinid, teisese oleku ja loogilise replikatsiooni üheks staatiliseks mooduliks, mida juhib jooneprotokollide server.

## Lahendatud probleemid

PostgreSQL'i täitmishunnik on jooneprotokol

See crate säilitab ainult PostgreSQL'i mootori osa:

- Kataloogide püsiv salvestamine, kataloogide
- Seansside täitmine: täielik `parser -> plan -> exec -> sysview -> gen` töövooahel
- DDL, DML, partitsioneerimine, indeksid, käivitajad ja PL/pgSQL rutiinid
- Teisene olek (HNSW, GIN, täistekstiosa, ülev
- Kahepoolne loogiline replikatsioon ja laienduspulgikese host

Protokollist sõltumatud Keyspace, kataloogimuutuste tellimused, GC ja konfiguratsioon pärinevad [`anydb_runtime`](https://crates.io/crates/anydb_runtime) moodulist; jooneprotokollide server pärineb `anydb_pg_server` moodulist.

## Kasutamine

```rust
use anydb_engine_spi::EngineModuleSpi;
use anydb_pg_engine::PgModule;

assert_eq!(PgModule::KIND, anydb_base::EngineKind::Pg);
```

`PgModule` integreerib tegeliku organisatsiooni autentimise, sissetuleva replikatsiooni, `pgoutput` väljamineku ning jooneprotokollide serveri tüübid; rakenduskiht saab need otse registreerida — stubikoodi pole vaja.

## Omadused

- Mingit funktsiooni pole lubatud: mootori tuum
- `mock`: lubab manustatud TiKV/PD emulaatori testimiseks ja ühe sõlme silumiseks
- `pg_abi`: linkib natiivse C-laienduse hosti
- `builtin_all` ja iga eraldi laienduse funktsioon (`pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore`): lubab sisseehitatud laiendusi

`mock` jäetakse väljaandmisversiooni
