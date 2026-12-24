# anydb_pg_engine

Vstavaný engine PostgreSQL 19. Integruje katalógy, relácie, DDL, DML, rutiny, sekundárne stavy a logickú replikáciu do jedného statického modulu ovládaného serverom wire protocol.

## Vyriešené problémy

Výkonnostný zásobník PostgreSQL je podstatne rozsiahlejší než samotný wire protocol. Zliatie enginu so serverom protokolu do toho istého aplikačného crate prinúti aj ostatné enginy prepojiť sa s týmto analyzátorom a vykonávačom, čo vedie k neustálemu nárastu aplikačnej vrstvy a sťažuje jej audit.

Tento crate zachováva iba časť enginu PostgreSQL:

- Perzistentné katalógy, organizácia katalógov a vyrovnávací cache deskriptorov
- Vykonávanie relácií: kompletný pipeline `parser -> plan -> exec -> sysview -> gen`
- DDL, DML, partície, indexy, spúšťače a rutiny PL/pgSQL
- Sekundárne stavy (HNSW, GIN, fulltextové vyhľadávanie, spill)
- Obojsmerná logická replikácia a hostiteľ pluginových rozšírení

Protokolovo nezávislé Keyspace, odber zmien katalógu, GC a konfigurácia pochádzajú z [`anydb_runtime`](https://crates.io/crates/anydb_runtime); server wire protocol pochádza z `anydb_pg_server`.

## Použitie

```rust
use anydb_engine_spi::EngineModuleSpi;
use anydb_pg_engine::PgModule;

assert_eq!(PgModule::KIND, anydb_base::EngineKind::Pg);
```

`PgModule` napája skutočné overovanie organizácie, vstupnú replikáciu, výstupný `pgoutput` a typy servera

## Funkcie

- Žiadna funkcia nie je povolená: jadro enginu
- `mock`: Povolí vstavaný simulátor TiKV/PD, určený na testovanie a ladenie jedného uzla
- `pg_abi`: prepojí natívneho hostiteľa rozšírení v jazyku C
- `builtin_all` a jednotlivé nezávislé rozširujúce funkcie (`pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore`): Povolí zabudované rozšírenia

`mock` je vylúčený z produkčnej build.
