# anydb_pg_engine

Procesový engine PostgreSQL 19. Zloží katalóg, reláciu, DDL, DML, rutiny, stav druhej vrstvy a logickú replikáciu do statických modulov, ktoré môže ovládať server sieťového protokolu.

## Aký problém rieši

Vykonávací stack PostgreSQL je podstatne väčší než samotný sieťový protokol. Zoskupenie enginu a servera protokolu do jedného balíka aplikačnej vrstvy by prinútilo ostatné enginy prepojiť sa s týmto analyzátorom a vykonávačom a zároveň by aplikačná vrstva narástla do rozmerov, ktoré by bolo ťažké preskúmať.

Tento crate zachováva iba časť enginu PostgreSQL:

- Trvalé ukladanie katalógov, katalógy tenantov a vyrovnávacia pamäť deskriptorov
- Celý reťazec relácie: `parser -> plan -> exec -> sysview -> gen`
- DDL, DML, partície, indexy, spúšťače a rutiny PL/pgSQL
- Stav druhej vrstvy (HNSW, GIN, fulltextové vyhľadávanie, prepisovanie)
- Obojsmerná logická replikácia a hostiteľ rozšírení pomocou pluginov

Protokolovo nezávislé Keyspace, odber zmien katalógov, GC a konfigurácia pochádzajú z [`anydb_runtime`](https://crates.io/crates/anydb_runtime); server sieťového protokolu pochádza z `anydb_pg_server`.

## Spôsob použitia

```rust
use anydb_engine_spi::EngineModuleSpi;
use anydb_pg_engine::PgModule;

assert_eq!(PgModule::KIND, anydb_base::EngineKind::Pg);
```

`PgModule` viaže skutočnú autentifikáciu tenantov, prichádzajúcu replikáciu, odchádzajúci `pgoutput` a typ servera sieťového protokolu; aplikačná vrstva ich priamo zaregistruje bez potreby náhradnej implementácie.

## Funkcionality

- Žiadna funkcionálna položka: samotný engine
- `mock`: Aktivuje interný emulátor TiKV/PD na testovanie a ladenie v samostatnom procese
- `pg_abi`: Prepojí hostiteľa natívnych C rozšírení
- `builtin_all` a jednotlivé rozširujúce funkcionality (`pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore`): Aktivuje zabudované rozšírenia

`mock` sa nezahrnie do produkčnej zostavy.
