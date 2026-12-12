# anydb_pg_engine

Beágyazott PostgreSQL 19-es motor. A könyvtárat, az üléseket, a DDL-t, a DML-t, a rutinokat, a második szintű állapotot és a logikai replikációt olyan statikus modulokká állítja össze, amelyeket egy vinyulapi-protokoll-kiszolgáló vezérelhet.

## Milyen problémát old meg?

A PostgreSQL végrehajtási veremje jóval nagyobb, mint maga a vinyulapi-protokoll. Ha a motort és a protokoll-kiszolgálót egyetlen alkalmazásrétegi csomagba keverjük, a többi motort arra kényszerítjük, hogy kapcsolódjon ehhez az elemzőhöz és végrehajtóhoz, az alkalmazásréteg pedig olyan mértékben felduzzad, hogy már nehezen ellenőrizhető.

Ez a crate kizárólag a PostgreSQL motorját tartalmazza:

- A könyvtár tartós tárolása, a bérlői könyvtár és a leírók gyorsítótára
- Az ülés végrehajtásának teljes lánca: `parser -> plan -> exec -> sysview -> gen`
- DDL, DML, partíciók, indexek, triggerek és PL/pgSQL-rutinok
- Második szintű állapot (HNSW, GIN, teljes szöveges keresés, túlcsordulásos kiírás)
- Kétkirányú logikai replikáció és bővítmény-bővítési gazdagép

A protokolltól független Keyspace, a könyvtárváltozások előfizetése, a GC és a konfiguráció a [`anydb_runtime`](https://crates.io/crates/anydb_runtime) csomagból származik; a vinyulapi-protokoll-kiszolgáló pedig az `anydb_pg_server` csomagból.

## Használat

```rust
use anydb_engine_spi::EngineModuleSpi;
use anydb_pg_engine::PgModule;

assert_eq!(PgModule::KIND, anydb_base::EngineKind::Pg);
```

A `PgModule` valódi bérlői hitelesítést, bejövő replikációt, `pgoutput` kimenetet és vinyulapi-protokoll-kiszolgáló-típust köt össze; az alkalmazásréteg közvetlenül regisztrálhatja, helyettesítő megvalósítás nélkül.

## Jellemzők

- Üres jellemző: maga a motor
- `mock`: engedélyezi a beágyazott TiKV/PD-szimulátort teszteléshez és egygépes hibakereséshez
- `pg_abi`: a natív C-bővítmény-gazdagéphez kapcsolódik
- `builtin_all` és egyedi bővítmény-jellemzők (`pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore`): engedélyezik a beépített bővítményeket

A `mock` nem kerül be a kiadási összeállításba.
