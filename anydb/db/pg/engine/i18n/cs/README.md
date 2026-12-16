# anydb_pg_engine

Integrovaný modul PostgreSQL 19. Sdružuje katalog, relace, DDL, DML, rutiny, stav druhé úrovně a logickou replikaci do statického modulu řízeného serverem protokolu wire-protocol.

## Řešený problém

Spouštěcí zásobník PostgreSQL je mnohem rozsáhlejší než samotný protokol wire-protocol. Spojení modulu a serveru protokolu do jediného modulu aplikační vrstvy nutí ostatní moduly propojovat tento parser a spouštěč a nafukuje aplikační vrstvu natolik, že je obtížně auditovatelná.

Tento modul zachovává pouze část týkající se modulu PostgreSQL:

- Přetrvávání katalogu, katalog organizace a mezipamět deskriptorů
- Spouštění relací: kompletní řetězec `parser -> plan -> exec -> sysview -> gen`
- DDL, DML, partice, indexy, spouštěče a rutiny PL/pgSQL
- Stav druhé úrovně (HNSW, GIN, fulltextové vyhledávání, přelévání)
- Obousměrná logická replikace a hostitel rozšíření pluginů

Nezávislé na protokolu Keyspace, odběr změn katalogu, GC a konfigurace pocházejí z [`anydb_runtime`](https://crates.io/crates/anydb_runtime); server protokolu wire-protocol pochází z `anydb_pg_server`.

## Použití

```rust
use anydb_engine_spi::EngineModuleSpi;
use anydb_pg_engine::PgModule;

assert_eq!(PgModule::KIND, anydb_base::EngineKind::Pg);
```

`PgModule` propojuje skutečné ověřování organizace, příchozí replikaci, odchozí `pgoutput` a typy serveru protokolu wire-protocol; aplikační vrstva jej registruje přímo — nejsou potřeba žádné náhradní stuby.

## Funkcionality

- Žádné funkcionality zapnuty: jádro modulu
- `mock`: zapíná integrovaný simulátor TiKV/PD pro testování a ladění na jednom uzlu
- `pg_abi`: propojuje nativní hostitele rozšíření v jazyce C
- `builtin_all` a jednotlivá rozšíření (`pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore`): zapínají vestavěná rozšíření

`mock` je v produkčních sestavách vyloučena.
