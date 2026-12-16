# anydb_pg_engine

Prozesu barruko PostgreSQL 19 motorra. Katalogoa, saioa, DDLa, DMLa, errutinak, bigarren mailako egoera eta erreplikazio logikoa protokolo-seriaren zerbitzariak gidatutako modul estatiko batean biltzen ditu.

## Konpontzen duen arazoa

PostgreSQLren exekuzio-estaka protokolo-seriaren bera baino askoz handiagoa da. Motorra eta protokolo-zerbitzaria aplikazio-geruzako kaxa bakar batean nahasteak bestelako motoreak analizatzaile eta exekutzaile horrekin lotzera behartzen ditu, eta aplikazio-geruza hainbeste handitzen du, ezen auditatzea zaila bihurtzen baita.

Kaxa honek PostgreSQL motorraren zatia baino ez du gordetzen:

- Katalogoaren iraunkortasuna, erakundeen katalogoa eta deskriptoreen kuxa
- Saioaren exekuzioa: `analizatzailea -> plangintza -> exekuzioa -> sistema-bista -> sorkuntza` lineamendu osoa
- DDLa, DMLa, partizionamendua, indeksak, pizgarriak eta PL/pgSQL errutinak
- Bigarren mailako egoera (HNSW, GIN, testu-osoko bilaketa, spill)
- Erreplikazio logiko bi noranzkoko eta pluginen hedapen-ostalaria

Protokoloarekiko agnostikoak diren Keyspace, katalogo-aldaketen harpidetza, GC eta konfigurazioa [`anydb_runtime`](https://crates.io/crates/anydb_runtime) kaxatik datoz; protokolo-seriaren zerbitzaria, berriz, `anydb_pg_server` kaxatik.

## Erabilera

```rust
use anydb_engine_spi::EngineModuleSpi;
use anydb_pg_engine::PgModule;

assert_eq!(PgModule::KIND, anydb_base::EngineKind::Pg);
```

`PgModule` erakundeen benetako autentifikazioa, sarrerako erreplikazioa, `pgoutput` irteerak eta protokolo-seriaren zerbitzari motak konektatzen ditu; aplikazio-geruzak zuzenean erregistratzen du, ez da ordezko stub-ik behar.

## Ezaugarriak

- Ezaugarririk gabe: motorraren nukleoa
- `mock`: prozesu barruko TiKV/PD simulagailua aktibatzen du, probetarako eta nodo bakarreko arazteketarako
- `pg_abi`: C jatorrizko hedapen-ostalaria lotzen du
- `builtin_all` eta hedapen-ezaugarri indibidualak (`pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore`): hedapen integratuak aktibatzen dituzte

`mock` kanpoan geratzen da askapen-eraikuntzetatik.
