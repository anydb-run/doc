# anydb_pg_engine

Prozesu-barreko PostgreSQL 19 motorra. Katalogoak, saioak, DDL, DML, errutinak, bigarren mailako egoerak eta erreplikazio logikoa, kable-protokoloaren zerbitzariak gidatu ditzakeen modulu estatikoan bildu egiten ditu.

## Zer arazo konpontzen du?

PostgreSQLen exekuzio-estakaia kable-protokoloa bera baino askoz handiagoa da. Motorra eta protokolo-zerbitzaria aplikazio-geruzako crate batean nahasteak beste motorrei analisatzaile eta exekutzaile hauekin lotzera behartzen ditu, eta aplikazio-geruza berrikustea zaildu arte handitzen du.

Crate honek PostgreSQL motorraren zatia baino ez du gordetzen:

- Katalogoen iraunkortasuna, arrendatzaileen katalogoak eta deskriptoreen cachea
- Saioek `parser -> plan -> exec -> sysview -> gen` kate osoa exekutatzen dute
- DDL, DML, partizioak, indizeak, triggerrak eta PL/pgSQL errutinak
- Bigarren mailako egoerak (HNSW, GIN, testu-osoko bilaketa, gainditzea)
- Bi noranzkoetako erreplikazio logikoa eta plugin/hedapenen ostalaria

Protokoloarekiko independenteak diren Keyspace, katalogo-aldaketen harpidetzak, GC eta konfigurazioa [`anydb_runtime`](https://crates.io/crates/anydb_runtime) liburutik datoz; kable-protokoloaren zerbitzaria, berriz, `anydb_pg_server`-tik.

## Erabilera-modua

```rust
use anydb_engine_spi::EngineModuleSpi;
use anydb_pg_engine::PgModule;

assert_eq!(PgModule::KIND, anydb_base::EngineKind::Pg);
```

`PgModule`-k benetako arrendatzaile-egiaztapena, sarrerako erreplikazioa, `pgoutput` irteera eta kable-protokoloaren zerbitzari-mota lotzen ditu; aplikazio-geruzak zuzenean erregistratu behar du, inplementazio-ordezkoen beharrik gabe.

## Ezaugarriak

- Ezaugarrik ez: motorraren bera
- `mock`: prozesu-barreko TiKV/PD simulagailua aktibatzen du, probetarako eta makina bakarreko arazketarako
- `pg_abi`: C jatorrizko hedapenen ostalariarekin lotzen du
- `builtin_all` eta banakako hedapen-ezaugarriak (`pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore`): barneko hedapenak aktibatzen ditu

`mock` ez da argitalpeneko eraikuntzetan sartuko.
