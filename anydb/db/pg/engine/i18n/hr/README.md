# anydb_pg_engine

Ugrađeni PostgreSQL 19 mehanizam. Objedinjuje katalog, sesiju, DDL, DML, rutine, stanje drugog stupnja i logičku replikaciju u statički modul kojim upravlja poslužitelj žičanog protokola.

## Problem koji rješava

Stek izvršavanja PostgreSQLa znatno je veći od samog žičanog protokola. Spajanje mehanizma i poslužitelja protokola u jednu kôru aplikacijskog sloja prisiljava druge mehanizme da povežu ovaj parser i izvršavač te povećava veličinu aplikacijskog sloja do te mjere da ga postaje teško provjeravati.

Ova kôra zadržava samo dio koji se odnosi na PostgreSQL mehanizam:

- Trajnost kataloga, katalog organizacije i predmemorija deskriptora
- Izvršavanje sesije: cijeli tijek `parser -> plan -> exec -> sysview -> gen`
- DDL, DML, particioniranje, indeksi, okidači i PL/pgSQL rutine
- Stanje drugog stupnja (HNSW, GIN, pretraživanje punog teksta, izlijevanje)
- Dvosmjerna logička replikacija i domaćin za proširenja priključaka

Neovisni o protokolu Keyspace, pretplata na promjene kataloga, GC i konfiguracija potječu iz [`anydb_runtime`](https://crates.io/crates/anydb_runtime); poslužitelj žičanog protokola potječe iz `anydb_pg_server`.

## Upotreba

```rust
use anydb_engine_spi::EngineModuleSpi;
use anydb_pg_engine::PgModule;

assert_eq!(PgModule::KIND, anydb_base::EngineKind::Pg);
```

`PgModule` povezuje stvarnu autentikaciju organizacije, ulaznu replikaciju, izlazni `pgoutput` i tipove poslužitelja žičanog protokola; aplikacijski sloj registrira ga izravno — nisu potrebne zamjenske potkose.

## Značajke

- Nijedna značajka nije omogućena: osnovni mehanizam
- `mock`: omogućuje ugrađeni simulator TiKV/PD-a za testiranje i otklanjanje pogrešaka na jednom čvoru
- `pg_abi`: povezuje domaćin izvornih C proširenja
- `builtin_all` i pojedinačne značajke proširenja (`pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore`): omogućuju ugrađena proširenja

`mock` se izostavlja iz verzija za objavu.
