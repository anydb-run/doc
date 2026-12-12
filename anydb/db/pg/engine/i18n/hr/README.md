# anydb_pg_engine

In-process PostgreSQL 19 engine. Sklapa katalog, sesije, DDL, DML, procedure, sekundarno stanje i logičku replikaciju u statički modul koji vodi server žičanog protokola.

## Koji problem rješava

Izvršni stup PostgreSQLa znatno je veći od samog žičanog protokola. Miješanje enginea i servera protokola u istom crateu na sloju aplikacije natjera ostale engineove da linkaju ovaj parser i izvršitelj, a sloj aplikacije napuhuje do točke gdje ga je teško pregledati.

Ovaj crate zadržava samo PostgreSQL engine:

- Persistencija kataloga, tenant katalog i keš deskriptora
- Izvršavanje sesije kroz cijeli lanac `parser -> plan -> exec -> sysview -> gen`
- DDL, DML, particioniranje, indeksi, triggeri i PL/pgSQL procedure
- Sekundarno stanje (HNSW, GIN, pretraga punog teksta, spill)
- Dvosmjerna logička replikacija i domaćin za plugin proširenja

Protokol-neovisni Keyspace, pretplata na promjene kataloga, GC i konfiguracija dolaze iz [`anydb_runtime`](https://crates.io/crates/anydb_runtime); server žičanog protokola dolazi iz `anydb_pg_server`.

## Način korištenja

```rust
use anydb_engine_spi::EngineModuleSpi;
use anydb_pg_engine::PgModule;

assert_eq!(PgModule::KIND, anydb_base::EngineKind::Pg);
```

`PgModule` veže stvarnu tenant autentifikaciju, dolaznu replikaciju, `pgoutput` odlaznu i tipove servera žičanog protokola; sloj aplikacije registrira ih izravno, bez placeholder implementacija.

## Značajke

- Prazne značajke: sam engine
- `mock`: omogućuje in-process TiKV/PD simulator za testiranje i debug na jednom čvoru
- `pg_abi`: linka domaćina nativnih C proširenja
- `builtin_all` i pojedinačne značajke proširenja (`pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore`): omogućuju ugrađena proširenja

`mock` se ne uključuje u release izgradnju.
