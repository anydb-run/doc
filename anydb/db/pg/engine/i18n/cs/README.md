# anydb_pg_engine

Vestavěný engine PostgreSQL 19. Integruje katalogy, relace, DDL, DML, rutiny, sekundární stavy a logickou replikaci do jednoho statického modulu řízeného serverem lineárního protokolu.

## Řešené problémy

Exekuční zásobník PostgreSQL je podstatně rozsáhlejší než samotný lineární protokol. Sloučení enginu a serveru protokolu do jednoho aplikačního crate by donutilo i ostatní enginy odkazovat se na tento analyzátor a exekutér, což by vedlo k neustálému růstu aplikační vrstvy a ztížilo její revizi.

Tento crate zachovává pouze část enginu PostgreSQL:

- Persistování katalogů, organizace katalogů a mezipaměť deskriptorů
- Exekuce relací: kompletní pipeline `parser -> plan -> exec -> sysview -> gen`
- DDL, DML, partice, indexy, spouštěče a rutiny PL/pgSQL
- Sekundární stavy (HNSW, GIN, plnotextové vyhledávání, přelévání)
- Obousměrná logická replikace a hostitel rozšíření pluginů

Protokolově nezávislé Keyspace, odběry změn katalogů, GC a konfigurace pocházejí z [`anydb_runtime`](https://crates.io/crates/anydb_runtime); server lineárního protokolu pochází z `anydb_pg_server`.

## Použití

```rust
use anydb_engine_spi::EngineModuleSpi;
use anydb_pg_engine::PgModule;

assert_eq!(PgModule::KIND, anydb_base::EngineKind::Pg);
```

`PgModule` napojuje skutečné ověřování organizace, příchozí replikaci, odchozí `pgoutput` a typy serveru lineárního protokolu; aplikační vrstva je může přímo registrovat — bez nutnosti zástupného kódu.

## Funkcionality

- Žádné funkce nejsou povoleny: jádro enginu
- `mock`: povolí vestavěný simulátor TiKV/PD pro testování a ladění jednoho uzlu
- `pg_abi`: propojuje nativní hostitele rozšíření v jazyce C
- `builtin_all` a jednotlivé rozšiřující funkce (`pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore`): povolí vestavěná rozšíření

`mock` je při produkčním sestavení vyloučen.
