# anydb_pg_engine

Beépített PostgreSQL 19-es motor. A katalógust, az ülést, a DDL-t, a DML-t, a rutinokat, a másodlagos szintű állapotot és a logikai replikációt egyetlen, a hálózati protokoll szervertől vezérelt statikus modulba tömöríti.

## A megoldott probléma

A PostgreSQL futtatóvereme jóval nagyobb, mint maga a hálózati protokoll. A motor és a protokollszerver egyetlen alkalmazásrétegi dobozba történő egyesítése arra kényszeríti a többi motort, hogy ezt az elemzőt és futtatót is bekapcsolja, miközben az alkalmazásréteget annyira felfújja, hogy azt már nehéz ellenőrizni.

Ez a doboz kizárólag a PostgreSQL motorral kapcsolatos részeket tartalmazza:

- A katalógus tartósítása, a szervezeti katalógus és a leírók gyorsítótára
- Ülésvégrehajtás: a teljes `parser -> plan -> exec -> sysview -> gen` folyamat
- DDL, DML, partícionálás, indexek, triggerek és PL/pgSQL-rutinok
- Másodlagos szintű állapot (HNSW, GIN, teljes szöveges keresés, spill)
- Kétirányú logikai replikáció és a bővítménykiterjesztés-gazda

A protokollfüggetlen Keyspace, a katalógusváltozás-előfizetés, a GC és a konfiguráció a [`anydb_runtime`](https://crates.io/crates/anydb_runtime) modulból származik; a hálózati protokoll szervert pedig az `anydb_pg_server` biztosítja.

## Használat

```rust
use anydb_engine_spi::EngineModuleSpi;
use anydb_pg_engine::PgModule;

assert_eq!(PgModule::KIND, anydb_base::EngineKind::Pg);
```

A `PgModule` összekapcsolja a valódi szervezeti hitelesítést, a bejövő replikációt, a `pgoutput` kimenetet és a hálózati protokollszerver típusait; az alkalmazásréteg közvetlenül regisztrálja, így nincs szükség helyettesítő csökevényekre.

## Jellemzők

- Nincs bekapcsolt jellemző: a motor alapja
- `mock`: beépített TiKV/PD-szimulátort engedélyez teszteléshez és egycsomópontos hibakereséshez
- `pg_abi`: összekapcsolja a natív C-bővítménykiterjesztés-gazdát
- `builtin_all` és az egyes bővítményjellemzők (`pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore`): engedélyezik a beépített bővítményeket

A `mock` ki van zárva a kiadási összeállításokból.
