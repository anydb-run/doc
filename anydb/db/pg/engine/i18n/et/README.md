# anydb_pg_engine

Protsessisisene PostgreSQL 19 mootor. Koondab kataloogi, seansi, DDL-i, DML-i, rutiinid, teise taseme oleku ja loogilise replikatsiooni staatilisse moodulisse, mida juhatab juhtme-protokolli server.

## Probleem, mida see lahendab

PostgreSQLi täitmishunnik on palju suurem kui juhtme-protokoll ise. Mootori ja protokolli serveri ühendamine üheks rakenduskihiliseks kastiks sunnib teisi mootoreid linkima selle parsija ja täitjat ning paisutab rakenduskihi, kuni see muutub raskesti auditeeritavaks.

See kast hoiab ainult PostgreSQLi mootori osa:

- Kataloogi püsivus, organisatsiooni kataloog ja deskriptorite vahemälu
- Seansi täitmine: täielik `parser -> plan -> exec -> sysview -> gen` torustik
- DDL, DML, partitsioneerimine, indeksid, käivitajad ja PL/pgSQL rutiinid
- Teise taseme olek (HNSW, GIN, täistekstotsing, ülekanne)
- Kahepoolne loogiline replikatsioon ja laienduspulgikese host

Protokollisõltumatu Keyspace, kataloogimuutuste tellimus, GC ja konfiguratsioon pärinevad [`anydb_runtime`](https://crates.io/crates/anydb_runtime); juhtme-protokolli server pärineb `anydb_pg_server`-ist.

## Kasutamine

```rust
use anydb_engine_spi::EngineModuleSpi;
use anydb_pg_engine::PgModule;

assert_eq!(PgModule::KIND, anydb_base::EngineKind::Pg);
```

`PgModule` seob kokku tegeliku organisatsiooni autentimise, sissetuleva replikatsiooni, `pgoutput` väljamineku ja juhtme-protokolli serveri tüüpide; rakenduskiht registreerib selle otse – vahepealseid tühikaluseid pole vaja.

## Omadused

- Ühtegi omadust pole lubatud: mootori tuum
- `mock`: lubab protsessisisese TiKV/PD simulaatori testimiseks ja ühesõlmeliseks silumiseks
- `pg_abi`: linkib natiivse C-laienduse hosti
- `builtin_all` ja üksikud laienduse omadused (`pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore`): lubavad sisseehitatud laiendusi

`mock` on väljalaskeversioonidest välja jäetud.
