# anydb_pg_engine

Beágyazott PostgreSQL 19 motor. A kataloguszokat, munkameneteket, DDL-t, DML-t, routinekat, másodlagos állapotot és a logikai replikációt egyetlen, a vezetékes protokoll-kiszolgáló által vezérelt statikus modulba integrálja.

## Megoldott problémák

A PostgreSQL futtatóvereme jóval nagyobb, mint maga a vezetékes protokoll. Ha a motort és a protokoll-kiszolgálót ugyanabba az alkalmazásrétegű crate-ba keverjük, a többi motornak is ehhez a szintaktikai elemzőhöz és végrehajtóhoz kell kapcsolódnia, ami az alkalmazásréteg folyamatos duzzadásához és nehezen auditálhatóvá válásához vezet.

Ez a crate kizárólag a PostgreSQL motorrészét tartalmazza:

- Katalogusz-tartósítás, szervezeti katalogusz és leírók gyorsítótárazása
- Munkamenet-végrehajtás: a teljes `parser -> plan -> exec -> sysview -> gen` feldolgozási sor
- DDL, DML, partíciók, indexek, triggerek és PL/pgSQL routinek
- Másodlagos állapotok (HNSW, GIN, teljes szöveges keresés, túlcsordulás)
- Kétirányú logikai replikáció és a bővítménykiterjesztés-gazda

A protokollfüggetlen Keyspace, a kataloguszváltozások előfizetése, a GC és a konfiguráció a [`anydb_runtime`](https://crates.io/crates/anydb_runtime) modulból származik; a vezetékes protokoll-kiszolgáló pedig az `anydb_pg_server`-ből.

## Használat

```rust
use anydb_engine_spi::EngineModuleSpi;
use anydb_pg_engine::PgModule;

assert_eq!(PgModule::KIND, anydb_base::EngineKind::Pg);
```

A `PgModule` valódi szervezeti hitelesítést, bejövő replikációt, `pgoutput` kimenetet és vezetékes protokoll-kiszolgáló-típusokat kapcsol be; az alkalmazásréteg közvetlenül regisztrálhatja — nincs szükség helyettesítő stub-kódra.

## Jellemzők

- Nincs feature engedélyezve: a motor magja
- `mock`: bekapcsolja a beágyazott TiKV/PD szimulátort teszteléshez és egycsomópontos hibakereséshez
- `pg_abi`: összekapcsolja a natív C-bővítménykiterjesztés-gazdát
- `builtin_all` és az egyes kiterjesztési feature-ok (`pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore`): bekapcsolja a beépített kiterjesztéseket

A `mock` a kiadási buildből kizárásra kerül.
