# anydb_pg_engine

Procesně integrovaný engine PostgreSQL 19. Sdružuje katalogy, session, DDL, DML, rutiny, stav druhé úrovně a logickou replikaci do statického modulu, který lze řídit serverem linkového protokolu.

## Co tento modul řeší

Spouštěcí zásobník PostgreSQL je podstatně rozsáhlejší než samotný linkový protokol. Spojení enginu se serverem protokolu do jednoho balíčku aplikační vrstvy by donutilo ostatní enginy propojit s tímto analyzátorem a spouštěčem a zároveň by aplikační vrstvu natolik rozrostlo, že by ji bylo obtížné kontrolovat.

Tento crate zachovává pouze část enginu PostgreSQL:

- Přetrvávání katalogů, katalogy tenantů a vyrovnávací paměť deskriptorů
- Celý spouštěcí řetězec session `parser -> plan -> exec -> sysview -> gen`
- DDL, DML, partitionování, indexy, spouštěče a rutiny PL/pgSQL
- Stav druhé úrovně (HNSW, GIN, fulltextové vyhledávání, výpis do souboru)
- Dvousměrná logická replikace a hostitel pluginových rozšíření

Protokolově nezávislé Keyspace, odběry změn katalogů, GC a konfigurace pocházejí z [`anydb_runtime`](https://crates.io/crates/anydb_runtime); server linkového protokolu pochází z `anydb_pg_server`.

## Způsob použití

```rust
use anydb_engine_spi::EngineModuleSpi;
use anydb_pg_engine::PgModule;

assert_eq!(PgModule::KIND, anydb_base::EngineKind::Pg);
```

`PgModule` propojí skutečnou autentizaci tenantů, příchozí replikaci, odchozí `pgoutput` a typ serveru linkového protokolu; aplikační vrstva jej přímo registruje bez nutnosti placeholder implementací.

## Funkcionality

- Žádné funkcionality: samotné jádro enginu
- `mock`: Povolí interní emulátor TiKV/PD pro testování a ladění na jednom stroji
- `pg_abi`: Propojí hostitele nativních rozšíření v jazyce C
- `builtin_all` a samostatné funkcionality rozšíření (`pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore`): Povolí vestavěná rozšíření

`mock` není zahrnuto do produkční sestavy.
