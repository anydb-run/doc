# anydb_pg_engine

Ugrađeni mehanizam PostgreSQL 19. Objedinjuje direktorij, sesije, DDL, DML, rutine, sekundarna stanja i logičku replikaciju u statički modul koji pokreće poslužitelj linijskog protokola.

## Riješeni problemi

Stek izvršavanja PostgreSQLa znatno je opsežniji od samog linijskog protokola. Miješanje mehanizma i poslužitelja protokola u istom crateu aplikacijskog sloja prisililo bi i druge mehanizme da se povežu s istim parserom i izvršnim sustavom, što bi dovelo do stalnog širenja aplikacijskog sloja i otežalo reviziju.

Ovaj crate zadržava samo dio mehanizma PostgreSQL:

- Trajna pohrana direktorija, organizacija direktorija i predmemorija deskriptora
- Izvršavanje sesije: cjelovit tijek `parser -> plan -> exec -> sysview -> gen`
- DDL, DML, particioniranje, indeksi, okidači i rutine PL/pgSQL
- Sekundarna stanja (HNSW, GIN, pretraživanje punog teksta, prelijev)
- Dvosmjerna logička replikacija i domaćin za proširenja priključaka

Neovisni o protokolu Keyspace, pretplate na promjene direktorija, GC i konfiguracija preuzimaju se iz [`anydb_runtime`](https://crates.io/crates/anydb_runtime); poslužitelj linijskog protokola preuzima se iz `anydb_pg_server`.

## Upotreba

```rust
use anydb_engine_spi::EngineModuleSpi;
use anydb_pg_engine::PgModule;

assert_eq!(PgModule::KIND, anydb_base::EngineKind::Pg);
```

`PgModule` uključuje stvarnu organizacijsku provjeru autentičnosti, dolaznu replikaciju, odlazni `pgoutput` i tipove poslužitelja linijskog protokola; aplikacijski sloj može ih izravno registrirati — bez stub koda.

## Značajke

- Nijedna značajka nije uključena: jezgra mehanizma
- `mock`: uključuje ugrađeni emulator TiKV/PD za testiranje i otklanjanje pogrešaka na jednom čvoru
- `pg_abi`: povezuje domaćin izvornih C proširenja
- `builtin_all` i zasebne značajke ekstenzija (`pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore`): uključuje ugrađene ekstenzije

`mock` izostavlja se iz izdanja za proizvodnju.
