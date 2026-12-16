# anydb_pg_engine

Vnútorný modul PostgreSQL 19. Spája katalóg, relácie, DDL, DML, rutiny, stav druhej úrovne a logickú replikáciu do statického modulu riadeného serverom protokolu cez sieťové rozhranie.

## Problém, ktorý rieši

Výkonný zásobník PostgreSQL je podstatne väčší než samotný protokol cez sieťové rozhranie. Spojenie modulu a servera protokolu do jedného crate-u aplikačnej vrstvy núti ostatné moduly prepojiť sa s týmto analyzátorom a spúšťacím mechanizmom, čím sa aplikačná vrstva zväčšuje natoľko, že ju je ťažké audítovať.

Tento crate obsahuje iba časť týkajúcu sa modulu PostgreSQL:

- Uchovávanie katalógu, katalóg organizácie a vyrovnávacia pamäť popisovačov
- Spúšťanie relácií: celý pipeline `parser -> plan -> exec -> sysview -> gen`
- DDL, DML, partícionovanie, indexy, spúšťače a rutiny PL/pgSQL
- Stav druhej úrovne (HNSW, GIN, fulltextové vyhľadávanie, spill)
- Obojsmerná logická replikácia a hostiteľ pluginových rozšírení

Nezávislé od protokolu Keyspace, odber zmien katalógu, GC a konfigurácia pochádzajú z [`anydb_runtime`](https://crates.io/crates/anydb_runtime); server protokolu cez sieťové rozhranie pochádza z `anydb_pg_server`.

## Použitie

```rust
use anydb_engine_spi::EngineModuleSpi;
use anydb_pg_engine::PgModule;

assert_eq!(PgModule::KIND, anydb_base::EngineKind::Pg);
```

`PgModule` pripája skutočnú autentifikáciu organizácie, príchozú replikáciu, odchádzajúci `pgoutput` a typy servera protokolu cez sieťové rozhranie; aplikačná vrstva ho registruje priamo — nie sú potrebné žiadne náhradné stuby.

## Funkcie

- Bez aktivovaných funkcií: jadro modulu
- `mock`: aktivuje vnútorný simulátor TiKV/PD na testovanie a ladenie na jednom uzle
- `pg_abi`: prepojí natívneho hostiteľa rozšírení v jazyku C
- `builtin_all` a jednotlivé funkcie rozšírení (`pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore`): aktivujú zabudované rozšírenia

`mock` sa vylučuje z produkčných zostavení.
