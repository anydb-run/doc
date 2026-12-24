# anydb_pg_engine

Ingebedde PostgreSQL 19-enjin. Dit integreer katalogusse, sessies, DDL, DML, roetines, sekondêre toestande en logiese replikasie in een statiese module wat deur 'n lynprotokolbediener aangedryf word.

## Probleme wat opgelos word

PostgreSQL se uitvoerstapel is veel groter as die lynprotokol self. Die enjin en die protokolbediener in dieselfde toepassingslaag-crate te kombineer, dwing ander enjins om ook hierdie ontleder en uitvoerder te koppel, wat veroorsaak dat die toepassingslaag voortdurend aanswel en moeilik ouditeerbaar word.

Hierdie crate behou slegs die PostgreSQL-enjindeel:

- Kataloguspersistensie, organisasiekatalogusse en beskrywerkas
- Sessie-uitvoering: die volledige `parser -> plan -> exec -> sysview -> gen`-pyplyn
- DDL, DML, partisionering, indekse, aanhekkers en PL/pgSQL-roetines
- Sekondêre toestande (HNSW, GIN, volteksoek, oorstroom)
- Bidireksionele logiese replikasie en die propaan-uitbreidingsgasheer

Protokolonafhanklike Keyspace, katalogusveranderingsintekeninge, GC en konfigurasie kom van [`anydb_runtime`](https://crates.io/crates/anydb_runtime); die lynprotokolbediener kom van `anydb_pg_server`.

## Gebruik

```rust
use anydb_engine_spi::EngineModuleSpi;
use anydb_pg_engine::PgModule;

assert_eq!(PgModule::KIND, anydb_base::EngineKind::Pg);
```

`PgModule` integreer werklike organisasie-autentisering, inkomende replikasie, `pgoutput`-uitgaande data en lynprotokolbediener-tipes; die toepassingslaag kan dit direk registreer—sonder placeholder-stubkode.

## Kenmerke

- Geen funksies is ingeskakel nie: die enjinkern
- `mock`: skakel die ingebedde TiKV/PD-simulator in vir toetsing en enkelknoop-ontfouting
- `pg_abi`: koppel die inheemse C-uitbreidingsgasheer
- `builtin_all` en die afsonderlike uitbreidingsfunksies (`pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore`): skakel ingeboude uitbreidings in

`mock` word in vrystellingsbouings uitgesluit.
