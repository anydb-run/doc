# anydb_pg_engine

In-proses PostgreSQL 19-enjin. Dit voeg katalogus, sessie, DDL, DML, roetine, tweedevlaktoestand en logiese replikasie saam in 'n statiese module wat deur die draadprotokolbediener aangedryf word.

## Die probleem wat dit oplos

PostgreSQL se uitvoerstapel is baie groter as die draadprotokol self. Deur die enjin en die protokolbediener in 'n enkele toepassingslaag-kraam saam te voeg, word ander enjins gedwing om hierdie ontleder en uitvoerder te koppel, en word die toepassingslaag so opgeblaas dat dit moeilik word om te oudit.

Hierdie kraam behou slegs die PostgreSQL-enjindeel:

- Katalogusbewaring, org-katalogus en beskrywerkas
- Sessie-uitvoering: die volledige `ontleder -> beplanner -> uitvoerder -> stelselbeskouing -> gen`-pyplyn
- DDL, DML, partisionering, indekse, snellers en PL/pgSQL-roetine
- Tweedevlaktoestand (HNSW, GIN, voltekssoektog en uitspoeling)
- Bidireksionele logiese replikasie en die propaan-uitbreidingsgasheer

Protokol-agnostiese Keyspace, katalogusveranderingsintekening, GC en konfigurasie kom van [`anydb_runtime`](https://crates.io/crates/anydb_runtime); die draadprotokolbediener kom van `anydb_pg_server`.

## Gebruik

```rust
use anydb_engine_spi::EngineModuleSpi;
use anydb_pg_engine::PgModule;

assert_eq!(PgModule::KIND, anydb_base::EngineKind::Pg);
```

`PgModule` skakel werklike org-autentifikasie, inkomende replikasie, `pgoutput`-uitgaande en draadprotokolbediener-tipes aan; die toepassingslaag registreer dit direk—geen plekhouer-stubs is nodig nie.

## Kenmerke

- Geen kenmerke aangeskakel nie: die enjinkern
- `mock`: skakel 'n in-proses TiKV/PD-simulator aan vir toetsing en enkelknoop-ontfouting
- `pg_abi`: koppel die inheemse C-uitbreidingsgasheer
- `builtin_all` en individuele uitbreidingskenmerke (`pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore`): skakel ingeboude uitbreidings aan

`mock` word uit vrystellingsbouings uitgesluit.
