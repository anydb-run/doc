# anydb_pg_engine

'n In-proses PostgreSQL 19-enjin. Dit versamel die katalogus, sessies, DDL, DML, roetines, laag-2-toestand en logiese replikasie tot statiese modules wat deur 'n lynprotokolbediener aangedryf kan word.

## Watter probleem los dit op?

PostgreSQL se uitvoerstapel is veel groter as die lynprotokol self. Deur die enjin en die protokolbediener in een toepassingslaagpakket saam te voeg, word ander enjins gedwing om hierdie ontleder en uitvoerder te koppel, en word die toepassingslaag so geïnfleërd dat dit moeilik word om te hersien.

Hierdie crate behou slegs die PostgreSQL-enjindeel:

- Katalogusduurbaarheid, huurderkatalogusse en deskriptorkas
- Sessie-uitvoering oor die volle ketting: `parser -> plan -> exec -> sysview -> gen`
- DDL, DML, partisionering, indekse, snellers en PL/pgSQL-roetines
- Laag-2-toestand (HNSW, GIN, volteksoek, oorstroomskryf)
- Wedersydse logiese replikasie en gasheer vir invoegstukuitbreidings

Protokolonafhanklike Keyspace, katalogusveranderingsintekeninge, GC en konfigurasie kom uit [`anydb_runtime`](https://crates.io/crates/anydb_runtime); die lynprotokolbediener kom uit `anydb_pg_server`.

## Gebruikswyse

```rust
use anydb_engine_spi::EngineModuleSpi;
use anydb_pg_engine::PgModule;

assert_eq!(PgModule::KIND, anydb_base::EngineKind::Pg);
```

`PgModule` bind werklike huurdergoedkeuring, inkomende replikasie, `pgoutput`-uitgaande verkeer en die lynprotokolbedienertipe; die toepassingslaag registreer dit direk, sonder 'n plekhouerimplementering.

## Kenmerke

- Geen kenmerke nie: die enjin self
- `mock`: Akteiveer die in-proses TiKV/PD-simulator, vir toetsing en enkelmasjien-ontfouting
- `pg_abi`: Koppel aan die gasheer vir inheemse C-uitbreidings
- `builtin_all` en individuele uitbreidingskenmerke (`pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore`): Akteiveer ingeboude uitbreidings

`mock` word nie in vrystellingsbouings ingesluit nie.
