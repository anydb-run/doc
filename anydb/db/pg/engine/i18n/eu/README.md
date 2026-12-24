# anydb_pg_engine

PostgreSQL 19 motor integratua. Direktorioak, saioak, DDLak, DMLak, errutinak, bigarren mailako egoerak eta erreplikazio logikoa lineako protokoloaren zerbitzariak bultzatutako modulu estatiko bakarrean integratzen ditu.

## Konpondutako arazoa

PostgreSQLren exekuzio-estakaia lineako protokoloa bera baino askoz handiagoa da. Motorra eta protokoloaren zerbitzaria aplikazio-geruzako crate berean nahasteak bestelako motoreek analisari eta exekutzaile horrekin ere lotu behar izatea eragin dezake, aplikazio-geruza etengabe hazi eta auditatzeko zaila bihurtuz.

Crate honek PostgreSQL motorraren zatia baino ez du gordetzen:

- Direktorioen iraunkortzea, erakunde-direktorioak eta deskriptore-cachea
- Saioen exekuzioa: `parser -> plan -> exec -> sysview -> gen` lanaldi osoa
- DDLak, DMLak, partizioak, indizeak, triggerrak eta PL/pgSQL errutinak
- Bigarren mailako egoerak (HNSW, GIN, testu-osoko bilaketa, diskora irteera)
- Erreplikazio logiko bi noranzkoko eta pluginen hedapen-ostalaria

Protokoloarekiko independenteak diren Keyspacea, direktorio-aldaketen harpidetzak, GC eta konfigurazioa [`anydb_runtime`](https://crates.io/crates/anydb_runtime) liburutik datoz; lineako protokoloaren zerbitzaria, berriz, `anydb_pg_server` liburutik.

## Erabilera

```rust
use anydb_engine_spi::EngineModuleSpi;
use anydb_pg_engine::PgModule;

assert_eq!(PgModule::KIND, anydb_base::EngineKind::Pg);
```

`PgModule` benetako erakunde-egiaztapenarekin, sarrerako erreplikazioarekin, `pgoutput` irteerarekin eta lineako protokoloaren zerbitzari motekin integratzen da; aplikazio-geruzak zuzenean erregistratu ahal du, kode-ordezketarik gabe.

## Ezaugarriak

- Ezaugarririk gabe: motorraren nukleoa
- `mock`: TiKV/PD simulatzaile integratua aktibatzen du, testetarako eta nodo bakarreko arazketarako
- `pg_abi`: C jatorrizko hedapen-ostalaria lotzen du
- `builtin_all` eta banakako hedapen-ezaugarriak (`pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore`): eraikitako hedapenak aktibatzen ditu

`mock` ez da argitalpeneko konpilazioetan sartzen.
